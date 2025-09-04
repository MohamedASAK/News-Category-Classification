# News Category Classification

This project classifies news articles into four categories: **World**, **Sports**, **Business**, and **Sci/Tech** using machine learning and deep learning models.

## Dataset

- **Source:** [Kaggle - AG News Classification Dataset](https://www.kaggle.com/datasets/amananandrai/ag-news-classification-dataset)
- **Files Used:** `train.csv`

## Workflow

1. **Data Loading:** Loads the dataset using `kagglehub`.
2. **Data Preprocessing:**
   - Combines title and description.
   - Cleans text (lowercase, removes punctuation).
   - Tokenizes, removes stopwords, and lemmatizes.
3. **Feature Extraction:** Uses TF-IDF vectorization.
4. **Model Training & Evaluation:**
   - **Logistic Regression**
   - **XGBoost**
   - **LightGBM**
   - **Artificial Neural Network (ANN)**
   - Evaluates models using accuracy, precision, recall, F1 score, classification report, and confusion matrix.
5. **Visualization:** Plots frequent words and confusion matrices.
6. **Model Saving:** Saves trained models using `joblib` and Keras.

## Requirements

- Python 3.8+
- Libraries: numpy, pandas, seaborn, matplotlib, kagglehub, nltk, scikit-learn, xgboost, lightgbm, tensorflow, joblib

Install dependencies:
```bash
pip install numpy pandas seaborn matplotlib kagglehub nltk scikit-learn xgboost lightgbm tensorflow joblib
```

## Usage

Open and run `News Category Classification.ipynb` in Jupyter Notebook or VS Code.

## Results

- Multiple models are trained and evaluated.
- Best models are saved with accuracy in the filename.