---
title: "How-to use the OWLready library to implement formal ontologies and logic in Python"
date: 2026-01-06T18:07:16-05:00
author: "Kay"
categories:
  - knowledge-graphs-with-python
featured_image: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-the-OWLready-library-to-implement-formal-ontologies-and-logic-in-Python-1024x512.jpg"
featureimage: "https://www.drivewingrow.com/wp-content/uploads/2026/01/How-to-use-the-OWLready-library-to-implement-formal-ontologies-and-logic-in-Python-1024x512.jpg"
slug: "how-to-use-the-owlready-library-to-implement-formal-ontologies-and-logic-in-python"
---
Imagine representing complex knowledge and reasoning about it directly within your [Python](https://www.drivewingrow.com/how-to-use-list-comprehensions-for-concise-code/) code. OWLready is a Python library that allows you to implement formal ontologies and logic, bringing the power of Semantic Web technologies to your projects.

Ontologies provide a structured and formal way to represent knowledge, defining concepts, relationships, and properties within a specific domain. By using OWLready, developers can leverage these formal structures to build intelligent applications capable of reasoning, inference, and knowledge sharing.

**Installation**

To begin using OWLready, you’ll need to install it using pip:

```bash
pip install owlready2
```

**Creating a Simple Ontology**

Let’s start by creating a very basic ontology for representing information about animals. We’ll define classes for `Animal`, `Mammal`, and `Bird`, and establish relationships between them.

```python
from owlready2 import *

# Create a new ontology
onto = get_ontology("http://example.org/animal_ontology")

# Define classes
class Animal(onto.Thing):
    pass

class Mammal(Animal):
    pass

class Bird(Animal):
    pass

# Define properties
class HasFur(onto.Property):
    domain = [Mammal]
    range = [True]  # Represents whether the mammal has fur

class CanFly(onto.Property):
    domain = [Bird]
    range = [True]

# Define individuals (instances)
lion = Animal("lion")
eagle = Animal("eagle")

# Classify individuals
lion.add_to_class(Mammal)
eagle.add_to_class(Bird)

# Assert properties
with onto:
    lion.hasFur.append(True)
    eagle.canFly.append(True)

# Save the ontology (optional, for persistence)
onto.save()
```

In this example, `get_ontology` creates a new, in-memory ontology. The `Animal`, `Mammal`, and `Bird` classes are defined as subclasses of `onto.Thing`, providing a top-level class. Properties such as `HasFur` and `CanFly` are defined to describe characteristics of the classes. Individuals like `lion` and `eagle` are created and classified, and properties are asserted about them, which defines the relationships.

**Reasoning with OWLready**

OWLready provides a reasoner that can infer implicit knowledge based on the defined ontology and asserted facts. A reasoner analyzes the ontology and the data to determine if there are any logical consequences that can be derived.

```python
from owlready2 import *

# Load the ontology (if you saved it earlier)
onto = get_ontology("http://example.org/animal_ontology").load()

# Get the reasoner
reasoner = Reasoner()

# Perform reasoning
reasoner.classify()

# Query the ontology
for individual in onto.search(type=Mammal):
    print(individual.name)  # Output: lion

for individual in onto.search(type=Bird):
    print(individual.name)   # Output: eagle

# Check if an individual is an instance of a class
print(lion.is_a(Mammal)) #Output: True
print(eagle.is_a(Animal)) #Output: True
```

Here, the ontology is loaded from the file (or remains in memory). The `Reasoner()` creates an instance of the reasoner, and `reasoner.classify()` performs the reasoning process. The code then demonstrates how to query the ontology to find individuals belonging to specific classes and how to check the class membership of an individual. This demonstrates that the reasoner infers relationships based on the defined ontology.

**More Complex Examples: Defining Relationships**

Let’s extend our ontology to represent a more complex relationship. We’ll add a `Habitat` class and link animals to their habitats.

```python
from owlready2 import *

onto = get_ontology("http://example.org/animal_ontology")

class Animal(onto.Thing):
    pass

class Mammal(Animal):
    pass

class Bird(Animal):
    pass

class Habitat(onto.Thing):
    pass

class LivesIn(onto.ObjectProperty):
    domain = [Animal]
    range = [Habitat]

# Define individuals
lion = Animal("lion")
eagle = Animal("eagle")
forest = Habitat("forest")
ocean = Habitat("ocean")

# Classify individuals
lion.add_to_class(Mammal)
eagle.add_to_class(Bird)

# Define relationships
with onto:
    lion.livesIn.append(forest)
    eagle.livesIn.append(ocean)

onto.save()

#Reasoning
onto = get_ontology("http://example.org/animal_ontology").load()
reasoner = Reasoner()
reasoner.classify()

#Query
for animal in onto.search(type=Animal):
    print(f"{animal.name} lives in:")
    for habitat in animal.livesIn:
        print(f"  {habitat.name}")
```

In this example, `LivesIn` is defined as an `ObjectProperty` linking `Animal` to `Habitat`. Instances of `Animal` and `Habitat` are created, and the `livesIn` property is used to establish the relationship between them. The query retrieves all animals and prints the habitats they live in, demonstrating the effective use of relationships within the ontology.

**Why is OWLready Effective?**

OWLready provides a powerful and flexible way to work with ontologies in Python. It allows developers to represent knowledge in a structured and formal manner. Furthermore, the built-in reasoner enables automated inference and knowledge discovery, and its Pythonic interface makes it accessible to a wide range of users.

Explore the OWLready documentation to delve deeper into its capabilities and discover more advanced features.
