# Fine-Tuning Gemini for Cybersecurity Use Cases

**By Shimon Ben Ishay**

---

Read the full article on Medium: [From Generalist to Specialist: Fine-Tuning Gemini for Terraform Scans & Phishing Detection](https://medium.com/google-cloud/from-generalist-to-specialist-fine-tuning-gemini-for-terraform-scans-phishing-detection-ee6043816c37)

Two supervised fine-tuning notebooks for Gemini 2.5 on Vertex AI, applied to security tasks where the base model is inconsistent.

## What's in here

1. **Terraform misconfiguration scanner** ([sft_gemini_cyber_use_case.ipynb](sft_gemini_cyber_use_case.ipynb)). Gemini 2.5 Flash. Code in, pipe-delimited list of finding IDs out. Fine-tuning shows an improvement over the base model.
2. **Multimodal phishing detector** ([sft_gemini_mm_phishing.ipynb](sft_gemini_mm_phishing.ipynb)). Gemini 2.5 Flash-Lite. Takes URL + HTML + screenshot, returns a structured JSON verdict. Fine-tuning shows an improvement over the base model.

Both notebooks cover the full loop: baseline evaluation, JSONL dataset preparation, tuning via the Vertex AI tuning API with LoRA, and a final evaluation on a held-out test set. See the article for the metrics.

## Files

| Path | Description |
|---|---|
| `sft_gemini_cyber_use_case.ipynb` | Terraform misconfiguration scanner |
| `sft_gemini_mm_phishing.ipynb` | Multimodal phishing detector |
| `data/terraform/` | Prepared Terraform dataset (CSVs + .tf files zip) and credits |
| `data/phishing/README.md` | Reproduction guide for the phishing dataset |
| `requirements.txt` | Python package versions used during testing |
| `LICENSE` | Apache License 2.0 |

## Datasets

- **Terraform**: derived from [TerraDS](https://zenodo.org/records/14217386) (Bühler et al., 2024). Released under CC BY 4.0. Included in this repo under `data/terraform/`.
- **Phishing**: derived from the TR-OP corpus described in [KnowPhish](https://www.usenix.org/conference/usenixsecurity24/presentation/li-yuexin) (Li et al., USENIX Security '24), which combines URLs from [Tranco](https://tranco-list.eu/) and [OpenPhish](https://openphish.com/). The prepared dataset is several GB and is not redistributed here. See [data/phishing/README.md](data/phishing/README.md) for the reproduction pipeline.

## Run

1. Open either notebook in Colab or Vertex AI Workbench.
2. Set `PROJECT_ID` to your Google Cloud project.
3. Set `BUCKET_NAME` to a GCS bucket in your project. For the Terraform notebook, upload the files from `data/terraform/` to your bucket. For the phishing notebook, build the dataset following the reproduction guide and upload it.
4. Run the cells top to bottom. Each tuning job takes about 30 minutes.

## Requirements

- A Google Cloud project with the Vertex AI API enabled
- Gemini 2.5 supervised tuning quota in `us-central1`
- A GCS bucket for staging tuning artifacts and storing the dataset
- Python 3.10+

Install Python dependencies with:

```bash
pip install -r requirements.txt
```

## Tested with

`google-cloud-aiplatform>=1.151.0` and `google-genai>=1.70.0` as of August 2025. Vertex AI tuning APIs evolve. If a cell errors out, check the [supervised tuning docs](https://cloud.google.com/vertex-ai/generative-ai/docs/models/gemini-supervised-tuning-prepare) for the current SDK shape.
