---
title: "How to Apply K-Nearest Neighbors KNN Algorithm in Python for Data Science"
date: 2026-01-05T18:57:27-05:00
author: "Vic Gupta"
categories:
  - data-science-with-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Apply-K-Nearest-Neighbors-KNN-Algorithm-in-Python-for-Data-Science-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Apply-K-Nearest-Neighbors-KNN-Algorithm-in-Python-for-Data-Science-1024x512.jpg"
slug: "how-to-apply-k-nearest-neighbors-knn-algorithm-in-python-for-data-science"
---
The simplicity of a well-chosen neighbor can unlock surprising insights from your data.

K-Nearest Neighbors (KNN) is a supervised machine learning algorithm used for both classification and regression tasks, operating on the principle that similar data points are located close to each other. It classifies a new data point based on the majority class among its *k* nearest neighbors in the feature space, making it an intuitive and easy-to-understand approach.

**Installation**

To utilize KNN in [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/), the scikit-learn library is essential. It can be installed using pip:

```bash
pip install scikit-learn
```

**Code Implementation**

Let’s illustrate the KNN algorithm with a practical example using Python and scikit-learn. We will use a simple dataset to predict categorical labels.

```python
import numpy as np
from sklearn.neighbors import KNeighborsClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

# Sample Data - Replace with your actual dataset
X = np.array([[1, 2], [2, 3], [3, 1], [6, 5], [7, 7], [8, 6]])
y = np.array([0, 0, 0, 1, 1, 1])  # 0 and 1 are the class labels

# Split data into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)

# Create a KNN classifier
# n_neighbors specifies the number of neighbors to consider
knn = KNeighborsClassifier(n_neighbors=3)

# Train the model
knn.fit(X_train, y_train)

# Make predictions on the test set
y_pred = knn.predict(X_test)

# Evaluate the model
accuracy = accuracy_score(y_test, y_pred)
print(f"Accuracy: {accuracy}")

# Predict for a new data point
new_point = np.array([[5, 4]])
prediction = knn.predict(new_point)
print(f"Prediction for new point [5, 4]: {prediction}")
```

**Explanation:**

1. **Import Libraries:** We import `numpy` for numerical operations, `KNeighborsClassifier` from scikit-learn for the KNN algorithm, `train_test_split` for splitting data, and `accuracy_score` to evaluate the model’s performance.
2. **Sample Data:** A sample dataset `X` contains features, and `y` contains the corresponding class labels (0 or 1). Replace this with your own data.
3. **Train-Test Split:** The data is divided into training and testing sets using `train_test_split`. This ensures that the model is evaluated on unseen data. `test_size=0.3` allocates 30% of the data to the test set. `random_state=42` ensures reproducibility.
4. **KNN Classifier:** A `KNeighborsClassifier` object is created. The `n_neighbors` parameter is set to 3, indicating that the algorithm will consider the 3 nearest neighbors for classification.
5. **Model Training:** The `fit()` method trains the KNN model using the training data (`X_train`, `y_train`). This step involves storing the training data in memory.
6. **Prediction:** The `predict()` method makes predictions on the test data (`X_test`). It identifies the class that is most frequent among the k nearest neighbors of each test point.
7. **Evaluation:** The `accuracy_score()` function calculates the accuracy of the model by comparing the predicted labels (`y_pred`) with the actual labels (`y_test`).
8. **New Point Prediction:** The `predict()` method is used again to predict the class label for a new, unseen data point `[5, 4]`.

**Distance Metrics:**

KNN relies on distance metrics to determine the nearest neighbors. Common distance metrics include:

* **Euclidean Distance:** The most commonly used metric, calculating the straight-line distance between two points.
* **Manhattan Distance:** Calculates the distance along axes at right angles.
* **Minkowski Distance:** A generalized form of both Euclidean and Manhattan distances.

The `KNeighborsClassifier` class allows you to specify the `metric` parameter to choose the appropriate distance metric for your data.

```python
# Example using Manhattan distance
knn_manhattan = KNeighborsClassifier(n_neighbors=3, metric='manhattan')
knn_manhattan.fit(X_train, y_train)
```

**Why KNN is Effective:**

KNN is a powerful tool due to its simplicity and adaptability. It’s easy to implement and understand, making it a great starting point for many machine learning tasks. Furthermore, it is versatile and can be used for both classification and regression, and it makes no assumptions about the underlying data distribution.

Explore the possibilities and start implementing KNN in your data science projects today.
