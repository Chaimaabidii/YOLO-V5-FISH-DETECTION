# YOLOv5 Fish Detection

This final-year project uses **YOLOv5** to detect fish in images and support automated fish-species identification. The workflow covers dataset preparation, training, validation, inference, and TensorFlow Lite export.

## Objectives

- Detect fish and fish species in underwater or aquarium images.
- Train a real-time YOLOv5 model on a custom labelled dataset.
- Evaluate detections and visualize training progress.
- Export a lightweight model for deployment.

## Repository contents

- `yolov5_final.ipynb` — training, validation, inference, and TFLite export workflow.
- `detect_separe.py` — detection script.
- `detect _meme_f.py` — alternative detection script.

## Requirements

- Python 3.9 or later
- Jupyter Notebook or JupyterLab
- PyTorch (CPU or CUDA build)
- YOLOv5 dependencies

## Dataset

The notebook expects a Roboflow-exported fish dataset in YOLO format, including a `data.yaml` file. Update the dataset paths and project/version identifiers before running.

> The Roboflow API-key field is intentionally empty. Add your own key locally for a private dataset; never commit it.

## Usage

```bash
jupyter notebook yolov5_final.ipynb
```

Run the cells in order: install YOLOv5, configure/download the dataset, train, inspect TensorBoard metrics, run inference, then export the best model if needed.

## Results

YOLOv5 writes loss curves, precision/recall, mAP, confusion matrices and `best.pt` to `runs/train/`. Detection images are saved in `runs/detect/`.

| Metric | Result |
| --- | --- |
| Precision | To be added |
| Recall | To be added |
| mAP@0.5 | To be added |
| mAP@0.5:0.95 | To be added |

## Notes

Datasets, trained weights, experiment outputs, virtual environments, and secret keys are excluded from version control.
