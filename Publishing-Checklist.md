# Publishing Checklist (GitHub, GitHub Wiki & Hugging Face)

Follow this step-by-step release checklist when you are ready to publish your updated repository, Wiki documentation, and trained model weights (`best.pt`).

---

## Step 1 — Publish the Code & Docs to GitHub

1. Review your working tree and make sure no large weight files (`*.pt`) or local datasets are staged:
   ```bash
   git status
   ```
2. Commit and push to `origin/master` (or your release branch):
   ```bash
   git add .
   git commit -m "Restructure repository, clean CLI scripts, and add GitHub Wiki & Hugging Face Model Card"
   git push origin master
   ```
3. (Optional) Create a versioned GitHub Release (e.g., `v2.0.0`) and attach release notes summarizing the restructured architecture and model metrics.

---

## Step 2 — Publish the GitHub Wiki

GitHub Wikis are hosted in a separate Git repository at `https://github.com/thippeswammy/ADAS-for-Indian-Road-Vehicle.wiki.git`.

1. On GitHub, open your repository **Settings → Features** and ensure **Wikis** is enabled. Create one initial placeholder page in the GitHub UI if the Wiki has never been initialized yet.
2. Clone the Wiki repository into a temporary folder outside the project:
   ```bash
   git clone https://github.com/thippeswammy/ADAS-for-Indian-Road-Vehicle.wiki.git /tmp/adas-wiki
   ```
3. Copy all Markdown files from `wiki/` into `/tmp/adas-wiki`:
   ```bash
   cp wiki/*.md /tmp/adas-wiki/
   ```
4. Commit and push the Wiki:
   ```bash
   cd /tmp/adas-wiki
   git add .
   git commit -m "Publish structured ADAS Indian Road Vehicle Wiki documentation"
   git push origin master
   ```
5. Verify on GitHub that the **Wiki** tab displays `Home`, the persistent `_Sidebar` navigation, and all internal links cleanly.

---

## Step 3 — Publish the Model to Hugging Face Hub

1. Install the Hugging Face CLI and authenticate:
   ```bash
   pip install -U huggingface_hub
   hf auth login
   ```
2. Create a new Model repository on Hugging Face (for example: `thippeswammy/adas-indian-road-yolov8l-seg`):
   ```bash
   hf repo create adas-indian-road-yolov8l-seg --repo-type model
   ```
3. Update the placeholder repo ID (`<HF_USERNAME>/adas-indian-road-yolov8l-seg`) inside `huggingface/README.md` with your actual Hugging Face repo ID.
4. Prepare a clean staging folder containing the Model Card, weights, training config, and key plots:
   ```bash
   mkdir -p /tmp/hf-roadseg/assets
   cp huggingface/README.md /tmp/hf-roadseg/README.md
   cp weights/best.pt /tmp/hf-roadseg/best.pt
   cp Model/RoadSeg/args.yaml /tmp/hf-roadseg/args.yaml
   cp Model/RoadSeg/results.csv /tmp/hf-roadseg/results.csv
   cp Model/RoadSeg/results.png Model/RoadSeg/val_batch0_pred.jpg Model/RoadSeg/MaskPR_curve.png Model/RoadSeg/confusion_matrix_normalized.png /tmp/hf-roadseg/assets/
   ```
5. Upload everything to the Hugging Face Hub:
   ```bash
   hf upload thippeswammy/adas-indian-road-yolov8l-seg /tmp/hf-roadseg . --repo-type model
   ```
6. Verify on `https://huggingface.co/thippeswammy/adas-indian-road-yolov8l-seg`:
   - YAML metadata tags (`image-segmentation`, `ultralytics`, `mit`) render properly.
   - Evaluation metrics appear in the right-hand Model Index panel.
   - Embedded images under `assets/` render properly.

---

## Step 4 — Cross-Link GitHub, Wiki, and Hugging Face

Once the Hugging Face model URL is live:
1. Replace the Hugging Face badge & download placeholder in the root `README.md` with your live `https://huggingface.co/...` URL.
2. Update the Hugging Face link in `wiki/_Sidebar.md` and push the Wiki update.
3. Add the GitHub Repository and GitHub Wiki links in the Hugging Face repo settings / Model Card.
