# IAR DRP Change Summary: 20261212T070336Z

## Source
- Current source file: `IA_INDVL_Feed_12_11_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_11_2026.xml.zip
- Retrieved at: 2026-12-12T07:03:36+00:00
- XML generated date: 2026-12-11
- XML files parsed from ZIP: 20
- SHA-256: `038f1b697aa55c1b2ba360e4dfa7c5778fa16effb44c025323fe488cec4a45d9`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 445,157
- DRP occurrence rows parsed: 60,132
- Representatives with at least one DRP flag: 60,132

## Changes Since Previous Run
- Previous run: `20261211T070654Z`
- Total reported changes: 194
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 135
- new_representative_with_drp: 17
- representative_removed_from_feed: 15
- drp_category_added: 12
- drp_count_changed: 9
- drp_category_removed: 6

### Changed Categories
- current_employer: 135
- any_drp: 32
- drp_count: 9
- has_customer_complaint: 7
- has_judgment: 6
- has_criminal: 3
- has_civil_judgment: 1
- has_investigation: 1

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261212T070336Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261212T070336Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
