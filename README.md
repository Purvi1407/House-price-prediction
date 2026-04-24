
# 🏡 House Price Prediction App

A Machine Learning web application built using Streamlit that predicts house prices based on user inputs like crime rate, number of rooms, tax rate, and more.

---

## 🚀 Features

- 📊 Interactive UI using Streamlit  
- 🤖 Random Forest Machine Learning model  
- 📈 Real-time price prediction  
- 📉 Displays model performance (R² Score)  
- 🔄 Model trains automatically (no .pkl file needed)

---

## 🧠 Tech Stack

- Python  
- Streamlit  
- NumPy  
- Pandas  
- Scikit-learn  

---

## 📂 Dataset

- Boston Housing Dataset (loaded directly from GitHub)

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/house-price-prediction.git
cd house-price-prediction
````

### 2. Install dependencies

```bash
pip install streamlit numpy pandas scikit-learn
```

### 3. Run the app

```bash
streamlit run app.py
```

---

## 📊 Input Features

* Crime Rate
* Residential Land Zone (%)
* Industrial Area (%)
* Near River (Yes/No)
* Nitric Oxide Level
* Average Rooms
* Old Houses (%)
* Distance to Employment
* Highway Access Index
* Property Tax
* Pupil-Teacher Ratio
* Population Proportion
* Lower Status Population (%)

---

## 💰 Output

* Predicted house price in USD
* Model performance score (R²)

---

## 📈 Model Details

* Algorithm: Random Forest Regressor
* Train-Test Split: 80-20
* Evaluation Metric: R² Score

---

## ⚠️ Note

* This project is for educational purposes
* Dataset may not reflect current real-world housing prices

---

## 🌟 Future Improvements

* Deploy on Streamlit Cloud
* Add data visualizations
* Improve UI/UX
* Use advanced ML models


