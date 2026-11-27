# Usage-Metering Insights Console

Batch 4 — Section 3AG

A fully client-side B2B SaaS usage-metering dashboard. All numbers are computed in the browser from simulated account telemetry stored in `localStorage`. There is no backend.

## Features

| # | Page | What it does |
|---|------|--------------|
| 1 | Overview | KPI cards, platform API usage by tier, top 5 accounts closest to quota breach |
| 2 | Account Directory | Searchable and filterable list with 30-day sparklines |
| 3 | Account Deep-Dive | Per-account quotas, daily velocity chart, transparent rule audit |
| 4 | Cohort Comparison | Grouped and trend charts by tier or signup quarter |
| 5 | Upsell Pipeline | High Intent / Approaching Limit / Healthy columns with estimated expansion MRR |
| 6 | Rule Engine | Live sliders and toggles for upsell thresholds, rule logic preview, impact vs default rules |
| 7 | Usage Simulator | Inject traffic spikes, onboard new accounts, advance one day, reset data |
| 8 | Alerts & Logs | Chronological audit trail with filters and Acknowledge / Reviewed toggle |
| 9 | Billing Estimator | Tier comparison with overage calculation and monthly savings |
| 10 | Project Docs | Architecture pipeline, formula reference, team credits |

## Run locally

Open `index.html` in a browser. An internet connection is needed for the CDN scripts (React, Babel, Tailwind) and Google Fonts.

## Deploy with GitHub Pages

1. Push `index.html` and `README.md` to a GitHub repository.
2. In the repository, go to Settings → Pages.
3. Under Source, choose the `main` branch and the `/ (root)` folder, then save.
4. The site will be available at `https://<your-username>.github.io/<repo-name>/`.

## Rule logic

- **High Intent**: API usage rule AND consecutive-hot-days rule both pass.
- **Approaching Limit**: any one enabled rule passes.
- **Healthy**: no rule passes.

Default thresholds: API quota 80%, consecutive hot days 5, seat utilization 85%.

## Tech

React 18 (UMD), Babel Standalone, Tailwind CDN, Inter and JetBrains Mono fonts, inline SVG charts, `localStorage` for state.

## Team

| Member | Roll No. | Contribution |
|--------|----------|--------------|
| Bhargav Dixit | 2415000438 | Overview Dashboard & Account Sparkline Directory |
| Chaitanya Khurana | 2415000465 | Account Deep-Dive & Cohort Comparison Analytics |
| Deepak Yadav | 2415000484 | Upsell-Signal Pipeline & Transparent Rule Engine |
| Dev Kushwah | 2415000499 | Client-Side Usage Simulator & Threshold Alerts Log |
| Devesh Sharma | 2415000516 | Billing Tier Estimator & System Documentation |
