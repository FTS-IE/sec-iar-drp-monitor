# IAR DRP Change Summary: 20261209T004132Z

## Source
- Current source file: `IA_INDVL_Feed_12_08_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_08_2026.xml.zip
- Retrieved at: 2026-12-09T00:41:32+00:00
- XML generated date: 2026-12-08
- XML files parsed from ZIP: 20
- SHA-256: `bed5e845f7763865421255755b448670655364c0a825d80019c5d8cd7afba8f8`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 444,967
- DRP occurrence rows parsed: 60,127
- Representatives with at least one DRP flag: 60,127

## Changes Since Previous Run
- Previous run: `20261208T033110Z`
- Total reported changes: 233
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 170
- new_representative_with_drp: 21
- drp_count_changed: 14
- drp_category_added: 14
- representative_removed_from_feed: 11
- drp_category_removed: 3

### Changed Categories
- current_employer: 170
- any_drp: 32
- drp_count: 14
- has_judgment: 8
- has_customer_complaint: 7
- has_bankrupt: 1
- has_criminal: 1

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261209T004132Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261209T004132Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
