---
title: "How to Perform Feature Scaling and Normalization in Python for Data Science"
date: 2026-01-05T18:57:31-05:00
author: "Vic Gupta"
categories:
  - data-science-with-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Perform-Feature-Scaling-and-Normalization-in-Python-for-Data-Science-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-Perform-Feature-Scaling-and-Normalization-in-Python-for-Data-Science-1024x512.jpg"
slug: "how-to-perform-feature-scaling-and-normalization-in-python-for-data-science"
---
Feature scaling and normalization are essential preprocessing steps in data science that can significantly impact the performance of machine learning models. These techniques transform numerical features to a similar scale, preventing features with larger values from dominating the model and ensuring that all features contribute equally.

Feature scaling and normalization are closely related but distinct concepts; scaling generally refers to transformations that preserve the shape of the original distribution, while normalization often centers the data around zero with a unit standard deviation. Both methods aim to improve the efficiency and accuracy of algorithms like gradient descent and distance-based methods.

No specific libraries need to be installed beyond a standard data science environment. Typically, you’ll use libraries like NumPy and scikit-learn, which are almost certainly already present in a typical data science setup.

Table of Contents

[Toggle](#)

* [Standardization (Z-Score Normalization)](#Standardization_Z-Score_Normalization)
* [Min-Max Scaling](#Min-Max_Scaling)
* [Robust Scaling](#Robust_Scaling)
* [Normalizer](#Normalizer)

### Standardization (Z-Score Normalization)

Standardization, also known as Z-score normalization, transforms data to have a mean of 0 and a standard deviation of 1. This is achieved by subtracting the mean from each value and dividing by the standard deviation.

```python
import numpy as np
from sklearn.preprocessing import StandardScaler

# Sample data
data = np.array([[1.0], [2.0], [3.0], [4.0], [5.0]])

# Create a StandardScaler object
scaler = StandardScaler()

# Fit the scaler to the data and transform it
scaled_data = scaler.fit_transform(data)

# Print the original and scaled data
print("Original Data:\n", data)
print("\nScaled Data:\n", scaled_data)

# Accessing the mean and scale used for transformation
print("\nMean of scaled data:", scaled_data.mean())
print("Standard deviation of scaled data:", scaled_data.std())
```

**Explanation:**

1. **Import Libraries:** We import NumPy for numerical operations and `StandardScaler` from scikit-learn for standardization.
2. **Sample Data:** A simple NumPy array is created to represent our data.
3. **Create `StandardScaler`:** An instance of the `StandardScaler` class is created.
4. **`fit_transform()`:** This method calculates the mean and standard deviation from the data and then applies the standardization formula. It both learns the parameters and transforms the data in one step.
5. **Accessing Parameters:** The mean of the transformed data should be close to zero, and the standard deviation should be close to one, demonstrating the standardization.

### Min-Max Scaling

Min-Max scaling transforms data to a range between 0 and 1. It is calculated by subtracting the minimum value from each data point and dividing by the difference between the maximum and minimum values.

```python
import numpy as np
from sklearn.preprocessing import MinMaxScaler

# Sample data
data = np.array([[1.0], [2.0], [3.0], [4.0], [5.0]])

# Create a MinMaxScaler object
scaler = MinMaxScaler()

# Fit the scaler to the data and transform it
scaled_data = scaler.fit_transform(data)

# Print the original and scaled data
print("Original Data:\n", data)
print("\nScaled Data:\n", scaled_data)
```

**Explanation:**

1. **Import Libraries:** We import NumPy and `MinMaxScaler` from scikit-learn.
2. **Sample Data:** The same sample data is used.
3. **Create `MinMaxScaler`:** An instance of the `MinMaxScaler` class is created.
4. **`fit_transform()`:** This method calculates the minimum and maximum values from the data and then applies the min-max scaling formula, transforming the data to the range [0, 1].

### Robust Scaling

Robust scaling is similar to standardization, but it uses the median and interquartile range (IQR) instead of the mean and standard deviation. This makes it more robust to outliers.

```python
import numpy as np
from sklearn.preprocessing import RobustScaler

# Sample data with outliers
data = np.array([[1.0], [2.0], [3.0], [4.0], [100.0]])

# Create a RobustScaler object
scaler = RobustScaler()

# Fit the scaler to the data and transform it
scaled_data = scaler.fit_transform(data)

# Print the original and scaled data
print("Original Data:\n", data)
print("\nScaled Data:\n", scaled_data)
```

**Explanation:**

1. **Import Libraries:** We import NumPy and `RobustScaler` from scikit-learn.
2. **Sample Data:** This time, the sample data includes an outlier (100.0).
3. **Create `RobustScaler`:** An instance of the `RobustScaler` class is created.
4. **`fit_transform()`:** This method calculates the median and IQR and applies the robust scaling formula. Note that the outlier has less impact on the scaling compared to standardization.

### Normalizer

The `Normalizer` class transforms data to have unit norm. It’s useful when the magnitude of the vectors is not as important as their direction.

```python
import numpy as np
from sklearn.preprocessing import Normalizer

# Sample data
data = np.array([[1.0, 2.0], [3.0, 4.0], [5.0, 6.0]])

# Create a Normalizer object
normalizer = Normalizer()

# Fit the scaler to the data and transform it
normalized_data = normalizer.fit_transform(data)

# Print the original and normalized data
print("Original Data:\n", data)
print("\nNormalized Data:\n", normalized_data)

# Verify that each row has a norm of 1
print("\nNorms of normalized data:", np.linalg.norm(normalized_data, axis=1))
```

**Explanation:**

1. **Import Libraries:** We import NumPy and `Normalizer` from scikit-learn.
2. **Sample Data:** A 2D NumPy array is created.
3. **Create `Normalizer`:** An instance of the `Normalizer` class is created.
4. **`fit_transform()`:** This method calculates the norm of each row and divides each element by its row’s norm, ensuring that each row has a magnitude of 1.
5. **Verify Norm:** We check that each row in the normalized data has a Euclidean norm (magnitude) of 1.

**Why Feature Scaling/Normalization is Effective:**

Scaling prevents features with large values from dominating distance calculations. It accelerates gradient descent by ensuring consistent step sizes across features. Normalization is crucial for algorithms sensitive to feature magnitudes, like k-Nearest Neighbors and Support Vector Machines.

Explore different scaling techniques to optimize your model’s performance based on your dataset’s characteristics.
