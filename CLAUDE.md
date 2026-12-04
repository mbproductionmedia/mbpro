# MB Production Dashboard (MBPro)

This is the handoff file for the project. Claude Code reads `CLAUDE.md` automatically when it sits in the repo root, so keep it there and update it when things change.

## Owner and working preferences

- Owner: Mo (Mohammed Bucheeri), founder of MB Production, a solo photo/video/social media studio in Bahrain. Currency is BHD (BD), 3 decimals.
- Mo is not a developer. Explain changes in plain words, give step-by-step install instructions (which file to upload, which SQL to run), and show the order of steps when order matters.
- **Never use em dashes** in messages, UI copy or docs Mo will read.
- **Verify before stating.** Do not present unverified info as fact; label anything not checked. Never invent his business data (payment dates, amounts, clients). Earlier, test-fixture data was once mistaken for his real data; don't repeat that.
- Never ask for or handle his passwords or the Supabase service_role key.
- After any styling change, render and check every tab (a past CSS rewrite once deleted the table/badge/calendar styles).

## What the app is

A single-file PWA business dashboard used daily on iPhone (home-screen app) and a Mac browser. It tracks clients, projects, pricing/quotes, invoices, payments, shoot days and a calendar, and exports a yearly Excel report.

- Live URL: https://mbproductionmedia.github.io/mbpro/
- Hosting: GitHub Pages, repo `mbpro` under the GitHub account `mbproductionmedia`. Mo uploads files through the GitHub web UI (no git CLI so far).
- Database: Supabase project `mbproduction` (ref `ugrwamfzmoxbcgqsqugb`, free plan).
- Current version: **v11.2** (marker shown in the header next to the sync status).

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML + CSS + JS, ~184 KB). Source copy is named `mb-production.html` in the chat outputs; it is deployed as `index.html`. |
| `service-worker.js` | Network-first for pages, cache-first for static assets, ignores cross-origin requests (Supabase and CDN calls are never cached). `CACHE_NAME` is `mbpro-v7`. |
| `manifest.json` | PWA manifest. |
| `icon-192.png`, `icon-512.png` | App icons (icon-512 is also the in-app header logo and login logo). |
| `logo-invoice.png`, `signature.png` | Used on the printed/PDF invoice. |
| `MadaniArabic-{Light,Regular,SemiBold,Bold,ExtraBold}.woff2` | Invoice font. |
| `*.sql` | Migrations, run by hand in the Supabase SQL editor (see below). Not deployed. |

## Release checklist (every change)

1. Bump the version marker in the header (`&middot; v11` → `v12`).
2. Bump `CACHE_NAME` in `service-worker.js` when assets or caching changed (forces devices to drop old caches).
3. Syntax-check the scripts, then test in headless Chromium against a mocked Supabase (see Testing).
4. Tell Mo exactly which files to upload and which SQL to run, in order. If he says nothing changed: check the live version marker first (the live site was once still on v9 when he thought v10 was deployed).

## Tech and conventions

- Vanilla JS in **ES5 style** (`var`, `function`, `.then`), no framework, no build step, no npm deps at runtime. Keep it that way unless Mo agrees to a rebuild.
- External scripts are loaded lazily only for PDF export, from cdnjs: `html2canvas@1.4.1`, `jspdf@2.5.1`.
- State lives in global arrays: `projects`, `payments`, `clients`, `invoices`, `fixedPackages`, `customGear`, `projectDays`, plus `gSel` (selected gear for the open quote).
- Pattern: write to Supabase with `sb()`, then mutate the local array, then re-render with innerHTML builders. `loadAll()` loads everything; `startAutoRefresh()` reloads every 30 s; a `visibilitychange` handler pauses/resumes it.
- Escape user text with `esc()`. Prefer passing array indexes or `data-` attributes to inline handlers rather than raw names.
- html2canvas clones the page into an iframe, so inline `on*` attributes that fire during render (e.g. `ontoggle`) throw there. Use `addEventListener` for those.

## Supabase

