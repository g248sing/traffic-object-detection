# Traffic Object Detection

A GitHub-ready computer vision project for detecting **vehicles, pedestrians, and traffic signs** from road scene images using object detection and image preprocessing techniques.

This project is designed for resume/project portfolio use and includes a clean Python package structure, CLI scripts, preprocessing utilities, YOLO-based inference, result visualization, and evaluation metrics such as confidence scores, bounding box accuracy, precision, recall, F1-score, and IoU.

## Features

- Detect traffic-related objects in road scene images.
- Supports YOLO-style object detection through the `ultralytics` package.
- Includes OpenCV-based preprocessing for contrast enhancement, resizing, denoising, and sharpening.
- Saves annotated output images with bounding boxes and confidence scores.
- Exports prediction results to CSV.
- Evaluates predictions against YOLO-format ground-truth labels.
- Provides modular code suitable for extension into a larger deep learning pipeline.

## Target Classes

The default configuration focuses on common traffic scene objects:

- person / pedestrian
- bicycle
- car
- motorcycle
- bus
- truck
- traffic light
- stop sign

These labels map well to common pretrained COCO YOLO models.

## Project Structure

```text
traffic_object_detection/
├── configs/
│   └── default.yaml
├── data/
│   ├── images/          # Put input road images here
│   ├── labels/          # Optional YOLO-format ground-truth labels
│   └── outputs/         # Detection outputs are saved here
├── docs/
│   └── PROJECT_SUMMARY.md
├── scripts/
│   ├── run_detection.py
│   └── run_evaluation.py
├── src/
│   └── traffic_detection/
│       ├── __init__.py
│       ├── config.py
│       ├── detector.py
│       ├── evaluator.py
│       ├── preprocessing.py
│       ├── schemas.py
│       └── visualization.py
├── tests/
│   └── test_iou.py
├── .gitignore
├── LICENSE
├── pyproject.toml
├── requirements.txt
└── README.md
```

## Setup

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS/Linux
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Add Road Scene Images

Place your images inside:

```text
data/images/
```

Supported formats include `.jpg`, `.jpeg`, and `.png`.

## Run Detection

```bash
python scripts/run_detection.py --config configs/default.yaml
```

Outputs will be saved to:

```text
data/outputs/
```

The detector creates:

- annotated images with bounding boxes
- `predictions.csv` containing image name, class, confidence score, and bounding box coordinates

## Run on a Single Image Folder

```bash
python scripts/run_detection.py --image-dir data/images --output-dir data/outputs
```

## Evaluation

To evaluate predictions, add YOLO-format labels under:

```text
data/labels/
```

Each image should have a matching `.txt` label file:

```text
data/images/road_001.jpg
data/labels/road_001.txt
```

YOLO label format:

```text
class_id x_center y_center width height
```

Run evaluation:

```bash
python scripts/run_evaluation.py \
  --predictions data/outputs/predictions.csv \
  --labels data/labels \
  --images data/images
```

## Example Output CSV

```csv
image,class_id,class_name,confidence,x1,y1,x2,y2
road_001.jpg,2,car,0.91,120,80,320,240
road_001.jpg,0,person,0.84,400,90,455,260
```

## Technologies Used

- Python
- OpenCV
- PyTorch/YOLO via Ultralytics
- NumPy
- Pandas
- PyYAML

## Resume Description

**Traffic Object Detection** — Computer Vision, Object Detection, Deep Learning

- Built a computer vision system to detect vehicles, pedestrians, and traffic signs from road scene images using object detection and image preprocessing techniques.
- Evaluated detection results using confidence scores, bounding box accuracy, precision, recall, and error analysis to improve model reliability.
- **Tech:** Python, OpenCV, TensorFlow/PyTorch, YOLO concepts, NumPy

## Notes

The repository does not include large pretrained model weights. By default, Ultralytics automatically downloads the selected YOLO model, such as `yolov8n.pt`, the first time inference runs.
