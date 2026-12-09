# Experimental records and curated endpoints

- `experimental_workbook.xlsx`: unmodified input workbook.
- `all_recorded_observations.csv`: 297 responses with original sheet, row and response-cell identifiers.
- `endpoint_records.csv`: 117 eligible endpoint conditions (19 source and 98 target), preserving q numerically.
- `excluded_endpoints.csv`: the three Al endpoints excluded for missing adsorbent mass; no mass was imputed.
- `recorded_response_headers.csv`: original response headers and selected counts for each system.
- `SHA256SUMS.csv`: integrity manifest for the published data/results and executed snapshot.

The endpoint selection fixes dosage at 1.5 g/L and stored time at 1440. pH is 5.5 for Al and 5.0 for Fe. Functionalized-block time headers and the Al–Si-APTS-CO response header remain unresolved; original values are not silently converted. The other response headers read mg/g; Al–Si-APTS-CO reads mg/L.

The archive does not establish whether each q is a single determination or an average of experimental replicates. No quantitative blank correction, replicate error, simulated observation or inferred measurement is added. The separate time-series and pH records provide experimental context and are not additional endpoint test observations.

Use the exact repository commit and file checksums when citing this data revision. The software DOI 10.5281/zenodo.24059033 identifies v0.1.0 and is not a DOI for this data addition.
