# Executed snapshot and verification

`executed_endpoint_snapshot.zip` contains the exact benchmark and architecture source, requirements, executed environment, and original frozen protocol and manifests. It is preserved separately from the sanitized v0.1.0 public code. The source execution was archived at project commit 0832ecbd7802038c59f1bc4fe7991fc7a94ef226.

The frozen plan contains 117 endpoints, 468 condition–fold assignments and 23,520 record–seed–fold–fraction assignments. Seeds are 0–9. Source training alone defines scaling. The saved source-code and manifest hashes must pass before a full rerun.

`metric_recalculation_checks.json` records comparison of every target fit/pooled metric against the original predictions. No target vector was inferred from aggregate scores. Original CRLF line endings were restored when recovering line-addressed file excerpts, and both original Git blob hashes were matched exactly before publication.

Saved neural weights and the full training-history archive are not included. This does not change the supplied observed/predicted vectors or score tables and is not represented as an exact checkpoint replay package.
