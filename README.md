# North Jakarta High-Flow Warning

A tool that takes recent local rainfall plus today's river flow and warns whether tomorrow is likely to be a high river-flow day in North Jakarta, so a flood-response team can prepare (clear drains, warn residents).

## What it is (and isn't)
A "high-flow day" means modelled river flow above the 95th percentile of the training years (16.3 m³/s). It predicts high river flow, not street flooding.

## How it works
- Data: Open-Meteo Historical Weather API (rain), Open-Meteo Flood API (modelled river flow), Jakarta Open Data flood records (for checking)
- Model: logistic regression (scikit-learn), trained on 2000-2020, tested on 2021-2024
- Compared against a "tomorrow = today" baseline

## Results (test years 2021-2024)
- 75 high-flow days: the model caught 48 (172 false alarms), the baseline caught 27 (48 false alarms)

## Run it
Open the notebook in Google Colab and choose Runtime → Run all.

## Limitations
No drainage or tide data. The label is modelled river flow, not recorded street flooding.

## AI tools used
Claude and Gemini
