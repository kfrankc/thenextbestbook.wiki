### Description

- The Recommendation Engine for this project was trained using SVD algorithm in [Scikit-Surprise](https://anaconda.org/conda-forge/scikit-surprise).
- [`RecommendationEngine`](recommendationengine/recommendation_engine.py) stores trained model in form of pickle file, 
which can be stored in database.The pickle file can be used to make predictions for a new user.



### Setup

**1. Install dependencies** <br>
From the root directory of the project run 
```bash
pip install -r requirements.txt
```
**2. Import[`RecommendationEngine`](recommendationengine/recommendation_engine.py) and create an instance of the class. Use the instance to train SVD model and generate recommendations for new and existing users.
```python
model = RecommendationEngine()
model.train_svd()
model.get_top_n(10)
```


