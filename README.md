# Iris Species Classification | K-Nearest Neighbors

> **Academic learning activity - not a full research study.** The professor provided the code and data for this activity. The assignment was to study the concepts, follow the workflow, and understand how K-Nearest Neighbors (KNN) works; the code is not presented as independently authored. The result below comes from one fixed train/test split and is an instructional outcome, not a validated claim of general performance.

## Project snapshot

| | |
|---|---|
| **Task** | Predict an Iris flower species from its measurements |
| **Algorithm** | K-Nearest Neighbors classifier, `k = 3` |
| **Data** | Scikit-learn's built-in Iris dataset: 150 observations, 4 features, 3 classes |
| **Evaluation setup** | 80% training / 20% test; `random_state=0`; 30 test observations |
| **Recorded result** | 96.67% accuracy (29 of 30 test observations correct) |
| **Tools** | Python, Jupyter Notebook, scikit-learn, Matplotlib |
| **Scope** | Course activity demonstrating model training, prediction, evaluation, and visualization |

**View the activity paper:** [Open the PDF](PT-P2-BILLONES_JERMAINE.pdf).

## Abstract

This activity uses professor-provided code to demonstrate K-Nearest Neighbors classification of Iris flowers from sepal and petal measurements. Its learning goal is to understand the algorithm and its workflow: loading labeled data, splitting observations, fitting a classifier with `k = 3`, predicting labels, and interpreting evaluation metrics. On the notebook's recorded 80/20 split, the model achieved 96.67% accuracy across 30 test observations. This is an instructional result from one split, not evidence of generalizable performance.

## 1. Introduction

Supervised classification learns a mapping from labeled examples to categories. This activity uses the Iris dataset to demonstrate the core steps of a machine learning project: loading labeled data, partitioning it, fitting a model, predicting unseen labels, and interpreting evaluation metrics.

KNN classifies an observation by identifying its `k` nearest training examples in feature space and assigning the most common class among them. Here, `k = 3`. KNN was appropriate for demonstrating a simple distance-based classifier on a small, labeled dataset. No feature scaling or parameter search is performed in the notebook.

## 2. Methods

### Data card

The notebook calls `sklearn.datasets.load_iris`; no separate dataset file is required. This standard teaching dataset contains 150 flower observations with four numeric measurements and three species labels. It is not data collected for this activity.

| Data role | Fields |
|---|---|
| Predictors (`X`) | Sepal length, sepal width, petal length, petal width (cm) |
| Target (`y`) | Setosa, versicolor, virginica |
| Source | Dataset bundled with scikit-learn (`load_iris`) |

### Workflow

1. Load the 150 observations and species labels.
2. Split the data using `train_test_split(test_size=0.2, random_state=0)`: 120 training observations and 30 test observations. The notebook does not use stratified splitting.
3. Create `KNeighborsClassifier(n_neighbors=3)` and fit it on the training data.
4. Predict labels for the held-out test data.
5. Calculate accuracy, a classification report, and a confusion matrix; visualize the confusion matrix and selected test observations.

The scikit-learn classifier uses Euclidean distance and uniform neighbor voting by default for this configuration. The features are used without standardization, and `k` is not tuned. These implementation choices define the limits of the reported result.

### Technologies

- **Python** for the implementation
- **Jupyter Notebook** for the documented, executable workflow
- **scikit-learn** for data loading, splitting, KNN classification, and metrics
- **Matplotlib** for plots

## 3. Results

The saved notebook output reports 29 correct classifications out of 30 test observations.

| Metric | Recorded value |
|---|---:|
| Accuracy | 96.67% |
| Macro precision | 0.95 |
| Macro recall | 0.97 |
| Macro F1-score | 0.96 |

Confusion matrix (rows are true classes; columns are predicted classes):

| True \\ Predicted | Setosa | Versicolor | Virginica |
|---|---:|---:|---:|
| Setosa | 11 | 0 | 0 |
| Versicolor | 0 | 12 | 1 |
| Virginica | 0 | 0 | 6 |

The single error was a versicolor observation predicted as virginica. Since these metrics come from one 30-observation test subset, they are descriptive of this run and are not a robust estimate of future performance.

## 4. Discussion and limitations

The activity shows how a distance-based model can classify labeled measurements and how a confusion matrix reveals the type of error behind an overall accuracy score. It also provides a foundation for discussing how the choice of `k`, distance metric, and feature scales can affect KNN.

This repository documents a **course/programming activity**, not a fully fledged research study. The professor supplied the code and data; the student's objective was to learn the KNN concept and understand how the workflow operates. It does not present a research design for scientific inference, collect novel data, compare algorithms systematically, use repeated cross-validation, quantify uncertainty, or independently replicate results. The reported score should not be represented as a production-ready model or as evidence of generalization.

Possible next steps for a more rigorous experiment include using stratified cross-validation, applying feature standardization within a pipeline, comparing several values of `k` and distance metrics, and reporting variation across folds. These are extensions, not results of the current activity.

## Reproduction

Open [`PT-P2-BILLONES_JERMAINE.ipynb`](PT-P2-BILLONES_JERMAINE.ipynb) in Jupyter Notebook or Google Colab to review the professor-provided code and run the cells. The Iris data is loaded from scikit-learn. Install the required packages with:

```bash
pip install scikit-learn matplotlib jupyter
```

## Repository files

| File | Purpose |
|---|---|
| [`PT-P2-BILLONES_JERMAINE.ipynb`](PT-P2-BILLONES_JERMAINE.ipynb) | Notebook containing professor-provided code used to study the KNN workflow, evaluation metrics, and plots |
| [`PT-P2-BILLONES_JERMAINE.pdf`](PT-P2-BILLONES_JERMAINE.pdf) | PDF copy of the course activity paper |
| `README.md` | Project overview, IMRAD case study, results, limitations, and reproduction steps |

# Citation and academic integrity

When reusing this repository, retain the attribution that the professor supplied the dataset and starter code/notebook. The student contribution is the learning exercise, interpretation, and accompanying documentation/report, as applicable to the submitted course work. Do not present the supplied code or dataset as independently authored.

## License

No license is specified. The dataset and starter code are course-provided materials; obtain permission from the instructor before redistributing or reusing them outside the intended academic context.
