# Harvestify: Crop Recommendation

Recommends one of 22 crops from seven soil and climate inputs (N, P, K, temperature, humidity, pH, rainfall). Built for an AI hackathon.

## Results (CatBoost, 2,200 samples)

| Metric | Score |
|---|---|
| Test accuracy (80/20 stratified split) | 99.32% |
| 5-fold cross-validation | 99.18% |

Other classifiers are compared in `Crop_Recommendation_AI.ipynb`.

## Run

```bash
pip install -r requirements.txt
python crop_recommendation.py
```

The script downloads the data, trains the model and saves it to `model/`.

## Web demo

![Web demo](Working%20model.jpeg)

The web app code is not yet in this repository.

## Dataset credit

[Gladiator07/Harvestify](https://github.com/Gladiator07/Harvestify)
