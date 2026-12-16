# IAR DRP Change Summary: 20261216T221150Z

## Source
- Current source file: `IA_INDVL_Feed_12_16_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_16_2026.xml.zip
- Retrieved at: 2026-12-16T22:11:50+00:00
- XML generated date: 2026-12-16
- XML files parsed from ZIP: 20
- SHA-256: `cc8724683eb1eb4fa450dc87498584c01914e2463bf3632e53b2822342cd125a`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 445,562
- DRP occurrence rows parsed: 60,162
- Representatives with at least one DRP flag: 60,162

## Changes Since Previous Run
- Previous run: `20261216T065817Z`
- Total reported changes: 191
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 129
- new_representative_with_drp: 14
- representative_removed_from_feed: 13
- drp_category_added: 13
- drp_count_changed: 13
- drp_category_removed: 9

### Changed Categories
- current_employer: 129
- any_drp: 27
- drp_count: 13
- has_bankrupt: 7
- has_customer_complaint: 7
- has_judgment: 3
- has_reg_action: 2
- has_investigation: 1
- has_termination: 1
- has_criminal: 1

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261216T221150Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261216T221150Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
