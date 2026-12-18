# IAR DRP Change Summary: 20261218T185309Z

## Source
- Current source file: `IA_INDVL_Feed_12_18_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_18_2026.xml.zip
- Retrieved at: 2026-12-18T18:53:09+00:00
- XML generated date: 2026-12-18
- XML files parsed from ZIP: 20
- SHA-256: `739648688fb40f1b4e02dae193baaf1e61e5b91011d3adbfb0539d6ec79bafc0`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 445,693
- DRP occurrence rows parsed: 60,172
- Representatives with at least one DRP flag: 60,172

## Changes Since Previous Run
- Previous run: `20261217T185955Z`
- Total reported changes: 132
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 67
- representative_removed_from_feed: 22
- drp_count_changed: 14
- drp_category_added: 13
- new_representative_with_drp: 11
- drp_category_removed: 5

### Changed Categories
- current_employer: 67
- any_drp: 33
- drp_count: 14
- has_customer_complaint: 7
- has_judgment: 7
- has_bankrupt: 2
- has_termination: 1
- has_investigation: 1

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261218T185309Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261218T185309Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
