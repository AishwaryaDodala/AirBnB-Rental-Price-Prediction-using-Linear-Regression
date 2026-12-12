### 🎯 Project Definition

This project focuses on developing an end-to-end machine learning pipeline to predict AirBnB rental prices based on property characteristics, geographic locations, and host attributes. By applying Linear Regression, the model establishes an interpretable baseline for pricing properties accurately across a competitive rental market.

---

### 📊 Dataset Overview

* **Total Records:** 27,379 AirBnB property listings


* **Target Variable:** Rental listing price
* **Key Feature Categories:**
* Property specifications (room type, accommodates, bedrooms, bathrooms)
* Geographic location details (neighborhood, latitude, longitude)
* Host metrics and review scores (number of reviews, availability, host response rates)


* **Data Quality:** Contained missing values, categorical variables requiring encoding, and extreme price outliers addressed during preprocessing.



---

### ⚙️ Methodology

1. **Data Cleaning:** Handled missing or null entries and removed irrelevant identifier columns to prevent noise.


2. **Outlier Treatment:** Applied the Interquartile Range (IQR) method to detect and remove extreme price outliers that could skew linear model coefficients.


3. **Feature Engineering & Encoding:** Converted categorical attributes (such as neighborhood groups and room types) into numerical representations using One-Hot / Label Encoding.


4. **Feature Scaling:** Standardized numerical features to ensure uniform scale and improve model convergence.


5. **Model Training & Evaluation:** Split the dataset into training and testing subsets, trained a Linear Regression model, and evaluated predictive accuracy using $R^2$, Mean Absolute Error (MAE), and Root Mean Squared Error (RMSE).



---

### 🛠️ Technologies Used

* **Programming Language:** Python


* **Data Manipulation & Analysis:** Pandas, NumPy
* **Machine Learning & Preprocessing:** Scikit-learn (`LinearRegression`, `StandardScaler`, encoders, evaluation metrics)
* **Data Visualization:** Matplotlib, Seaborn

---

### 💡 Key Insights

* **Impact of Outlier Removal:** Filtering extreme rental values via the IQR method significantly stabilized variance and improved the linear fit across standard market listings.


* **Primary Price Drivers:** Room type (e.g., entire home/apartment vs. private room), property capacity, and neighborhood location emerged as the strongest predictors of listing price.
* **Feature Scaling Benefits:** Standardizing continuous features ensured balanced weight distribution across variables with different measurement scales.



---

### 🏁 Conclusion

The pipeline successfully demonstrates how structured preprocessing—specifically IQR outlier treatment, categorical encoding, and feature scaling—enhances the reliability of Linear Regression for real-world pricing tasks. Evaluated through $R^2$, MAE, and RMSE, the model provides a transparent, data-driven foundation for estimating AirBnB rental prices and can be extended in future iterations using regularized or tree-based ensemble models.
