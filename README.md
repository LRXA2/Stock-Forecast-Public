# Stock Forecast on Energy Companies
## Data Collection
First, our team sourced for data related to stock data. We looked at the following sources to start off the project:

1. Daily Stock Data
2. Company Annual Reports

We planned to look at **Daily Stock Data** as our main source of training data for the forecast model. These data would then be supplemented with **Annual Reports** to give an overview of company performance for the past year(s).
<br>

## Data Exploration and Visualization
After our sources of data were finalized, we did a simple Exploratory Data Analysis and Visualization of each dataset individually. We wanted to explore features which had a high correlation to the target, as well as determine features with high correlation to each other for `feature selection`.

The below section examines some visualizations done, as well as our conclusions

### Daily Stock Data
First, simple data cleaning was done. We did:<br>
1. Filtered data based on date to ensure all companies' stock data started on the same date
2. Identified columns for all companies to determine how many Null values there was
3. Dropped columns where all values were Null

Next, some visualizations were done as shown below:

### Overview of Feature trends for the entire dataset (for Shell)
![alt text](images/image.png)

### Correlation Matrix of Dataset Features (for Shell)
![alt text](images/image-1.png)

From the above 2 charts, it seems that many features have correlation to each other. Furthermore, our target `(Bloomberg_Close_Price)` also seems to have a high correlation to many features, such as PX_High, Sales_Rev_Turn and PX_to_Book_ratio. However, for the purpose of forecasting stock price, it is not logical for us to have some features at the same date, such as `PX_High` and `PX_Low`. Further exploration of lagged features after feature selection (when less features are present) could shed greater light for possible correlations.

### Company Annual Financial Reports
After looking at the Daily Stock Data, we then explored our dataset of Companies' Annual Financial Reports. A similar process of data cleaning was done as shown:<br>
1. Filtered data based on date to ensure all companies' annual reports started on the same year
2. Identified columns for all companies to determine how many Null values there was
3. Dropped columns where all values were Null

Similarly, some visualizations were created based on this dataset:

### Correlation Matrix of Dataset Features (for Shell)
![alt text](images/image-2.png)

### Exploring Net Worth across Companies (after currency conversion to USD)
![alt text](images/image-3.png)

### Correlation Matrix of Lagged Dataset Features (for Shell)
![alt text](images/image-4.png)

## Combining datasets for final data exploration and visualization
After initial analysis of the datasets independently, we now plan to combine both datasets for a unified analysis. This would also set us up for the preparation of dataset(s) for model forecasting training.

In order to join both datasets correctly, the following steps were done:

**Step 1:** Repeat the basic Data Cleaning and Preprocessing on the original datasets (including *filtering data based on date*, handling of *Null values* as well as *currency conversion to USD*)<br>
**Step 2.1:** Join both sources of data, and introduce new lagged numerical features<br>
**Step 2.2:** Create a new feature representing the energy type(s) a Company produces<br>

These steps ensure sufficient and relevant features are created, helping to create a unified dataset which contains enough features for further analysis.
<br><hr>

Following the above steps, `feature selection` using domain-knowledge and previous analysis was done. Further data engineering on the dataset was then done to allow for various types of forecasting to be done (monthly forecast vs quarterly forecast)

**Step 3:** Drop features with high correlation from the previous Exploratory Data Analysis, as well as features which do not logically correlate to the target feature<br>
**Step 4.1:** Aggregate and Separate the dataset to monthly-aggregated and quarterly-aggregated<br>
**Step 4.2:** Further introduce lag to the target feature for both aggregation types<br><br>
*At the end of this step, 4 datasets should be created*
1. Monthly Aggregated with no lag on target
2. Monthly Aggregated with lag on target
3. Quarterly Aggregated with no lag on target
4. Quarterly Aggregated with lag on target

<hr>

Finally, a unified analysis is done on the combined datasets. We continued to explore correlations between features, seeking to further fine-tune our feature selection process. Furthermore, we also sought to determine our baseline forecasting performance on each of the 4 combined datasets.

**Step 5:** Calculate the R values for the features of each of the 4 datasets, against the target feature<br>
**Step 6.1:** Find all possible combinations of features to be used as the "training dataset" against the target feature<br>
**Step 6.2:** Calculate the R2 value for each feature combination (as computed above) against the target feature, by training a simple Linear Regression model on the training dataset given a feature combination<br>
**Step 7:** Compute the VIF Score for each feature, using only the monthly-aggregated and quarterly-aggregated datasets because lagged features are not used

