# Data dictionary

Source file: `Gas_Practice_PowerBI.xlsx`. All values are simulated for practice and are not real market data. The `Scenario` sheet describes the task and is not loaded into the model.

## Storage (daily, one row per country per day)

| Column | Type | Description |
|---|---|---|
| Date | date | Day of the reading (2024-01-01 to 2025-12-31) |
| CountryCode | text | ISO country code (AT, DE, FR, IT, NL) |
| Country | text | Country name |
| CapacityTWh | whole number | Total storage capacity of the country |
| StorageTWh | decimal | Gas in storage at the end of the day |
| InjectionTWh | decimal | Gas injected into storage that day |
| WithdrawalTWh | decimal | Gas withdrawn from storage that day |

Raw file: 3,667 rows. After cleaning: 3,655 rows (12 duplicates removed). See the main README for the quality issues.

## Imports (one row per LNG cargo)

| Column | Type | Description |
|---|---|---|
| CargoID | text | Unique cargo ID (CG-1001 …) |
| LoadingDate | date | Date the cargo was loaded at origin |
| ArrivalDate | date | Date the cargo arrived at the terminal |
| Terminal | text | Receiving LNG terminal (9 terminals) |
| CountryCode | text | Country of the terminal (BE, DE, FR, IT, NL) |
| Origin | text | Supplying country (USA, Qatar, Norway, Algeria, Nigeria, Trinidad and Tobago, Other) |
| VolumeGWh | text → decimal | Cargo size. Arrives as text such as "920 GWh" and is converted to a number |

659 cargoes, all with unique IDs.

## Prices (daily, weekdays only)

| Column | Type | Description |
|---|---|---|
| Date | date | Trading day |
| TTF, THE, PEG, PSV | decimal | Gas price in EUR/MWh at the Dutch, German, French and Italian hubs |

Unpivoted in Power Query to `Date | Hub | Price` (2,092 rows = 523 trading days × 4 hubs).

## Countries (dimension)

| Column | Type | Description |
|---|---|---|
| CountryCode | text | Key used by Storage, Imports and Targets |
| Country | text | Country name |
| Region | text | Central, North-West or South |
| CapacityTWh | whole number | Storage capacity. Total for the 5 storage countries is 815 TWh |

Belgium (BE) is added in Power Query because LNG cargoes arrive there. Its capacity is left empty because the dataset has no Belgian storage data.

## Targets

| Column | Type | Description |
|---|---|---|
| CountryCode | text | Country |
| TargetDate | date | Deadline (1 November of each year) |
| TargetFill | decimal | Required fill level (0.90 = 90%) |

## UserAccess

| Column | Type | Description |
|---|---|---|
| UserEmail | text | Demo user (fictional `demo-energy.com` addresses) |
| Region | text | Region the user may see. Prepared for row-level security |
