# 🏠 House Price Prediction Project

A machine learning project that predicts Indonesian house prices based on house size using Linear Regression. This project demonstrates the complete data science workflow from data generation to model deployment.

## 📋 Project Overview

This project implements a Linear Regression model to predict house prices in Indonesian Rupiah (IDR) based on house size in square meters. The model is trained on simulated data that reflects realistic Indonesian real estate market conditions.

## 🎯 Key Features

- **Data Generation**: Simulated Indonesian house price dataset (100 houses)
- **Data Visualization**: Scatter plots and correlation analysis  
- **Machine Learning**: Linear Regression with 80/20 train-test split
- **Model Evaluation**: R², RMSE, and performance metrics
- **Interactive Predictions**: Price prediction function for any house size
- **Market Analysis**: Price per m² insights for Indonesian market

## 📊 Model Performance

- **R² Score**: >0.95 (Excellent accuracy)
- **RMSE**: ~20M IDR (Low prediction error)
- **Price Formula**: Price = 15M IDR/m² + 300M IDR base cost
- **Dataset**: 100 houses (50m² average, 10m² std deviation)

## 🛠️ Technologies Used

- **Python 3.12+**
- **NumPy** - Numerical computations and array operations
- **Pandas** - Data manipulation and DataFrame operations
- **Matplotlib** - Data visualization and plotting
- **Scikit-learn** - Machine learning algorithms and metrics
- **Seaborn** - Statistical data visualization
- **Jupyter Notebook** - Interactive development environment

## 📁 Project Structure

```
house-price-prediction/
├── HousePricePrediction.ipynb    # Main project notebook
├── README.md                     # Project documentation
├── TECHNICAL_DOCUMENTATION.md   # Detailed technical specs
└── .gitignore                   # Git ignore file
```

## 🚀 Getting Started

### Prerequisites

```bash
pip install numpy pandas matplotlib scikit-learn seaborn jupyter
```

### Running the Project

1. Clone this repository:

```bash
git clone https://github.com/BayuOzora/house-price-prediction.git
cd house-price-prediction
```

2. Open Jupyter Notebook:

```bash
jupyter notebook HousePricePrediction.ipynb
```

3. Run all cells to see the complete analysis

## 💡 Code Examples

### Data Generation
```python
# Generate sample Indonesian house data
np.random.seed(30)
house_sizes = np.random.normal(50, 10, 100)  # 50m² average, 10m² std
noise = np.random.normal(0, 20_000_000, 100)  # ±20M IDR variation
house_prices = 15_000_000 * house_sizes + 300_000_000 + noise
```

### Model Training
```python
# Train Linear Regression model
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=30)
model = LinearRegression()
model.fit(X_train, y_train)
```

### Price Prediction
```python
# Predict price for 65 m² house
def predict_house_price(size):
    size_df = pd.DataFrame({'Size (m2)': [size]})
    return model.predict(size_df)[0]

price = predict_house_price(65)
print(f"65 m² house → Rp {price:,.0f}")
# Output: 65 m² house → Rp 1,275,000,000
```

## 📈 Sample Results

| House Size | Predicted Price |
|------------|----------------
| 36 m²      | Rp 840M         |
| 50 m²      | Rp 1.05B        |
| 65 m²      | Rp 1.28B        |
| 80 m²      | Rp 1.50B        | 

## 🔮 Future Enhancements

- [ ] Add multiple features (bedrooms, bathrooms, location)
- [ ] Implement advanced algorithms (Random Forest, XGBoost)
- [ ] Use real Indonesian property dataset
- [ ] Create web application interface
- [ ] Add geospatial analysis for location-based pricing

## 📚 Learning Outcomes

This project demonstrates:

- Complete machine learning pipeline implementation
- Data science workflow from generation to deployment
- Linear regression concepts and evaluation
- Python libraries for data science
- Model interpretation and business insights
- Code documentation and version control

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements!

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Bayu Ozora**
- GitHub: [@BayuOzora](https://github.com/BayuOzora)
- Project: [House Price Prediction](https://github.com/BayuOzora/house-price-prediction)

## 🙏 Acknowledgments

- Indonesian real estate market research
- Scikit-learn documentation and community  
- Data science learning resources and tutorials

---

⭐ **If you found this project helpful, please give it a star!** ⭐
