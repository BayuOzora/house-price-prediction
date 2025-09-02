# 🏠 House Price Prediction Project

A comprehensive machine learning project that predicts Indonesian house prices based on size using Linear Regression.

## 📋 Project Overview

This project demonstrates the complete data science workflow from data generation to model deployment. Built specifically for the Indonesian real estate market, it predicts house prices in IDR based on house size in square meters.

## 🎯 Key Features

- **Data Generation**: Realistic Indonesian house price simulation
- **Data Visualization**: Interactive plots and correlation analysis
- **Machine Learning**: Linear Regression model with train/test split
- **Model Evaluation**: R², RMSE, and comprehensive performance metrics
- **Interactive Predictions**: Easy-to-use price prediction function
- **Business Insights**: Market analysis and price per m² calculations

## 📊 Model Performance

- **R² Score**: 0.99+ (Excellent accuracy)
- **RMSE**: ~20M IDR (Very low prediction error)
- **Price Formula**: Price = 15M IDR/m² + 300M IDR base cost
- **Market Segment**: Mid-range Indonesian property market

## 🛠️ Technologies Used

- **Python 3.12+**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib & Seaborn** - Data visualization
- **Scikit-learn** - Machine learning algorithms
- **Jupyter Notebook** - Interactive development

## 📁 Project Structure

```
DATA LEARN/
├── HousePricePrediction.ipynb    # Main project notebook
├── linear_regression_tutorial.ipynb  # Learning tutorial
├── linearregression.py          # Python script version
└── README.md                    # Project documentation
```

## 🚀 Getting Started

### Prerequisites

```bash
pip install numpy pandas matplotlib scikit-learn seaborn jupyter
```

### Running the Project

1. Clone this repository:
```bash
git clone https://github.com/yourusername/house-price-prediction.git
cd house-price-prediction
```

2. Open Jupyter Notebook:
```bash
jupyter notebook HousePricePrediction.ipynb
```

3. Run all cells to see the complete analysis

## 💡 Usage Examples

### Predict House Price
```python
# Example: Predict price for a 65 m² house
predicted_price = predict_house_price(65)
print(f"65 m² house → {format_price(predicted_price)}")
# Output: 65 m² house → Rp 1.28 billion
```

### Model Insights
- **Price per m²**: Rp 15 million per square meter
- **Base cost**: Rp 300 million (fixed costs)
- **Target market**: Indonesian residential properties (30-100 m²)

## 📈 Sample Results

| House Size | Predicted Price | Market Segment |
|------------|----------------|----------------|
| 36 m² | Rp 840M | Rumah sederhana |
| 50 m² | Rp 1.05B | Rumah standar |
| 70 m² | Rp 1.35B | Rumah menengah |
| 100 m² | Rp 1.80B | Rumah mewah |

## 🔮 Future Enhancements

- [ ] Add multiple features (bedrooms, bathrooms, location)
- [ ] Implement advanced algorithms (Random Forest, XGBoost)
- [ ] Use real Indonesian property dataset
- [ ] Create web application interface
- [ ] Add geospatial analysis for location-based pricing

## 📚 Learning Outcomes

This project demonstrates:
- Complete machine learning pipeline
- Data science best practices
- Model evaluation and interpretation
- Business insight generation
- Code documentation and reproducibility

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements!

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)

## 🙏 Acknowledgments

- Indonesian real estate market data references
- Scikit-learn documentation and community
- Data science learning resources

---

⭐ **If you found this project helpful, please give it a star!** ⭐
