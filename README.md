# Bangalore House Price Prediction

A web app that estimates the price of a home in Bangalore from its area, location, bedrooms and bathrooms.

**Built with:** Python, pandas, scikit-learn, Flask, HTML/CSS/JavaScript

## Approach

- Started with 13,320 listings and cleaned them down to 7,251.
- Converted ranges such as "2100 - 2850" sq ft to their average.
- Grouped locations with 10 or fewer listings as "other", cutting about 1,300 locations to 242.
- Removed price and size outliers.
- Compared Linear Regression, Lasso and Decision Tree with grid search.

## Results

| Model | Cross-validated R² |
|---|---|
| **Linear Regression (used in the app)** | **0.82** |
| Decision Tree | 0.72 |
| Lasso | 0.69 |

Linear Regression scored an R² of 0.85 on a separate 20% test split.

## Run it

```bash
pip install -r requirements.txt
cd server
python server.py
```

Then open `client/app.html` in your browser. I also deployed the app on AWS EC2 with Nginx in front of Flask.

## Structure

```
client/   web page
server/   Flask API and saved model
model/    training notebook
```
