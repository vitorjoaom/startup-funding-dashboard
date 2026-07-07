# Startup Funding Analytics Dashboard

An interactive Power BI dashboard analyzing 26 startup/company funding rounds (VC, private equity and debt financing) scraped from public news sources, spanning March–August 2024. Built to demonstrate end-to-end BI craft on a small, messy real-world dataset: text parsing, dimensional modeling, multi-value field handling, time intelligence and layout design — not just charting.

**File:** `report37.pbix`

## Contents
- [Data source](#data-source)
- [Data model](#data-model)
- [Calculated columns](#calculated-columns)
- [DAX measures](#dax-measures)
- [Dashboard pages — design rationale](#dashboard-pages--design-rationale)
- [Key insights & perceived strategies](#key-insights--perceived-strategies)
- [Technical nuances & fixes](#technical-nuances--fixes)
- [Limitations](#limitations)

## Data source

A flat CSV extract with one row per funding round: `Website Domain`, `Effective date`, `Found At` (date the article was published), `Financing Type` / `Financing Type Normalized`, `Categories`, `Investors`, `Investors Count`, `Amount` (free-text, mixed currencies), `Amount Normalized` (pre-converted to USD), `Source Urls`.

Two fields arrive as **stringified lists** rather than atomic values — `Categories` looks like `["series_b", "venture"]` and `Investors` is a comma-separated string like `"alantra.com, blueearth.capital"`. Neither is analysis-ready as-is; both needed unpivoting (see [Data model](#data-model)).

`Amount` is free text in five different notations (`$1.9b`, `£41.7m`, `US$8 million`, `AU$10.7M`, `CAD$2.5M`, `$24.6 million CAD`...). `Amount Normalized` already carries the USD-converted value, but the original currency was thrown away in that conversion — recovered with a parsed `Original Currency` column (see below) because "what currency did this round close in" is itself a useful cut of the data.

## Data model

```
Business Funding Data (fact, 26 rows)
        │  Best Date  →  Calendar[Date]   (single active relationship, one-to-many)
        │
        ├── Categories Bridge   (calculated table, unpivoted — 35 rows)
        └── Investors Bridge    (calculated table, unpivoted — 37 rows)

Calendar (calculated date table, marked as Date Table)
```

**Why a dedicated `Calendar` table instead of Power BI's auto date/time tables:** the fact table has two possible date columns (`Effective date`, often blank, and `Found At`, always populated) and the auto-generated tables created one hidden date table per column — two disconnected date hierarchies with no single table to drive time intelligence. Replaced both with:
- `Best Date` — a calculated column that coalesces `Effective date` with `Found At`, so every row has one canonical date to filter by.
- A single `Calendar` calculated table (`CALENDAR()` + `ADDCOLUMNS`) spanning the min/max of `Best Date`, marked as the model's official Date Table.

**Why two bridge tables:** `Categories` and `Investors` are multi-valued per deal. Counting or summing directly on the fact table by category or investor would double-count (a deal tagged `["seed", "venture"]` would inflate a category-level total). Both bridge tables are DAX calculated tables built with the same pattern — split the delimited text into a path with `SUBSTITUTE`, then explode it into one row per item with `GENERATESERIES` + `PATHITEM` — carrying `Website Domain`, `Best Date` and `Amount Normalized` along so category/investor-level measures stay self-contained (no relationship needed back to the fact table, which also avoids double-counting risk in the reverse direction).

## Calculated columns

All on `Business Funding Data` unless noted.

| Column | Logic | Why it exists |
|---|---|---|
| `Best Date` | `COALESCE(Effective date, Found At)`, truncated to date-only | Canonical date for the `Calendar` relationship. **Nuance:** the first version kept the time-of-day component (`01:00:00`, `02:00:00`) from the source timestamps, which silently broke every relationship-based measure — `Calendar[Date]` is midnight-only, so no row ever matched. Fixed by truncating to `DATE(YEAR(...), MONTH(...), DAY(...))`. |
| `Financing Type Clean` | Capitalizes `Financing Type Normalized` (`series_b` → `Series B`); falls back to `Debt Financing` / `Private Equity` (read from `Categories`) or `Undisclosed / Other` when no round type was reported | DAX has no `PROPER()` function (that's Excel) — capitalization is done manually with `LEFT`/`MID`/`UPPER`/`LOWER`. **Nuance:** the fallback check first used `ISBLANK()`, which missed empty-string values (`""` is not the same as `BLANK()` in this source), silently leaving 11 rows unlabeled — fixed by checking `LEN(RawType) > 0` instead. |
| `Original Currency` | Pattern-matches the raw `Amount` text (`CAD`, `AU$`, `US$`/`USD`, `£`, `Û`/`€`, else `$` → `USD`) | Recovers the pre-conversion currency, which `Amount Normalized` discards. Order-sensitive: `CAD` is checked before the generic `$` because strings like `"$24.6 million CAD"` contain both. |
| `Deal Size Tier` | Buckets `Amount Normalized` into Micro / Small / Mid / Large / Mega, prefixed `1-` to `5-` for natural sort | Turns a heavily right-skewed continuous amount into a chart-friendly categorical axis (see [Insights](#key-insights--perceived-strategies) on skew). |
| `Category Count` | Counts items in the `Categories` list | Quick single-value stand-in for "how many tags" without needing the bridge table. |
| `Investor Count Clean` | `Investors Count` text → integer, `"N/A"` → `0` | Source stores counts as text with a literal `"N/A"` sentinel instead of a blank. |
| `Has Investors Disclosed` / `Is Venture Backed` | Boolean flags off `Investors` / `Categories` | Cheap filters for measures like disclosure rate without string-matching in every measure. |
| `Deal Label` | `Website Domain – Mmm YYYY` | Human-readable identifier for tooltips, axis labels and the deal-level table (raw row keys aren't unique or readable). |

## DAX measures

30 measures across four display folders.

### 01 · Core KPIs

| Measure | DAX | Purpose |
|---|---|---|
| `Total Funding (USD)` | `SUM('Business Funding Data'[Amount Normalized])` | Headline capital raised. |
| `Deal Count` | `COUNTROWS('Business Funding Data')` | Headline volume. |
| `Companies Funded` | `DISTINCTCOUNT([Website Domain])` | Distinguishes deals from unique companies — some companies raised more than once in the window. |
| `Avg Deal Size (USD)` | `DIVIDE([Total Funding (USD)], [Deal Count])` | Mean check size. |
| `Median Deal Size (USD)` | `MEDIAN([Amount Normalized])` | Deliberately placed next to the average — the gap between the two is the headline insight (see below). |
| `Max Deal (USD)` / `Min Deal (USD)` | `MAX` / `MIN` | Range context for the average. |
| `Avg Investors per Deal` | `AVERAGE([Investor Count Clean])` | Proxy for syndication activity. |
| `% Deals with Disclosed Investors` | `DIVIDE(CALCULATE([Deal Count], KEEPFILTERS([Has Investors Disclosed] = TRUE)), [Deal Count])` | Data-quality-as-insight: how much of the market is actually visible in press coverage. |
| `Total Funding (Compact)` | Scales `Total Funding (USD)` to `$5.9B` / `$226.5M` style text via nested `SWITCH` | KPI cards read better with a compact suffix than a 12-digit number. |

### 02 · Time Intelligence

| Measure | DAX | Purpose |
|---|---|---|
| `Funding MTD` / `QTD` / `YTD` | `TOTALMTD` / `TOTALQTD` / `TOTALYTD([Total Funding (USD)], 'Calendar'[Date])` | Standard period-to-date tracking. |
| `Funding PY` | `CALCULATE([Total Funding (USD)], SAMEPERIODLASTYEAR('Calendar'[Date]))` | Included for completeness; **returns blank** — the dataset only covers 2024, so there's no prior year to compare against. Documented rather than hidden, since a real deployment would light this up once more history loads. |
| `Funding YoY %` | `DIVIDE([Total Funding (USD)] - [Funding PY], [Funding PY])` | Same caveat as above. |
| `Funding Rolling 3M` | `CALCULATE([Total Funding (USD)], DATESINPERIOD('Calendar'[Date], MAX('Calendar'[Date]), -3, MONTH))` | With only 26 deals, single months are lumpy (one mega-deal can 10x a month) — the rolling window is what actually goes on the trend chart, not the raw monthly bars. |

### 03 · Rankings & Distribution

| Measure | DAX | Purpose |
|---|---|---|
| `% of Total Funding` | `DIVIDE([Total Funding (USD)], CALCULATE([Total Funding (USD)], ALL('Business Funding Data')))` | Share-of-whole for any filter context (a company, a financing type, a tier). |
| `Deal Rank (by Amount)` | `RANKX(ALL('Business Funding Data'), [Total Funding (USD)], , DESC, DENSE)` | Powers the sortable deal-level table on page 2. |
| `Mega Deals Count` / `Mega Deals % of Total` | `CALCULATE([Deal Count], KEEPFILTERS([Deal Size Tier] = "5 - Mega ($250M+)"))` | Quantifies how much of the count vs. how much of the dollar volume mega-rounds represent — the gap between the two is the point. |
| `Financing Type Rank (by Amount)` | `RANKX(ALL([Financing Type Clean]), CALCULATE([Total Funding (USD)]), , DESC, DENSE)` | Ranks round types by dollars, not by deal count — the two rankings disagree (see insights). |
| `Deals with Multiple Investors %` | `CALCULATE([Deal Count], KEEPFILTERS([Investor Count Clean] > 1))` | Syndication rate. |

### 04 · Categories & Investors *(live on the bridge tables)*

| Measure | DAX | Purpose |
|---|---|---|
| `Category Deal Count` / `Category Total Funding` | `COUNTROWS` / `SUM` on `Categories Bridge` | Category-level breakdowns without touching the fact table (avoids double-counting multi-tagged deals). |
| `Distinct Categories` | `CALCULATE(DISTINCTCOUNT([Category]), KEEPFILTERS([Category] <> "Undisclosed"))` | Excludes the placeholder tag used for untagged deals. |
| `Top Category (by Funding)` | `TOPN(1, SUMMARIZE(...), [Amt], DESC)` + `CONCATENATEX` | Single-value "most-funded category" for a KPI card. |
| `Investor Deal Count` / `Investor Total Funding` | Same pattern on `Investors Bridge`, excluding `"Undisclosed"` | Investor-level leaderboard. |
| `Distinct Investors` | `CALCULATE(DISTINCTCOUNT([Investor Domain]), KEEPFILTERS(...))` | Named investor count. |
| `Top Investor (by Deals)` | `TOPN(1, SUMMARIZE(...), [Deals], DESC)` + `CONCATENATEX` | Most active investor for a KPI card. |

## Dashboard pages — design rationale

Three pages, each with its own accent color for wayfinding (teal / coral / violet) on a shared dark-canvas layout.

### Page 1 — Overview
| Visual | Why this visual, not another |
|---|---|
| 5 KPI cards (`Total Funding (Compact)`, `Deal Count`, `Companies Funded`, `Avg Deal Size`, `% Disclosed Investors`) | Answers "how big, how many, how healthy" in the first three seconds — including one data-quality metric (disclosure rate) alongside the vanity numbers, so the viewer is primed to distrust the averages that follow. |
| Trend chart: monthly `Total Funding` + `Funding Rolling 3M` overlay | Raw monthly totals are spiky by construction (26 deals over 6 months means one mega-round dominates its month) — the rolling line is the one that actually communicates trajectory; the bars are there to show *why* the line looks the way it does. |
| Donut — funding by `Financing Type Clean` | Deliberately surfaces a counter-intuitive read: ~84% of dollar volume sits in "Undisclosed / Other" (mostly credit facilities and debt financing reported without a formal round label), while classic VC rounds (Seed → Series I) are a small slice of dollars despite being most of the deal *count*. A donut makes that share impossible to miss. |
| Treemap — funding by `Category` | Categories are multi-valued and overlapping (a deal can be both `venture` and `series_b`) — treemap area encodes relative weight without implying the slices sum to 100%, which a pie/donut would falsely suggest here. |

### Page 2 — Deals & Rankings
| Visual | Why this visual, not another |
|---|---|
| Sortable table/matrix (`Deal Label`, `Financing Type Clean`, `Amount Normalized`, `Original Currency`, `Deal Rank`) | The average hides the story (mean $226M vs. median $11.6M) — a ranked, row-level table lets the viewer see the long tail directly instead of trusting a single summary number. |
| Bar chart — `Investor Total Funding` by investor (top 10) | Surfaces that the "investor network" is sparse: only one investor (`cibc.com`) appears in more than one deal in this window. A network graph would have overstated how connected this ecosystem looks with n=26. |
| Scatter — `Investor Count Clean` × `Amount Normalized` | Tests an implicit hypothesis: "do bigger rounds have more co-investors?" The answer here is largely *no* — several of the biggest checks are single-lender debt facilities, not syndicated VC rounds, which the scatter shows as large-dollar, low-investor-count points. That absence of correlation is itself the insight. |

### Page 3 — Investors & Categories
| Visual | Why this visual, not another |
|---|---|
| 4 KPI cards (`Top Investor`, `Top Category`, `Distinct Investors`, `Distinct Categories`) | Fast-reference facts that would otherwise require reading the full leaderboard. |
| Slicers (period / financing type / category) | With only ~6 months and a handful of categories, slicers turn the dashboard into a lightweight what-if tool — e.g. filtering out "Undisclosed / Other" instantly reframes the story from "credit-heavy" to "VC-heavy," which is worth letting the viewer discover interactively rather than only asserting in prose. |
| Column chart — deal count by `Deal Size Tier` | Makes the bimodal shape of the distribution visible: a cluster of micro/small deals, a handful of mega deals, and comparatively few in between — reinforcing the skew called out on page 2 with a shape instead of a number. |

## Key insights & perceived strategies

- **The average is misleading by design.** Mean deal size is ~$226M against a median of $11.6M — five mega-deals (19% of count) carry the bulk of the $5.9B tracked. Any headline "average round size" number for this market should be read with the median alongside it.
- **Most of the dollar volume isn't venture capital.** 84% of funding sits in deals with no disclosed financing round type (largely debt/credit facilities), while labeled VC rounds (Seed through Series I) are a small fraction of dollars despite being the majority of deal *count*. Volume and count tell different stories here.
- **May 2024 was the peak month** ($2.53B), driven almost entirely by a single $2B round (Canva) — a reminder that month-over-month swings in a small-n dataset are usually one deal, not a trend.
- **Disclosure is inconsistent.** Only 50% of deals name an investor, and the average deal has under one disclosed investor — press coverage of private financing is patchy, so investor-level analysis here is directional, not exhaustive.
- **The investor network is shallow.** Across 23 distinct named investors, only one (`cibc.com`) recurs across more than one deal — not enough repetition in this sample to claim a "core" investor cluster.
- **Currency mix signals geographic reach.** 19 of 26 deals settle in USD, with the rest split across EUR, GBP, AUD and CAD — a small but genuinely international sample rather than a single-market dataset.
- **Deal size and syndication size don't track together.** The largest checks are frequently single-lender facilities, not multi-investor syndicates — sizing a round and staffing its investor base appear to be independent decisions in this data.

## Technical nuances & fixes

Two bugs worth flagging because they're easy to reintroduce when extending this model:

1. **Relationship silently not filtering anything.** `Best Date` originally kept a time-of-day component inherited from the source timestamps, while `Calendar[Date]` is date-only — every row failed to match, and every time-intelligence measure returned blank with no error. Fixed by truncating `Best Date` to `DATE(YEAR(...), MONTH(...), DAY(...))`.
2. **`CALCULATE` filter arguments overriding row context instead of intersecting.** Measures like `Investor Deal Count` originally used `CALCULATE(COUNTROWS(...), 'Investors Bridge'[Investor Domain] <> "Undisclosed")` — inside a visual grouped by investor, that filter argument *replaced* the visual's own filter on the same column instead of combining with it, so every investor showed the same count (24, the count for the whole table). Fixed by wrapping the condition in `KEEPFILTERS(...)` everywhere a `CALCULATE` filter argument targets a column that a grouping visual might also filter on.

## Limitations

- Small sample (26 deals, ~6 months, single year) — time intelligence like YoY and multi-year seasonality is structurally not answerable with this data and is included in the model for completeness/pattern demonstration, not because it's currently meaningful.
- Source is scraped news coverage, not a regulatory filing feed — disclosure gaps (investor names, round types) are a feature of the data, not a modeling gap, and are surfaced as metrics (`% Deals with Disclosed Investors`) rather than papered over.
- Currency parsing (`Original Currency`) is pattern-matching on free text and would need hardening (more symbols/edge cases) before pointing it at a larger, messier feed.
