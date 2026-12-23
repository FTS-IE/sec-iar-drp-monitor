# IAR DRP Change Summary: 20261223T195752Z

## Source
- Current source file: `IA_INDVL_Feed_12_23_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_23_2026.xml.zip
- Retrieved at: 2026-12-23T19:57:52+00:00
- XML generated date: 2026-12-23
- XML files parsed from ZIP: 20
- SHA-256: `32baf2465b082a5bdadae01f8cd098d565a3d4938e048a89a3018e3b9e53129c`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 445,862
- DRP occurrence rows parsed: 60,167
- Representatives with at least one DRP flag: 60,167

## Changes Since Previous Run
- Previous run: `20261222T202503Z`
- Total reported changes: 123
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 62
- drp_count_changed: 17
- representative_removed_from_feed: 13
- drp_category_added: 13
- new_representative_with_drp: 10
- drp_category_removed: 8

### Changed Categories
- current_employer: 62
- any_drp: 23
- drp_count: 17
- has_judgment: 7
- has_customer_complaint: 6
- has_bankrupt: 4
- has_criminal: 2
- has_termination: 1
- has_reg_action: 1

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261223T195752Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261223T195752Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
