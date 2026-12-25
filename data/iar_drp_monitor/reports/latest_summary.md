# IAR DRP Change Summary: 20261225T194927Z

## Source
- Current source file: `IA_INDVL_Feed_12_25_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_25_2026.xml.zip
- Retrieved at: 2026-12-25T19:49:27+00:00
- XML generated date: 2026-12-25
- XML files parsed from ZIP: 20
- SHA-256: `9390018ec3f1a1f2401e3724ce75bbc05cad415113af48bd4d15cdf37d6cd416`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 445,861
- DRP occurrence rows parsed: 60,155
- Representatives with at least one DRP flag: 60,155

## Changes Since Previous Run
- Previous run: `20261224T195854Z`
- Total reported changes: 69
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 37
- representative_removed_from_feed: 15
- drp_category_added: 7
- drp_count_changed: 6
- new_representative_with_drp: 4

### Changed Categories
- current_employer: 37
- any_drp: 19
- drp_count: 6
- has_judgment: 3
- has_bankrupt: 2
- has_customer_complaint: 1
- has_criminal: 1

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261225T194927Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261225T194927Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
