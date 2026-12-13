# Property Management Agent — Design

Date: 2026-12-13
Status: Draft for owner review

## 1. Intent

A family-owned property company is starting to manage 7–8 properties and will
grow. Today everything lives in spreadsheets that are hard to keep up to date.
They want one internal web app, with an AI agent built in, that:

- keeps the books per property with as little typing as possible, and turns
  them into usable dashboards;
- manages tenants and leases;
- evaluates each property's usage options and improvement ideas;
- shows market trends for areas they own in or watch;
- surfaces investment opportunities ("Hot Market Deals") that match criteria
  they set;
- explains tax strategy options as informational guidelines;
- lets them ask questions across all of it in plain English.

**Success:** the family stops maintaining spreadsheets by hand; numbers are
current within a month; they can answer "how is each property doing?" in
seconds; and they hear about matching deals without searching.

## 2. Goals, non-goals, anti-goals

**Goals (v1)**
- Internal use by family members/staff only (a handful of logins).
- Getting financial data in cheaply: one-time spreadsheet import, monthly bank
  CSV upload with AI categorization, receipt photo capture.
- Dashboards: cash flow, NOI, expenses by category, per-property and portfolio.
- Tenant/lease records, rent status, renewal and maintenance tracking.
- AI agent (chat) grounded in the company's own data.
- Hot Market Deals from Rentcast listings plus county public-record leads,
  matched to saved criteria, with alerts.

**Non-goals (v1)**
- Automatic bank sync (Plaid) — designed for, not built. Import pipeline must
  accept new sources without redesign.
- Online rent collection / tenant portal / tenant logins.
- Public sign-up, multi-company tenancy, selling the product to others.
- Full double-entry accounting or tax filing. Export to the CPA instead.
- Per-user permissions (everyone sees everything in v1).

**Anti-goals (would be a failure even if it works)**
- Anything that needs as much manual upkeep as the spreadsheets.
- Presenting tax content as advice or telling the user what they should do.
- Scraping sites whose terms forbid it (Zillow, Redfin, Realtor.com), bypassing
  logins/CAPTCHAs, or storing copyrighted listing photos/descriptions.
- The agent inventing numbers: financial answers must come from the database.

## 3. Constraints

- Small budget: hosting ~$0–25/mo, plus AI usage and Rentcast tier.
- Low-maintenance: a non-developer family must be able to run it.
- Sensitive data (tenant PII, bank transactions): authenticated access only,
  encrypted in transit and at rest, regular backups.
- The repo currently holds an unrelated ML library (`rectified-flow/`); leave it
  untouched. The new app goes in its own top-level folder (`property-agent/`).

## 4. Approaches considered

| Approach | Trade-off | Decision |
|---|---|---|
| **Hosted web app** (DB + web UI + AI agent + scheduled jobs) | Works anywhere for the whole family, background deal alerts, scales; small monthly cost and needs proper auth/backups | **Chosen by owner** |
| Google Sheets as source of truth with app on top | Familiar, but keeps the failing system; hand edits break structure | Rejected |
| Local desktop app | Cheapest/private, but one machine, no phone, alerts only when on | Rejected |

Data-in approaches: **A) spreadsheet import + monthly bank CSV upload with AI
categorization + receipt snapshots — chosen**; B) Plaid bank sync — later;
C) Stripe rent collection — later, if ever.

Market data: free public data (trends) + Rentcast (listings, rent/value
estimates) + scrapers of county public records for off-market leads — chosen.
ATTOM, MLS feeds, AirDNA are possible later additions. Unofficial scrapers of
the big listing portals are excluded.

## 5. Decisions made with the owner

- Users: the family company only; starts at 7–8 properties.
- Financial ingestion: option A (above); future switch to bank sync expected.
- Platform: hosted web app.
- Tax: informational guide of options, each with "who typically qualifies" and
  "questions to ask your CPA"; persistent disclaimer.
- Deals: Rentcast + legal county-record scraping, respecting terms/robots.txt.

## 6. Design

### 6.1 Stack (builder's call, proposed)
- Next.js (TypeScript) web app, deployed on Vercel.
- Supabase: Postgres, auth (email magic link / password), file storage for
  receipts and uploads, row-level security limiting access to invited users.
- Claude API for categorization, receipt reading and the chat agent (tool use).
- Scheduled jobs (Vercel Cron or Supabase scheduled functions) for nightly deal
  refresh and market data refresh.
- Charts: a standard React charting library.
- Email alerts via a transactional email service.

### 6.2 Core data model
- `properties` — address, type, units, purchase price/date, current value
  estimate, mortgage (lender, balance, rate, payment), usage (LTR/STR/vacant).
