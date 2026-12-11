# IAR DRP Change Summary: 20261211T070654Z

## Source
- Current source file: `IA_INDVL_Feed_12_10_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_10_2026.xml.zip
- Retrieved at: 2026-12-11T07:06:54+00:00
- XML generated date: 2026-12-10
- XML files parsed from ZIP: 20
- SHA-256: `294901883f742d08600fc245c6437c7d6d67413275da08786a462d3c7d617627`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 445,098
- DRP occurrence rows parsed: 60,127
- Representatives with at least one DRP flag: 60,127

## Changes Since Previous Run
- Previous run: `20261210T050153Z`
- Total reported changes: 151
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 97
- representative_removed_from_feed: 16
- drp_count_changed: 13
- new_representative_with_drp: 10
- drp_category_added: 10
- drp_category_removed: 5

### Changed Categories
- current_employer: 97
- any_drp: 26
- drp_count: 13
- has_customer_complaint: 7
- has_bankrupt: 4
- has_judgment: 3
- has_termination: 1

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261211T070654Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261211T070654Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
