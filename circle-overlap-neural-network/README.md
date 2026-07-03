# Circle Overlap Detection and Quantification with a Dual Head Neural Network

This repository contains the first experimental project from the BSc thesis **Potential of Neural Networks in Clinical Brain Image Evaluation**.

The project uses a fully synthetic geometry task to test whether a neural network can learn two related outputs from the same input:

1. detect whether two circles overlap,
2. estimate the percentage of the smaller circle covered by the intersection.

The task is intentionally simple and mathematically controlled. It was used as a foundational experiment before moving to phantom based and clinical brain imaging projects.

## Repository contents

```text
.
├── notebooks/
│   └── Circles4.0.ipynb
├── data/
│   └── README.md
├── docs/
│   ├── bachelor_thesis.pdf
│   └── THESIS_NOTICE.md
├── results/
│   └── README.md
├── requirements.txt
├── environment.yml
├── CITATION.cff
├── LICENSE
├── .gitignore
└── README.md
```

## Notebook status

The notebook is included **exactly as originally provided**.

No cells were rewritten, removed, reordered, or cleaned. This repository wraps the original notebook with documentation, dependency files, citation metadata, and licensing information.

## Method summary

The notebook generates random pairs of circles in a two dimensional coordinate system. Each circle is represented by:

```text
x, y, radius
```

For each pair, the notebook computes:

```text
overlap label: 0 or 1
overlap percentage: intersection area / smaller circle area
```

The model is a small neural network with a shared dense feature extractor and two output heads:

```text
classification head: predicts whether overlap exists
regression head: predicts overlap percentage
```

The regression output is logically gated by the classification output so that predicted overlap percentage is forced toward zero when the model predicts no overlap.

## Dataset

The dataset is synthetic and generated inside the notebook.

The training dataset contains 15,000 generated circle pairs. The independent test dataset contains 10,000 generated circle pairs.

No external dataset is required.

## Reported thesis results

According to the thesis, the independent test set contained 10,000 randomly generated circle pairs. The model achieved:

| Task | Metric | Value |
|---|---:|---:|
| Overlap classification | Accuracy | 0.992 |
| Overlap classification | Precision | 0.980 |
| Overlap classification | Recall | 0.987 |
| Overlap classification | F1 score | 0.983 |
| Overlap classification | AUC | 1.000 |
| Overlap percentage regression | MAE | 0.125 |
| Overlap percentage regression | RMSE | 0.182 |
| Overlap percentage regression | R² | 0.732 |

## How to run

Create a Python environment and install the dependencies:

```bash
pip install -r requirements.txt
```

Then open:

```text
notebooks/Circles4.0.ipynb
```

Run the notebook from top to bottom.

The notebook generates local files such as:

```text
circle_data4.0.txt
circle_data4.0_test.txt
model_plot.png
```

These are generated artifacts and are ignored by Git.

## Limitations

This is a controlled synthetic task, not a clinical imaging model.

The dataset is perfectly labelled by analytical geometry, so the problem does not include the noise, annotation uncertainty, domain shift, and acquisition variability present in real medical imaging.

The classification task is easier than the regression task. The thesis results reflect this, with near perfect classification but lower regression performance.

## License

Code in this repository is released under the MIT License.

The thesis PDF is included for academic context. See `docs/THESIS_NOTICE.md` before redistributing it separately.
