# IAR DRP Change Summary: 20261201T044103Z

## Source
- Current source file: `IA_INDVL_Feed_11_30_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_11_30_2026.xml.zip
- Retrieved at: 2026-12-01T04:41:03+00:00
- XML generated date: 2026-11-30
- XML files parsed from ZIP: 20
- SHA-256: `73f02613739757cacf47cf598da23e453bd81e1d4824668de3cc7210d5e50f2c`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 444,590
- DRP occurrence rows parsed: 60,109
- Representatives with at least one DRP flag: 60,109

## Changes Since Previous Run
- Previous run: `20261127T224136Z`
- Total reported changes: 53
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 25
- drp_count_changed: 8
- drp_category_removed: 7
- new_representative_with_drp: 6
- drp_category_added: 4
- representative_removed_from_feed: 3

### Changed Categories
- current_employer: 25
- any_drp: 9
- drp_count: 8
- has_bankrupt: 7
- has_customer_complaint: 3
- has_judgment: 1

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261201T044103Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261201T044103Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
