# Changelog

## 1.5.3 — 2026-12-06 (last two open issues)

- **Excel "Unicode text" CSVs now import** (O-01). They are UTF-16 with a byte-order mark; the safety check read their NUL bytes as binary and refused them. Files with a UTF-16 mark are now decoded as UTF-16 everywhere a CSV, TSV or JSON is read; a NUL byte without the mark is still refused.
- **Deleting a source while its video is processing leaves nothing on disk** (O-02). If the source is gone when the job ends, its media folder (sampled frames) is removed again.
- Tests: 136 passing (2 new).

## 1.5.2 — 2026-11-17 (pass 3: model-based testing)

Found by a seeded generator that drives the real app through every action in every state, every pair of actions, every lifecycle path, pairwise settings, fuzzed inputs and long random sequences, with the money checked after every step. Details: `EXHAUSTIVE_QA_REPORT.md`.

**Fixed: money**
- **Creator share could be one cent short.** 30% of 19 + 120.50 + 120.50 − 0.85 fee is 77.745, which rounds to 77.75; float sums gave 77.74, and every statement, CSV, PDF, portal and payout file carried it. Shares are now worked out in exact decimals.
- **Amounts with fractions of a cent were stored as typed** (or imported), so gross showed $0.01 for a $0.015 sale while the shares used the unrounded amount. Every money input is now stored in whole cents (half-up).
- **One bad number could break a record for good.** Infinity, 1e999 or 1e308 in a price, sale, cost, payout, guarantee or experiment result was stored, and from then on that page (and the dashboard) answered "Something went wrong". Such numbers are refused with a plain message.
- **More purchases than visits** (a typo) crashed the experiment page, the experiments list and the dashboard. It now shows a note asking you to check the numbers.

