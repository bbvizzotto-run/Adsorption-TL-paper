# Adsorption TL endpoint benchmark — code, data and results

This repository supports the manuscript **Transfer Learning-Based Recurrent Neural Networks for Predicting Al(III) and Fe(III) Removal by Raw and Functionalized Silicas**.

## Data availability update — 9 December 2026

The experimental records, curated endpoint dataset, original measured-condition predictions and archived result tables are now distributed here, following the manuscript author's instruction to make the data public. The earlier **v0.1.0** release was code-only; its scope has not been changed retroactively.

- [data/](data/): original experimental workbook, 297 cell-referenced recorded responses, 117 eligible endpoints, exclusions and source response headers.
- [results/](results/): 35,280 target prediction rows, 7,200 target fit-metric rows, 1,800 seed-level pooled scores, temperature-specific summaries, learning curves, and separate source-model predictions/results.
- [reproducibility/](reproducibility/): the exact executed code and frozen protocol, original condition partitions and seed-specific nested training subsets, environment record, and metric checks.
- [figures/](figures/): additional R² and MAE learning curves for second-round review.

Compressed CSV files use standard gzip; they retain the original CSV bytes and can be opened with `pandas.read_csv(path)` or decompressed with `gzip -dk file.csv.gz`. File hashes are listed in [data/SHA256SUMS.csv](data/SHA256SUMS.csv).

## Cite the software and the data revision distinctly

The publicly archived software snapshot is **v0.1.0**, DOI [10.5281/zenodo.24059033](https://doi.org/10.5281/zenodo.24059033), archived on 8 November 2026. The concept DOI is [10.5281/zenodo.24059032](https://doi.org/10.5281/zenodo.24059032). These identifiers refer to that software release; they must not be described as already archiving the December data addition.

For the data supplied with the second-round revision, cite this repository at the exact Git commit used, with the file paths and checksums. [docs/DATA_RELEASE_2026-12-09.md](docs/DATA_RELEASE_2026-12-09.md) records the scope of the data addition. No new Zenodo data DOI is asserted here.

## Recalculate scores without training

`results/observed_predictions.csv.gz` contains only predictions for measured target endpoints, not simulation-grid outputs. The observed responses agree with the curated source records. All 7,200 per-fit metric rows and 1,800 pooled metric rows were checked against those predictions; see [metric checks](reproducibility/metric_recalculation_checks.json). No model was retrained during this data publication.

## Code and exact execution snapshot

The active code under `benchmarks/endpoints/` remains the sanitized public implementation. It requires an explicit workbook path and does not default to a developer-local file. It is not byte-identical to the original executed source.

The [executed snapshot ZIP](reproducibility/executed_endpoint_snapshot.zip) preserves the original implementation and frozen file hashes separately. Its `protocolo_completo/` folder includes the exact 23,520 record–seed–fold–fraction assignments, 117 observations and 468 condition–fold assignments. Extract the ZIP to a separate directory. From that directory, a full rerun uses:

```sh
python -m pip install -r requirements.txt
python endpoint_tl_benchmark.py run --plan protocolo_completo --out NEW_full_results
```

The full run is computationally expensive (4,800 target neural fits, 2,400 target baseline evaluations and 40 source fits). It was not repeated for this publication. Fitted neural weights and the complete training-history archive are not supplied. The retained architecture file is imported only for its model constructor; its historical `main()` is not the benchmark entry point.

## Scientific scope

The task is retrospective prediction of recorded endpoints under globally temperature-held-out partitions. Endpoint scores do not validate unmeasured kinetic paths, establish equilibrium, identify an adsorption mechanism or prove laboratory-data savings. Original q values and unit headers are retained. The Al–Si-APTS-CO response unit remains unresolved; compare absolute errors only within each system. Computational seed SD is not measurement uncertainty or a confidence interval.

## License

The MIT license applies to the software. The data addition does not retroactively assign an open-data license to experimental measurements. See [data and license notes](docs/DATA_AND_LICENSE_POLICY.md). Experimental-data attribution and any additional reuse conditions remain distinct from the software license.
