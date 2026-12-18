# European Gas Storage & LNG Analysis (Power BI)

A three-page Power BI report for a gas trading desk. It answers four morning questions: **how full are European gas storages compared with the 90% winter target, how fast is gas being injected or withdrawn, how are LNG imports developing, and where are hub prices?**

The dataset is simulated practice data covering 2024 and 2025. It is not real market data.

![Storage vs Target](screenshots/01_storage_vs_target.png)

## Report pages

| Page | Question it answers | Visuals |
|---|---|---|
| **1. Storage vs Target** | Will storages reach the 90% fill target on 1 November? | 6 KPI cards, daily fill line vs last year and target, fill on 1 Nov by country, monthly net injection, country table with a safety-buffer check |
| **2. LNG Imports** | How much LNG arrives, from where, and through which terminals? | 5 KPI cards, monthly volume by origin (stacked), supply mix donut, volume by terminal, terminal details table |
| **3. Gas Prices** | Where are prices at the TTF, THE, PEG and PSV hubs, and how do they relate to storage? | 6 KPI cards, daily price by hub, average price by hub, storage fill vs price combo chart, hub summary table |

Every page has slicers for **Year** and **Country** (or **Hub**). Page 1 also has a **Safety buffer** what-if parameter, which raises the required fill above the official target to show which countries would still be at risk.

| LNG Imports | Gas Prices |
|---|---|
| ![LNG Imports](screenshots/02_lng_imports.png) | ![Gas Prices](screenshots/03_gas_prices.png) |

## Key insights

**Storage**
- **2024 reached the target:** storages were **95.1% full on 1 November 2024**, 5.1 points above target.
- **2025 missed it:** only **83.5%** on 1 November 2025, which is **6.5 points short**. No country reached 90%. Italy came closest (88.3%) and Austria was furthest away (77.6%).
- In 2025, withdrawals (574 TWh) were higher than injections (500 TWh). The fill level fell to about **34% at the start of April 2025**, which left a lot to refill over the summer.

**LNG**
- LNG imports grew **16%** from 2024 to 2025 (289 → 335 TWh, 306 → 353 cargoes).
- The **USA supplies about half** of all LNG (48.9% in 2025), well ahead of Qatar and Norway.
- **Gate Rotterdam** is the largest terminal (79 TWh in 2025). A cargo takes **16 days** on average from loading to arrival.

**Prices**
- The average hub price rose **20%**, from €32.88/MWh in 2024 to €39.44/MWh in 2025.
- The 2025 peak was **€51.36/MWh in January**. Prices were highest in the first quarter, when storage was falling fastest.
- **PSV (Italy) is the most expensive hub and TTF (Netherlands) the cheapest.** THE (Germany) trades about **€1.60 above TTF**.

## Data preparation and quality checks

The raw export comes from one Excel workbook with six tables. I loaded it with Power Query, then checked the data with DAX queries (row counts, duplicates, blanks and unmatched keys) before building visuals. The checks found **four problems**, and I fixed all of them in Power Query:

| Problem found | Effect on the report | Fix (Power Query step) |
|---|---|---|
| 20 storage rows had a leading space in the country code (`" AT"`) | Rows did not join to the Countries table. A "(Blank)" country appeared, and those days lost storage, which caused sharp dips in the fill line | `Text.Trim` on `CountryCode` and `Country` |
| 12 duplicate storage rows (same date and country) | Storage was counted twice, so the fill jumped above 100% on some days (up to 112%) | `Table.Distinct` on `Date` + `CountryCode` |
| 6 storage values were empty | The fill dropped by up to 25 points for a single day | Sort by country and date, then `Table.FillDown` on `StorageTWh` |
| 77 LNG cargoes (Zeebrugge) had country code `BE`, which was missing from the Countries table | These cargoes had no country and disappeared when filtering by country | Added a Belgium row to Countries. Its capacity is left empty, so storage fill % is not affected |

Other preparation steps:
- `VolumeGWh` arrived as text such as `"920 GWh"`. The unit was removed and the column converted to a number.
- Dates arrived as numbers and were converted with the German locale.
- The price table had one column per hub. It was **unpivoted** into `Date | Hub | Price` so hubs can be used as a slicer and legend.

**After cleaning:** storage has exactly 3,655 rows (731 days × 5 countries), with no duplicates, blanks or unmatched codes. The largest day-to-day change in fill is now 0.8 points.

> Prices exist for 523 of the 731 days because gas hubs only trade on weekdays. This is expected, not a data gap.

## Data model

A star schema with two dimension tables and four fact tables:

- **Dimensions:** `Calendar` (DAX date table, 2023-12-01 to 2025-12-31) and `Countries` (code, name, region, storage capacity)
- **Facts:** `Storage` (daily per country), `Imports` (one row per LNG cargo), `Prices` (daily per hub), `Targets` (fill target per country and year)
- **Helper tables:** `All_Measures` (measure table), `Safety Buffer` (what-if parameter 0–10 pp), `UserAccess` (user-to-region mapping, prepared for row-level security)

All facts connect to `Calendar` on date and to `Countries` on `CountryCode`. `Imports` has an active relationship on `ArrivalDate` and an inactive one on `LoadingDate`.

## DAX

The model has 28 measures in a dedicated measure table, grouped into folders, plus the what-if parameter measure. The full list with formulas is in [measures/Gas_Measures.md](measures/Gas_Measures.md). Some examples:

```dax
Storage Level = CALCULATE(SUM('Storage'[StorageTWh]), LASTDATE('Calendar'[Date]))

Fill % on 1 Nov =
VAR SelectedYear = MAX('Calendar'[Year])
RETURN CALCULATE([Full %], 'Calendar'[Date] = DATE(SelectedYear, 11, 1))

Required Fill = IF(ISBLANK([Fill % on 1 Nov]), BLANK(), [Target Fill] + [Safety Buffer Value] / 100)

Price vs Prev Year % =
VAR cur = [Avg Price (EUR/MWh)]
VAR prev = CALCULATE([Avg Price (EUR/MWh)], SAMEPERIODLASTYEAR('Calendar'[Date]))
RETURN IF(NOT ISBLANK(prev), DIVIDE(cur - prev, prev))
```

- **Storage Level** uses `LASTDATE`, because storage is a stock and not a flow: the level at the end of the period is what counts, not the sum of every day.
- **Status Color** returns a hex colour that drives conditional formatting of the status column, so "At risk" shows in red.

## Folder contents

```
European-Gas-Storage-LNG-Analysis/
├── Gas Storage LNG Report.pbix    the report (data included, opens without refresh)
├── pbip-project/                  same report saved as a Power BI Project (PBIR + TMDL),
│                                  so every page, visual, query and measure is readable as text
├── data/
│   ├── Gas_Practice_PowerBI.xlsx  raw source workbook (6 tables + scenario sheet)
│   └── README.md                  data dictionary
├── measures/
│   └── Gas_Measures.md            every DAX measure with its formula and purpose
└── screenshots/                   one image per report page
```

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows, free).
2. Open `Gas Storage LNG Report.pbix`. The data is already imported.
3. To refresh, go to **Transform data → Data source settings** and point the source to `data/Gas_Practice_PowerBI.xlsx`.

The `pbip-project` folder has no cached data. Open `Gas Storage LNG Report.pbip`, update the file path as above, and refresh.

## Tools

Power BI Desktop · Power Query (M) · DAX · Power BI Project format (PBIR / TMDL) · Excel
