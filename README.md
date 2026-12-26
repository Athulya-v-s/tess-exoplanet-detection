# Exoplanet Detection with NASA TESS Data

A machine learning model that predicts whether a TESS Object of Interest looks like a planet.

## Data
TOI table from the NASA Exoplanet Archive: 8,183 signals.
2,889 labelled signals were used for training and testing.

## Method
- 11 features describing the signal and its star
- 80/20 split grouped by star
- Median filling for missing values (Logistic Regression and Random Forest)
- 5-fold grouped cross-validation

## Results
| Model | CV F1 |
|---|---|
| Logistic Regression | 0.706 |
| Gradient Boosting | 0.835 |
| Random Forest | 0.844 |

Random Forest on the test set (582 signals): **86% accuracy**, planet recall 0.89, precision 0.84.

Most important features: planet radius, equilibrium temperature, transit duration.

## Limitations
A high score does not confirm a planet. Some features, such as star distance, may reflect which planets are easier to detect.

## Demo
![TESS Exoplanet Detector with prediction](app1.png)

![Remaining input fields](app2.png)

## Tools
Python, pandas, scikit-learn, Matplotlib, Gradio, Google Colab
