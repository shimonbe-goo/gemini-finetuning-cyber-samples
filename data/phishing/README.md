# Phishing dataset (reproduction guide)

This directory does not contain the prepared phishing dataset. The full set
of HTML files and screenshots is several GB, which is too big to ship in a
GitHub repo. The underlying URL list also comes from a published research
paper, so the right thing is to point you at the original source rather
than mirror it here.

Follow the steps below to rebuild the dataset that
[`sft_gemini_mm_phishing.ipynb`](../../sft_gemini_mm_phishing.ipynb) expects.
The notebook is not patched to read from this folder. Once you have built
the dataset, upload it to your own GCS bucket and update `BUCKET_NAME`
and `INPUT_SOURCE_DATA_URI` at the top of the notebook.

Plan for a few hours of API calls plus some manual review time.

## Source data and credits

This work builds on the following datasets. Cite them if you use the resulting
fine-tuned model.

### TR-OP / KnowPhish

The labeled URL list comes from the KnowPhish paper. The TR-OP corpus
combines URLs from Tranco and OpenPhish.

```bibtex
@inproceedings{li2024knowphish,
  title     = {{KnowPhish}: Large Language Models Meet Multimodal Knowledge Graphs for Enhancing {Reference-Based} Phishing Detection},
  author    = {Yuexin Li and Chengyu Huang and Shumin Deng and Mei Lin Lock and Tri Cao and Nay Oo and Hoon Wei Lim and Bryan Hooi},
  booktitle = {33rd USENIX Security Symposium (USENIX Security 24)},
  year      = {2024},
  isbn      = {978-1-939133-44-1},
  address   = {Philadelphia, PA},
  pages     = {793--810},
  url       = {https://www.usenix.org/conference/usenixsecurity24/presentation/li-yuexin},
  publisher = {USENIX Association},
  month     = aug
}
```

### Tranco

Source for the legitimate domains in TR-OP.

- URL: https://tranco-list.eu/
- License: CC0
- Citation: Le Pochat et al., NDSS 2019

### OpenPhish

Source for the phishing URLs in TR-OP.

- URL: https://openphish.com/
- License: free tier with attribution required
- Terms: https://openphish.com/terms.html

## Reproduction pipeline

1. **Crawl** each URL from the TR-OP list. Save the rendered HTML and a
   full-page PNG screenshot. Playwright or Puppeteer with a short timeout
   works well. Skip URLs that error out or return non-200. A meaningful
   share will be dead by the time you crawl, especially on the phishing
   side. Upload HTML and PNG to a GCS bucket and keep the URIs.

2. **Auto-label via consensus.** Send `(url, html, screenshot)` to a few
   strong general-purpose models as judges. Use the same
   `SYSTEM_INSTRUCTION` and `TASK_PROMPT` defined in the notebook.
   Keep only the samples where all judges return identical JSON. This
   filters out the ambiguous cases and leaves you with a few thousand
   high-confidence examples.

3. **Manual review** of the consensus set. Spot-check a sample by hand
   and fix obvious misclassifications.

4. **Split** into train/validation/test, stratified by verdict. Add a
   `split` column.

## Final CSV schema

The notebook expects `websites_ds.csv` with these columns:

| Column | Type | Example |
|---|---|---|
| `id` | string | `phishing_001` or `legitimate_001` (the notebook uses `id.str.startswith('phishing')`) |
| `url` | string | `https://login-support.xyz/auth` |
| `html_uri` | string | GCS URI to the HTML file: `gs://your-bucket/html/001.html` |
| `image_uri` | string | GCS URI to the PNG screenshot: `gs://your-bucket/images/001.png` |
| `result` | string (JSON) | `{"targeted_brand":"Microsoft","has_credential_form":true,"has_credential_redirect":false,"credential_taking_intention":"explicit","verdict":"phishing"}` |
| `split` | string | `train`, `validation`, or `test` |

The `html_uri` and `image_uri` must point to a GCS bucket that the tuning
job can read. Use the same project running the tuning, or grant the Vertex AI
service agent `roles/storage.objectViewer` on the bucket.

## Where to put it

Once built, upload `websites_ds.csv` and the HTML + PNG files to your own
GCS bucket. Update `BUCKET_NAME` and `INPUT_SOURCE_DATA_URI` at the top of
`sft_gemini_mm_phishing.ipynb` to point to your bucket.
