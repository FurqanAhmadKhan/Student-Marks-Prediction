# Student Marks Prediction

This project predicts student marks based on the number of hours they study and the number of courses they are enrolled in.

## Dataset

The dataset used in this project is `Student_Marks.csv`. It contains the following columns:
- `time_study`: The number of hours a student studies.
- `number_courses`: The number of courses a student is enrolled in.
- `Marks`: The marks obtained by the student.

## Model

A Linear Regression model is used to predict the marks. The features (`time_study` and `number_courses`) are scaled using `StandardScaler` before being fed into the model.

The model is evaluated using the following metrics:
- Mean Squared Error
- R^2 Score
- Mean Absolute Error
- Explained Variance Score

## Usage

To run the prediction, execute the `StudentMarksPrediction.ipynb` notebook. You will be prompted to enter the number of study hours and the number of courses to get a predicted marks value.

## Files

- `Student_Marks.csv`: The dataset file.
- `StudentMarksPrediction.ipynb`: The Jupyter Notebook containing the code for data processing, model training, and prediction.
