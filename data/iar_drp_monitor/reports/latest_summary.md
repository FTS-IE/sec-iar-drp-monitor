# IAR DRP Change Summary: 20261215T112608Z

## Source
- Current source file: `IA_INDVL_Feed_12_15_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_15_2026.xml.zip
- Retrieved at: 2026-12-15T11:26:08+00:00
- XML generated date: 2026-12-15
- XML files parsed from ZIP: 20
- SHA-256: `cff20cdc9ededed708b05cd785b0d36cbd67a91edfd05cb595d33eb93804fdd6`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 445,451
- DRP occurrence rows parsed: 60,156
- Representatives with at least one DRP flag: 60,156

## Changes Since Previous Run
- Previous run: `20261212T070336Z`
- Total reported changes: 321
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 197
- new_representative_with_drp: 38
- representative_removed_from_feed: 24
- drp_count_changed: 24
- drp_category_added: 24
- drp_category_removed: 14

### Changed Categories
- current_employer: 197
- any_drp: 62
- drp_count: 24
- has_judgment: 11
- has_bankrupt: 10
- has_customer_complaint: 9
- has_criminal: 6
- has_reg_action: 2

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261215T112608Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261215T112608Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
