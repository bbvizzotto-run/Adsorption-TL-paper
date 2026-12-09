# Source-code provenance

The reviewed benchmark files in `benchmarks/endpoints/` were selected from the earlier project repository, specifically its endpoint benchmark implementation at source commit `0832ecbd7802038c59f1bc4fe7991fc7a94ef226`. They were placed in this repository as a fresh-history, data-free snapshot; the prior repository history was not imported.

Before inclusion, the benchmark runner was changed to remove the developer-specific absolute workbook path, require an explicit workbook path, remove the private workbook's hard-coded expected SHA, and record only the workbook filename (not its local filesystem path) in a generated protocol. The architecture constructor was retained as a standalone definition but the earlier historical data-ingestion and training `main()`—which contains local paths—was excluded. The original code's data parsing, split generation, model training, metric calculation, and plot/diagnostic source files were otherwise selected for inclusion, subject to subsequent author review and testing.

These privacy sanitizations mean that the files in this repository are **not byte-identical** to the code used for the archived benchmark run. The immutable v0.1.0 software release does not contain the data, record-level manifests, predictions, weights, or aggregate numeric results. That software release is a code snapshot, not a self-contained replication archive. Do not claim exact reproduction of the archived run or the published metrics from this repository alone.

For a formal article release, record the exact source commit, code diff, protocol version, environment, data access/rights status, and author approvals in the release metadata. This file should be updated to identify the final reviewed source revision before a public tag is created.


## December 2026 data and execution-material addition

The current branch adds the recorded input data and original measured-endpoint outputs from project commit 0832ecbd7802038c59f1bc4fe7991fc7a94ef226, plus the exact executed code and frozen protocol in `reproducibility/executed_endpoint_snapshot.zip`. These materials are independent of the privacy-sanitized code snapshot. The predictor and metric files match their original Git blob hashes, and all target metrics were checked against the recovered vectors. No model was retrained and no experimental value was generated. The data release does not retroactively modify the contents of the v0.1.0 Zenodo archive.
