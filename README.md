# Gurgaon Real Estate Property Analysis

A comprehensive data analysis and machine learning project for predicting property prices in Gurgaon, with interactive analytics dashboards and recommendation systems.

## Project Overview

This project analyzes Gurgaon real estate data to:
- Predict property prices using machine learning models
- Provide interactive analytics and visualizations
- Generate property recommendations based on user preferences
- Perform exploratory data analysis (EDA) and feature engineering

## Features

- **Price Predictor**: Machine learning model for price prediction
- **Analytics Dashboard**: Interactive visualizations and insights
- **Property Recommender**: Personalized property recommendations
- **Comprehensive EDA**: Data exploration and analysis
- **Feature Engineering**: Advanced feature creation and selection

## Project Structure

```
├── app/                          # Streamlit application
│   ├── app.py                   # Main application
│   └── pages/                   # Streamlit pages
│       ├── 1_Price_Predictor.py
│       ├── 2_Analytics_Dashboard.py
│       └── 3_Recommend_Properties.py
├── data/
│   ├── raw/                     # Original datasets
│   │   ├── appartments.csv
│   │   ├── flats.csv
│   │   ├── gurgaon_properties.csv
│   │   └── houses.csv
│   └── processed/               # Processed & engineered datasets
│       ├── gurgaon_properties_post_feature_selection_v2.csv
│       └── latlong.csv
├── notebooks/                   # Jupyter notebooks for analysis
│   ├── eda-*.ipynb             # Exploratory data analysis
│   ├── data-preprocessing-*.ipynb
│   ├── feature-*.ipynb         # Feature engineering & selection
│   ├── outlier-treatment.ipynb
│   ├── baseline model.ipynb
│   ├── model-selection.ipynb
│   └── recommender-system.ipynb
├── src/                         # Source code modules
│   ├── data/
│   │   └── make_dataset.py     # Data loading & preparation
│   ├── features/
│   │   └── build_features.py   # Feature engineering
│   └── models/
│       └── train_models.py     # Model training
├── models/                      # Trained model artifacts
├── requirements.txt             # Python dependencies
└── setup.py                     # Project setup configuration
```

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd "Data Analyst\Real"
   ```

2. **Create a virtual environment** (optional but recommended)
   ```bash
   python -m venv venv
   source venv/Scripts/activate  # On Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### 🚀 Live Deployment
Access the deployed application here:
**[Gurgaon Real Estate Data Science Application](https://real-estate-data-science-application-2herwu2appszq5w4kwjynd.streamlit.app/)**

### Run the Streamlit App Locally
```bash
streamlit run app/app.py
```

The app will open in your browser and provide access to:
- **Price Predictor**: Input property details to get price predictions
- **Analytics Dashboard**: Explore market trends and property insights
- **Recommender**: Get personalized property recommendations

### Explore Notebooks
Jupyter notebooks in the `notebooks/` folder document the analysis pipeline:
- Start with EDA notebooks for data exploration
- Follow data-preprocessing for cleaning steps
- Review feature engineering and model selection
- Check recommender-system for recommendation logic

## Data

### Raw Data
- **appartments.csv**: Apartment listings
- **flats.csv**: Flat listings
- **houses.csv**: House listings
- **gurgaon_properties.csv**: Combined property data

### Processed Data
- **gurgaon_properties_post_feature_selection_v2.csv**: Final engineered features
- **latlong.csv**: Geographic coordinates

## Models

Trained models are stored in the `models/` directory. The project includes:
- Price prediction models
- Recommendation system models

## Requirements

See `requirements.txt` for all dependencies. Key packages:
- pandas, numpy: Data manipulation
- scikit-learn: Machine learning
- streamlit: Web application framework
- plotly, matplotlib: Visualization
- jupyter: Notebook environment

## Analysis Pipeline

1. **Data Loading**: Raw data collection
2. **EDA**: Univariate, multivariate, and visual analysis
3. **Data Preprocessing**: Missing values, outliers, merging datasets
4. **Feature Engineering**: Creating new features
5. **Feature Selection**: Selecting relevant features
6. **Model Selection & Training**: Building and evaluating models
7. **Recommendations**: Personalized property suggestions

## Contributing

Contributions are welcome! Please:
1. Create a feature branch
2. Make your changes
3. Submit a pull request

## License

[Specify license if applicable]

## Contact

For questions or issues, please contact the project team.
