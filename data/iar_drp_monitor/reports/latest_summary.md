# IAR DRP Change Summary: 20261208T033110Z

## Source
- Current source file: `IA_INDVL_Feed_12_07_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_07_2026.xml.zip
- Retrieved at: 2026-12-08T03:31:10+00:00
- XML generated date: 2026-12-07
- XML files parsed from ZIP: 20
- SHA-256: `5f77379ba020bfdc2c6f4c8dfc5c2b4d1f70fa7ee30ff7e599e19c6d2587349d`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 444,878
- DRP occurrence rows parsed: 60,109
- Representatives with at least one DRP flag: 60,109

## Changes Since Previous Run
- Previous run: `20261204T215949Z`
- Total reported changes: 170
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 102
- drp_count_changed: 18
- new_representative_with_drp: 17
- drp_category_added: 14
- representative_removed_from_feed: 10
- drp_category_removed: 9

### Changed Categories
- current_employer: 102
- any_drp: 27
- drp_count: 18
- has_customer_complaint: 9
- has_judgment: 7
- has_bankrupt: 7

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261208T033110Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261208T033110Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
