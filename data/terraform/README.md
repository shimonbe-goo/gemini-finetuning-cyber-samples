# Terraform misconfiguration dataset

This directory contains the prepared dataset used by
[`sft_gemini_cyber_use_case.ipynb`](../../sft_gemini_cyber_use_case.ipynb).
Total size is ~3 MB (compressed), small enough to ship in the repo.

The notebook itself still pulls from a GCS bucket. To use this local copy,
either upload these files to your own bucket and update `BUCKET_NAME` in the
notebook, or change the `gsutil cp` cells to read from the relative path
`./data/terraform/`.

## Source and credits

This dataset is derived from **TerraDS**, a public collection of Terraform
HCL programs from open-source repositories. We added the misconfiguration
labels by running each `.tf` file through a static security scanner and
keeping only the CRITICAL and HIGH severity findings.

```bibtex
@misc{Buhler2024-il,
  title     = {{TerraDS}: A Dataset for Terraform {HCL} Programs},
  author    = {B{\"u}hler, Christoph and Spielmann, David and Meier, Roland and Salvaneschi, Guido},
  abstract  = {The TerraDS dataset provides a comprehensive collection of Terraform programs, compiling metadata and source code from over 62,000 open-source repositories. It aims to address the lack of large-scale public datasets to foster research on best practices, vulnerabilities, and improvements in Infrastructure as Code (IaC).},
  publisher = {Zenodo},
  year      = {2024},
  doi       = {10.5281/zenodo.14217386},
  url       = {https://zenodo.org/records/14217386}
}
```

**License:** TerraDS is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Redistribution is permitted with attribution. The misconfiguration labels we
added are released under the same license.

## Files

| File | Description |
|---|---|
| `critical_findings_train.csv` | Training split |
| `critical_findings_validation.csv` | Validation split |
| `critical_findings_test.csv` | Test split (held out from training) |
| `issues_db.csv` | Misconfiguration ID + title + severity reference table |
| `tf_ds_files.zip` | All `.tf` source files referenced by the CSVs |

## Schema

`critical_findings_*.csv`:

| Column | Type | Description |
|---|---|---|
| `repo_id` | int | TerraDS source repo ID |
| `path` | string | Relative path to the `.tf` file inside `tf_ds_files.zip` |
| `orig_path` | string | Original path in the upstream repo |
| `num_of_critical_and_high_misconfigurations` | int | Count of findings in this file |
| `misconfigurations` | string | Pipe-delimited list of finding IDs (the model's training target) |
| `misconfigurations_raw` | string (JSON) | Full finding objects with type, id, title, severity |

`issues_db.csv`:

| Column | Type | Description |
|---|---|---|
| `id` | string | Finding ID, e.g. `AVD-AWS-0028` |
| `type` | string | Always `Terraform Security Check` |
| `title` | string | Human-readable description |
| `severity` | string | `HIGH` or `CRITICAL` |
