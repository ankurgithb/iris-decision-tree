# Iris Decision Tree Classifier

A simple machine learning project that trains a Decision Tree Classifier on the Iris dataset using scikit-learn.

## Features

- Loads the Iris dataset
- Splits data into training and testing sets
- Trains a Decision Tree Classifier
- Evaluates model accuracy
- Visualizes the decision tree
- Saves the tree as a PNG image

## Requirements

```bash
pip install scikit-learn matplotlib
```

## Project Structure

```text
des_tree.py          # Main script
decision.png         # Saved decision tree image
README.md            # Project documentation
```

## How It Works

1. Load the Iris dataset.
2. Split the dataset into training and testing sets.
3. Train a Decision Tree Classifier.
4. Predict the classes of the test data.
5. Calculate model accuracy.
6. Visualize and save the decision tree.

## Run the Project

```bash
python des_tree.py
```

## Example Output

```text
Accuracy: 1.0
```

## Sample Decision Tree

After running the script, a file named `decision.png` will be generated containing the visual representation of the trained decision tree.

## Technologies Used

- Python
- Scikit-learn
- Matplotlib

## Future Improvements

- Add a Confusion Matrix
- Add a Classification Report
- Compare Gini vs Entropy criteria
- Tune `max_depth` and other hyperparameters
- Add Cross-Validation
- Visualize Feature Importance
- Save and load trained models using Joblib

## Dataset

This project uses the Iris dataset, a classic machine learning dataset included with Scikit-learn.

Features:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target Classes:
- Setosa
- Versicolor
- Virginica

## Author

Ankur Joshi
