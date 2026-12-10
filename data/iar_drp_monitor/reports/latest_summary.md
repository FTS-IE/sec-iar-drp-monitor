# IAR DRP Change Summary: 20261210T050153Z

## Source
- Current source file: `IA_INDVL_Feed_12_09_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_09_2026.xml.zip
- Retrieved at: 2026-12-10T05:01:53+00:00
- XML generated date: 2026-12-09
- XML files parsed from ZIP: 20
- SHA-256: `fb8276afc1e5b85586ac0110d0c0ff446139d29b2ccf8232944a13afeeb24f59`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 445,032
- DRP occurrence rows parsed: 60,128
- Representatives with at least one DRP flag: 60,128

## Changes Since Previous Run
- Previous run: `20261209T004132Z`
- Total reported changes: 173
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 91
- representative_removed_from_feed: 22
- drp_count_changed: 20
- drp_category_added: 19
- new_representative_with_drp: 15
- drp_category_removed: 6

### Changed Categories
- current_employer: 91
- any_drp: 37
- drp_count: 20
- has_customer_complaint: 9
- has_judgment: 8
- has_bankrupt: 6
- has_criminal: 1
- has_reg_action: 1

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261210T050153Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261210T050153Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
