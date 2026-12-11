# AirBurden

**A machine-learning service that estimates the health burden of air pollution by country, with an evaluation that shows where it stops working.**

[![CI](https://github.com/prattaybanik03/airburden/actions/workflows/ci.yml/badge.svg)](https://github.com/prattaybanik03/airburden/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A model's headline score can come from how the data was split, not from what the model learned. This data is a **panel**: every country appears in every year. A random row split puts 2012 Brazil in the test set and 2011 and 2013 Brazil in training, so the model only has to recognise which country it is looking at. A team that deploys on that number is serving predictions it never tested.

That is the setup my 2024 version was evaluated on. Reproduced here, my Random Forest scores **R²** (share of variance explained; 1 is perfect, 0 is no better than predicting the mean) of 0.92 on a random split. On countries it has never seen, it scores 0.31 ± 0.12 (mean ± standard deviation over 5 country folds; 5,332 country-year rows, 172 countries, 1990-2020). A plain region average scores 0.29. So on unseen countries the model is not clearly better than the baseline ([docs/evaluation.md](docs/evaluation.md)).

This repo keeps that result in front. It contains the service (FastAPI and a React dashboard), the pipeline that trains and gates the model, the three-split evaluation with baselines, and a record of what was wrong in the 2024 version.

| | |
|---|---|
| **Question** | How well does country-level pollution exposure predict health burden, and on which kind of split does the score hold? |
| **Answer** | R² 0.92 on a random split, 0.31 ± 0.12 on unseen countries, 0.74 when forecasting later years ([evaluation.md](docs/evaluation.md)) |
| **The catch** | On unseen countries a region average scores 0.29; for forecasting, carrying the last value forward scores 0.94. The model does not beat trivial baselines |
| **Try it** | Live demo at [airburden.onrender.com](https://airburden.onrender.com) ([API docs](https://airburden-api.onrender.com/docs); free instances, so the first request after a pause can take about a minute), or `docker compose up --build` |
| **Built by** | 2024 group coursework (three people); the 2026 audit, rebuild and evaluation are mine ([Credits](#credits)) |

## Contents

1. [The question](#the-question)
2. [What this model can't do](#what-this-model-cant-do)
3. [What I built](#what-i-built)
4. [How I tested it](#how-i-tested-it)
5. [Results](#results)
6. [What went wrong](#what-went-wrong)
7. [What this does not show](#what-this-does-not-show)
8. [What I'd recommend](#what-id-recommend)
9. [Reproduce](#reproduce)
10. [Evidence map](#evidence-map)
11. [Outlook](#outlook)
12. [Data, credits and licence](#data-credits-and-licence)

## The question

AirBurden estimates the **DALY rate** (disability-adjusted life years: years of life lost to early death plus years lived with disability, as a rate attributable to air pollution) for a country and year, from population-weighted exposure to NO2, ozone and PM2.5. The data is an extract of the State of Global Air estimates ([data/README.md](data/README.md)).

The 2024 notebook evaluated on a random split. Reproduced here, that setup gives R² 0.92 ([v1-vs-v2.md](docs/v1-vs-v2.md), finding 4). In 2026 I went back to ask a narrower question: does that score hold on the kind of input the service would actually get?

![AirBurden home page](docs/img/home.png)

## What this model can't do

Each line links to its evidence. The figures are in [Results](#results).

- **Generalise to a new country.** It is no better than a region average on held-out countries. The API refuses a country it was not trained on with a 422 ([test](backend/tests/test_models_api.py)).
- **Forecast better than doing nothing.** Carrying each country's last observed value forward beats it on 2014-2020.
- **Show that pollution drives the burden.** Most of the random-split score comes from recognising the country, which pollutant levels alone already reveal ([evaluation.md](docs/evaluation.md), "What this means" point 2; [experiments.md](docs/experiments.md), EXP-001 conclusion).
- **Say anything causal or individual.** The data is country-year averages. Income, healthcare access, age structure and smoking all move with pollution ([evaluation.md](docs/evaluation.md), "What this means" point 4).

Every prediction response says so: "Exploratory estimate from a model trained on country-level data. It is not validated for unseen countries and is not a medical or policy tool" ([model_service.py](backend/app/services/model_service.py)).

## What I built

One command (`python -m ml.pipeline run`, or `dvc repro`) takes the raw extract to a gated model. Every setting comes from [params.yaml](backend/params.yaml), and a failing stage stops the run, the CI job and the Docker build.

```mermaid
flowchart LR
    D[("data/dataset.json")] --> V["validate<br/>(contracts)"] --> T["train"] --> G{"gate"}
    V --> E["evaluate"] --> G
    P[["params.yaml"]] -.-> V & T & E & G
    G --> MLF[("MLflow")] & B[("model_bundle.joblib<br/>+ model card")]
    UI["React 18 + Vite + MUI"] -- JSON --> API["FastAPI /v1"]
    API --> MS["ModelService"] --> B
    API --> M["/metrics → Prometheus"]
    API --> EXT["OpenCage / IQAir / NewsAPI"]
```

| Stage | What it does | Where |
|---|---|---|
| Validate | Pins the dataset SHA-256, enforces **data contracts** (pandera checks on types, ranges, regions, uniqueness) and stops if more than 10% of a column looks corrupted | `backend/ml/contracts.py`, `backend/ml/pipeline.py` |
| Train | Seeded Random Forest regressor and classifier (200 trees each) and K-Means exposure profiles (k = 3). Records params, data hashes and a drift reference profile | `backend/ml/train.py` |
| Evaluate | Random, held-out-country and temporal splits, with trivial baselines | `backend/ml/evaluate.py` |
| Gate | **Release gates**: thresholds the evaluation results must clear before the model is packaged. Writes the [model card](docs/model-card.md) and one MLflow run | `backend/ml/gates.py`, `backend/ml/tracking.py` |
| Serve | FastAPI `/v1`, warnings for inputs outside the training range, `/health`, `/ready`, Prometheus `/metrics`, JSON logs with request IDs | `backend/app/` |
| Monitor | Per-feature drift check (Population Stability Index) against the training distribution | `backend/ml/drift.py` |

The reasons behind each piece are in [docs/mlops.md](docs/mlops.md), and the service layout in [docs/architecture.md](docs/architecture.md).

## How I tested it

I evaluated the same model on three splits, because each answers a different question ([evaluation.md](docs/evaluation.md)):

| Split | Question it answers | Test set |
|---|---|---|
| Random 70/30 | Can it fill in a missing row of a country it has already seen? (the 2024 setup) | 30% of the 5,332 rows |
| Held-out countries (5-fold `GroupKFold` by country) | Does it generalise to a country it has never seen? | each of 5 folds over 172 countries |
| Temporal (train 1990-2013, test 2014-2020) | Can it forecast later years for countries it has seen? | the last 7 years |

The served feature set was compared with trivial baselines on the held-out and temporal splits: a region mean for unseen countries, and the last observed value or the country mean for forecasting. No baseline was computed for the random split. Evaluation fits use 100 trees with `random_state=42` ([params.yaml](backend/params.yaml), `evaluate`). I also ran four feature sets, to see how much of the score comes from country identity.

## Results

**Regression (R², higher is better).** Held-out results are mean ± standard deviation over 5 country folds. Random and temporal results are one split with one seed, so they have no interval.

| Features | Random split | Held-out countries | Temporal |
|---|---|---|---|
| **App features** (year, country id, region id, 3 pollutants) | **0.92** | 0.31 ± 0.12 | 0.74 |
| No country id (year, region id, 3 pollutants) | 0.86 | **0.43 ± 0.09** | 0.62 |
| Pollutants only | 0.65 | 0.14 ± 0.07 | 0.02 |
| Year + region only (no pollutants) | 0.36 | 0.38 ± 0.18 | 0.36 |
| *Baseline* | n/a (none computed) | region mean 0.29 | last value 0.94 |

**Baselines against the app-features model, with mean absolute error (MAE, in DALY rate).**

| Setting | Baseline | Baseline R² (MAE) | Model R² (MAE) |
|---|---|---|---|
| Temporal | Last observed value carried forward | **0.94** (333) | 0.74 (712) |
| Temporal | Country mean of training years | 0.04 (1,409) | 0.74 (712) |
| Held-out countries | Region mean | 0.29 (1,891) | 0.31 (1,743) |

**Risk classification** (Low / Moderate / High tercile, using all six app features): accuracy 0.93 random, 0.60 ± 0.04 on held-out countries (chance 0.33), 0.83 temporal.

Two results cut against the simple story. Without the country id, the model scores higher on average on unseen countries (0.43 ± 0.09 against 0.31 ± 0.12), and year plus region alone scores 0.38 ± 0.18. The fold spreads overlap and I ran no paired test, so the most I can say is that the served feature set is no better there. Pollutants alone reach 0.14 ± 0.07 on unseen countries, so exposure carries a little signal, not enough to beat a region average.

## What went wrong

**1. My 2024 service fed the model its inputs in the wrong column order.** The model was trained on `[year, country_id, region_id, NO2, ozone, PM2.5]`, but the service built the row from the request dict in a different order, and un-scaled the output with the wrong scaler column ([v1-vs-v2.md](docs/v1-vs-v2.md), findings 1-3). The fix is one shared `FEATURES` list ([backend/ml/data.py](backend/ml/data.py)) that training and serving both use; the service takes its column order from that list, never from the request ([model_service.py](backend/app/services/model_service.py)). Regression tests check the column order against the trained model, check that request key order does not change the answer, and check a known training row against its observed value ([test_models_api.py](backend/tests/test_models_api.py)). The lesson: test the served path end to end, not only the model.

**2. The 2024 evaluation used a random split on panel data.** Reproduced here, that setup gives R² 0.92. It answered the easy question. Australia was also listed twice per year, giving 31 duplicated country-years that leaked across train and test ([v1-vs-v2.md](docs/v1-vs-v2.md), findings 4-5).

**3. About 7-8% of the source pollutant values look corrupted.** 7.5% of NO2, 7.8% of ozone and 8.1% of PM2.5 values look like lost decimal points ([data-quality.md](docs/data-quality.md)), not yet confirmed against the publisher's files ([experiments.md](docs/experiments.md), Decision). I did not silently repair them. An opt-in interpolation repair raised the random-split R² from 0.921 to 0.962 but moved held-out countries only from 0.306 to 0.322, less than one fold's standard deviation ([EXP-001](docs/experiments.md)). Better data alone does not close the gap.

**4. Still open: the release gates check no baseline.** The gates are fixed thresholds ([params.yaml](backend/params.yaml), `gates`; [gates.py](backend/ml/gates.py)). The temporal gate is R² ≥ 0.60. The evaluated model scores 0.74 (0.7413 in the model card) and passes, while carrying the last value forward scores 0.94 (0.9371) ([model-card.md](docs/model-card.md)). So "Release gates: PASSED" means the model cleared fixed bars, not that it beat a trivial forecast. I have not added a baseline-relative gate yet.

## What this does not show

- One dataset, one model family (Random Forest), one seed.
- No baseline for the random split, so I can't say whether 0.92 beats a simple fill-in of a seen country's missing year.
- The risk classifier is compared only with chance (0.33), not with a region-majority baseline. It is a discretisation of the regression target into terciles, not a separate measure.
- No prediction intervals. Every health-burden estimate is a point estimate.
- The pollutant inputs are unreliable: about 7-8% of each pollutant column looks corrupted in the source extract, so the values and unit labels cannot be taken at face value ([data-quality.md](docs/data-quality.md)). The data has not been checked against the publisher's original files.

## What I'd recommend

For teams deploying a model like this:

1. **Validate on the split that matches deployment, and check the data first.** If the model will see new countries, customers or sites, group the split by that entity; a random split on panel data measures memory. Pin the dataset hash and fail the run on a data-quality threshold, as [params.yaml](backend/params.yaml) does.
2. **Put a trivial baseline next to every score, and gate on it.** A fixed threshold let this model pass while a last-value forecast beat it.
3. **Test the served path, not just the model.** One shared feature list and a test that checks a known row now guard against my 2024 bug.
4. **Tell the caller where the model stops.** Here every response carries a disclaimer, inputs outside the training range return warnings and are counted in a Prometheus metric, and unknown countries are refused ([model_service.py](backend/app/services/model_service.py), [observability.py](backend/app/observability.py)).
5. **Know what it costs to run.** The model endpoints need no API keys, and the demo runs on free hosting plans that sleep when idle ([deployment.md](docs/deployment.md)). The price is a cold start of about a minute.

## Reproduce

Requirements: Python 3.12, Node 20+. The model endpoints need no API keys. Only `/air_quality` and `/health_news` need them, and they return 503 without one.

```bash
docker compose up --build     # API: http://localhost:8000/docs   UI: http://localhost:8080
```

Or step by step:

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.lock
cp .env.example .env            # optional: add API keys for the live air-quality and news panels
python -m ml.pipeline run       # validate -> train -> evaluate -> gate, logged to MLflow
python -m ml.evaluate           # writes docs/evaluation_results.json
python -m pytest -q             # backend test suite
LOG_FORMAT=text python -m uvicorn app.main:app --reload     # http://127.0.0.1:8000/docs
```

The same steps are `make pipeline`, `make evaluate`, `make test`, `make cov` (fails under 85% coverage, as CI does) and `make backend`; `make help` lists all targets. The frontend runs with `cd frontend && npm install && npm run dev`.

**API.** `POST /v1/predictions/health-burden`, `POST /v1/predictions/risk-level`, `POST /v1/predictions/batch` (up to 500 rows), `POST /v1/clusters/assign`, `GET /v1/model`, `GET /health`, `GET /ready`, `GET /metrics`. Interactive docs are at `/docs`. The unversioned routes the dashboard uses are still served but deprecated. Deployment guides: [Render](docs/deployment.md), [Google Cloud Run](docs/deploy-gcp.md), and an [AWS design](docs/aws-architecture.md) (a design, not a deployed system).

## Evidence map

| Figure | Reported in | Produced by | Raw output |
|---|---|---|---|
| R² and accuracy on three splits, baselines | [docs/evaluation.md](docs/evaluation.md) | `backend/ml/evaluate.py` | [docs/evaluation_results.json](docs/evaluation_results.json) |
| Gate values and thresholds | [docs/model-card.md](docs/model-card.md) | `backend/ml/gates.py` via `python -m ml.pipeline gate` | thresholds in [params.yaml](backend/params.yaml) |
| Corrupted pollutant shares | [docs/data-quality.md](docs/data-quality.md) | `backend/ml/data_quality.py` | not saved separately |
| EXP-001 repair results | [docs/experiments.md](docs/experiments.md) | `python -m ml.pipeline run --set data.pollutant_repair=interpolate --artifacts artifacts-repair` | MLflow runs are local and not committed |
| 2024 findings 1-3 (column order, scaler, combined effect) | [docs/v1-vs-v2.md](docs/v1-vs-v2.md) | a replay of the 2024 service code | the replay script is not in this repo |
| 2024 findings 4-5 (random split, duplicates) | [docs/v1-vs-v2.md](docs/v1-vs-v2.md) | `backend/ml/evaluate.py`, `backend/ml/data.py` | [docs/evaluation_results.json](docs/evaluation_results.json) |
| Column-order fix and regression tests | [docs/v1-vs-v2.md](docs/v1-vs-v2.md) | [backend/tests/test_models_api.py](backend/tests/test_models_api.py) (column order, key order, known training row) | `make test` output, not saved |

## Outlook

Planned: schedule the drift check (`ml.drift`) over logged requests. EXP-001 showed that cleaner pollutant data alone does not close the unseen-country gap, so these are the next steps worth trying ([evaluation.md](docs/evaluation.md), "Next steps worth trying"):

- within-country modelling (the change in burden against the change in exposure), which removes country identity from the problem;
- covariates such as income, age structure and health expenditure;
- **prediction intervals** (a range that should contain the true value at a stated rate), from a quantile forest or conformal prediction;
- data re-sourced from the publisher ([data-quality.md](docs/data-quality.md)).

## Data, credits and licence

### Data and attribution

Exposure and health-burden estimates come from the **State of Global Air** (Health Effects Institute, with IHME). See [data/README.md](data/README.md) for the citation, the distribution terms and a known data issue, and check the publisher's current terms at <https://www.stateofglobalair.org>.

### Security

`main` only changes through pull requests that pass every check. Please report vulnerabilities privately as described in [SECURITY.md](SECURITY.md), not in a public issue.

### Credits

Originally a group assignment for COS30049 (Computing Technology Innovation Project) at Swinburne University of Technology. I designed and built the application and models; Christine Bong and William Bakos were my teammates on the unit, and I'm grateful for their help. The 2026 audit, rebuild and evaluation are mine.

### Licence

MIT, see [LICENSE](LICENSE).
