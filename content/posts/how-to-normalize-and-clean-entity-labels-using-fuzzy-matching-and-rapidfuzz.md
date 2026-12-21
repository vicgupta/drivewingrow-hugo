---
title: "How-to normalize and clean entity labels using fuzzy matching and RapidFuzz"
date: 2026-01-10T12:00:49-05:00
author: "Kay"
categories:
  - basics-of-knowledge-graphs
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-normalize-and-clean-entity-labels-using-fuzzy-matching-and-RapidFuzz-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-normalize-and-clean-entity-labels-using-fuzzy-matching-and-RapidFuzz-1024x512.jpg"
slug: "how-to-normalize-and-clean-entity-labels-using-fuzzy-matching-and-rapidfuzz"
---
Imagine transforming a chaotic collection of entity labels into a pristine, unified dataset – it’s more achievable than you might think. Entity label normalization and cleaning is a critical process in data preprocessing, ensuring consistency and accuracy for downstream tasks like data integration, knowledge graph construction, and machine learning. This process involves identifying and merging variations of the same entity, which often arise from human error, different data sources, or evolving naming conventions.

Let’s delve into how to achieve this using fuzzy matching and the RapidFuzz library. Fuzzy matching, unlike exact matching, allows for minor variations and misspellings, making it ideal for real-world data. RapidFuzz provides efficient implementations of several fuzzy matching algorithms, significantly simplifying the normalization process.

**Installation**

First, install RapidFuzz using pip:

```bash
pip install rapidfuzz
```

**Code Implementation**

Here’s a comprehensive breakdown of how to normalize and clean entity labels using fuzzy matching and RapidFuzz, along with detailed code examples:

```python
from rapidfuzz import fuzz
from rapidfuzz import process

# Sample dataset of entity labels (simulating data from various sources)
entity_labels = [
    "Apple Inc.",
    "Apple",
    "apple inc",
    "Microsoft Corporation",
    "Microsoft",
    "MSFT",
    "Google LLC",
    "Google",
    "Alphabet",
    "Amazon",
    "Amazon.com",
    "Amazon Web Services"
]

# Define a function to normalize entity labels using fuzzy matching
def normalize_entity_labels(labels, threshold=90):
    """
    Normalizes a list of entity labels using fuzzy matching.

    Args:
        labels (list): A list of entity labels to normalize.
        threshold (int): The minimum fuzzy match score for considering labels as duplicates (default: 90).

    Returns:
        list: A list of normalized entity labels.
    """

    normalized_labels = []
    master_labels = []  # Keep track of the 'master' normalized labels

    for label in labels:
        best_match = None
        best_score = 0

        for master_label in master_labels:
            score = fuzz.ratio(label.lower(), master_label.lower()) #Case-insensitive comparison
            if score > best_score:
                best_score = score
                best_match = master_label

        if best_score >= threshold:
            # Label is a duplicate of an existing master label
            continue  # Skip adding it; it's already represented
        else:
            # Label is a new master label
            normalized_labels.append(label)
            master_labels.append(label) #Add label to master list

    return normalized_labels

# Normalize the entity labels
normalized_labels = normalize_entity_labels(entity_labels)

# Print the normalized labels
print("Original Labels:", entity_labels)
print("Normalized Labels:", normalized_labels)

# Example of using process.extract to find the closest matches to a given label
def find_closest_matches(label, choices, limit=5):
    """
    Finds the closest matches to a given label from a list of choices using fuzzy matching.

    Args:
        label (str): The label to find matches for.
        choices (list): A list of labels to search through.
        limit (int): The maximum number of matches to return (default: 5).

    Returns:
        list: A list of tuples, where each tuple contains a matching label and its fuzzy score, sorted by score.
    """
    results = process.extract(label, choices, limit=limit, scorer=fuzz.ratio)
    return results

# Find closest matches for "apple"
closest_matches = find_closest_matches("apple", entity_labels)
print("\nClosest matches for 'apple':", closest_matches)

#Demonstrating a more complex scenario: handling abbreviations and synonyms
entity_labels_complex = [
    "United States of America",
    "USA",
    "U.S.A.",
    "United States",
    "US",
    "The United States",
    "Microsoft",
    "Microsoft Corp",
    "MS",
    "MSFT"
]

normalized_labels_complex = normalize_entity_labels(entity_labels_complex, threshold=85)
print("\nComplex Scenario Normalized Labels:", normalized_labels_complex)
```

**Explanation**

1. **`normalize_entity_labels(labels, threshold=90)` Function:** This function takes a list of entity labels and a threshold value as input. The core logic iterates through each label and compares it against a list of “master” labels that have already been normalized. The `fuzz.ratio()` function calculates the fuzzy match score between the label and each master label. If the score exceeds the defined `threshold`, the label is considered a duplicate and is skipped. Otherwise, the label is added to the `normalized_labels` list and the `master_labels` list, becoming a new “master” label. The lower() method ensures case-insensitive comparison.
2. **`find_closest_matches(label, choices, limit=5)` Function:** This function demonstrates how to use `process.extract` to find the top N closest matches for a given label within a list of choices. The `scorer=fuzz.ratio` argument explicitly specifies the fuzzy matching algorithm to be used.
3. **Threshold Adjustment:** The `threshold` parameter is crucial. A higher threshold means stricter matching, while a lower threshold allows for more variations to be considered duplicates. Experimentation is key to finding the optimal threshold for your specific dataset.
4. **Complex Scenario:** The inclusion of the complex scenario demonstrates how abbreviations and shortened versions of entities can be addressed, furthering normalization capabilities.

**Why this is Effective**

Fuzzy matching significantly improves data quality by accounting for inconsistencies and errors. RapidFuzz’s efficiency makes the normalization process scalable even with large datasets. By grouping similar entities together, the quality and usability of your data is greatly improved.

Explore the possibilities of cleaner, more unified data by implementing this normalization technique today.