- `units` — per property.
- `tenants`, `leases` — tenant contact info, unit, start/end, rent, deposit,
  status; renewal reminders.
- `transactions` — date, amount, description, property (nullable until
  assigned), category, source (`spreadsheet_import`, `bank_csv`, `receipt`,
  `manual`, later `plaid`), source reference, review status
  (`suggested` / `confirmed`), dedupe hash.
- `categories` — rent, repairs, utilities, insurance, taxes, mortgage interest,
  mortgage principal, management, capex, etc. Map to Schedule E lines where
  sensible so CPA export is clean.
- `receipts` — image, extracted fields, linked transaction.
- `maintenance_requests` — property/unit, description, status, cost.
- `deal_criteria` — saved searches (areas, price range, beds, min cap rate /
  cash-on-cash, property type).
- `deals` — source (`rentcast`, `county:<name>`), address, price, key facts,
  computed metrics, matched criteria, first seen, status (new/saved/dismissed).
- `market_metrics` — area, metric, period, value, source.

### 6.3 Modules
1. **Imports.** Upload existing spreadsheets → column-mapping screen → preview →
   import. Bank CSV upload → parse (per-bank column mapping saved once) → dedupe
   → AI suggests property + category per row (using description, amount,
   history of past confirmed rows) → review queue where a person confirms or
   corrects in bulk. Corrections feed future suggestions. Receipt photo (mobile
   friendly) → AI extracts vendor, date, amount, likely property → matched to an
   existing bank transaction when possible, otherwise creates one.
   Ingestion is a pluggable "source" interface so Plaid can be added later.
2. **Financial dashboards.** Portfolio and per-property: monthly cash flow,
   income vs expenses, expenses by category, NOI, cap rate, cash-on-cash, YTD
   vs last year, rent collected vs expected. Date range filters. Export to CSV/
   Excel (including a Schedule E–style summary per property for the CPA).
3. **Tenants.** Tenant and lease records, rent roll, who is late (based on
   expected rent vs received transactions), upcoming renewals/expirations,
   maintenance requests with cost tracking. No tenant logins in v1.
4. **Property evaluation.** For a property: compare usage options (long-term
   rental, short-term rental, mid-term, sell, renovate-and-hold) using its own
   numbers plus market rent/value estimates; list improvement ideas with
   estimated cost, expected rent/value lift and payback. AI-generated narrative
   with the numbers shown and assumptions editable.
5. **Market trends.** For owned and watched areas: home value and rent indices
   (Zillow Research / Redfin data center files), mortgage rates (FRED), HUD Fair
   Market Rents, Census income/population. Refreshed monthly.
6. **Hot Market Deals.** Nightly job pulls Rentcast listings for watched areas
   and runs county-record scrapers for configured counties (tax-delinquent,
   pre-foreclosure, auctions, where public and permitted). Each lead gets
   estimated rent, cap rate, cash-on-cash using the company's financing
   assumptions; leads matching saved criteria are listed and emailed as a
   digest. Store facts only, link to source. County scrapers are one module per
   county; start with the counties the family names.
7. **Tax strategy guide.** Curated informational pages (depreciation, cost
   segregation, bonus depreciation, 1031 exchange, STR rules, REPS, QBI, repairs
   vs improvements, home office, entity structure basics). Each: what it is,
   who typically qualifies, trade-offs, questions for your CPA. The agent may
   point out which topics may be relevant given the portfolio, framed as
   "worth discussing with your CPA". Disclaimer on every page.
8. **AI agent (chat).** Available on every page. Uses tools that query the
   database (financial summaries, transactions, leases, deals, market metrics)
   and run calculators; never states a figure it did not retrieve or compute.
   Read-only in v1, except proposing actions (e.g., "categorize these 12
   transactions as repairs") that a person confirms.

### 6.4 Security and operations
- Invite-only accounts; all tables protected by row-level security.
- Secrets (Claude, Rentcast, email) in host environment variables.
- Daily database backups (Supabase built-in) plus monthly full CSV export.
- Audit fields (who/when) on financial records.

## 7. Suggested build order
1. Foundation: project, auth, properties/units, data model.
2. Imports (spreadsheet, bank CSV, review queue, AI categorization).
3. Financial dashboards and exports.
4. Tenants and leases.
5. AI agent over the above.
6. Market trends.
7. Hot Market Deals (Rentcast first, then county scrapers).
8. Property evaluation.
9. Tax guide.

## 8. Left to the builder
- Exact libraries, UI component kit, chart library, email provider.
- Category list details and Schedule E mapping.
- Dedupe rules for transactions.
- Deal metric formulas and default financing assumptions (editable in settings).
- Prompt design and model choice for each AI task.