### Data access
- REST via one helper: `sb(method, table, body, query)` → `SUPA_URL/rest/v1/<table>?<query>`, headers `apikey: <anon key>`, `Authorization: Bearer <user access token>`, `Prefer: return=representation`. On 401 it refreshes the token once and retries.
- The anon key in the HTML is public by design; security comes from RLS + login.

### Auth (added v10)
- Raw fetch to `/auth/v1/token?grant_type=password` and `grant_type=refresh_token` (not supabase-js). Session stored in `localStorage` key `mbpro_session` (wrapped in try/catch). Token refreshed 60 s before expiry and on 401. `doLogout()` calls `/auth/v1/logout` and shows the login overlay.
- Exactly one Auth user (Mo's business email). Public sign-ups should be OFF (Authentication → Sign In / Providers). Mo confirmed login works (Dec 2026).

### RLS
- `rls_lockdown.sql` enables RLS on every app table, creates policy `auth_all` (`FOR ALL TO authenticated USING (true) WITH CHECK (true)`) and revokes anon access. Mo ran it; the app works signed in.
- History: RLS errors `42501 new row violates row-level security policy` came from RLS being on while the deployed app (v9) had no login. Any new table needs the same policy or the app will silently get `[]` / fail on writes.

### Tables (columns the app uses)
- `projects`: id, client, contact, service, subservice, date, description, status (Quote/Active/Complete), quote, discount, discount_type, g_sel (json), edit_hours, edit_rate, outsource (json), commute_cost, pricing_mode ('legacy'|'fixed'|'custom'|'royalty'), package_id, package_name, package_variant, custom_price, value_photos, value_videos, value_complexity, value_usage, value_turnaround, value_revisions, royalty_rate, royalty_photos, royalty_videos, is_royalty, created_at.
- `payments`: id, client, project_id, mile (milestone), amount, date, type, created_at. A few early rows have no project_id.
- `clients`: name (used as the key in queries), contact, is_royalty.
- `invoices`: id, invoice_no, project_id, client, client_label (billing name printed on the invoice), date, line_items (json: title, sub, qty, rate), discount_qty, discount_rate, subtotal, discount, total, terms, paid_override (null|'paid'|'unpaid').
- `fixed_packages`: id, name, price, is_recurring, price_min, price_max. Variant selector shows only when min ≠ max.
- `custom_gear`: id, name, cat, cost.
- `project_days`: id, project_id, date, note (indexes on project_id and date).
- `fixed_expenses`, `logged_expenses`: still exist, no longer used (Profit tab was removed on Mo's request). Do not delete data.

### Migrations already run (in order)
`invoices_schema.sql`, `pricing_model_schema.sql`, `royalty_schema.sql`, `update_v5_schema.sql`, `rls_lockdown.sql`. **Pending at handoff:** `packages_v11.sql` (replaces old packages with Interior Design Photography 75, Videography 120, Social Media Retainer monthly at 0 for Mo to set in-app). Confirm with Mo whether he ran it.

## Features (v11), by tab

**Sign-in and sync:** private login; stays signed in per device; Log out button; Synced/Offline indicator; 30 s auto-sync; installable PWA.

**New:** add project (client, contact, service, sub-service, date, description); client autocomplete; Clients manager (collapsible, search, edit name/contact, delete). Renaming a client also updates `projects.client`, `payments.client`, `invoices.client`; `client_label` on invoices is never changed (audit). Deleting a client only removes the `clients` row.

**Gear (pricing):**
- Three pricing modes: Fixed Package, Custom Quote (value-based: photos, videos, complexity, usage, turnaround, revisions), Royalty.
- Royalty rate: 50 BD for photos or videos, 100 BD for both, +50 BD per extra photo set or reel. Royalty clients shown as tags plus an "add" dropdown; their projects open in Royalty mode.
- "Edit my packages": rename, reprice, mark monthly, add, delete packages in-app.
- Internal cost: edit hours × internal rate, gear chips (built-in `GEAR` list + custom gear merged into its category, marked "mine", with ✕), outsourcing lines, commute, discount (amount or %), cost floor warnings.
- Shoot days per project with labels; .ics export.
- Save quote; start project as Active without advance payment; send quote to invoice. `SERVICE_PRICING_MODE` maps sub-services to default mode/package.

**Ledger:** month view with status badges; carried-over projects as their own rows; edit (incl. price and gear), delete; Price button jumps to Gear.

**Invoice:** from project or blank; auto number; date; billing name; line items; discount row; optional PAID stamp; 4-point default terms (`DEFAULT_TERMS`) with reset; live A4 preview scaled to one page (`fitInvoiceToPage`); save in place (PATCH when loaded from history); paid status derived from payments with manual override; history grouped by month (latest open). **Save as PDF** builds a real PDF (html2canvas → jsPDF); on touch devices a "PDF ready" sheet calls `navigator.share` (needs a fresh tap on iOS), elsewhere it downloads. Print button: desktop print; in the iOS home-screen app it falls back to PDF (iOS PWAs can't `window.print()`).

**Income:** log payments (only projects with money due are listed); monthly view with descriptions and carried-over income; delete; yearly Excel (.xlsx, hand-built zip) report on a cash basis (by payment date).

**Calendar:** month grid of shoot days/projects; tap a day for details below; .ics export for a day or month.

## Default invoice terms
1. 25% advance on agreeing to the quotation, remaining 75% after submission of the work.
2. Content delivered within 5 days.
3. Two revision adjustments included; further revisions charged by the work required.
4. Agreeing to the invoice allows behind-the-scenes filming for marketing.

## Testing approach used so far
- Serve the folder on localhost, run Playwright Chromium, inject a fake session into `localStorage`, and route `*/rest/v1/*` to an in-memory mock (GET/POST/PATCH/DELETE with `col=eq.value` filters). Route cdnjs URLs to local `node_modules` copies of html2canvas/jspdf.
- Check: no page errors (ignore ServiceWorker registration errors on non-https), each tab renders, screenshots at desktop and iPhone 13 sizes, PDF rasterized with `pdftoppm` to inspect.
- This is a mock; say so when reporting, and ask Mo to confirm on his phone.

## Known context and open items
- Mo plans more changes to package categories; packages are now editable in-app.
- Bahrain VAT: 10%, mandatory registration above BHD 37,500 annual supplies (verified Nov 2026). Not implemented in the app.
- iOS limits: no `window.print` in standalone PWA, no home-screen widgets, no push without extra setup.
- Possible future: client-name fallback for old payments without project_id in the year report; password reset flow (the app does not handle Supabase recovery links, so reset by deleting/re-creating the Auth user or via the dashboard).

## v11.1 (Dec 2026)
- New tab (and the Ledger edit window): Service list is Photography / Video / Video Editing / Social Media Service. Sub-service list is built from the Gear packages (`fixedPackages`), matched to a service by keywords in the package name (`SERVICE_KEYWORDS`); packages that match no keyword appear under every service; "Custom quote" is always offered. Lists refresh when packages are added, renamed or deleted.
- Choosing a package as sub-service opens Gear in Fixed Package mode with that package selected. Old projects keep their saved sub-service (e.g. "Portraits") and it still shows when editing.
- `SERVICE_MAP` is no longer used for these dropdowns.

## v11.2 (Dec 2026)
- Calendar tab: "Retainer shoots" card under the calendar. Lists each retainer client (projects whose package is monthly/recurring or has "retainer" in the name) with "x of 2 planned" for the selected month, plus shoots done early for next month. Form: client, shoot date, "Counts for" (this month / next month, shooting early), optional label.
- Stored as normal `project_days` rows on the client's latest retainer project, note format `Retainer shoot N for YYYY-MM · label` (parsed by `parseRetainerNote`, shown via `dayLabel`). No SQL needed. `RETAINER_SHOOTS = 2`.
- Retainer shoots show in amber on the grid ("Shoot 1 · Client", or "Shoot 1 for Jan · Client" when early) and in .ics exports.
