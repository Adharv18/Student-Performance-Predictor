# Student Marks Prediction

A beginner machine learning project that predicts a student's final exam marks using Multiple Linear Regression. Built in Python using a Jupyter Notebook.

## Features

The model uses five input features:

- Study hours
- Attendance percentage
- Mock Exam 1 marks
- Mock Exam 2 marks
- Mock Exam 3 marks

The target variable is `Normalised Marks`, representing final marks on a scale of 0–100.

## Tech Stack

- Python
- NumPy and Pandas
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Generate a synthetic dataset of 1,000 students.
2. Inspect the dataset and check for missing values and duplicates.
3. Separate input features and target values.
4. Split the data into 60% training and 40% testing sets.
5. Train a Multiple Linear Regression model.
6. Compare actual and predicted marks and evaluate prediction errors.
7. Predict marks for new students using a reusable function.

## Model Performance

Results from the notebook's 400 test records:

| Metric | Value |
| --- | ---: |
| Mean Absolute Error (MAE) | 0.8141 |
| Mean Squared Error (MSE) | 1.0556 |
| Root Mean Squared Error (RMSE) | 1.0274 |
| R² Score | 0.9869 |

The model explains approximately 98.69% of the variation in the synthetic test marks. Predictions differ from actual marks by approximately 0.81 marks on average.

## How to Run

1. Download or clone this repository.
2. Open `predictionModel.ipynb` in VS Code or Jupyter Notebook.
3. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn joblib
   ```

4. Run the notebook cells in order to generate the dataset and train the model.
5. Use the prediction function to test custom inputs:

   ```python
   print(predictmarks(5, 76, 56, 65, 67))
   ```

   Arguments: study hours, attendance, and the three mock exam marks.

## Project Files

| File | Description |
| --- | --- |
| `predictionModel.ipynb` | Dataset generation, training, evaluation and prediction |
| `studentMarks.csv` | Generated synthetic student dataset |
| `README.md` | Project documentation |

## Limitations and Future Improvements

This project uses synthetic data generated from a predefined weighted formula with random noise. The evaluation results demonstrate learning on this dataset, not accuracy on real student records.

Future improvements include data visualization, training with real-world data, comparing regression algorithms, and saving the trained model for deployment.

---

Built as my first machine learning project to understand the end-to-end ML workflow.
