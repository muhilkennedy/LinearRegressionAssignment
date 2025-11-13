# BoomBikes Demand Analysis - Linear Regression
> A comprehensive analysis to predict bike-sharing demand using multiple linear regression, helping BoomBikes optimize their business strategy post-COVID-19.


## Table of Contents
* [General Info](#general-information)
* [Technologies Used](#technologies-used)
* [Conclusions](#conclusions)
* [Acknowledgements](#acknowledgements)

## General Information
- **Project Overview**: This project analyzes bike-sharing demand patterns to help BoomBikes recover from COVID-19 revenue losses and optimize their business strategy for post-pandemic growth.

- **Background**: BoomBikes, a US bike-sharing provider, has experienced significant revenue drops due to the Corona pandemic. The company needs to understand demand patterns to prepare for post-lockdown market recovery and stand out from competitors.

- **Business Problem**: The primary goal is to identify which variables significantly predict shared bike demand and understand how well these variables explain bike demand variations. This enables data-driven decision making for resource allocation, pricing strategies, and market positioning.

- **Dataset**: Daily bike demand data across the American market spanning 2018-2019 (730 records) with 16 variables including weather conditions, seasonal patterns, and user demographics. The target variable is total bike rental count (cnt = casual + registered users).

## Conclusions

1. **Temperature Impact**: Temperature (temp) is the strongest positive predictor with coefficient 0.4279, indicating bike demand increases significantly with warmer weather.

2. **Weather Conditions**: Light snow/rain weather conditions strongly reduce demand (coefficient -0.2413), confirming weather as a critical business factor.

3. **Seasonal Patterns**: Spring season shows negative impact (-0.1413) compared to other seasons, while year 2019 shows positive growth (+0.2360) indicating recovering market trends.

4. **Final Model Performance**: The linear regression model achieves 78% R-squared accuracy with statistically significant predictors: temp, windspeed, season_Spring, yr_2019, weathersit_Light_Snow_Rain, and mnth_July.

5. **Business Equation**: Bike demand = 0.2596 + 0.4279×temp - 0.1524×windspeed - 0.1413×season_Spring + 0.2360×yr_2019 - 0.2413×weathersit_Light_Snow_Rain - 0.0715×mnth_July


## Technologies Used

* Python - version 3.12.5
* pandas - version 2.2.2 (data manipulation and analysis)
* numpy - version 1.26.4 (mathematical operations)
* matplotlib - version 3.9.0 (plotting and visualization)
* seaborn - version 0.13.2 (statistical data visualization)
* scikit-learn - version 1.5.1 (machine learning algorithms)
* statsmodels - version 0.14.2 (statistical modeling and VIF analysis)
* scipy - version 1.14.0 (statistical tests and Q-Q plots)
* Jupyter Notebook - version 7.2.1 (development environment)
 

## Acknowledgements
Give credit here.
- This project was inspired by...
- References if any...
- This project was based on

## Contact

Created by [muhilkennedy] - Linear Regression Assignment


<!-- Optional -->
<!-- ## License -->
<!-- This project is open source and available under the [... License](). -->

<!-- You don't have to include all sections - just the one's relevant to your project -->