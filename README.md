# Decision Trees and Random Forests

## Objective
This project demonstrates Decision Tree and Random Forest classifiers using the Iris dataset.

## Tools Used
- Python
- Scikit-learn
- Matplotlib

## Steps
1. Load the Iris dataset.
2. Split data into training and testing sets.
3. Train a Decision Tree Classifier.
4. Visualize the Decision Tree.
5. Analyze overfitting by controlling tree depth.
6. Train a Random Forest Classifier.
7. Compare the accuracy of both models.
8. Display feature importance.
9. Evaluate the model using 5-fold cross-validation.

## Results
- Decision Tree achieved high classification accuracy.
- Random Forest performed equally well or better while reducing overfitting.
- Petal length and petal width were the most important features.
- Cross-validation confirmed the model's stability.

## Files
- decision_tree_random_forest.py
- README.md

## Libraries Required

pip install scikit-learn matplotlib graphviz

## Conclusion
Decision Trees are simple and interpretable but can overfit. Random Forest improves generalization by combining multiple Decision Trees, resulting in better performance and more reliable predictions.
