# Unsupervised Machine Learning Capstone

## Overview

This project performs an unsupervised learning analysis on the `UsArrests.csv` dataset. The workflow includes data inspection, correlation analysis, principal component analysis (PCA), and clustering using both K-Means and hierarchical clustering.

The aim of the project is to explore structure within the dataset without using predefined labels, then interpret how the resulting clusters relate to crime-related features in the data.

## Project Structure

- `Code Files/unsupervised_task.ipynb` - the main Jupyter notebook containing the full analysis
- `Code Files/UsArrests.csv` - the dataset used in the notebook

## What the Project Covers

The notebook walks through the following steps:

1. Loading the dataset
2. Inspecting the data for structure and missing values
3. Analysing feature correlations
4. Scaling the numeric variables
5. Performing PCA
6. Visualising PCA results with a biplot
7. Choosing the number of principal components
8. Applying K-Means clustering
9. Applying hierarchical clustering
10. Comparing and interpreting the clustering results

## Technologies Used

- Python
- Jupyter Notebook
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- scipy

## How to Run the Project

### Option 1: Run in Jupyter Notebook

1. Open a terminal in the project root.
2. Install the required libraries if they are not already installed:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy notebook
```

3. Launch Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `9. Unsupervised Machine Learning/Code Files/unsupervised_task.ipynb`.
5. Run the notebook cells from top to bottom.

### Option 2: Run in Visual Studio Code

1. Open the repository in Visual Studio Code.
2. Open `9. Unsupervised Machine Learning/Code Files/unsupervised_task.ipynb`.
3. Ensure a Python interpreter with the required packages is selected.
4. Run the notebook cells sequentially.

## Expected Output

Running the notebook will produce:

- a dataset preview and summary statistics
- a correlation heatmap
- PCA explained variance output
- a PCA biplot
- scree and cumulative explained variance plots
- K-Means clustering visualisations and summary statistics
- hierarchical clustering visualisations, dendrogram, and summary statistics
- final written interpretations comparing the clustering methods

## Notes

- This project is implemented as a notebook rather than a standalone Python script.
- The analysis is intended to be run in sequence because later steps depend on variables created earlier in the notebook.