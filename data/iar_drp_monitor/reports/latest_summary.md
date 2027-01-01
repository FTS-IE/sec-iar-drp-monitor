# IAR DRP Change Summary: 20270101T211927Z

## Source
- Current source file: `IA_INDVL_Feed_01_01_2027.xml.zip`
- Source URL: https://reports.adviserinfo.sec.gov/reports/CompilationReports/IA_INDVL_Feed_01_01_2027.xml.zip
- Retrieved at: 2027-01-01T21:19:27+00:00
- XML generated date: 2027-01-01
- XML files parsed from ZIP: 20
- SHA-256: `a407f01ae9b578e015f63f22755f5011088d55fef69091c24c1868d5b1959911`

## Scope And Method
- Scope: Registered Investment Adviser Representative compilation feed only.
- Change detection: DRP rollup flags and current employer lists; other profile changes are not reported.
- Method: stream-parse the SEC/IAPD XML feed, normalize each representative's DRP category flags and current employers, compare the current rollup with the previous successful local run.
- Reporting caution: a DRP flag is a disclosure signal in the source feed, not an independent finding that misconduct occurred.

## Current Run Counts
- Representatives parsed: 443,277
- DRP occurrence rows parsed: 59,666
- Representatives with at least one DRP flag: 59,666

## Changes Since Previous Run
- Previous run: `20261231T205522Z`
- Total reported changes: 739
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`

### Change Types
- representative_removed_from_feed: 412
- current_employer_changed: 282
- drp_count_changed: 21
- drp_category_removed: 18
- drp_category_added: 6

### Changed Categories
- any_drp: 412
- current_employer: 282
- drp_count: 21
- has_bankrupt: 18
- has_customer_complaint: 5
- has_termination: 1

## Output Files
- Representatives CSV: `data/iar_drp_monitor/processed/20270101T211927Z_representatives.csv`
- DRP occurrence CSV: `data/iar_drp_monitor/processed/20270101T211927Z_drps.csv`
- Rollup CSV: `data/iar_drp_monitor/processed/latest_drp_rollup.csv.gz`
- Change CSV: `data/iar_drp_monitor/reports/latest_drp_changes.csv`
