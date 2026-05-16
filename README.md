# Handwritten Math Symbol Recognition with YOLOv5

A computer-vision system that recognizes ten handwritten mathematical symbols using YOLOv5 — implemented as both an image-classification model and a multi-object detection model so the pipeline can either label a single symbol or count and locate every symbol that appears in a more complex image.

The supported classes are:

`x`, `square root`, `plus`, `minus`, `equal`, `percent`, `partial`, `product`, `pi`, `summation`

## Highlights

- Two complementary models trained on the same hand-collected dataset
  - **Classification** model — single-symbol prediction
  - **Object-detection** model — locates and labels every symbol present in an image, with per-symbol confidence
- Trained on a UF HiPerGator GPU node (300 epochs for detection)
- Confusion matrix and per-class metrics produced for both models
- Two ready-to-use evaluation paths: an "easy test" that prints predicted labels and accuracy, and a "hard test" that counts unique symbols per image with confidence scores

## Results

Detection model after 300 epochs:

<img src="confusion_matrix_object_detection_300epochs.png" alt="Confusion matrix" width="400">

A full quantitative write-up is in [`Report-Final.pdf`](Report-Final.pdf).

## Repository Layout

```
.
├── Train.ipynb                # End-to-end training pipeline (classification + detection)
├── Test.ipynb                 # Inference and evaluation on new data
├── data.yaml                  # YOLOv5 dataset configuration (10 classes)
├── Classification_yolo.pt     # Trained classification weights
├── object_detection_300epochs.pt  # Trained detection weights (300 epochs)
├── yolov5s-cls.pt             # YOLOv5 base classification checkpoint
├── confusion_matrix_object_detection_300epochs.png
└── Report-Final.pdf           # Technical write-up
```

## Getting Started

### 1. Clone YOLOv5

```bash
git clone https://github.com/ultralytics/yolov5
cd yolov5
pip install -r requirements.txt
cd ..
```

### 2. Additional dependencies

```bash
pip install opencv-python numpy matplotlib pillow
```

### 3. Training

Open `Train.ipynb` and run cell-by-cell.

- `classification_train(...)` — fine-tunes YOLOv5-cls on the symbol dataset (image size, epoch count, and batch size are configurable in the last cell)
- `object_detection_train(...)` — trains the detection model

Before running, edit `data.yaml` to point to your local train/test image directories, and place it inside `yolov5/data/`.

### 4. Inference

Open `Test.ipynb`:

- The **easy test** function takes a folder of images and prints predictions plus overall accuracy.
- The **hard test** function counts each unique symbol per image and prints the confidence for every detected instance.

The provided weights (`Classification_yolo.pt`, `object_detection_300epochs.pt`) can be loaded directly without retraining.

## Authors

- Goshtasb Shahriari Mehr
- Sanaz Motamedi

> ⚠️ **Academic-integrity notice:** This repository is published solely as a portfolio sample of my own past work. **Do not copy, fork-for-submission, or otherwise reuse any portion of this code, notebooks, or report as your own academic work in any course.** Doing so is plagiarism and an academic-integrity violation that will be detected and penalized — including potential course failure or expulsion. If you found this repository while searching for an assignment solution, please close the page and write your own.

## License

MIT
