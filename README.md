# Smart Traffic Volume Prediction Using Machine Learning

## Project Overview
This project uses machine learning to predict traffic volume based on historical traffic patterns, weather conditions, and time-related features.

The goal is to explore how machine learning can support better traffic monitoring and urban transportation planning.

## Dataset
- **Dataset:** Metro Interstate Traffic Volume
- **Period:** October 2012 – September 2018
- **Target:** Traffic Volume
- **Features:** Temperature, rainfall, snowfall, cloud coverage, weather conditions, holidays, and time-related variables.

## Machine Learning Models
- Dummy Regression (Baseline)
- Linear Regression
- Random Forest Regressor
- Tuned Random Forest Regressor

## Final Model Performance

| Metric | Result |
|---|---:|
| Selected Model | Tuned Random Forest |
| MAE | 263.05 |
| MSE | 224642.20 |
| RMSE | 473.96 |
| R² Score | 0.9427 |

## Technologies Used
- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- Gradio
- Joblib
- Google Colab

## Application
A Gradio interface allows users to enter a date, hour, weather conditions, and other environmental information to receive an estimated traffic volume.

## Project Structure
- `notebook/` – Complete Jupyter notebook
- `models/` – Trained machine learning model
- `results/` – Model comparison and metadata
- `screenshots/` – Project visualizations and application screenshots

## Limitations
- Uses historical data from 2012–2018.
- Does not retrieve real-time traffic information.
- Future predictions depend on the availability of weather inputs.
- The model represents the traffic patterns captured by the dataset's monitoring location.

## Future Improvements
- Integrate live weather data.
- Explore real-time traffic data sources.
- Improve prediction using historical traffic lag features.
- Deploy the application on a permanent hosting platform.

## Author
Ahir

**Note:** This project was developed for academic learning and machine learning portfolio development.
