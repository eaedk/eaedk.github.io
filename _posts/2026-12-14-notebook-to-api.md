---
title: From a notebook to an API, the template I give my students
description: A trained model is only useful once other software can call it. This is the minimal FastAPI structure I teach, and the mistakes it is designed to prevent.
date: 2026-12-14 06:00:00 +0000
tags: [machine learning, fastapi, teaching]
---
Most machine learning courses end with a good score in a notebook. Then someone asks to use the model from a mobile app or a dashboard, and the notebook is of no help. For several years I have given my students, at the Dakar Institute of Technology and in Azubi Africa's programmes, the same small [template](https://github.com/eaedk/template-of-ML-API) to bridge that gap. Here is its structure, trimmed and updated.

## 1. Save the whole preprocessing with the model

The model was trained on transformed data: encoded categories, scaled numbers, filled gaps. If the API does not apply exactly the same transformations, its predictions are wrong without any error message. So the fitted preprocessor is saved next to the model, or better, both live in one scikit-learn pipeline:

```python
import joblib
joblib.dump(pipeline, "assets/churn_pipeline.joblib")   # preprocessing + model, already fitted
```

## 2. Load once, at start-up

Loading a model from disk takes time. It happens once when the API starts, never inside the prediction function:

```python
from typing import List, Literal

import joblib
import pandas as pd
from fastapi import FastAPI
from pydantic import BaseModel

pipeline = joblib.load("assets/churn_pipeline.joblib")

app = FastAPI(title="Customer churn prediction", version="1.0")
```

## 3. Describe the input exactly

The input class mirrors the columns the model was trained on, with the same names and types. `Literal` restricts categories to the values the model knows, so a typo is rejected with a clear message instead of producing a silent wrong prediction:

```python
class Customer(BaseModel):
    tenure_months: int
    monthly_charges: float
    contract: Literal["monthly", "one_year", "two_year"]
    region: Literal["dakar", "thies", "saint_louis", "other"]


class Customers(BaseModel):
    inputs: List[Customer]
```

## 4. Two endpoints to start

One to check that the service is alive, one to predict. Batch prediction takes a list, because the people calling your API will rarely send one row at a time:

```python
@app.get("/status")
def status():
    return {"message": "online"}


@app.post("/predict")
def predict(payload: Customers):
    df = pd.DataFrame([c.model_dump() for c in payload.inputs])
    probabilities = pipeline.predict_proba(df)[:, 1]
    return {"churn_probability": [round(float(p), 3) for p in probabilities]}
```

Run it with `uvicorn main:app --reload`, open `http://127.0.0.1:8000/docs`, and FastAPI gives you an interactive page to try the endpoints. That page is often the moment students understand that their model has become something others can use.

## What the template prevents

- **Training and serving disagree.** Saving the fitted pipeline removes the most common cause of wrong predictions in production.
- **Column names drift.** The input class makes the expected columns explicit and documented.
- **Slow responses.** Loading the model per request turns a millisecond prediction into a second-long one.
- **"It works on my machine."** The template pins its dependencies in `requirements.txt` and runs in a virtual environment from the first day.

## Next steps

Once this works, the same code goes into a Docker image and can be deployed almost anywhere. Some of [my own demos](https://huggingface.co/eaedk) run this way, as Docker apps on Hugging Face Spaces, which is free for small projects and a good place to show work to a future employer.
