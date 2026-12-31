# Solving SHEIN's Sizing Problem with Real Clothing Fit Data

SHEIN customers often receive the wrong size because sizing
varies between products. I used real public clothing fit data
to predict bad fit before ordering.

## Data
Clothing Fit Dataset for Size Recommendation (Kaggle),
collected from ModCloth and RentTheRunWay customers.
192,544 real reviews where customers reported whether the
item was small, fit, or large.

Note: This is not SHEIN's internal data, which is not public.
It is real data for the same sizing problem.

## Problem
26.2% of customers reported a bad fit.

## Model
HistGradientBoostingClassifier with:
- Category, body type, occasion
- Size, age, height, weight, BMI, bust size
- Engineered features: customer's weight, height and BMI
  compared with the median customer who ordered that size

## Results
- ROC AUC: 0.589
- At threshold 0.50: Accuracy 73.9%, but only 1.2% of bad fits caught
- At threshold 0.30: Accuracy 68.3%, 26.1% of bad fits caught

## Key Finding
Accuracy alone was misleading. Predicting "fit" for everyone
also gives 73.8% accuracy. Lowering the threshold caught
more bad fits at the cost of accuracy.

The model is limited because the data has customer
measurements but not the actual garment measurements.
That is the real fix for SHEIN: publish accurate garment
measurements for every product and predict fit from them.
