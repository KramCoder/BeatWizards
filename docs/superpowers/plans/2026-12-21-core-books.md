# Core Books (Plan 1 of 6) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A deployed, invite-only web app where the family sets up entities, properties and bank accounts, uploads monthly bank CSVs and receipt photos, has Claude sort transactions by property and category, reviews them, and sees per-property and portfolio financial dashboards with CPA exports.

**Architecture:** Next.js (App Router, TypeScript) in `property-agent/`, backed by Supabase (Postgres with row-level security, auth, storage). All business logic (CSV parsing, dedupe, ownership dating, commingling, categorization, receipt matching, metrics, exports) lives in pure TypeScript modules under `src/lib/` with unit tests; pages and server actions are thin wrappers over them. Claude is called server-side only, through the official `@anthropic-ai/sdk`.

**Tech Stack:** Next.js 15, TypeScript (strict), Tailwind CSS, Supabase (`@supabase/supabase-js`, `@supabase/ssr`, Supabase CLI for migrations and pgTAP tests), `@anthropic-ai/sdk` + `zod`, `papaparse`, Recharts, Vitest, Playwright.

**Spec:** `docs/superpowers/specs/2026-12-13-property-management-agent-design.md`

**Later plans (not in this one):** 2 Tenants & leases (incl. Zelle rent matching, rent collected vs expected, setup step for tenants/leases); 3 AI agent chat (incl. "describe it and I'll fill the form" setup help); 4 Market trends; 5 Hot Market Deals; 6 Property evaluation + Tax guide.

## Global Constraints

- App lives in `property-agent/`; never modify `rectified-flow/`.
- Internal use only: invite-only accounts; no public sign-up; everyone signed in sees everything (no per-user permissions).
- Every table has row-level security; anonymous and non-invited users read and write nothing.
- Money is stored and computed as integer cents (`bigint` in SQL, `number` in TS). Positive = money in, negative = money out.
- Dates are `YYYY-MM-DD` strings in TS and `date` in SQL.
- Transaction `source` values: `bank_csv`, `receipt`, `manual` (later `plaid`). Review status values: `suggested`, `confirmed`.
- Ownership: properties belong to a placeholder "owner" entity until the series LLC exists; reassignment keeps history and records an effective date; transactions before it stay with the prior owner.
- Commingling flags are surfaced for review, never silently fixed.
- Claude: model `claude-opus-5-5`; enable server-side refusal fallbacks (`betas: ["server-side-fallback-2026-07-01"]`, `fallbacks: "default"`); check `stop_reason` before reading content; API key only in server env (`ANTHROPIC_API_KEY`), never sent to the browser.
- Secrets live in host environment variables; `.env.example` lists names only.
- Financial records carry audit fields `created_by`, `created_at`, `updated_by`, `updated_at`.
- Budget target: Vercel Pro + Supabase Pro (~$45/mo); nothing in this plan adds a paid service.

## Review Focus

1. **The same bank CSV uploaded twice, or two months that overlap** → no duplicate transactions; but two genuinely identical rows in one file (two $25.00 Zelle payments from the same person on the same day) are both kept. Tests in Tasks 5 and 6.
2. **Bank CSV quirks** (separate debit/credit columns, `($1,234.50)` negatives, `$` and thousands separators, BOM, blank or summary rows at the end) → parsed correctly, or reported as numbered row errors; a row is never silently dropped. Test in Task 5.
3. **Claude is down, times out, refuses, or returns nothing usable** → the import still succeeds and rows stay unsuggested for manual review. Test in Task 7.
4. **A property moved into its series mid-year** → reports scoped to each entity split at the effective date; earlier transactions stay with the prior owner. Tests in Tasks 3 and 10.
5. **A property with no transactions, no value estimate, or zero cash invested** → dashboards show "—", never `NaN`, `Infinity` or a crash. Test in Task 10.

---

### Task 1: Project scaffold and money utilities

**Files:**
- Create: `property-agent/` (Next.js app via `create-next-app`, TypeScript, App Router, Tailwind, ESLint, `src/` dir)
- Create: `property-agent/vitest.config.ts`, `property-agent/.env.example`
- Create: `property-agent/src/lib/money.ts`
- Test: `property-agent/src/lib/money.test.ts`

