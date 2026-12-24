# IAR DRP Change Summary: 20261224T195854Z

## Source
- Current source file: `IA_INDVL_Feed_12_24_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_24_2026.xml.zip
- Retrieved at: 2026-12-24T19:58:54+00:00
- XML generated date: 2026-12-24
- XML files parsed from ZIP: 20
- SHA-256: `a85281c204cc78e4ea25f446e51ec86cf12ed38f3a47d66c37a8a9bed44bb1e0`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 445,877
- DRP occurrence rows parsed: 60,160
- Representatives with at least one DRP flag: 60,160

## Changes Since Previous Run
- Previous run: `20261223T195752Z`
- Total reported changes: 138
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 76
- representative_removed_from_feed: 24
- drp_category_added: 15
- drp_count_changed: 12
- new_representative_with_drp: 9
- drp_category_removed: 2

### Changed Categories
- current_employer: 76
- any_drp: 33
- has_customer_complaint: 13
- drp_count: 12
- has_judgment: 2
- has_criminal: 1
- has_bankrupt: 1

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261224T195854Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261224T195854Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
