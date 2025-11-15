# Student-Depression-Prediction-AIML
An AI/ML project for predicting student depression using Logistic Regression. Includes data preprocessing in one notebook and model training/hyperparameter tuning in another, with emphasis on bias and ethics.

## Project Structure
- `Data_Preprocessing_and_Hyperparameter_Tuning.ipynb`: Loads dataset, performs preprocessing, and initial hyperparameter tuning.
- `Model_Training_and_Evaluation.ipynb`: Trains Logistic Regression model, performs final hyperparameter tuning, and evaluates performance.

## Dataset
- Download the main dataset (`student_depression_dataset.csv`) from [[Kaggle link](https://www.kaggle.com/datasets/adilshamim8/student-depression-dataset)].
- Preprocessed versions (`rfe_pca_df.csv & chi2_pca_df.csv`) are generated in the preprocessing notebook.

## Setup
1. Open in Colab: Click "Open in Colab" badge on each notebook.
2. Mount Google Drive for data access.
3. Run cells sequentially.

## Ethical Considerations
- Based on "Bias and Ethics in AI/ML" guidelines, the model prioritizes interpretability to mitigate bias in depression prediction.

## Results
- Baseline Accuracy: ~0.84
- Tuned F1-Score: ~0.87