**Fixed: consistency and safety**
- An opportunity that already has a product can no longer be rejected (the page already hid the button; the API and the experiment "Stop" decision didn't agree).
- CSV exports (statement, payout file, report CSVs) neutralise cells a spreadsheet would run as a formula (`=`, `+`, `-`, `@`), including audience quotes copied from the internet.
- Malformed links (over-long names, hidden right-to-left characters, bad ports) are refused in plain words instead of an error.
- Unknown values for the AI provider, theme or Whisper model are refused (an unknown provider made the dashboard fail).
- An invalid audience status, a CSV with a cell over the size limit and a `null` name or status were answered with an error page; they now get a plain message or are ignored.
- A refused request no longer echoes the rejected value back (it could itself fail to send).
- **Two creators could end up with the same name** (by renaming one), and "Add creator" with that name then attached the new audience to whichever came first. Renaming to a name already in use is refused; names match regardless of case, including letters like Ñ.

**UX**
- Leaving the product setup or the deal form with unsaved edits (sidebar, breadcrumbs, closing the tab) now asks first.
- The experiment page explains that Stop doesn't reject an idea that already has a product.
- A page for something that no longer exists (deleted, or an old link) offers "Go to the dashboard" instead of a "Try again" that could never work.

## 1.5.1 — 2026-11-16 (live-app QA pass)

Found by operating the running app like a person: real mouse clicks and typing, keyboard only, phone width, two windows at once, a slow network, the AI engine and the app server stopped mid-task. Details and evidence: `LIVE_QA_REPORT.md`.

**Fixed: money and data**
- **Cancelling a deal edit didn't throw it away.** Change 70% to 60%, press Cancel, later open the form to fix a note and save: the 60% was saved too, and every balance changed. The form now always reopens on the saved terms.
- **A second window could silently overwrite newer deal terms.** A page opened before someone changed the deal now gets "These deal terms were changed in another window… Nothing was saved" instead.
- **Saving a product from an out-of-date window reverted other fields** (for example a newer price). Only the fields you changed are sent.
- **A follower count typed as "12,5k" was dropped without a word.** Counts like 12500, 12,500, 12.5k and 1.2M are understood; anything else gets a plain message. Channel errors now show inside the channel dialog.
- **A blank creator, audience or product name** was ignored or saved. It is now refused with "can't be blank".

**Fixed: keyboard and screen readers**
- Dialogs keep keyboard focus inside them, start on the first field and give focus back when closed. A stray click on the dimmed background no longer closes a form and loses what you typed.
- The file drop zone, problem rows and source rows work with Tab + Enter. Pressing Enter on a quote opened the evidence drawer and closed it again at once; it now stays open.
- A "Skip to main content" link for keyboard users.

**Improved**
- **Stop analysis** button while an analysis runs (with a confirmation).
- When the local AI engine stops mid-analysis, the message says so in plain words, and the Run button comes back by itself once the engine is restarted.
- Phone width: status filters wrap instead of hiding two options, label/value lists stack, wide tables scroll inside their card, the new-creator channel row fits.
- Research Library keeps your search and filters when you open a result and press Back.
- Closing an asset draft with unsaved edits asks first. Rejecting an opportunity asks first, and isn't offered once a product exists. Removing a channel asks first.
- The analysis model list no longer offers the embedding model (which can't analyze). "Add content first" no longer shows while imports are still waiting.
- Dashboard shows the 8 latest activity items, with "Show all".
- Settings shows the chosen vision model even while the AI engine is off.
- A "Skip to main content" link; the e2e full journey no longer hangs on exit.

## 1.5.0 — 2026-11-16 (production-readiness audit)

A full audit: every page and button driven in headless Chrome on a scratch copy, plus an independent security review. Details: `ISSUE_TRACKER.md` (36 issues fixed), `QA_MATRIX.md`, `FINAL_READINESS_REPORT.md`.

**Fixed: serious (P1)**
- **Reprocessing a source deleted the evidence behind finished analyses**: quotes, signals and opportunity links. They are now kept and re-linked (migration 005).
- **The launch gate could be skipped through the API** (draft → paused → launched). Only launched products can be paused, and launch needs a recorded approval.
- **Importing a video sent its frames to an external AI with no per-run consent** whenever one was the active provider. Imports now use only the local vision model.
- **DNS rebinding** could make a link fetch reach this Mac or the local network. The address actually connected to is now checked.
- **Describing video frames locked the database**, so other saves could fail.
- **A small analysis could run for 30+ minutes** at the opportunity stage. With fewer than 6 verified signals, product ideas are skipped with a plain reason.

**Fixed: money**
- Dashboard "Owed to creators" no longer nets off an overpaid creator.
- Statements warn about undated orders left out of a period, orders outside the deal term, and changed deal terms.
- Checkout sync warns when it couldn't read every page.
- Money dates must be YYYY-MM-DD. A refund can't exceed its sale. A deal can't end before it starts.
- Confirmation before deleting orders and costs, and before recording a payout bigger than the balance.

**Fixed: other**
- Flagged asset claims must be confirmed in the API too, not just the UI.
- CSV imports handle BOM headers, single-column files with commas, extra cells and very long fields. JSON with a BOM works. DOCX decompression bombs are refused.
- Settings are type-checked: the string "false" can no longer switch external AI on.
- API keys in request URLs are no longer written to the log.
- Ingested text can't close the prompt's untrusted-material wrapper.
- Cancelled jobs stay cancelled, and a cancelled analysis or import is closed out.
- Progress no longer shows the previous stage's label.
- Unknown `/api` paths return a 404.
- Retired products can be reopened as drafts.
- Faint and warning text now meet WCAG AA contrast.
- The sidebar becomes an icon rail in narrow windows.

**New:** the `e2e/` folder (headless journey, route sweep and edge-case scripts). The automated suite went from 82 to 117 tests.

## 1.4.0 — 2026-11-06 (all checkouts, models verified for real)

- **Shopify and Lemon Squeezy checkout sync** (read-only), alongside Stripe and Gumroad.
  - **Shopify** counts only this product's line items and refunds, and takes the channel from `utm_source` on the landing page. The token is only ever sent to your `*.myshopify.com` store.
  - **Lemon Squeezy** matches each order on its first item.
  - Neither reports payment fees per order. Those orders show the existing "fees missing" warning.
- **Migration 004** rebuilds the products table so the new providers are allowed. The migration runner now switches foreign keys off for table rebuilds, so sales and costs are kept. A test covers this.
- **Grouping by meaning is better.** Text sent to `nomic-embed-text` now gets the `clustering:` task prefix it was trained with. The number of groups is picked by separation quality (silhouette score, Ward linkage) rather than a fixed fraction. In a real test the gluten-free requests went from merged with equipment questions to their own group.
- **Verified with the real models** (now installed): `qwen2.5vl:3b` described video frames and an image accurately, in about 70 s. Embedding sampling on 700 comments kept 6 rare gluten-free requests that likes-only sampling dropped (0).
- Tests can no longer reach the real local AI engine, so results don't depend on which models are installed.

## 1.3.0 — 2026-11-06 (roadmap: money features, analysis extras, public repo)

Now on GitHub: https://github.com/MatchappAI/audienceos (public), with CI (pytest + frontend build).

**Money (Creators & Revenue, product page)**
- **Deal options.** *Loss carry-forward*: losses on one product, or in an earlier period, are offset against later profit before the creator's share (deal-wide, cumulative). Off by default, so losses are still never charged to the creator. *Minimum guarantee*: a recoupable monthly minimum for each completed month since the deal start, optionally capped. Statements show earned share, guarantee top-up, entitlement and any loss carried forward.
- **Payout file.** "Payouts due" on Creators & Revenue lists every creator with a balance owed. The CSV download uses Wise's batch-payment columns, and any bank can read it as a plain list. Demo creators are excluded, and missing emails are flagged.
- **PDF statement** with approval and acknowledgement lines and a SHA-256 fingerprint. An unchanged statement always produces the same fingerprint.
- **Creator view (read-only portal).** One self-contained HTML page per creator, covering earnings, statement, products, channels and payouts. It contains no scripts and is served with a strict CSP. Open it or download it to send.
- **Next tests (optimization loop).** Rules-based suggestions on each launched product: tracking, offer rework, price test (+25% or −20% depending on refunds), the best channel or a second channel, refunds, margin, and pending revisions. Each one states its numbers and can prefill an experiment. `/api/optimize` compares launched products side by side.
- **Checkout sync (read-only)** from Stripe Payment Links (restricted key) and Gumroad (access token). Re-syncing is safe, refunds and fees on existing orders are updated, and non-USD orders are flagged. Keys are stored in the Keychain and sent only to the provider's API host.

**Analysis**
- **OCR** for scanned PDFs and images, using Apple Vision through a small Swift helper that compiles on first use into `data/bin/`. When OCR is unavailable, the source shows an "OCR unavailable" note.
- **Embedding sampling/clustering** with local `nomic-embed-text`. Large comment sets are sampled across topics, and signals beyond the clustering window attach to the nearest theme. Without the model it falls back to keyword grouping.
- **One-click model downloads** in Settings for the vision models (`qwen2.5vl:3b`/`7b`) and `nomic-embed-text`, with layer-aware progress.

**Fixed**
- When the 8-item limit applied, the dashboard could drop a running analysis from Next actions. Running analyses are now always listed first.

## 1.2.0 — 2026-11-06 (new icon, end-to-end run, fixes)

**New icon.** A blue rounded square with a white creator dot sending out arcs of audience dots. One gold dot marks the signal that pays. It's on the Desktop app (`AudienceOS.icns`; the stock applet `Assets.car` was removed so macOS uses it), and a simplified version is the sidebar mark and browser-tab icon. Sources and the generator script are in `docs/brand/`.

**Fixed (found by driving the whole loop in the UI on a fresh copy)**
- **The landing page showed the wrong price.** Drafts render at the opportunity's test price, so the button said "Get it — $50" while the product sold at $39. The page now uses the product's price (the same product its checkout link already came from). Launch approval also warns when an asset's text quotes a different amount.
- **A flagged draft could be approved in one click.** When the claim review flags something, Approve now stays disabled until you tick "I fixed or checked the flagged claim".
- **Opportunity page made duplicate experiments.** Once an experiment or product exists, the header shows *Open experiment* / *Open product*. *New experiment* is still there if you want a second test.
- **Criteria without thresholds were blamed on "missing data".** Go/no-go now says "Set a threshold for each success criterion", and the row shows a *set a threshold* badge.
- **The dashboard asked you to start an analysis that was already running.** It now says the analysis is running.
- **A mistyped audience tab URL showed a blank page.** It now opens the overview.
- **Audience Intelligence showed "Analysis in progress" twice.** It now shows it once.

## 1.1.0 — 2026-11-05 (session 2: bugs, live verification, polish)

**Bugs fixed**
- **Theme/evidence IDs in prose:** the opportunity prompt now forbids `T#`/`E#` in text fields. Any that slip through are stripped (including lists like `(T1, T3)` and `[E1-E3]`) from every free-text field and gap before storing, and from auto-written experiment hypotheses.
- **`existing_spending` mislabels:** the reported mislabels came from analysis `an_50a6d9292370414f` (21:17 UTC), the earliest run, made before the lexical guard. Later runs on the same quotes stored `engagement`/`curiosity`. Every stored signal now passes `rules.guard_intent` in `store_signals` (one chokepoint for every path). When explicit buying language is present it decides the label, e.g. "Where can I buy…" becomes `buying_question`. Regression tests cover the exact quotes.
- **Product "Draft" despite sales:** a material edit (name, price, pricing model or checkout link) after approval or launch now records what changed, when, and who approved it before. Products expose `reapproval`. The UI shows "Back to draft — price changed after launch; re-approve to relaunch. Sales history is kept." on the product page, product list, statement and dashboard.
- **Library content results lack `source_id`:** content, comment and evidence results now carry `source_id`. The Library links straight to the source (`?source=…&item=…` opens the drawer on that item).
- Date inputs defaulted to the **UTC** date, so evening entries were dated tomorrow. They now use the local date.
- `stop.sh` didn't stop the bundled AI engine when it had been started with a relative path. It now matches on the executable path, and never touches a system Ollama.
- An interrupted analysis left its AI-call log rows "running". They are now closed out with it.
- **Asset drafts lost when the model omitted the title.** Found in the fresh-DB run: `qwen2.5:7b` returned an *offer* without `title` twice, so the job failed. The title is now optional and falls back to "<Kind> — <product>".
- **Deleting an audience (or the demo) left files behind** in `data/media` and `data/reports`. They are now removed with it.
- The Pydantic warning about the `copy` field is gone (the field is renamed internally; the API still accepts `copy`).
- **Invented contact details:** the same draft contained a made-up website for the demo creator. The claim review now flags every link, email and phone number in a draft for replacement with the creator's real one.

**Clarity & polish (4 passes)**
- The dashboard always has a next step: review proposed opportunities, decide on experiments with results, create the product for a validated idea, re-approve, mark launched, import first orders.
- The Sources tab says when everything is ready ("N sources ready → Run analysis") or still processing.
- The analysis empty state no longer offers "Go to analysis" while running or when already there, and says the job survives a restart.
- Experiments: an orders-vs-daily-rows purchase mismatch is a visible warning. The metrics table is readable in the sidebar. Criteria show units (`≥ 2%`). Overriding the recommendation is labeled. Auto-hypotheses read as sentences.
- Opportunities: header actions wrap cleanly. The fee hint separates payment fees from fulfillment. "Missing evidence" no longer repeats "Unknown".
- Products: the storefront form fits the sidebar, and input placeholders are no longer truncated.
- Landing pages: a sentence-length call to action becomes a lead paragraph above a short button. The product's checkout link is used when the experiment has none.
- Statement CSV: money to the cent, whole order counts. Backups are named in local time.
- "Generate report" is disabled until an analysis exists, and the empty state links to the analysis.
- Settings only offers vision-capable models for frame analysis. "Excl. demo" labels are on dashboard totals. Pluralization fixes. The analysis duration estimate now matches measured runs.

**Docs:** README, FEATURES, TESTING, AUDIT and PROGRESS_LOG added.

**Tests:** 29 → 56.

**Data:** `~/AudienceOS/data` was reset to a clean, empty database after verification. A backup of the verified demo state is in `data/backups/audienceos_2026-11-05_202945.db`.

## 1.0.0 — 2026-11-05

**Foundation**
- Local server on 127.0.0.1:8760; SQLite with migrations `001_init` and `002_agency`.
- Persisted background jobs that resume after a quit or crash.
- Project-local Ollama runtime with `qwen2.5:7b` and `qwen2.5:3b`; Whisper `base`; bundled FFmpeg.

**Ingestion**
- Files: text, Markdown, HTML, PDF, DOCX, CSV and JSON (comments, analytics or plain tables), audio, video and images.
- URLs: YouTube (oEmbed, plus the YouTube Data API with a key), TikTok and X (oEmbed), Reddit (public JSON, respects robots.txt), RSS/Atom, Substack, Apple Podcasts (lookup → RSS, optional local episode transcription), and generic web pages.
- Instagram, Facebook and LinkedIn are honestly reported as unsupported, with export instructions.
- SSRF protection, file sniffing, size caps.
- Comment deduplication, spam flags and hashed authors.

**Intelligence**
- A 7-stage pipeline with validated schemas.
- Every quote is verified against its source, and evidence links go back to the comment or the timestamp.
- Strong-intent guard; intent counted per distinct voice; a split pass for over-broad clusters.
- Opportunities must cite evidence (up to 8 quotes from their own themes).
- Configurable scoring rubric; scenarios with formulas.

**Validation**
- Experiments with success criteria, manual and CSV results, and order imports (idempotent).
- Separate-denominator metrics, a 95% interval on conversion, and go/revise/stop recommendations plus a recorded decision.
- Asset generation (13 types) with rule-based and AI claim review, approval, preview under a strict CSP, and export to MD/HTML/DOCX.
- Safe calculator generation.

**Reports & library**
- Reports in HTML, PDF, JSON and CSV.
- Library search across everything; database backup; per-audience JSON export.

**Agency operations (pilot readiness)**
- Creators carry a pipeline stage, contact details and a deal (configurable revenue share and basis).
- Products have a launch gate: checklist, https checkout link, all assets approved, named approver. Changing price, name or link sends the product back for approval.
- Sales come from checkout CSV imports or manual entry, with channel attribution and duplicate protection.
- Costs are recorded as shared or agency-only. Payouts are tracked, and creator statements (with a period filter and CSV export) show the balance owed.
- The dashboard shows product sales and the total owed to creators.

**Fixes found in testing**
- PyAV decode error on video transcription → decode our own WAV.
- The 7B model mislabeled frustration as "spending" → lexical guard.
- Over-broad clusters → specific-theme prompt and an automatic split pass.
- Every opportunity citing all evidence → limited to its own themes.
- Pasted comments didn't report duplicates/spam.
- Timestamp lookup when a quote starts at a marker.
- Cent rounding on statements (half-up).
- Interrupted analyses left "running" → now resumed, with the stale run closed out.
- Non-deterministic local model output → seed 42, temperature 0.
