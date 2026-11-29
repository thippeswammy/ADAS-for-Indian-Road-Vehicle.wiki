# Quickstart & Download

Get **ADAS for Indian Road Vehicle** running locally in under 5 minutes.

---

## 1. Clone the Repository

```bash
git clone https://github.com/thippeswammy/ADAS-for-Indian-Road-Vehicle.git
cd ADAS-for-Indian-Road-Vehicle
```

---

## 2. Create Environment & Install Dependencies

```bash
python -m venv .venv
source .venv/bin/activate        # Linux / macOS
# .venv\Scripts\activate         # Windows PowerShell

pip install --upgrade pip
pip install -r requirements.txt
```

> **GPU Users:** Install a CUDA-enabled PyTorch wheel matching your NVIDIA driver from [pytorch.org](https://pytorch.org/get-started/locally/) for real-time inference and training.

---

## 3. Download Pretrained Weights (`RoadSeg` — YOLOv8l-Seg)

| Artifact | Link | Local Destination |
| :--- | :--- | :--- |
| **Fine-Tuned `RoadSeg` Weights (`best.pt`)** | [Download from Google Drive](https://drive.google.com/file/d/1jWOH5aDEPbf-oOUqRSweqnsfHgOfhyfb/view?usp=sharing) | `weights/best.pt` |
| **Full Demo Video** | [Watch on Google Drive](https://drive.google.com/file/d/112LswURMs_aveyLxTfg6pWAl1nmTxpx8/view?usp=drive_link) | *(Online preview)* |
| **Hugging Face Model Card** | [huggingface/README.md](https://github.com/thippeswammy/ADAS-for-Indian-Road-Vehicle/blob/master/huggingface/README.md) | *(Hub upload ready)* |

Place the downloaded checkpoint at:

```text
ADAS-for-Indian-Road-Vehicle/
└── weights/
    └── best.pt
```

---

## 4. Run Your First Inference

### Single-Model Road Segmentation (Recommended `854×480` Real-Time Mode)

```bash
python inference/predict_video.py \
  --source path/to/dashcam.mp4 \
  --road-model weights/best.pt \
  --resolution 854 480 \
  --conf 0.75 \
  --save outputs/road_segmented.mp4
```

### Dual-Model ADAS Safe-Corridor Mode (Road + Vehicles/Pedestrians)

```bash
python inference/predict_video.py \
  --source path/to/dashcam.mp4 \
  --road-model weights/best.pt \
  --object-model yolo11x-seg.pt \
  --resolution 854 480 \
  --conf 0.75 \
  --save outputs/adas_safe_corridor.mp4
```

### Live Webcam Demo

```bash
python inference/predict_video.py --source 0 --road-model weights/best.pt --resolution 854 480
```

Press **`q`** to stop playback, or add `--no-display` when running on a headless machine.

---

## Next Steps

- Understand how the pipeline works: **[Architecture & Pipeline](Architecture-and-Pipeline)**
- Build or convert your own Indian road dataset: **[Dataset Preparation](Dataset-Preparation)**
- Train or fine-tune a new model: **[Training Guide](Training-Guide)**
- Explore benchmarks and ablation plots: **[Evaluation & Benchmarks](Evaluation-and-Benchmarks)**
