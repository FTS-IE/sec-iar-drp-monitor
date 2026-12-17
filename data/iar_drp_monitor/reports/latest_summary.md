# IAR DRP Change Summary: 20261217T185955Z

## Source
- Current source file: `IA_INDVL_Feed_12_17_2026.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_12_17_2026.xml.zip
- Retrieved at: 2026-12-17T18:59:55+00:00
- XML generated date: 2026-12-17
- XML files parsed from ZIP: 20
- SHA-256: `9b644584626cfbbf4ef4078b55af7bdcffbd6b6f066e537e94bffd379ecb2391`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 445,644
- DRP occurrence rows parsed: 60,175
- Representatives with at least one DRP flag: 60,175

## Changes Since Previous Run
- Previous run: `20261216T221150Z`
- Total reported changes: 145
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- current_employer_changed: 78
- new_representative_with_drp: 20
- representative_removed_from_feed: 18
- drp_count_changed: 13
- drp_category_added: 12
- drp_category_removed: 4

### Changed Categories
- current_employer: 78
- any_drp: 38
- drp_count: 13
- has_customer_complaint: 9
- has_judgment: 4
- has_bankrupt: 2
- has_reg_action: 1

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20261217T185955Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20261217T185955Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
