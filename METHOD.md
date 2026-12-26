# Method

## Sources

Every figure in this repo comes from one of two federal records, read at the source:

- **OSHA enforcement** — news releases published by the U.S. Department of Labor and OSHA (dol.gov / osha.gov) announcing inspections, citations, proposed penalties and settlements. These are OSHA's own published account of its enforcement actions.
- **EPA Toxics Release Inventory (TRI)** — the Envirofacts database (data.epa.gov/efservice), tables `tri_facility` and `tri_reporting_form`: the facilities, parent companies, chemicals and reporting years from the Form R filings facilities submit to EPA and certify. TRI figures here are reporting year 2024, from EPA's preliminary 2024 dataset (published by EPA August 5, 2025, described by EPA as the data as submitted by facilities).

No figure comes from news coverage, rankings, advocacy summaries, or any third party's retelling of the federal record. Where news coverage reports something the federal record does not — for example, a death in the Camilla, Georgia incident that OSHA's release does not mention — it is not stated here.

## Rules

- **As published, as filed.** OSHA figures are published exactly as the Department stated them; TRI entries exactly as the facility certified them, with the facility name, TRI facility ID, chemical and reporting year named alongside.
- **Proposed is not final.** OSHA *proposed* penalties and *settlement* amounts are different facts and are always labeled as which they are. A proposed penalty is never presented as money paid; a settlement is never presented as the original assessment.
- **"Not reported" is not "zero."** A facility with no TRI report for a chemical is a facility that filed no report for it — below threshold, not covered, or not used. This repo never converts an absence into a zero, and never converts a zero into an absence.
- **One facility, one record.** TRI is reported facility by facility and chemical by chemical. No parent-company release total is presented unless it is summed from named facilities with the arithmetic shown — and no such sum is published yet (see Known limits).
- **Counts say what was counted.** The Tyson facility count is the count EPA's facility table returns for parent-company names containing "TYSON FOODS," and it is published in exactly those words.

## Known limits

- **OSHA's establishment-level inspection database was not used.** OSHA's Establishment Search endpoint refused this dig's requests (HTTP 405, December 26, 2026). The OSHA side is therefore built from the Department's published enforcement releases — OSHA's own account, but a release-level record, not the full inspection database. Inspection counts and penalty totals are the ones OSHA itself published.
- **TRI release quantities are not yet included.** EPA's release-quantity table (`tri_release_qty`) timed out repeatedly during this dig. Chemical identities, form counts and facility records were pulled and verified; pound figures were not, so none are published. Small TRI quantities are also range-reported by design — a range-coded entry has no exact pound figure in the data at all — which any future quantity table will state alongside its numbers.
- **TRI is self-reported.** Facilities estimate most quantities under EPA's rules; EPA publishes the data as submitted. A TRI figure is what the facility reported, which is the fact this repo publishes.
- **TRI coverage is sector-limited.** Manufacturing, mining, electric utilities and a few other sectors report. Warehousing, retail, and most services do not — so Amazon's warehouses and Dollar General's stores have no TRI record regardless of what they handle. State-plan OSHA states also run their own enforcement; the releases used here are federal OSHA actions.
- **Years differ by record.** TRI entries are reporting year 2024 (filed and certified in 2025). OSHA releases span 2023–2025 and describe enforcement reaching back to 2017 where the release says so. Each figure carries its own date.

Built by Bryan Lee (Afnuke), in AI collaboration.
