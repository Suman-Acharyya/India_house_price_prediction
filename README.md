# House Price Prediction Across India

A machine learning project that predicts Indian house prices, tests whether a model trained
on some cities still works in cities it has never seen, and explains each prediction in plain terms.

> **Dataset disclosure:** the dataset used in this project is **AI/algorithm-generated (synthetic)**.
> It is **not** scraped from real property listings. Results therefore show how well the methods work on
> this generated data and must not be read as statements about real Indian property markets.

## The problem in plain words
Most house-price projects (1) give a single number with no reasoning and (2) test on only one city.
This project tries to fix both:

1. **Explanation.** It uses SHAP, a method that shows which factors (size, location, age...) pushed a
   predicted price up or down.
2. **Other cities.** It trains on some cities and tests on cities the model has never seen, then compares
   that with a normal random test.

**Research problem statement:** Existing machine learning models for Indian house price prediction are
typically built and evaluated on a single city, and rarely explain which factors drive a predicted price.
This limits their reliability across diverse Indian real estate markets and their usefulness for real-world
decision-making.

## Objectives
1. Build an ML model predicting house prices from property, amenity and location features.
2. Compare multiple algorithms (Linear Regression, Random Forest, XGBoost / Gradient Boosting).
3. Test generalization across different cities and city tiers.
4. Explain predictions using SHAP.
5. Deploy as a simple Streamlit web app.

## Project status
| Step | What | State |
|---|---|---|
| 1 | Environment setup | In progress |
| 2-17 | Dataset, EDA, cleaning, modelling, SHAP, app, deployment | Not started |

This table is updated as each step is finished and merged.

## Folder guide
| Folder | Purpose |
|---|---|
| `data/raw` | Original dataset, never edited |
| `data/interim` | Partly cleaned data |
| `data/processed` | Model-ready data |
| `data_generation` | Program that generates the synthetic dataset, its checks and price sources |
| `notebooks` | Numbered Jupyter notebooks for exploring the data |
| `src` | Reusable Python code for the final pipeline |
| `models` | Saved trained models |
| `app` | Streamlit web app |
| `reports/figures` | Charts and SHAP plots |
| `docs` | Literature review and decisions log |
| `tests` | Automatic checks |

## How to run this project
You need [uv](https://docs.astral.sh/uv/) and Git with Git LFS installed. The project uses Python 3.14.

```bash
git clone <this-repository-address>
cd India-house-price-prediction
uv sync
```

`uv sync` builds the project's own virtual environment with the exact library versions used here.
If you prefer pip, `requirements.txt` lists the same libraries, but `uv.lock` is the main source of truth.