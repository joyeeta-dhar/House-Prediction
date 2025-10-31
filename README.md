# House-Prediction
A machine learning project that predicts house prices using Linear Regression. It analyzes features like area, bedrooms, and bathrooms, visualizes data trends, and evaluates model accuracy with metrics like R² score and MSE using Python, Pandas, and Scikit-learn.

# 🏠 House Price Prediction using Linear Regression

## 📌 Overview
This mini project predicts house prices based on different features such as area, bedrooms, bathrooms, floors, and grade.  
It uses **Linear Regression**, a fundamental machine learning algorithm for regression tasks, to find relationships between house characteristics and their prices.

---

## ⚙️ Technologies Used
- **Python**
- **Pandas** – Data loading and cleaning  
- **NumPy** – Numerical computation  
- **Matplotlib / Seaborn** – Data visualization  
- **Scikit-learn** – Machine Learning model (Linear Regression)

---

## 📊 Dataset
Dataset: *King County House Sales Dataset*  
Contains details of homes sold in Seattle, USA.  
**Key columns:**
- `price` — House sale price (target)
- `sqft_living` — Living area in square feet
- `bedrooms` — Number of bedrooms  
- `bathrooms` — Number of bathrooms  
- `floors` — Number of floors  
- `grade` — Construction and design quality  
- `lat`, `long` — Location coordinates  

---

## 🧠 Machine Learning Model
### Algorithm:
**Linear Regression**  
Equation:  
\[
\text{Price} = m_1(\text{sqft\_living}) + m_2(\text{bedrooms}) + m_3(\text{bathrooms}) + c
\]

### Workflow:
1. Data loading and exploration  
2. Feature selection  
3. Train-test split  
4. Model training (Linear Regression)  
5. Model evaluation using:
   - Mean Absolute Error (MAE)
   - Mean Squared Error (MSE)
   - R² Score  
6. Data visualization

---

## 📈 Visualizations
Some graphs included in the notebook:
- Price vs. Living Area  
- Average Price by Bedrooms  
- Average Price by Bathrooms  
- Feature Correlation Heatmap  
- Price Distribution  
- Price Distribution by Grade  
- Geographical Price Distribution (Latitude vs Longitude)

---

## 🧮 Model Evaluation
Example metrics (values depend on dataset):
