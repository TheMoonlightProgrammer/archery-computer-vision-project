# Automated Archery Target Scoring

Computer vision project using the Kaggle **Arrow Sequences** dataset.

## Author
Lindsey Soltis

## Main submission
- `archery_computer_vision_project.ipynb`

## Setup

1. Download the Arrow Sequences dataset from:
   https://www.kaggle.com/datasets/crigges/arrow-sequences
2. Extract one sequence into this repository as `sequence_001/`.
3. The folder should contain `00.png`, `01.png`, `01.json`, and later sequential files.
4. Add the manually verified arrow score to each JSON file as `"score": 9`, etc.
5. Install dependencies:

```bash
pip install -r requirements.txt
```

6. Start Jupyter:

```bash
jupyter notebook
```

7. Open and run `archery_computer_vision_project.ipynb`.

## Important
The dataset is approximately 16 GB and should **not** be committed to GitHub.
The included `.gitignore` excludes local sequence images and JSON files.

## Notebook compliance
- Python code lines: 912
- Code cells: 28
- Largest code cell: 50 lines
- Includes data loading/pre-processing, implementation, metrics, and 4 visualizations.
