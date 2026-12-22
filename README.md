# Assam Flood Early Warning System

Predicts the chance of a flood starting in the next 24 hours at 5 river stations in Assam
(Guwahati, Dibrugarh, Jorhat, Tezpur, Silchar) using XGBoost.

- Live river levels: CWC Flood Forecast System (ffs.india-water.gov.in)
- Live weather: Open-Meteo
- Dashboard: Streamlit

## Run
```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```
The trained model is included, so just run `streamlit run app/app.py`.
(Notebooks 01 → 04 are only needed to retrain.)

The app shows live data only and needs internet from inside India (the CWC portal does not answer from abroad).# flood_detector_assam
