# IAR DRP Change Summary: 20261202T122628Z

## Source
- Current source file: `IA_INDVL_Feed_12_02_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_02_2026.xml.zip
- Retrieved at: 2026-12-02T12:26:28+00:00
- XML generated date: 2026-12-02
- XML files parsed from ZIP: 20
- SHA-256: `85035a6b3c1f0f3fe3b5039da56e93af04c84c17c4968b00aa0d0c2d659d8ff3`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 444,724
- DRP occurrence rows parsed: 60,108
- Representatives with at least one DRP flag: 60,108

## Changes Since Previous Run
- Previous run: `20261201T044103Z`
- Total reported changes: 410
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 257
- representative_removed_from_feed: 42
- new_representative_with_drp: 34
- drp_count_changed: 33
- drp_category_added: 25
- drp_category_removed: 19

### Changed Categories
- current_employer: 257
- any_drp: 76
- drp_count: 33
- has_judgment: 14
- has_bankrupt: 12
- has_customer_complaint: 12
- has_criminal: 5
- has_reg_action: 1

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261202T122628Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261202T122628Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
