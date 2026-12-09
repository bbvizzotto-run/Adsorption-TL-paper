# Archived measured-endpoint results

The publication retains all favorable and unfavorable outcomes. Data come from the completed, frozen ten-seed benchmark, not a smoke test or newly fitted models.

- `observed_predictions.csv.gz`: all 35,280 target test-prediction rows against measured endpoints; original uncompressed Git blob 8a326a9f2598f9e8099ee12ab6c2fcbc2c6d6dd0.
- `all_metrics.csv.gz`: all 7,200 target evaluation rows; original uncompressed Git blob bf4d61a14142f2347aa4d58b666075424d5f380d.
- `pooled_oof_metrics.csv`: 1,800 target seed-level scores across the four held-out temperatures.
- `pooled_oof_mean_sd.csv` and `learning_curves_all_metrics.csv`: 180 target–method–fraction summaries.
- `temperature_metrics_all_fractions.csv`: 720 target–method–fraction–temperature summaries.
- `temperature_metrics_full_fraction.csv`: 120 full-fraction rows corresponding to Tables S3.1–S3.5.
- `source_metrics.csv` and `source_observed_predictions.csv`: 40 source fits and 190 source test predictions, separate from target results.

Means and sample SD summarize computational seeds. Pooled R² is recalculated on unique out-of-fold predictions; it is not the average of temperature-fold R² and not the score of a single fitted model. Negative R² is retained. RMSE and MAE use q as recorded and are comparable within a target system. Simulation grids have no observed truth and are not included in these result files.
