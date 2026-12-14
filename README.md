# 🍃 AI-Based Food Waste Prediction Using Machine Learning

## 📌 Project Overview

Food waste is a major problem in restaurants, hotels, hostels, and college canteens. This project uses Machine Learning techniques to predict food waste and support better food preparation and inventory planning.

The main goal is to analyze historical food waste data, train machine learning models, and predict the amount of food waste.

## 🎯 Objectives

- Analyze food waste data.
- Clean and preprocess the dataset.
- Train different Machine Learning models.
- Compare model performance.
- Predict food waste using the best-performing model.
- Visualize prediction results.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib

## 🤖 Machine Learning Algorithms

1. Linear Regression
2. Random Forest Regressor
3. Gradient Boosting Regressor

## 📊 Model Evaluation

The models are evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

The model with the lowest MAE is selected as the preferred model.

## 📁 Project Structure

```text
AI-Based-Food-Waste-Prediction-Using-Machine-Learning/
│
├── data/
│   └── food_waste_dataset.csv
│
├── notebooks/
│   └── Food_Waste_Prediction.ipynb
│
├── models/
│
├── outputs/
│
├── main.py
├── requirements.txt
├── README.md
└── .gitignore
```

## 🚀 How to Run

### Using Google Colab

1. Open Google Colab.
2. Upload the project notebook.
3. Upload `food_waste_dataset.csv` when prompted.
4. Run the notebook cells.
5. View the model evaluation results and visualizations.
6. Download the generated project results.

### Using VS Code

1. Clone or download this repository.
2. Install the required packages:

```bash
pip install -r requirements.txt
```

3. Run the Python file:

```bash
python main.py
```

## 📈 Expected Outputs

- Model performance comparison.
- Actual vs. predicted food waste graph.
- Feature importance visualization.
- Sample food waste prediction.
- Saved trained machine learning model.

## 🌱 Applications

- Restaurants
- Hotels
- College canteens
- Hostels
- Catering services
- Food management organizations

## ⚠️ Dataset Disclaimer

The dataset used in this educational project is synthetic. The model results are illustrative and have not been validated in real-world food service operations. Predictions should not be treated as deployment-ready estimates.

## 👩‍💻 Author

Created as a Data Science and Machine Learning project.

## ⭐ Conclusion

This project demonstrates how Machine Learning can be applied to food waste prediction. It provides a learning-based prototype for understanding data preprocessing, model training, evaluation, and prediction.

**If you find this project useful, consider giving the repository a star!** ⭐
