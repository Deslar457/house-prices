# House Price Prediction

Predicts California house prices with four models, from simple to advanced:

1. Simple linear regression (income only)
2. Multiple linear regression (all features)
3. Random forest
4. XGBoost

**Data:** California Housing, built into scikit-learn. 20,640 districts from the 1990 US census.

**Method:** 60% training, 20% validation, 20% test. Models are compared on validation, and only the winner is scored on test.

## Run it

```
py -3.12 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

Open `house_prices.ipynb` in VS Code, choose the `.venv` kernel, then click **Run All**.
