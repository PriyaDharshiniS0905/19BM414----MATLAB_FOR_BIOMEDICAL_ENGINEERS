## EXPERIMENT 5: DISEASE CLASSIFICATION USING BIOMEDICAL DATASETS
## AIM:
To classify biomedical observations into disease classes using supervised machine learning.
## INPUT:
A CSV dataset with rows as samples, numerical biomedical predictors and one categorical class column named Disease. Example: biomedical_dataset.csv.
## INPUT FILE / PARAMETERS:
File name / Model: biomedical_satasets.csv
## THEORY / PRINCIPLE:
Biomedical classification uses measured features to predict predefined classes. This experiment demonstrates data cleaning, missing-value imputation, train/test separation, decision-tree training, prediction and performance evaluation.
## PROCESSING FLOWCHART:
<img width="678" height="181" alt="image" src="https://github.com/user-attachments/assets/722463a6-8764-4ab7-b986-58cedbf93328" />

## PROCEDURE:
1. Load and inspect the dataset.
2. Separate the disease label from predictors.
3. Select numerical predictors.
4. Impute missing values using the median.
5. Partition data into training and test sets.
6. Train a decision tree.
7. Predict the test set.
8. Calculate accuracy and class-wise metrics.
9. Display the confusion matrix and tree.
## OBSERVATIONS:

## OUTPUT:
## CONFUSION MATRIX
<img width="515" height="411" alt="image" src="https://github.com/user-attachments/assets/618fb5b3-5e30-4760-a34f-ab9e501e60e0" />

## CLASSIFICATION TREE VIEWER
<img width="1042" height="362" alt="image" src="https://github.com/user-attachments/assets/cb1577f4-bf49-4555-bedb-50467881f8eb" />

## DECISION TREE CLASSIFICATION
<img width="502" height="408" alt="image" src="https://github.com/user-attachments/assets/2a49ab19-7190-401e-b2ae-e75a460a5780" />

## BIOMEDICAL FEATURE DISTRIBUTIONS
<img width="513" height="412" alt="image" src="https://github.com/user-attachments/assets/76813af0-9ae2-4261-b43d-1630ed260ac6" />

## RESULT:
The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
