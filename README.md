# Perceptron Learning Algorithm on Raisin Dataset

This project implements the **Perceptron Learning Algorithm** from scratch for a binary classification problem using the **Raisin Dataset**.

The goal is to classify raisin samples as either:

* `Kecimen`
* `Besni`

---

## Dataset

The project uses the **Raisin Dataset** from the UCI Machine Learning Repository.

The dataset contains:

* 900 samples
* 7 numerical features
* 2 target classes

The features are:

* `Area`
* `MajorAxisLength`
* `MinorAxisLength`
* `Eccentricity`
* `ConvexArea`
* `Extent`
* `Perimeter`

The class labels are converted into numerical values for model training.

---

## Project Content

This project includes:

* Data loading and exploration
* Missing value check
* Feature scaling
* Train-test split
* Perceptron implementation from scratch
* Manual calculation of evaluation metrics
* Decision boundary visualization
* Feature pair comparison
* Incremental learning experiment
* Fisher’s Linear Discriminant projection

---

## Libraries Used

```python
numpy
pandas
matplotlib
ucimlrepo
scikit-learn
```

The Perceptron algorithm, evaluation metrics, and Fisher’s Linear Discriminant are implemented manually.

---

## How to Run

Install the required libraries:

```bash
pip install numpy pandas matplotlib ucimlrepo scikit-learn notebook
```

Run the notebook:

```bash
jupyter notebook notebook.ipynb
```

Then run all cells from top to bottom.

---

## Method

First, the dataset is loaded and the target labels are converted into numerical values.

Then, the feature values are standardized because the dataset contains features with very different numerical ranges. Standardization helps the Perceptron learn more effectively.

The dataset is split into:

* 80% training data
* 20% test data

After preprocessing, the Perceptron model is trained using all seven features.

The model updates its weights when it makes a wrong prediction. This process continues for a fixed number of epochs.

---

## Evaluation Metrics

The following metrics are calculated manually:

* Accuracy
* Precision
* Recall
* F1 Score

These metrics are used to evaluate the model performance more clearly.

---

## Results

The Perceptron model achieved the following results:

| Metric             |  Value |
| ------------------ | -----: |
| Training Accuracy  | 0.8250 |
| Testing Accuracy   | 0.8722 |
| Training Precision | 0.8893 |
| Training Recall    | 0.7479 |
| Training F1 Score  | 0.8125 |

The results show that the Perceptron model performs reasonably well on the Raisin Dataset.

---

## Decision Boundary Analysis

To visualize the decision boundary, different pairs of features were selected and the Perceptron was trained again using only two features.

Example feature pair results:

| Feature Pair                       | Training Accuracy |
| ---------------------------------- | ----------------: |
| Area vs Eccentricity               |            0.5056 |
| Area vs ConvexArea                 |            0.5056 |
| MajorAxisLength vs MinorAxisLength |            0.6625 |
| Extent vs Perimeter                |            0.4944 |

The best result among these feature pairs was obtained with:

```text
MajorAxisLength vs MinorAxisLength
```

This shows that feature selection has a strong effect on the decision boundary and classification performance.

---

## Fisher’s Linear Discriminant

Fisher’s Linear Discriminant was also implemented to project the data into one dimension.

This method helps to observe how well the two raisin classes can be separated on a single axis.

The result shows that Fisher’s LD gives a clearer separation than some 2D feature pairs, but the classes still overlap in some regions.

---

## Conclusion

This project shows how a simple linear classifier works on a real dataset.

The main findings are:

* Feature scaling is important for Perceptron training.
* The Perceptron can classify the raisin samples with reasonable accuracy.
* Different feature pairs create different decision boundaries.
* The dataset is not perfectly linearly separable.
* Fisher’s Linear Discriminant is useful for visualizing class separation in one dimension.

Overall, this project demonstrates the basic working logic of the Perceptron algorithm, manual metric calculation, decision boundary visualization, and dimensionality reduction.
