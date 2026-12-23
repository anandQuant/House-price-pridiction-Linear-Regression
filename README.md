## 🏡 Bengaluru House Price Prediction Project

This project aims to build an accurate predictive machine learning model to estimate residential real estate prices in Bengaluru based on physical features, location metrics, and development profiles.

### 📋 Project Workflow

1. **Exploratory Data Analysis (EDA) & Cleaning**
   * Loaded raw dataset and checked descriptive statistics.
   * Handled missing value imputations cleanly using neighborhood-specific and configuration-specific medians.
   * Removed physical size outliers (properties $\ge 5000$ sqft) to ensure reliable prediction generalization.

2. **Feature Engineering**
   * Normalized highly skewed features (`area_sqft`, `price_lakhs`, `distance_to_metro_km`) using logarithmic transformations (`log1p`).
   * Standardized messy and misspelled location naming variants (e.g., merging `Koramangla` into `Koramangala`, `E-City` into `Electronic City`).
   * Encoded categorical properties into formats suitable for numerical modelling (One-Hot Encoding for localities, Ordinal/Label Encoding for furnishing and gated society features).

3. **Model Selection & Optimization**
   * Implemented **Linear Regression** as our baseline model, yielding an **$R^2$ score of ~96.33%** on the validation set.
   * Validated linear regression assumptions using detailed residual error diagnostics (Residual vs. Fit and Error Normal Distribution analyses).
   * Compared performance against a non-linear competitor (**Random Forest Regressor**), which achieved an $R^2$ of **91.60%**.

4. **Production Helper Function**
   * Built an end-to-end `predict_house_price()` function capable of handling user configuration inputs, preprocessing variables on the fly, and outputting estimated listing values in Lakhs.

---
