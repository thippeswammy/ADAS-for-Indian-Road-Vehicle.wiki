# Inference & Deployment

This page covers running real-time inference on videos, image folders, and live cameras, as well as exporting the trained model for edge ADAS hardware.

---

## Unified CLI Inference (`inference/predict_video.py`)

### 1. Single-Model Road Segmentation (Recommended Real-Time Profile)

```bash
python inference/predict_video.py \
  --source path/to/dashcam.mp4 \
  --road-model weights/best.pt \
  --resolution 854 480 \
  --conf 0.75 \
  --alpha 0.5 \
  --save outputs/road_segmented.mp4
```

### 2. Dual-Model ADAS Safe-Corridor Mode

Combines the road model with a general object segmentation/detection checkpoint (such as `yolo11x-seg.pt` or `yolov8m.pt`) to subtract detected vehicles and pedestrians from the drivable road mask:

```bash
python inference/predict_video.py \
  --source path/to/dashcam.mp4 \
  --road-model weights/best.pt \
  --object-model yolo11x-seg.pt \
  --resolution 854 480 \
  --conf 0.75 \
  --save outputs/adas_safe_corridor.mp4
```

### 3. Headless Batch Image Inference with SLIC Refinement

```bash
python inference/predict_video.py \
  --source path/to/test_images/ \
  --road-model weights/best.pt \
  --superpixel majority \
  --n-segments 500 \
  --no-display \
  --save outputs/refined_images/
```

### Key CLI Flags

| Flag | Default | Description |
| :--- | :--- | :--- |
| `--source` | *(required)* | Video file, single image, directory of images, or webcam index (`0`). |
| `--road-model` | `weights/best.pt` | Path to fine-tuned YOLOv8-Seg road weights. |
| `--object-model` | `None` | Optional secondary YOLO model for obstacle detection & safe-area subtraction. |
| `--resolution W H` | Original | Resize input frames before inference (e.g., `854 480` for optimal speed/IoU balance). |
| `--conf` | `0.75` | Confidence threshold for segmentation masks and obstacle boxes. |
| `--alpha` | `0.5` | Transparency weight for blending the green drivable road overlay. |
| `--superpixel` | `none` | Optional SLIC boundary post-processing: `none`, `majority`, or `any`. |
| `--device` | Auto | Explicit device string (`cuda`, `0`, or `cpu`). |
| `--save` | `None` | Output video path (`.mp4`) or output directory for images. |
| `--no-display` | `False` | Disable OpenCV GUI window for servers / SSH sessions. |

---

## Exporting for Edge ADAS Deployment (ONNX / TensorRT)

Because `RoadSeg` is a standard Ultralytics YOLOv8l-Seg checkpoint, it can be exported directly for NVIDIA Jetson, TensorRT, or ONNX Runtime deployments:

```bash
# Export to ONNX (simplified)
yolo export model=weights/best.pt format=onnx imgsz=640 simplify=True

# Export to TensorRT FP16 engine (run on the target NVIDIA GPU / Jetson device)
yolo export model=weights/best.pt format=engine imgsz=640 half=True
```

---

## Legacy & Desktop Packaging Scripts

Original research scripts are archived under `inference/legacy/` for reproducibility:
- `RoadSegmentPresentTesting.py`: Includes experimental Kalman filter tracking (`filterpy`) and morphological mask smoothing.
- `Road_segment_for_creating_exe_file.py`: Reference script prepared for bundling with PyInstaller into a Windows `.exe`.
