# DAX measures

All measures live in the `All_Measures` table, except `Safety Buffer Value`, which belongs to the what-if parameter table.

## Storage

| Measure | Formula | Purpose |
|---|---|---|
| Storage Level | `CALCULATE(SUM('Storage'[StorageTWh]), LASTDATE('Calendar'[Date]))` | Gas in storage (TWh) on the last day of the selected period. Storage is a stock, so it is not summed over days |
| Total Capacity | `SUM('Countries'[CapacityTWh])` | Storage capacity of the selected countries |
| Full % | `DIVIDE([Storage Level], [Total Capacity])` | How full storage is |
| Full % Last Year | `CALCULATE([Full %], SAMEPERIODLASTYEAR('Calendar'[Date]))` | Same day one year earlier, for the comparison line |
| Total Injection | `SUM('Storage'[InjectionTWh])` | Gas put into storage |
| Total Withdrawal | `SUM('Storage'[WithdrawalTWh])` | Gas taken out of storage |
| Net Injection | `[Total Injection] - [Total Withdrawal]` | Positive = storage filling up, negative = storage emptying |
| Fill % on 1 Nov | `VAR SelectedYear = MAX('Calendar'[Year]) RETURN CALCULATE([Full %], 'Calendar'[Date] = DATE(SelectedYear, 11, 1))` | Fill level on the target date of the selected year |
| Target Fill | `MAX(Targets[TargetFill])` | Official target (90%) |
| Target Line | `CALCULATE(MAX(Targets[TargetFill]), REMOVEFILTERS('Calendar'))` | Target shown as a flat line on every date of the line chart |
| Gap vs Target (pp) | `([Fill % on 1 Nov] - [Target Fill]) * 100` | Distance to target in percentage points |
| Target Status | `IF([Fill % on 1 Nov] >= [Target Fill], "Reached", "Missed")` | Text status for the KPI card |

## Safety buffer (what-if)

| Measure | Formula | Purpose |
|---|---|---|
| Safety Buffer Value | `SELECTEDVALUE('Safety Buffer'[Safety Buffer], 0)` | Extra points chosen with the slicer (0–10) |
| Required Fill | `IF(ISBLANK([Fill % on 1 Nov]), BLANK(), [Target Fill] + [Safety Buffer Value] / 100)` | Target plus the safety buffer |
| Buffer Gap (pp) | `IF(ISBLANK([Fill % on 1 Nov]), BLANK(), ([Fill % on 1 Nov] - [Required Fill]) * 100)` | Distance to the stricter requirement |
| Buffer Status | `IF(ISBLANK([Fill % on 1 Nov]), BLANK(), IF([Fill % on 1 Nov] >= [Required Fill], "Safe", "At risk"))` | Safe or At risk per country |
| Status Color | `IF([Fill % on 1 Nov] >= [Required Fill], "#1E9E6A", "#D64550")` | Colour for conditional formatting of the status column |

The `ISBLANK` checks stop countries without storage data (Belgium) from showing as "Safe".

## LNG

| Measure | Formula | Purpose |
|---|---|---|
| LNG Cargoes | `COUNTROWS(Imports)` | Number of cargoes |
| LNG Volume (TWh) | `DIVIDE(SUM(Imports[VolumeGWh]), 1000)` | Total volume, converted from GWh to TWh |
| Avg Cargo (GWh) | `AVERAGE(Imports[VolumeGWh])` | Typical cargo size |
| Avg Voyage Days | `AVERAGEX(Imports, DATEDIFF(Imports[LoadingDate], Imports[ArrivalDate], DAY))` | Average days from loading to arrival |
| USA Share % | `DIVIDE(CALCULATE(SUM(Imports[VolumeGWh]), Imports[Origin] = "USA"), SUM(Imports[VolumeGWh]))` | Share of volume from the largest supplier |

## Prices

| Measure | Formula | Purpose |
|---|---|---|
| Avg Price (EUR/MWh) | `AVERAGE(Prices[Price])` | Average price |
| Latest Price | `VAR d = MAX(Prices[Date]) RETURN CALCULATE(AVERAGE(Prices[Price]), 'Calendar'[Date] = d)` | Price on the last trading day in the selection |
| Max Price | `MAXX(VALUES('Calendar'[Date]), CALCULATE(AVERAGE(Prices[Price])))` | Highest daily price |
| Min Price | `MINX(VALUES('Calendar'[Date]), CALCULATE(AVERAGE(Prices[Price])))` | Lowest daily price |
| THE-TTF Spread | `CALCULATE(AVERAGE(Prices[Price]), Prices[Hub] = "THE") - CALCULATE(AVERAGE(Prices[Price]), Prices[Hub] = "TTF")` | German premium over the Dutch benchmark hub |
| Price vs Prev Year % | `VAR cur = [Avg Price (EUR/MWh)] VAR prev = CALCULATE([Avg Price (EUR/MWh)], SAMEPERIODLASTYEAR('Calendar'[Date])) RETURN IF(NOT ISBLANK(prev), DIVIDE(cur - prev, prev))` | Change against the same period last year |

## Labels

| Measure | Formula | Purpose |
|---|---|---|
| Report Title | `"European Gas Storage & LNG Report " & IF(HASONEVALUE('Calendar'[Year]), VALUES('Calendar'[Year]), "2024-2025")` | Dynamic title text for the selected year |
