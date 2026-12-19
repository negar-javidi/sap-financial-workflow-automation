# Synthetic examples

No data fixtures are included yet. Add deliberately synthetic examples only after their schemas have been matched to the published source or demonstration.

A useful set would include one valid payment receipt, a missing-field receipt, consistent operational/insurance records, an outdated-preview scenario and expected outputs. Use a reserved synthetic namespace for identifiers and preserve relationships between files. Simply replacing names in real corporate documents is not sufficient sanitization.

The `.gitignore` permits specifically reviewed `.csv`, `.xlsx` and `.pdf` files directly inside `examples/synthetic/`. That exception is not a safety guarantee: review every such file and its metadata.