**Interfaces:**
- Produces: `type Cents = number`; `parseMoney(text: string): Cents | null`; `formatCents(c: Cents): string` (e.g. `-123456 → "-$1,234.56"`).

- [ ] **Step 1: Scaffold**

Run from repo root: `npx create-next-app@latest property-agent --ts --app --tailwind --eslint --src-dir --import-alias "@/*" --use-npm`, then in `property-agent/`: `npm i -D vitest @vitest/coverage-v8` and add `"test": "vitest run"` to `package.json`. `.env.example` lists `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `ANTHROPIC_API_KEY`.

- [ ] **Step 2: Write the failing test**

```ts
import { parseMoney, formatCents } from "./money";
test("parses bank money formats", () => {
  expect(parseMoney("1,234.50")).toBe(123450);
  expect(parseMoney("$1,234.50")).toBe(123450);
  expect(parseMoney("-25")).toBe(-2500);
  expect(parseMoney("($1,234.50)")).toBe(-123450);
  expect(parseMoney("0.1")).toBe(10);
  expect(parseMoney("")).toBeNull();
  expect(parseMoney("abc")).toBeNull();
});
test("formats cents", () => {
  expect(formatCents(-123456)).toBe("-$1,234.56");
  expect(formatCents(0)).toBe("$0.00");
});
```

- [ ] **Step 3: Run it** — `npm test -- money` → FAIL (module not found).
- [ ] **Step 4: Implement `parseMoney` and `formatCents` in `src/lib/money.ts`.** Parse by string (strip `$`, `,`, spaces; parentheses mean negative), never via float multiplication of the whole value, so `0.1` → `10` exactly.
- [ ] **Step 5: Run it** — `npm test -- money` → PASS. Also `npm run build` → succeeds.
- [ ] **Step 6: Commit** — `git add property-agent && git commit -m "Scaffold property-agent app with money utilities"`

---

### Task 2: Database schema, invite-only auth and row-level security

**Files:**
- Create: `property-agent/supabase/config.toml` (via `npx supabase init`)
- Create: `property-agent/supabase/migrations/0001_core.sql`
- Create: `property-agent/supabase/migrations/0002_rls.sql`
- Create: `property-agent/supabase/seed.sql`
- Create: `property-agent/src/lib/supabase/server.ts`, `property-agent/src/lib/supabase/browser.ts`, `property-agent/src/middleware.ts`
- Create: `property-agent/src/app/login/page.tsx`
- Create: `property-agent/src/lib/db/types.ts` (generated)
- Test: `property-agent/supabase/tests/rls.test.sql`

**Interfaces:**
- Produces tables (all with `id uuid pk default gen_random_uuid()` and audit fields):
  - `members(user_id uuid unique references auth.users, email text unique, invited_at)` — the invite list.
  - `entities(name, kind text check in ('owner','master_llc','series'), parent_id uuid null, ein text null, tax_filing_type text null)`
  - `properties(name, address, property_type, units_count int, purchase_price_cents bigint null, purchase_date date null, value_estimate_cents bigint null, cash_invested_cents bigint null, usage text check in ('long_term','short_term','mid_term','vacant'))`
  - `property_ownership(property_id, entity_id, effective_from date)` — unique `(property_id, effective_from)`.
  - `units(property_id, label)`
  - `mortgages(property_id, lender, original_principal_cents, rate_bps int, term_months int, first_payment_date date, monthly_payment_cents)`
  - `bank_accounts(entity_id, institution, last4 text, nickname, default_property_id uuid null, csv_mapping jsonb null)`
  - `categories(name unique, kind text check in ('income','operating_expense','debt_service','capex','transfer'), tax_line text null)`
  - `import_batches(bank_account_id, filename, row_count, error_count)`
  - `transactions(bank_account_id null, date, amount_cents bigint, description, property_id null, category_id null, source text check in ('bank_csv','receipt','manual','plaid'), source_ref text, review_status text check in ('suggested','confirmed') default 'suggested', suggestion_confidence text null, dedupe_hash text unique null, import_batch_id null)`
  - `receipts(storage_path, vendor, date, total_cents, transaction_id null, extracted jsonb)`
  - SQL function `is_member() returns boolean` (true when `auth.uid()` is in `members`).
- Produces: `createServerClient()` in `server.ts` and `createBrowserClient()` in `browser.ts`, both typed with `Database` from `types.ts`.

- [ ] **Step 1: Write `0001_core.sql` and `seed.sql`.** Seed categories: income — Rent, Late fees, Other income; operating_expense — Repairs, Maintenance, Utilities, Insurance, Property tax, HOA, Management, Legal & professional, Advertising, Supplies, Travel, Other expense; debt_service — Mortgage payment; capex — Capital improvement; transfer — Owner contribution, Owner distribution, Transfer between accounts. `tax_line` for each is left null (configurable later, per spec §9).
- [ ] **Step 2: Write the failing RLS test** in `supabase/tests/rls.test.sql` (pgTAP):
  - anonymous role: `select count(*) from transactions` throws or returns 0 after a row is inserted as service role;
  - an authenticated user **not** in `members`: sees 0 rows in every table and cannot insert into `transactions`;
  - an authenticated user in `members`: can select and insert.
- [ ] **Step 3: Run it** — `npx supabase start && npx supabase test db` → FAIL (no policies). (Needs Docker. If Docker is unavailable in the build environment, record that, and run this in CI or on Darrien's machine before the task is approved.)
- [ ] **Step 4: Write `0002_rls.sql`**: enable RLS on every table; one policy per table `for all to authenticated using (is_member()) with check (is_member())`. Disable public sign-ups in `config.toml` (`enable_signup = false`); members are invited from the Supabase dashboard and added to `members` (documented in Task 11).
- [ ] **Step 5: Run it** — `npx supabase db reset && npx supabase test db` → PASS.
- [ ] **Step 6: Auth wiring.** Generate types (`npx supabase gen types typescript --local > src/lib/db/types.ts`); add `server.ts`, `browser.ts`, a `/login` page (email + password, plus magic link), and `middleware.ts` redirecting signed-out users to `/login` for every route except `/login` and `/api/health`.
- [ ] **Step 7: Verify** — `npm run build` passes; with local Supabase running, visiting `/` signed out redirects to `/login`.
- [ ] **Step 8: Commit** — `git commit -m "Add schema, invite-only auth and row-level security"`

---

### Task 3: Ownership dating and commingling rules

**Files:**
- Create: `property-agent/src/lib/ownership.ts`
- Test: `property-agent/src/lib/ownership.test.ts`

**Interfaces:**
- Produces:
  - `type OwnershipRecord = { propertyId: string; entityId: string; effectiveFrom: string }`
  - `ownerOn(history: OwnershipRecord[], propertyId: string, date: string): string | null` — entity owning the property on that date (latest `effectiveFrom <= date`), `null` if none.
  - `type CommingleCheck = { bankAccountEntityId: string | null; propertyId: string | null; date: string; categoryKind: string | null }`
  - `commingleReason(t: CommingleCheck, history: OwnershipRecord[], entityKinds: Record<string, string>): "account_entity_mismatch" | "inter_series_transfer" | null`

- [ ] **Step 1: Write the failing tests**

```ts
const h = [
  { propertyId: "p1", entityId: "owner", effectiveFrom: "2026-01-01" },
  { propertyId: "p1", entityId: "seriesA", effectiveFrom: "2027-03-15" },
];
test("owner before and after the move", () => {
  expect(ownerOn(h, "p1", "2027-03-14")).toBe("owner");
  expect(ownerOn(h, "p1", "2027-03-15")).toBe("seriesA");
  expect(ownerOn(h, "p1", "2025-12-31")).toBeNull();
});
test("flags a series account paying another series' property", () => {
  const h2 = [...h, { propertyId: "p2", entityId: "seriesB", effectiveFrom: "2027-01-01" }];
  const kinds = { owner: "owner", seriesA: "series", seriesB: "series" };
  expect(commingleReason({ bankAccountEntityId: "seriesA", propertyId: "p2", date: "2027-04-01", categoryKind: "operating_expense" }, h2, kinds)).toBe("account_entity_mismatch");
  expect(commingleReason({ bankAccountEntityId: "seriesA", propertyId: "p1", date: "2027-04-01", categoryKind: "operating_expense" }, h2, kinds)).toBeNull();
  expect(commingleReason({ bankAccountEntityId: "seriesA", propertyId: null, date: "2027-04-01", categoryKind: "transfer" }, h2, kinds)).toBe("inter_series_transfer");
});
```

- [ ] **Step 2: Run** — `npm test -- ownership` → FAIL.
- [ ] **Step 3: Implement** in `src/lib/ownership.ts`. `inter_series_transfer` applies when the account's entity is a `series` and the category kind is `transfer` (owner contributions/distributions to the master LLC still need review because Texas series separation depends on clean records). Before any series exists (all `owner`), nothing is flagged.
- [ ] **Step 4: Run** — PASS.
- [ ] **Step 5: Commit** — `git commit -m "Add ownership dating and commingling rules"`

---

### Task 4: Guided setup (entities, properties, units, mortgages, bank accounts)

**Files:**
- Create: `property-agent/src/app/setup/page.tsx` (step list with done/skip status)
- Create: `property-agent/src/app/setup/{entities,properties,bank-accounts}/page.tsx`
- Create: `property-agent/src/app/properties/[id]/edit/page.tsx` (units and mortgage on the property form)
- Create: `property-agent/src/app/setup/actions.ts` (server actions)
- Create: `property-agent/src/app/entities/[id]/move-property/page.tsx`
- Test: `property-agent/e2e/setup.spec.ts`, `property-agent/src/app/setup/actions.test.ts`

**Interfaces:**
- Consumes: tables from Task 2; `OwnershipRecord` from Task 3.
- Produces server actions: `createEntity(input)`, `createProperty(input: { …property fields, ownerEntityId: string, units: string[], mortgage?: {...} })` (also inserts `property_ownership` with `effectiveFrom = purchase_date ?? today`), `createBankAccount(input)`, `moveProperty(propertyId: string, toEntityId: string, effectiveFrom: string)`.

- [ ] **Step 1: Write the failing action test** (`actions.test.ts`, against local Supabase as a member): first visit with no entities auto-creates one `owner` entity named "Owner (before LLC)"; `createProperty` creates the property, its units, mortgage, and one ownership row; `moveProperty(p, seriesA, "2027-03-15")` adds a second ownership row and leaves the first; calling it with a date earlier than the latest existing row is rejected with message "Effective date must be after the current owner's start date".
- [ ] **Step 2: Run** — `npm test -- actions` → FAIL.
- [ ] **Step 3: Implement** the actions and pages. Setup page shows four steps (Entities, Properties, Bank accounts, then "Upload your first statement" linking to `/import`); each step has "Skip for now" and the page always shows which steps are unfinished. Bank account form offers "default property" only from properties owned by the chosen entity, with the hint "If this account only serves one property, pick it and every transaction will be assigned automatically."
- [ ] **Step 4: Write the e2e smoke** (`e2e/setup.spec.ts`): sign in as a seeded member, add a property with 2 units and a mortgage, add a bank account with that default property, see both on `/setup` marked done.
- [ ] **Step 5: Run** — `npm test -- actions` PASS; `npx playwright test e2e/setup.spec.ts --trace off` PASS.
- [ ] **Step 6: Commit** — `git commit -m "Add guided setup for entities, properties and bank accounts"`

---

### Task 5: Bank CSV parsing, mapping and dedupe keys

**Files:**
- Create: `property-agent/src/lib/ingest/csv.ts`, `property-agent/src/lib/ingest/dedupe.ts`
- Test: `property-agent/src/lib/ingest/csv.test.ts`, `property-agent/src/lib/ingest/dedupe.test.ts`, fixtures in `property-agent/src/lib/ingest/fixtures/*.csv`

**Interfaces:**
- Consumes: `parseMoney` (Task 1).
- Produces:
  - `type CsvMapping = { dateColumn: string; descriptionColumn: string; dateFormat: "MM/DD/YYYY" | "M/D/YY" | "YYYY-MM-DD"; amount: { kind: "single"; column: string; outflowsPositive: boolean } | { kind: "split"; debitColumn: string; creditColumn: string } }`
  - `type ParsedRow = { line: number; date: string; amountCents: Cents; description: string }`
  - `parseBankCsv(text: string, mapping: CsvMapping): { rows: ParsedRow[]; errors: { line: number; message: string }[] }`
  - `csvHeaders(text: string): string[]`
  - `dedupeHashes(bankAccountId: string, rows: ParsedRow[]): string[]` — same length and order as `rows`.

- [ ] **Step 1: Write the failing tests** with fixtures: `single.csv` (one signed amount column, BOM, quoted descriptions with commas), `split.csv` (Debit/Credit columns, `($45.00)` style), `trailing.csv` (2 good rows, a blank line, a "Total" summary row, an invalid date).

```ts
const r = parseBankCsv(read("trailing.csv"), mapping);
expect(r.rows).toHaveLength(2);
expect(r.errors).toEqual([{ line: 5, message: "Could not read date \"Total\"" }]); // blank lines are skipped, not errors
expect(r.rows.length + r.errors.length).toBe(3); // every non-blank data row is accounted for

const s = parseBankCsv(read("split.csv"), splitMapping);
expect(s.rows[0]).toEqual({ line: 2, date: "2027-01-03", amountCents: -4500, description: "HOME DEPOT #123, HOUSTON" });

const rows = [zelle25, zelle25copy]; // identical date, amount, description
const h = dedupeHashes("acct1", rows);
expect(h[0]).not.toBe(h[1]);                          // both kept
expect(dedupeHashes("acct1", rows)).toEqual(h);       // stable across re-uploads
```

- [ ] **Step 2: Run** — FAIL.
- [ ] **Step 3: Implement** with `papaparse` (`header: true`, `skipEmptyLines: "greedy"`). Dedupe hash = SHA-256 of `bankAccountId|date|amountCents|normalizedDescription|n`, where `n` is the occurrence index of that exact tuple within the file (0, 1, …). Overlapping uploads therefore match the same hashes.
- [ ] **Step 4: Run** — PASS.
- [ ] **Step 5: Commit** — `git commit -m "Add bank CSV parsing and dedupe keys"`

---

### Task 6: Ingestion pipeline and import screen

**Files:**
- Create: `property-agent/src/lib/ingest/source.ts`, `property-agent/src/lib/ingest/pipeline.ts`
- Create: `property-agent/src/app/import/page.tsx`, `property-agent/src/app/import/actions.ts`
- Test: `property-agent/src/lib/ingest/pipeline.test.ts`

**Interfaces:**
- Consumes: Task 5 functions; tables from Task 2.
- Produces:
  - `type NewTransaction = { bankAccountId: string | null; date: string; amountCents: Cents; description: string; source: "bank_csv" | "receipt" | "manual" | "plaid"; sourceRef: string; dedupeHash: string | null }`
  - `interface TransactionSource { kind: NewTransaction["source"]; read(): Promise<{ transactions: NewTransaction[]; errors: { line: number; message: string }[] }> }`
  - `bankCsvSource(bankAccountId: string, text: string, mapping: CsvMapping): TransactionSource`
  - `ingest(db: SupabaseClient<Database>, source: TransactionSource, opts: { filename?: string }): Promise<{ batchId: string; inserted: string[]; duplicates: number; errors: { line: number; message: string }[] }>` — inserts with `on conflict (dedupe_hash) do nothing`; sets `property_id` from the account's `default_property_id` when present.

- [ ] **Step 1: Write the failing test** (local Supabase): ingesting the same file twice inserts N then 0 (`duplicates = N`); ingesting a file that overlaps by 3 rows inserts only the new rows; rows from an account with a default property get that `property_id`; errors are returned and stored on the batch (`error_count`).
- [ ] **Step 2: Run** — FAIL.
- [ ] **Step 3: Implement** `source.ts` and `pipeline.ts`, then the `/import` page: choose bank account → upload CSV → if the account has no saved mapping, show a column-mapping form using `csvHeaders` with a 5-row preview → save mapping to `bank_accounts.csv_mapping` → import → result summary ("42 new, 3 already imported, 1 row couldn't be read: line 45 …") with a link to `/review`.
- [ ] **Step 4: Run** — PASS. Manual check: upload `fixtures/single.csv` twice through the UI; the second shows "0 new".
- [ ] **Step 5: Commit** — `git commit -m "Add ingestion pipeline and import screen"`

---

### Task 7: AI categorization

**Files:**
- Create: `property-agent/src/lib/ai/client.ts`, `property-agent/src/lib/ai/categorize.ts`
- Modify: `property-agent/src/app/import/actions.ts` (run categorization after ingest)
- Test: `property-agent/src/lib/ai/categorize.test.ts`

**Interfaces:**
- Consumes: inserted transaction ids from `ingest` (Task 6).
- Produces:
  - `getAnthropic(): Anthropic` (server-only; `import "server-only"`)
  - `type Suggestion = { transactionId: string; categoryId: string | null; propertyId: string | null; confidence: "high" | "medium" | "low" }`
  - `categorize(client: Anthropic, input: { rows: { id: string; date: string; amountCents: Cents; description: string; propertyId: string | null }[]; categories: { id: string; name: string; kind: string }[]; properties: { id: string; name: string; address: string }[]; examples: { description: string; amountCents: Cents; categoryName: string; propertyName: string | null }[] }): Promise<Suggestion[]>`
  - `suggestForTransactions(db, ids: string[]): Promise<void>` — loads context, calls `categorize` in chunks of 100 rows, writes `category_id`, `property_id` (only where still null), `suggestion_confidence`; status stays `suggested`.

- [ ] **Step 1: Write the failing tests** with a fake client object exposing `beta.messages.parse`:
  - valid output maps to suggestions; any `categoryId`/`propertyId` not in the provided lists becomes `null`;
  - a row with a preset `propertyId` keeps it even if the model suggests another;
  - fake returns `stop_reason: "refusal"` → returns `[]`; fake throws `Anthropic.APIConnectionError` → returns `[]`; `parsed_output: null` → `[]`;
  - `examples` are the 50 most recent `confirmed` transactions (asserted on the prompt passed to the fake).
- [ ] **Step 2: Run** — FAIL.
- [ ] **Step 3: Implement** with `client.beta.messages.parse({ model: "claude-opus-5-5", max_tokens: 16000, betas: ["server-side-fallback-2026-07-01"], fallbacks: "default", output_config: { effort: "low", format: zodOutputFormat(SuggestionsSchema) }, system, messages })` (confirm the beta binding against the SDK's README/tool-use docs; fix the call to whatever the installed SDK types accept). Categories and properties go in the system prompt (stable, cacheable); rows go in the user message. Catch errors with the SDK's typed classes, most specific first, and degrade to `[]`.
- [ ] **Step 4: Run** — PASS. Wire into the import action so a Claude failure leaves the import successful and the summary says "Couldn't auto-sort this time; rows are waiting in Review."
- [ ] **Step 5: Commit** — `git commit -m "Add AI categorization of imported transactions"`

---

### Task 8: Review queue

**Files:**
- Create: `property-agent/src/app/review/page.tsx`, `property-agent/src/app/review/actions.ts`
- Test: `property-agent/src/app/review/actions.test.ts`, `property-agent/e2e/review.spec.ts`

**Interfaces:**
- Consumes: `commingleReason` (Task 3); suggestions from Task 7.
- Produces: `confirmTransactions(ids: string[], patch?: { categoryId?: string; propertyId?: string | null }): Promise<void>` (sets `review_status = 'confirmed'`, `updated_by`); `addManualTransaction(input)` (source `manual`, status `confirmed`).

- [ ] **Step 1: Write the failing action test**: confirming with a patch updates all listed rows; confirming a row whose category is income/expense with no property is rejected ("Pick a property") unless the category kind is `transfer`; confirmed rows appear in the next `categorize` call's `examples`.
- [ ] **Step 2: Run** — FAIL.
- [ ] **Step 3: Implement.** Page lists `suggested` rows grouped by confidence (low first), with checkboxes, inline category/property pickers, "Confirm selected", "Set category for selected", and a red "Possible commingling" badge with the reason text from `commingleReason`. A manual-entry form handles cash payments.
- [ ] **Step 4: E2E** — seed 3 suggested rows; select 2, set "Repairs", confirm; they leave the queue.
- [ ] **Step 5: Run** — `npm test -- review` PASS; `npx playwright test e2e/review.spec.ts --trace off` PASS.
- [ ] **Step 6: Commit** — `git commit -m "Add review queue with bulk confirm and commingling flags"`

---

### Task 9: Receipt snapshots

**Files:**
- Create: `property-agent/src/lib/receipts/extract.ts`, `property-agent/src/lib/receipts/match.ts`
- Create: `property-agent/src/app/receipts/page.tsx`, `property-agent/src/app/receipts/actions.ts`
- Modify: `property-agent/supabase/migrations/0003_storage.sql` (private `receipts` bucket, members-only policies)
- Test: `property-agent/src/lib/receipts/match.test.ts`, `property-agent/src/lib/receipts/extract.test.ts`

**Interfaces:**
- Consumes: `getAnthropic` (Task 7), `ingest` with a `receipt` source (Task 6).
- Produces:
  - `type ReceiptFields = { vendor: string; date: string; totalCents: Cents; propertyHint: string | null }`
  - `extractReceipt(client: Anthropic, image: { mediaType: "image/jpeg" | "image/png" | "image/webp"; base64: string }): Promise<ReceiptFields | null>`
  - `matchReceipt(r: ReceiptFields, candidates: { id: string; date: string; amountCents: Cents; description: string }[]): string | null`

- [ ] **Step 1: Write the failing match tests**: matches when amount equals `-totalCents` and dates are within 5 days; with two such candidates, the one whose description contains the vendor's first word (case-insensitive) wins; if still tied, the closest date wins; no candidate within 5 days → `null`; an already-linked transaction is never a candidate (caller filters, asserted via the action test).
- [ ] **Step 2: Write the failing extract tests** with a fake client: valid parse → fields; refusal / error / null parse → `null`.
- [ ] **Step 3: Run** — FAIL.
- [ ] **Step 4: Implement.** Same Claude call pattern as Task 7, image as a base64 `image` content block, `effort: "low"`. The `/receipts` page uses `<input type="file" accept="image/*" capture="environment">` so phones open the camera; it uploads to storage, extracts, shows the fields for a person to correct, then links to the matched transaction or creates a `receipt`-source transaction (status `suggested`). If extraction fails, the person types the fields.
- [ ] **Step 5: Run** — PASS.
- [ ] **Step 6: Commit** — `git commit -m "Add receipt snapshots with extraction and matching"`

---

### Task 10: Financial metrics and dashboards

**Files:**
- Create: `property-agent/src/lib/metrics/index.ts`, `property-agent/src/lib/metrics/amortization.ts`
- Create: `property-agent/src/app/dashboard/page.tsx`, `property-agent/src/app/properties/[id]/page.tsx`, `property-agent/src/components/charts/*.tsx`
- Test: `property-agent/src/lib/metrics/metrics.test.ts`, `property-agent/src/lib/metrics/amortization.test.ts`

**Interfaces:**
- Consumes: `ownerOn` (Task 3); confirmed and suggested transactions.
- Produces:
  - `type Txn = { date: string; amountCents: Cents; categoryKind: "income" | "operating_expense" | "debt_service" | "capex" | "transfer" | null; categoryName: string | null; propertyId: string | null }`
  - `monthlyCashFlow(txns: Txn[], from: string, to: string): { month: string; incomeCents: Cents; expenseCents: Cents; netCents: Cents }[]` — every month in range present, zeros if empty; excludes `transfer`.
  - `noi(txns: Txn[]): Cents` — income minus operating expenses (excludes debt service, capex, transfer).
  - `expensesByCategory(txns: Txn[]): { categoryName: string; cents: Cents }[]` (sorted desc).
  - `capRate(annualNoiCents: Cents, valueCents: Cents | null): number | null`; `cashOnCash(annualCashFlowCents: Cents, cashInvestedCents: Cents | null): number | null` — `null` for null or ≤ 0 denominators.
  - `scopeToEntity(txns: (Txn & { date: string })[], history: OwnershipRecord[], entityId: string): Txn[]` — keeps transactions whose property was owned by `entityId` on the transaction date.
  - `interestForYear(m: { originalPrincipalCents; rateBps; termMonths; firstPaymentDate }, year: number): Cents`

- [ ] **Step 1: Write the failing tests**
  - `monthlyCashFlow` over Jan–Mar with data only in Feb returns 3 months, Jan and Mar zero.
  - `noi` excludes a −150000 mortgage payment and a −500000 capex row.
  - `capRate(1200000, null)` and `cashOnCash(500000, 0)` → `null`; `capRate(1200000, 15000000)` → `0.08`.
  - `scopeToEntity`: property moved on 2027-03-15 → March 10 row belongs to `owner`, March 20 row to `seriesA`.
  - `interestForYear` for $200,000 at 7.00% (700 bps), 360 months, first payment 2027-01-01 → first-year interest within ±$1 of $13,935 (check against a standard amortization table and pin the exact cents value the implementation produces once verified).
- [ ] **Step 2: Run** — FAIL.
- [ ] **Step 3: Implement** the metrics, then the pages. `/dashboard`: entity filter (All / each entity), date range (default year-to-date), KPI tiles (income, expenses, NOI, net cash flow, YTD vs same period last year), monthly cash-flow chart, expenses-by-category chart, per-property table (NOI, cap rate, cash-on-cash; `null` shown as "—"). `/properties/[id]`: same for one property plus its mortgage. A banner shows "N transactions still waiting for review" linking to `/review`. Rent collected vs expected is shown as "Coming with Tenants" (Plan 2).
- [ ] **Step 4: Run** — PASS. Manual check: a brand-new property with no transactions renders with zeros and "—", no errors in the console.
- [ ] **Step 5: Commit** — `git commit -m "Add financial metrics and dashboards"`

---

### Task 11: CPA exports, health check, deploy and operations guide

**Files:**
- Create: `property-agent/src/lib/export/csv.ts`, `property-agent/src/lib/export/scheduleE.ts`
- Create: `property-agent/src/app/exports/page.tsx`, `property-agent/src/app/api/exports/[kind]/route.ts`
- Create: `property-agent/src/app/api/health/route.ts`
- Create: `property-agent/docs/OPERATIONS.md`, `property-agent/README.md`
- Test: `property-agent/src/lib/export/export.test.ts`

**Interfaces:**
- Consumes: `scopeToEntity`, `interestForYear`, `noi` (Task 10).
- Produces:
  - `transactionsCsv(rows: …): string` — columns `Date,Property,Entity,Category,Description,Amount,Source,Status`.
  - `scheduleESummary(txns: Txn[], categories: { name: string; taxLine: string | null }[], mortgageInterestCents: Cents): { line: string; cents: Cents }[]` — groups by `tax_line`, falling back to category name; replaces the "Mortgage payment" total with the estimated interest line "Mortgage interest (estimated from loan terms)".
  - `GET /api/exports/transactions?entity=&from=&to=`, `GET /api/exports/schedule-e?entity=&property=&year=`, `GET /api/exports/everything` (zip of one CSV per table).
  - `GET /api/health` → `{ ok: boolean, db: "ok" | "error" }`.

- [ ] **Step 1: Write the failing tests**: CSV quoting (descriptions with commas and quotes round-trip through `papaparse`); Schedule E summary excludes `transfer` and `capex`, includes estimated interest, every exported page/route includes the line "Informational summary for your CPA. Not tax advice." as the first CSV row comment or page text.
- [ ] **Step 2: Run** — FAIL.
- [ ] **Step 3: Implement** exports, the `/exports` page (entity, property, year pickers), and the health route (unauthenticated, returns only `ok`/`db`).
- [ ] **Step 4: Run** — PASS.
- [ ] **Step 5: Write `docs/OPERATIONS.md`** for Darrien: creating the Supabase project and running migrations (`npx supabase link`, `npx supabase db push`); setting env vars in Vercel; inviting a family member (invite in Supabase Auth, then insert into `members`); daily backups (Supabase Pro) and the monthly "Export everything" download; restoring; rotating the Claude key; what `/api/health` is for (point a free uptime monitor at it). README: local dev in five commands.
- [ ] **Step 6: Verify** — `npm test` all PASS; `npm run build` succeeds; `npx playwright test --trace off` all PASS; `npx supabase test db` PASS.
- [ ] **Step 7: Commit** — `git commit -m "Add CPA exports, health check and operations guide"`
