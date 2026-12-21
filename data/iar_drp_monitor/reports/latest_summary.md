# IAR DRP Change Summary: 20261221T220340Z

## Source
- Current source file: `IA_INDVL_Feed_12_21_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_21_2026.xml.zip
- Retrieved at: 2026-12-21T22:03:40+00:00
- XML generated date: 2026-12-21
- XML files parsed from ZIP: 20
- SHA-256: `67471ea3eaa53cf3d83a7910747654d181fab9f24eaeea63c239ad12470242b6`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 445,723
- DRP occurrence rows parsed: 60,165
- Representatives with at least one DRP flag: 60,165

## Changes Since Previous Run
- Previous run: `20261218T185309Z`
- Total reported changes: 219
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 124
- representative_removed_from_feed: 25
- drp_count_changed: 23
- new_representative_with_drp: 17
- drp_category_removed: 16
- drp_category_added: 14

### Changed Categories
- current_employer: 124
- any_drp: 42
- drp_count: 23
- has_bankrupt: 14
- has_customer_complaint: 10
- has_judgment: 5
- has_termination: 1

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261221T220340Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261221T220340Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
