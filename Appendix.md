# Reproduction and Demo

## Run locally

Use a Python virtual environment in a checkout containing the benchmark merge, `1fa5233`. Run these commands from the repository root with that environment active.

```bash
python -m pip install -r requirements.txt
python run.py samples/01_clean.png --fixture
python run.py samples/02_stale.png --fixture
python run.py samples/03_messy.png --fixture
python benchmark.py
python -m pytest -q
```

The three single-form fixture runs should flag **0**, **1**, and **6** fields respectively when using the December 6, 2026 evaluation date. Some date-related outcomes can change with the date the validator runs. The offline benchmark scores the stored responses against `samples/ground_truth.json`.

## Repeat the live comparison

Use separate checkouts of `01b81b3` for the original prompt and `74ef80d` for the revised prompt. Provide `ANTHROPIC_API_KEY` through the environment and run the same command from each checkout. Live requests may incur charges.

```bash
IDP_MODEL=claude-sonnet-5-5 python benchmark.py --live
```

Save the JSON report with the model ID, validation date, and source revision. Use the evaluated field count and failed-document count alongside the exact-match rate. API responses can vary across runs.

## What to show in the demo

1. Run the clean form to show the structure of the report.
2. Run the messy form and explain how its short phone number can be copied correctly and still trigger a validation error.
3. Show the recorded live comparison. Point out that the case type improved and that the changed email domain still passed validation.
4. Reproduce the offline score and run the tests to show how the evaluation is checked locally.

[[Design]] · [[Results]]
