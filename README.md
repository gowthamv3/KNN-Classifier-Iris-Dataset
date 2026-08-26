# KNN Classifier - Iris Dataset
Iris flower classification project using K-Nearest Neighbors (KNN), with optimal K selection, accuracy evaluation, classification report, and data visualization.


## Project Overview

This project demonstrates a **K-Nearest Neighbors (KNN)** classification workflow using the Iris dataset.

The project uses KNN to classify Iris flowers into their respective species based on sepal and petal measurements.

Different values of K are tested to identify the best number of neighbors based on classification accuracy.

## Objective

The main objectives of this project are:

- Load and prepare the Iris dataset.
- Separate features and target variables.
- Split the dataset into training and testing sets.
- Test different K values for KNN.
- Identify the best K value based on accuracy.
- Train the final KNN classifier.
- Evaluate the model using accuracy and classification report.
- Visualize the dataset and classification results.

## Dataset

The project uses the Iris dataset stored in:
`iris.csv`

The dataset contains four input features:

- sepal_length
- sepal_width
- petal_length
- petal_width

The target variable is:

species

The target represents the Iris flower species.

Machine Learning Algorithm

K-Nearest Neighbors (KNN)

K-Nearest Neighbors is a supervised machine learning algorithm used for classification.

The algorithm classifies a new observation based on the classes of its nearest neighboring observations.

The number of neighbors is controlled by the parameter:

k

Data Preprocessing

The dataset is loaded using Pandas:

`data = pd.read_csv('iris.csv')`

The features and target variable are separated:

`X = data.drop('species', axis=1)
y = data['species']`

Train-Test Split

The dataset is divided into:

- 70% Training Data
- 30% Testing Data

The split uses:

`random_state=42
Selecting the Best K`

The project tests K values from:

1 to 10

For each K value:

- A KNN model is created.
- The model is trained using the training dataset.
- Predictions are made on the testing dataset.
- Accuracy is calculated.
- The accuracy is stored for comparison.

An accuracy-vs-K graph is generated to visualize model performance for different values of K.

Best K Value

The notebook identifies:

`Best K = 1`

The best K is selected based on the highest test-set accuracy among the tested K values.

Final KNN Model

The final KNN classifier is created using the selected K value:

`KNeighborsClassifier(n_neighbors=1)`

The model is trained using the training dataset and used to predict the Iris species in the test dataset.

Model Evaluation

The model is evaluated using:

- Accuracy Score
- Classification Report
- Accuracy Score

Accuracy measures the percentage of correctly classified Iris observations.

Classification Report

The classification report provides:

- Precision
- Recall
- F1-score
- Support

Visualization

The project includes an:

Accuracy vs. Number of Neighbors Plot

This visualization shows how classification accuracy changes as the value of K increases from 1 to 10.

The project also includes pair-wise feature visualizations using a Seaborn pairplot to explore relationships between Iris features.

- Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

#Project Workflow

-> Load Iris Dataset    
-> Data Preprocessing    
-> Separate Features & Target    
-> Train-Test Split
-> Test K Values (1-10)     
-> Select Best K
-> Train Final KNN Model
-> Make Predictions
-> Evaluate Model
-> Visualize Results

#Project Structure

-> KNN-Classifier-Iris-Dataset/
-> KNN Classifier - Iris Dataset.ipynb
-> iris(2).csv
-> README.md

Note: The notebook currently loads the file using iris.csv. If you upload the CSV as iris(2).csv to GitHub, rename it to iris.csv or change the notebook's pd.read_csv() line accordingly.

How to Run the Project
1. Install Required Libraries
`pip install pandas numpy matplotlib seaborn scikit-learn jupyter`
2. Open Jupyter Notebook
`jupyter notebook`
3. Open the Notebook

Open:

`KNN Classifier - Iris Dataset.ipynb`

Make sure the Iris CSV file is in the same folder as the notebook.

4. Run the Notebook

Run all cells from top to bottom.

Key Results

| Parameter        | Result                           |
| ---------------- | -------------------------------- |
| Algorithm        | K-Nearest Neighbors              |
| Dataset          | Iris Dataset                     |
| Train-Test Split | 70% / 30%                        |
| K Values Tested  | 1 - 10                           |
| Best K           | 1                                |
| Evaluation       | Accuracy & Classification Report |


Conclusion

This project demonstrates how the K-Nearest Neighbors algorithm can be used to classify Iris flower species.

Different K values are tested and compared using classification accuracy. The notebook identifies K = 1 as the best K value among the tested values.

The project provides practical experience with KNN classification, train-test splitting, model selection, accuracy evaluation, and data visualization.

Author

Gowtham V

License

This project is intended for educational and portfolio purposes.




