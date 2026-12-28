# IAR DRP Change Summary: 20261228T234858Z

## Source
- Current source file: `IA_INDVL_Feed_12_28_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_28_2026.xml.zip
- Retrieved at: 2026-12-28T23:48:58+00:00
- XML generated date: 2026-12-28
- XML files parsed from ZIP: 20
- SHA-256: `bb872cf2f42a43f9ac6140d27289c8f79e75b403dc31b0015913b911c1019c47`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 445,506
- DRP occurrence rows parsed: 60,087
- Representatives with at least one DRP flag: 60,087

## Changes Since Previous Run
- Previous run: `20261225T194927Z`
- Total reported changes: 94
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- representative_removed_from_feed: 69
- drp_count_changed: 8
- current_employer_changed: 7
- drp_category_removed: 5
- drp_category_added: 4
- new_representative_with_drp: 1

### Changed Categories
- any_drp: 70
- drp_count: 8
- current_employer: 7
- has_bankrupt: 5
- has_customer_complaint: 2
- has_criminal: 1
- has_termination: 1

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261228T234858Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261228T234858Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
