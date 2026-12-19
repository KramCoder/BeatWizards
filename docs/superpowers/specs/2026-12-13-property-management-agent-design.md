# Property Management Agent — Design

Date: 2026-12-13
Status: Draft for owner review (updated 2026-12-19 with owner answers)

## 1. Intent

A family-owned property company is starting to manage 7–8 properties and will
grow. They are starting from the ground up: there are no existing records to
migrate, and they want to avoid the spreadsheets that are hard to keep up to
date.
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

**Success:** the family never needs to keep the books in spreadsheets; numbers are
current within a month; they can answer "how is each property doing?" in
seconds; and they hear about matching deals without searching.

## 2. Goals, non-goals, anti-goals

**Goals (v1)**
- Internal use by family members/staff only (a handful of logins).
- Fast setup from scratch: a guided setup for entities, properties, units,
  mortgages, tenants and leases.
- Getting financial data in cheaply: monthly bank CSV upload with AI
  categorization, receipt photo capture.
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
- Anything that needs as much manual upkeep as spreadsheets would.
- Presenting tax content as advice or telling the user what they should do.
- Scraping sites whose terms forbid it (Zillow, Redfin, Realtor.com), bypassing
  logins/CAPTCHAs, or storing copyrighted listing photos/descriptions.
- The agent inventing numbers: financial answers must come from the database.

## 3. Constraints

- Budget: hosting ~$45/mo (Supabase Pro for daily backups and no idle pausing,
  ~$25; Vercel Pro, since the free tier disallows commercial use, ~$20), plus AI
  usage and Rentcast tier.
- Maintainer: Darrien maintains the app himself. Keep it conventional and well
  documented; add health checks so breakages (e.g., a county scraper) surface
  as clear alerts rather than silent gaps.
- Ownership: a Texas series LLC is planned (not yet formed), each property in
  its own series, kept fully separate. The app must work before the LLC exists,
  then respect and reinforce the separation once it does (see 6.2).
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

Data-in approaches: **A) monthly bank CSV upload with AI categorization +
receipt snapshots — chosen** (originally included a spreadsheet import, dropped
because there are no existing records); B) Plaid bank sync — later;
C) Stripe rent collection — later, if ever.

Market data: free public data (trends) + Rentcast (listings, rent/value
estimates) + scrapers of county public records for off-market leads — chosen.
ATTOM, MLS feeds, AirDNA are possible later additions. Unofficial scrapers of
the big listing portals are excluded.

## 5. Decisions made with the owner

- Users: the family company only; starts at 7–8 properties.
- Ownership: Texas series LLC planned, one property per series, fully
  separate. Not yet formed. Leaning toward one bank account per series, not
  decided.
- Rent: mostly paid by Zelle.
- No existing records: properties, tenants, leases and mortgages are entered
  fresh.
- Deals start with Harris County and surrounding counties.
- Darrien maintains the app.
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
- `entities` — the master LLC and each series (name, type, EIN if any, tax
  filing type). Each property belongs to exactly one series. The model allows a
  series to own several properties, though the plan is one each. Until the
  LLC is formed, properties sit under a placeholder "owner" entity; moving a
  property into its series later is a simple reassignment that keeps history
  and records the effective date (transactions before it stay with the prior
  owner for reporting).
- `bank_accounts` — institution, last four digits, owning entity, optional
  default property. If an account belongs to a single-property series, every
  transaction in it is assigned to that property automatically; only accounts
  shared across properties need AI property assignment. (One account per
  series is the leaning, not decided; this handles shared accounts too.)
- `properties` — address, type, units, purchase price/date, current value
  estimate, mortgage (lender, balance, rate, payment), usage (LTR/STR/vacant).
- `units` — per property.
- `tenants`, `leases` — tenant contact info, unit, start/end, rent, deposit,
  status; renewal reminders. Tenants carry `payer_aliases` (the names their
  Zelle payments arrive under) for rent matching.
- `transactions` — date, amount, description, bank account, entity, property
  (nullable until assigned), category, source (`bank_csv`, `receipt`,
  `manual`, later `plaid`), source reference, review status
  (`suggested` / `confirmed`), dedupe hash.
- `categories` — rent, repairs, utilities, insurance, taxes, mortgage interest,
  mortgage principal, management, capex, etc. Map to Schedule E lines where
  sensible so CPA export is clean. The tax-line mapping depends on each
  entity's filing type (e.g., Schedule E vs. a partnership return), set per
  entity by the CPA's guidance; the builder makes this mapping configurable.

- `receipts` — image, extracted fields, linked transaction.
- `maintenance_requests` — property/unit, description, status, cost.
- `deal_criteria` — saved searches (areas, price range, beds, min cap rate /
  cash-on-cash, property type).
- `deals` — source (`rentcast`, `county:<name>`), address, price, key facts,
  computed metrics, matched criteria, first seen, status (new/saved/dismissed).
- `market_metrics` — area, metric, period, value, source.

**Series separation rules.** Every report, dashboard and export can be scoped
to one series. The app flags possible commingling: a transaction in one
series' account assigned to another series' property, or transfers between
series accounts. Flags are surfaced for review, never silently fixed.

### 6.3 Modules
1. **Setup and imports.** A guided first-run setup walks through entities
   (placeholder owner now, series later), each property and its units,
   mortgage terms, and current tenants and leases. Each step can be skipped and
   finished later; the AI agent can help ("I bought 123 Elm for $210k with a 30
   year loan at 7%" → prefilled form to confirm). Bank CSV upload → parse (per-bank column mapping saved once) → dedupe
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
3. **Tenants.** Tenant and lease records, rent roll, who is late. Rent arrives
   mostly by Zelle, which shows in bank CSVs as a deposit with the payer's
   name: match on payer alias + amount + date window against active leases;
   partial or ambiguous matches go to the review queue; a person can always
   "mark paid" by hand (cash, checks, odd cases). Also upcoming renewals/expirations,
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
   county. **Start with Harris County**, then surrounding counties (Fort Bend,
   Montgomery, Brazoria, Galveston, Waller, Chambers, Liberty) in an order the
   owner picks. Before building each county module, do a feasibility check:
   which records are public, whether bulk downloads exist (preferred over
   scraping), and what the site's terms and robots.txt allow. Counties that
   cannot be done legally are skipped. Each scraper reports a health status;
   failures email Darrien.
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
- A short operations guide in the repo for Darrien: deploys, keys, backups,
  restoring, and fixing a broken scraper.
- Audit fields (who/when) on financial records.

## 7. Suggested build order
1. Foundation: project, auth, data model, guided setup (entities, properties,
   units, mortgages).
2. Bank CSV import, review queue, AI categorization, receipts.
3. Financial dashboards and exports.
4. Tenants and leases.
5. AI agent over the above.
6. Market trends.
7. Hot Market Deals (Rentcast first, then county scrapers).
8. Property evaluation.
9. Tax guide.

## 8. Still to come from the owner (design handles either answer)
- When the series LLC is formed, and the final bank account setup (leaning
  one account per series).
- Order of the surrounding counties after Harris.

## 9. Left to the builder
- Exact libraries, UI component kit, chart library, email provider.
- Category list details and Schedule E mapping.
- Dedupe rules for transactions.
- Deal metric formulas and default financing assumptions (editable in settings).
- Prompt design and model choice for each AI task.
