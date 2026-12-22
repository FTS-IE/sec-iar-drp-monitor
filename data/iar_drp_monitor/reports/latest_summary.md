# IAR DRP Change Summary: 20261222T202503Z

## Source
- Current source file: `IA_INDVL_Feed_12_22_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_22_2026.xml.zip
- Retrieved at: 2026-12-22T20:25:03+00:00
- XML generated date: 2026-12-22
- XML files parsed from ZIP: 20
- SHA-256: `7e542b87fdb2cae7eb35455f86caab52384c712f75f6fb0df8c2d143ba7ae057`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 445,750
- DRP occurrence rows parsed: 60,163
- Representatives with at least one DRP flag: 60,163

## Changes Since Previous Run
- Previous run: `20261221T220340Z`
- Total reported changes: 159
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 70
- representative_removed_from_feed: 26
- drp_count_changed: 22
- drp_category_added: 19
- new_representative_with_drp: 14
- drp_category_removed: 8

### Changed Categories
- current_employer: 70
- any_drp: 40
- drp_count: 22
- has_customer_complaint: 10
- has_criminal: 6
- has_judgment: 6
- has_bankrupt: 5

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261222T202503Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261222T202503Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
