# California Housing Price Prediction

Machine learning project (Python) that predicts median house values in California districts.

## Data
California Housing dataset (1990 census), 20,640 districts, 10 columns (`housing.csv`). Features include location, housing age, rooms, population, median income and distance to the ocean category.

## What I did
- Cleaned the data (207 rows with missing `total_bedrooms` removed)
- Explored distributions and correlations (median income has the strongest correlation with price, 0.69)
- Applied log transformation to skewed features, one-hot encoded `ocean_proximity`, added two ratio features
- Compared eight regression models: Linear, Ridge, ElasticNet, Decision Tree, KNN, Random Forest, Gradient Boosting, XGBoost
- Evaluated with R², MAE, RMSE and MAPE, and visualised actual vs predicted values

## Result (held-out 20% test set, `random_state=42`)
| Model | R² | MAE |
| --- | --- | --- |
| Random Forest | 0.82 | about $32,000 |

Note: some comparison tables in the notebook were computed on the same data the models were trained on, so the test-set results above are the ones to rely on.

## Tools
Python, pandas, NumPy, scikit-learn, XGBoost, matplotlib, seaborn

## Possible improvements
Hyperparameter tuning, cross-validation on all models, and using `ocean_proximity` in the final comparison.

*Course project, M.Sc. in Business Mathematics, Athens University of Economics and Business.*
