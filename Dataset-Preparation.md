# Dataset Preparation

This guide documents how the Indian Road ADAS dataset was constructed and how to prepare your own YOLO segmentation dataset or convert the public **Indian Driving Dataset (IDD 20k-II)**.

---

## Custom Indian Road Dataset Summary

| Attribute | Description |
| :--- | :--- |
| **Source Footage** | 40 dashcam videos recorded across Indian roads |
| **Extracted & Annotated Frames** | 45,000+ frames (full pool >53,000 frames; primarily `1920×1080` and `2520×1080`) |
| **Road Types** | National/state highways, urban streets, semi-urban junctions, rural roads |
| **Conditions** | Sunny daylight, overcast/cloudy, monsoon rain, and nighttime lighting |
| **Annotation Method** | Semi-automated polygon mask extraction using **SAM2 (Segment Anything Model 2)** |
| **Splits** | **80%** Train / **10%** Validation / **10%** Test |
| **Class Schema (`RoadSeg`)** | Single class (`0: road`) |

---

## Expected YOLO Segmentation Directory Structure

Ultralytics YOLOv8-Seg expects paired `images/` and `labels/` directories under each split:

```text
dataset/
├── data.yaml
├── train/
│   ├── images/
│   │   ├── frame_0001.jpg
│   │   └── ...
│   └── labels/
│       ├── frame_0001.txt
│       └── ...
├── valid/
│   ├── images/
│   └── labels/
└── test/
    ├── images/
    └── labels/
```

### Label File Format (`.txt`)

Each line represents one segmented object polygon using normalized `(x, y)` coordinates in `[0.0, 1.0]`:

```text
0 0.000000 0.785256 0.316707 0.610043 0.451923 0.557692 ... 0.000000 0.999074
```

### `data.yaml` Configuration

Start from `configs/road_dataset.example.yaml`:

```yaml
path: /path/to/dataset
train: train/images
val: valid/images
test: test/images

nc: 1
names:
  0: road
```

---

## Dataset Creation & Augmentation Tools

All dataset utilities live under `data_processing/`:

### 1. From Raw Videos or Annotated Image/Mask Pairs
- `data_processing/yolo_dataset_creator/create_yolo_folders.py`: Initializes `train/`, `valid/`, `test/` folders and writes `data.yaml`.
- `data_processing/yolo_dataset_creator/dataset_creator_from_images.py`: Converts paired RGB images and binary road masks into normalized YOLO polygons while applying GPU/CPU offline augmentations:
  - Gaussian blur & average blur (simulating motion/rain blur)
  - Gaussian noise & salt-and-pepper noise (simulating low-light sensor noise)
  - Multi-threaded batch saving with `ThreadPoolExecutor`
- `data_processing/yolo_dataset_creator/dataset_creator_from_video.py`: Extracts video frames and applies Albumentations pipelines directly into YOLO format.

### 2. Converting IDD 20k-II (Indian Driving Dataset)
If you want to train or evaluate on the public **IDD 20k-II** multi-class benchmark:
- Use `data_processing/idd_converter/idd_dataset_segmentation.py` to convert `*_gtFine_polygons.json` annotations into normalized YOLO `.txt` label files and automatically print the class-to-ID `names` YAML mapping.

### 3. Verifying Masks & Polygons
Before launching a long training run, visually verify your labels:
- `data_processing/mask_helpers/yolo_format_to_mask.py`: Rasterizes YOLO `.txt` polygon labels back into mask images for bulk QC.
- `data_processing/mask_helpers/check_mask_file.py`: Renders a polygon overlay side-by-side with its source RGB image.
- `evaluation/resolution/select_image_resolutions.py`: Audits image resolutions across a large dataset directory.