We analysed `R`, `R2` and `VIF` Scores for each of the 4 combined datasets.

From our analysis of R scores, we tried to find out common features which correlates strongly with our target.
![alt text](images/image-5.png)

Furthermore, with the R2 scores, we looked to see if the number of feature combinations greatly affected our R2 Score.
![alt text](images/image-6.png)

Lastly, for the VIF Scores, we took a distribution of each feature for all companies to determine the multi-collinearity of each feature.
![alt text](images/image-7.png)

### Conclusion
From our exploration, the R2 Plot seems to suggest that 5 features are at the point of diminishing returns as the R2 scores did not significantly improve with the addition of more features.

Additionally, from the VIF Plot, the features new_income and basic_earnings_per_share appear to have similarly high multi-collinearity. Comparisons could be done to choose the feature which correlates more to the target. 

## Final Steps

The function used to compute R2 Scores was then modified to generate feature combinations with a maximum count of 5. The R2 Scores were then visualized similarly as above.
![alt text](images/image-8.png)

Lastly, to compare the 2 features with high multi-collinearity, the above R2 scores were also used to determine the average R2 per company, for each combination containing the feature.



<table>
  <thead>
    <tr>
      <th>Company</th>
      <th>Avg R² (new_income only)</th>
      <th>Avg R² (earnings only)</th>
      <th>Top Combo (new_income only)</th>
      <th>Top Combo (earnings only)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>BP</td>
      <td>0.803110</td>
      <td>0.802865</td>
      <td>(PX_VOLUME, SALES_REV_TURN, PE_RATIO, debt, ne...</td>
      <td>(PX_VOLUME, SALES_REV_TURN, PE_RATIO, debt, ba...</td>
    </tr>
    <tr>
      <td>EDP</td>
      <td>0.619990</td>
      <td>0.638466</td>
      <td>(SALES_REV_TURN, PE_RATIO, TOT_DEBT_TO_TOT_EQY...</td>
      <td>(SALES_REV_TURN, PE_RATIO, TOT_DEBT_TO_TOT_EQY...</td>
    </tr>
    <tr>
      <td>ENL</td>
      <td>0.726055</td>
      <td>0.642255</td>
      <td>(PX_VOLUME, SALES_REV_TURN, PE_RATIO, debt, ne...</td>
      <td>(PX_VOLUME, SALES_REV_TURN, PE_RATIO, TOT_DEBT...</td>
    </tr>
    <tr>
      <td>ENG</td>
      <td>0.375150</td>
      <td>0.376453</td>
      <td>(PX_VOLUME, SALES_REV_TURN, PE_RATIO, free_cas...</td>
      <td>(PX_VOLUME, SALES_REV_TURN, PE_RATIO, basic_ea...</td>
    </tr>
    <tr>
      <td>IBE</td>
      <td>0.948892</td>
      <td>0.961163</td>
      <td>(PX_VOLUME, SALES_REV_TURN, PE_RATIO, debt, ne...</td>
      <td>(PX_VOLUME, SALES_REV_TURN, PE_RATIO, TOT_DEBT...</td>
    </tr>
    <tr>
      <td>RWE</td>
      <td>0.943585</td>
      <td>0.943908</td>
      <td>(PX_VOLUME, SALES_REV_TURN, debt, free_cash_fl...</td>
      <td>(PX_VOLUME, SALES_REV_TURN, debt, basic_earnin...</td>
    </tr>
    <tr>
      <td>SHE</td>
      <td>0.715024</td>
      <td>0.715374</td>
      <td>(PX_VOLUME, PE_RATIO, TOT_DEBT_TO_TOT_EQY, deb...</td>
      <td>(PX_VOLUME, PE_RATIO, TOT_DEBT_TO_TOT_EQY, deb...</td>
    </tr>
    <tr>
      <td>TOT</td>
      <td>0.853322</td>
      <td>0.853732</td>
      <td>(PX_VOLUME, SALES_REV_TURN, TOT_DEBT_TO_TOT_EQ...</td>
      <td>(PX_VOLUME, SALES_REV_TURN, TOT_DEBT_TO_TOT_EQ...</td>
    </tr>
    <tr>
      <td>TRI</td>
      <td>0.681500</td>
      <td>0.642352</td>
      <td>(PX_VOLUME, SALES_REV_TURN, debt, free_cash_fl...</td>
      <td>(PX_VOLUME, SALES_REV_TURN, debt, basic_earnin...</td>
    </tr>
    <tr>
      <td>VES</td>
      <td>0.609330</td>
      <td>0.588387</td>
      <td>(PX_VOLUME, SALES_REV_TURN, TOT_DEBT_TO_TOT_EQ...</td>
      <td>(PX_VOLUME, SALES_REV_TURN, PE_RATIO, TOT_DEBT...</td>
    </tr>
  </tbody>
</table>

<br><br><br>

# Forecasting of Stock Prices

## Method 1

The first method is I predict for each company.

To find the features for each company I brute force all the combinations and testing using a set of models:

- RandomForest  
- GradientBoosting  
- KNN  
- SVR  
- XGBoost  
- Lasso  
- Ridge  

### Models Used
The following models were tested:

- **Random Forest** - chosen for its ability to handle nonlinear relationships and provide feature importance.  
- **Gradient Boosting** - included as a strong ensemble method that can capture complex patterns.  
- **KNN (K-Nearest Neighbors)** - tested as a simple, distance-based method for comparison.  
- **SVR (Support Vector Regressor)** - selected to evaluate performance of margin-based regression.  
- **XGBoost** - a state-of-the-art boosting method, often competitive in structured data tasks.  
- **Lasso** - included for feature selection capability through L1 regularization.  
- **Ridge** - included to handle multicollinearity through L2 regularization.  

### Note on Model Coverage
The selected models span the main regression families:  
- **Linear models** (Ridge, Lasso)  
- **Ensemble tree-based models** (Random Forest, Gradient Boosting, XGBoost)  
- **Instance-based model** (KNN)  
- **Kernel-based model** (SVR)  

This provides a strong and diverse coverage of regression approaches.  
However, not all regression types are included - for example, **baseline Linear Regression, Bayesian regression, Gaussian Processes, and Neural Networks** were not tested.  

After getting the features for each company I did hyper parameter tuning as well as testing for different amount of lags:

- 1 month  
- 12 months  
- 24 months  


## Results

### 1-Month Horizon

#### 1-Month Lag

| Company | Model | MAPE     | RMSE      | Spearman |
|---------|-------|----------|-----------|----------|
| EDP     | Ridge | 0.042931 | 0.229728  | 0.844355 |
| ENG     | Ridge | 0.045807 | 0.774574  | 0.817339 |
| ENL     | Ridge | 0.051026 | 0.355475  | 0.739113 |
| IBE     | Ridge | 0.035568 | 0.469241  | 0.770565 |
| SHE     | Ridge | 0.229039 | 595.007146| 0.716532 |
| TRI     | Ridge | 0.030087 | 4.674767  | 0.910484 |
| VES     | Ridge | 0.096102 | 21.930991 | 0.466129 |
| RWE     | Lasso | 0.043304 | 2.012616  | 0.654435 |
| TOT     | Lasso | 0.067291 | 4.539040  | 0.915726 |

---

#### 12-Month Lag

| Company | Model | MAPE     | RMSE      | Spearman |
|---------|-------|----------|-----------|----------|
| EDP     | Ridge | 0.141583 | 0.697959  | 0.772581 |
| ENG     | Ridge | 0.151918 | 2.410833  | 0.214919 |
| ENL     | Ridge | 0.076415 | 0.521717  | 0.627016 |
| IBE     | Ridge | 0.057227 | 0.772299  | 0.446371 |
| SHE     | Ridge | 0.497133 | 1327.763483| 0.108065 |
| TRI     | Ridge | 0.262672 | 33.038155 | -0.159274|
| VES     | Ridge | 7.512745 | 1387.460950| -0.152419|
| RWE     | Lasso | 0.069147 | 3.225477  | 0.267742 |
| TOT     | Lasso | 0.100129 | 6.826144  | 0.814919 |

---

#### 24-Month Lag

| Company | Model | MAPE     | RMSE      | Spearman |
|---------|-------|----------|-----------|----------|
| EDP     | Ridge | 0.213662 | 1.057427  | -0.334274|
| ENG     | Ridge | 1.168698 | 20.877032 | 0.815323 |
| ENL     | Ridge | 0.122916 | 0.903113  | 0.154032 |
| IBE     | Ridge | 0.193805 | 2.755011  | 0.307661 |
| SHE     | Ridge | 0.933930 | 2507.950891| -0.238306|
| TRI     | Ridge | 0.371585 | 55.389461 | -0.879435|
| VES     | Ridge | 12.683552| 2707.707821| 0.318952 |
| RWE     | Lasso | 0.070892 | 3.051108  | 0.504435 |
| TOT     | Lasso | 0.187735 | 14.952470 | -0.670565|

---

### 3-Month Horizon

#### 1-Month Lag

| Company | Model | MAPE_1  | MAPE_2  | MAPE_3  | MAPE_mean | RMSE_1   | RMSE_2   | RMSE_3   | RMSE_mean | Spearman_1 | Spearman_2 | Spearman_3 | Spearman_mean |
|---------|-------|---------|---------|---------|-----------|----------|----------|----------|-----------|------------|------------|------------|---------------|
| BP      | GradientBoostingRegressor | 0.062899 | 0.067508 | 0.102070 | 0.077492 | 36.695265 | 40.690956 | 56.310142 | 44.565454 | 0.797140 | 0.615652 | 0.618824 | 0.677205 |
| EDP     | Ridge | 0.044276 | 0.060439 | 0.066000 | 0.056905 | 0.236037 | 0.315239 | 0.338773 | 0.296683 | 0.817241 | 0.668473 | 0.667488 | 0.717734 |
| ENG     | Ridge | 0.046386 | 0.052945 | 0.050000 | 0.049777 | 0.773534 | 0.858009 | 0.894493 | 0.842012 | 0.822660 | 0.741379 | 0.746798 | 0.770279 |
| ENL     | Ridge | 0.053348 | 0.075341 | 0.088545 | 0.072412 | 0.366275 | 0.513774 | 0.595258 | 0.491769 | 0.702956 | 0.581281 | 0.452217 | 0.578818 |
| IBE     | Ridge | 0.036246 | 0.050367 | 0.046861 | 0.044491 | 0.478094 | 0.651833 | 0.606507 | 0.578811 | 0.725616 | 0.480296 | 0.527094 | 0.577668 |
| SHE     | Ridge | 0.224277 | 0.227824 | 0.239017 | 0.230372 | 575.212564 | 592.000149 | 617.283047 | 594.831920 | 0.702956 | 0.681773 | 0.729557 | 0.704762 |
| TRI     | Ridge | 0.030811 | 0.045470 | 0.066966 | 0.047749 | 4.808089 | 6.502943 | 8.911934 | 6.740989 | 0.902956 | 0.881773 | 0.854680 | 0.879803 |
| VES     | Ridge | 0.099203 | 0.202940 | 0.403017 | 0.235053 | 22.506994 | 44.457889 | 79.789990 | 48.918291 | 0.382759 | 0.154187 | -0.002956 | 0.177997 |
| RWE     | Lasso | 0.044452 | 0.059255 | 0.062211 | 0.055306 | 2.065706 | 2.859065 | 3.008612 | 2.644461 | 0.587192 | 0.318227 | 0.459606 | 0.455008 |
| TOT     | Lasso | 0.042905 | 0.058247 | 0.074410 | 0.058521 | 3.030420 | 4.432029 | 5.605076 | 4.355842 | 0.909852 | 0.825616 | 0.718227 | 0.817898 |

---

#### 12-Month Lag

| Company | Model | MAPE_1  | MAPE_2  | MAPE_3  | MAPE_mean | RMSE_1   | RMSE_2   | RMSE_3   | RMSE_mean | Spearman_1 | Spearman_2 | Spearman_3 | Spearman_mean |
|---------|-------|---------|---------|---------|-----------|----------|----------|----------|-----------|------------|------------|------------|---------------|
| BP      | GradientBoostingRegressor | 0.127961 | 0.089026 | 0.101517 | 0.106168 | 68.821077 | 49.120937 | 53.954730 | 57.298915 | 0.625123 | 0.441872 | 0.445320 | 0.504105 |
| EDP     | Ridge | 0.154623 | 0.140474 | 0.152554 | 0.149217 | 0.835345 | 0.687018 | 0.752041 | 0.758135 | 0.784729 | 0.733005 | 0.590148 | 0.702627 |
| ENG     | Ridge | 0.124963 | 0.142125 | 0.115244 | 0.127444 | 2.042104 | 2.276665 | 2.007519 | 2.108763 | -0.535468 | -0.648276 | 0.162069 | -0.340558 |
| ENL     | Ridge | 0.058081 | 0.077333 | 0.085282 | 0.073566 | 0.393942 | 0.517382 | 0.567233 | 0.492853 | 0.694089 | 0.609852 | 0.612315 | 0.638752 |
| IBE     | Ridge | 0.037909 | 0.049644 | 0.052502 | 0.046685 | 0.511086 | 0.676229 | 0.727974 | 0.638430 | 0.687685 | 0.396059 | 0.412808 | 0.498851 |
| SHE     | Ridge | 0.491012 | 0.504236 | 0.514623 | 0.503290 | 1302.735015 | 1335.465471 | 1359.762978 | 1332.654488 | 0.097537 | 0.177833 | 0.297537 | 0.190969 |
| TRI     | Ridge | 0.087495 | 0.149551 | 0.280532 | 0.172526 | 11.975311 | 20.807659 | 37.773301 | 23.518757 | 0.811823 | 0.281773 | -0.737438 | 0.118719 |
| VES     | Ridge | 3.527644 | 5.981158 | 9.090149 | 6.199650 | 662.833223 | 1111.289447 | 1675.625306 | 1149.915992 | -0.204433 | -0.179310 | -0.148276 | -0.177340 |
| RWE     | Lasso | 0.056495 | 0.067148 | 0.073595 | 0.065746 | 2.748958 | 3.201005 | 3.399192 | 3.116385 | 0.554680 | 0.146798 | 0.119704 | 0.273727 |
| TOT     | Lasso | 0.063297 | 0.091694 | 0.149955 | 0.101649 | 4.321149 | 6.501448 | 10.005224 | 6.942607 | 0.909852 | 0.770443 | 0.500000 | 0.726765 |

---

#### 24-Month Lag

| Company | Model | MAPE_1  | MAPE_2  | MAPE_3  | MAPE_mean | RMSE_1   | RMSE_2   | RMSE_3   | RMSE_mean | Spearman_1 | Spearman_2 | Spearman_3 | Spearman_mean |
|---------|-------|---------|---------|---------|-----------|----------|----------|----------|-----------|------------|------------|------------|---------------|
| BP      | GradientBoostingRegressor | 0.075203 | 0.057028 | 0.083940 | 0.072057 | 39.988251 | 32.788469 | 50.884182 | 41.220301 | 0.526108 | 0.529064 | 0.427094 | 0.494089 |
| EDP     | Ridge | 0.260399 | 0.229760 | 0.139166 | 0.209775 | 1.364372 | 1.161926 | 0.680511 | 1.068937 | -0.405911 | -0.423645 | 0.187192 | -0.214122 |
| ENG     | Ridge | 0.773370 | 0.920639 | 0.302431 | 0.665480 | 14.160065 | 16.300788 | 5.088515 | 11.849789 | 0.848276 | 0.814778 | 0.375369 | 0.679475 |
| ENL     | Ridge | 0.116143 | 0.122280 | 0.113465 | 0.117296 | 0.830143 | 0.888647 | 0.845437 | 0.854742 | 0.266995 | 0.097044 | 0.076847 | 0.146962 |
| IBE     | Ridge | 0.110498 | 0.123618 | 0.113303 | 0.115806 | 1.363724 | 1.597071 | 1.501476 | 1.487423 | 0.204926 | 0.316749 | 0.367488 | 0.296388 |
| SHE     | Ridge | 0.994780 | 0.956667 | 0.909437 | 0.953628 | 2650.553632 | 2550.378517 | 2438.382954 | 2546.438368 | -0.384236 | -0.320690 | -0.266502 | -0.323810 |
| TRI     | Ridge | 0.250659 | 0.357459 | 0.281403 | 0.296507 | 38.860883 | 52.991853 | 41.213749 | 44.355495 | -0.767488 | -0.882759 | -0.858621 | -0.836289 |
| VES     | Ridge | 8.015645 | 10.634994 | 14.130265 | 10.926968 | 1612.669261 | 2498.568384 | 3227.739789 | 2446.325811 | 0.381281 | 0.488177 | 0.454680 | 0.441379 |
| RWE     | Lasso | 0.055621 | 0.085206 | 0.113621 | 0.084816 | 2.600176 | 4.023364 | 5.439321 | 4.020954 | 0.523645 | -0.256650 | -0.677340 | -0.136782 |
| TOT     | Lasso | 0.097977 | 0.178765 | 0.231306 | 0.169350 | 7.418558 | 14.265518 | 17.727060 | 13.137045 | 0.374384 | -0.713300 | -0.741872 | -0.360263 |

---

### Note on Lag Features

Lag features were created by shifting each selected feature backward by a given number of months.  
For example, with a 12-month lag window, each feature produces `feature_lag_1`, `feature_lag_2`, ..., `feature_lag_12`.  
This allows the model to use past values to predict the next step.

However, since testing showed no improvement when using lag features larger than **1 month**, lag windows beyond 1 month were **not applied in Method 2**.

---

## Method 2 - Use all companies’ features to forecast a single company

**Objective:** Forecast one company’s target using features sourced from all companies.  
The chosen company was **IBE**, since it showed the best forecasting performance in Method 1.

---

### Feature engineering (per company)
- Added a `year = Dates - 1` field and merged in that company’s **annual financials** on `year`.  
- Attached an `energy_type` list per company (e.g., Wind, Solar, Natural Gas, etc.).  

---

### Wide monthly dataset across companies
- Built a single merged monthly DataFrame where every non-date column is **prefixed by company** (e.g., `ENG_<metric>`), then sorted by `Dates`.  

---

### Energy-type (sector) aggregates
- Determined each company’s energy types and created a mapping from **energy type → companies**.  
- For every numeric metric:  
  - Rebased each company’s series to **index=100** at its first valid value.  
  - Computed **energy-type averages** (mean across companies in the same energy type).  
- Combined these **sector-level normalized features** with the wide, company-prefixed dataset.  

---

### Feature reduction (collinearity)
- From all numeric features (excluding `Dates`), dropped **highly collinear features** (|r| > 0.9).  
- Kept the feature with the **stronger absolute correlation with the target**.  

---

### Candidate feature set generation (multi-model)
- Used a diverse set of models: **RandomForest, GradientBoosting, KNN, SVR, XGBoost, Lasso, Ridge**.  
- Obtained **feature importances** (or permutation importance where needed).  
- Built multiple **top-N feature sets** from:  
  - Each model’s ranked importances,  
  - **Mutual information** ranking,  
  - **Correlation with the target**,  
  - An **ensemble consensus** (summing importances across models).  

---

### Evaluation and selection
- For every feature set, ran **5-fold cross-validation** across all models and recorded **R²**.  
- Calculated **average, std, min, max R²** per set, then ranked the sets.  
- Produced:  
  - A **Top-10 feature sets** table (with model-wise R² and summary stats).  
  - A **feature frequency analysis** showing which features appear most often in the top sets.  

## Method 2 Results

### 1-Month Horizon - 1-Month Lag

| Company | Model                     | MAPE     | RMSE     | Spearman |
|---------|---------------------------|----------|----------|----------|
| set1    | Ridge                     | 0.055496 | 0.721998 | 0.646994 |
| set10   | Ridge                     | 0.090776 | 1.138836 | 0.617669 |
| set2    | Ridge                     | 0.102905 | 1.408559 | -0.375733|
| set8    | Ridge                     | 0.085554 | 1.116808 | 0.669721 |
| set3    | Lasso                     | 0.038998 | 0.497573 | 0.806452 |
| set4    | Lasso                     | 0.038048 | 0.477646 | 0.800587 |
| set7    | GradientBoostingRegressor | 0.173034 | 2.205384 | -0.417965|
| set5    | XGBRegressor              | 0.059355 | 0.827433 | 0.374301 |
| set6    | XGBRegressor              | 0.106243 | 1.381777 | 0.427786 |
| set9    | XGBRegressor              | 0.109255 | 1.409265 | 0.355938 |

---

### 3-Month Horizon - 1-Month Lag

| Company | Model                         | MAPE_Avg | RMSE_Avg | Spearman_Avg | target_1_MAE | target_1_MAPE | target_1_RMSE | target_1_Spearman | target_2_MAE | target_2_MAPE | target_2_RMSE | target_2_Spearman | target_3_MAE | target_3_MAPE | target_3_RMSE | target_3_Spearman |
|---------|-------------------------------|----------|----------|--------------|--------------|---------------|---------------|-------------------|--------------|---------------|---------------|-------------------|--------------|---------------|---------------|-------------------|
| set1    | Lasso_MultiOutput             | 0.071560 | 0.972948 | 0.654516     | 0.481252     | 0.045114      | 0.565242      | 0.750739          | 0.679500     | 0.063110      | 0.835998      | 0.615764          | 1.174629     | 0.106455      | 1.349627      | 0.597044          |
| set2    | Lasso_MultiOutput             | 0.086960 | 1.196514 | -0.084401    | 0.870481     | 0.077819      | 1.017311      | 0.375369          | 1.109213     | 0.098222      | 1.309379      | -0.276355         | 0.972204     | 0.084840      | 1.243197      | -0.352217         |
| set3    | Lasso_MultiOutput             | 0.049613 | 0.801620 | 0.332841     | 0.375209     | 0.034503      | 0.451263      | 0.742857          | 0.637096     | 0.056258      | 0.851016      | 0.283744          | 0.667176     | 0.058079      | 0.999959      | -0.028079         |
| set4    | Lasso_MultiOutput             | 0.061449 | 0.889452 | 0.177504     | 0.406875     | 0.037629      | 0.482039      | 0.701478          | 0.853632     | 0.075738      | 1.026670      | 0.032020          | 0.811349     | 0.070980      | 1.042574      | -0.200985         |
| set6    | Lasso_MultiOutput             | 0.042445 | 0.596220 | 0.534483     | 0.371065     | 0.034266      | 0.445993      | 0.742857          | 0.528789     | 0.047190      | 0.681358      | 0.417734          | 0.511846     | 0.045879      | 0.635040      | 0.442857          |
| set7    | Lasso_MultiOutput             | 0.162025 | 1.953560 | 0.008867     | 1.564826     | 0.141517      | 1.644746      | 0.686207          | 1.838412     | 0.164268      | 1.976300      | -0.228079         | 2.035701     | 0.180290      | 2.199599      | -0.431527         |
| set8    | Lasso_MultiOutput             | 0.063943 | 0.866907 | 0.646305     | 0.435314     | 0.040815      | 0.507278      | 0.738916          | 0.623838     | 0.057975      | 0.746543      | 0.613793          | 1.027078     | 0.093039      | 1.199969      | 0.586207          |
| set10   | Lasso_MultiOutput             | 0.061668 | 0.853789 | 0.663383     | 0.389733     | 0.036455      | 0.474914      | 0.738424          | 0.538777     | 0.050499      | 0.679606      | 0.646798          | 1.077713     | 0.098051      | 1.224524      | 0.604926          |
| set9    | GradientBoosting_MultiOutput  | 0.100304 | 1.271986 | 0.226048     | 1.137036     | 0.101988      | 1.280546      | 0.236787          | 0.890984     | 0.079234      | 1.014839      | 0.199680          | 1.352492     | 0.119688      | 1.477886      | 0.241677          |
| set9    | XGBRegressor_MultiOutput      | 0.072556 | 0.986383 | 0.179146     | 1.115267     | 0.099573      | 1.268931      | 0.276847          | 0.591555     | 0.053035      | 0.724149      | 0.199015          | 0.740646     | 0.065061      | 0.885595      | 0.061576          |

---

## Future Improvements

While the current results provide a solid baseline, there are several areas for improvement:

- **Addressing lag in forecasts:**  
  The forecasts often appeared to be **one month behind**. Incorporating leading indicators such as **financial sentiment analysis** (e.g., FinBERT on news and reports) could help capture forward-looking signals.

- **Incorporating financial domain knowledge:**  
  This study was done without deep financial feature engineering. Future work can include domain-specific metrics such as **beta, delta, or volatility measures**, which may improve explanatory power.

- **Sentiment Analysis using News Articles:**  
  Recent news articles could affect stock prices in the short term. Hence, we could look more into adding sentiment analysis of relevant news articles to reflect possible trends and shifts in sentiment which affects the forecast.

- **Feature transformations:**  
  Aggregating features using **moving averages** could improve trend detection. In particular, the **50-day** and **200-day moving averages** are widely used in stock trading to capture intermediate and long-term trends, respectively.
