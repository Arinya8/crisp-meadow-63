# Personalized Early-Risk Detector for Chronic Diseases

> **Udbhav'26** (Coding Club, IIT Guwahati, hosted on Ovuge) - Healthcare track. Submissions close Dec 6, 2026, 11:59 PM IST (repo + brief + demo video).
> This repo starts as README + datasets; the build happens here. Framing and dataset links come from the private workspace [Arinya8/udbhav-2026](https://github.com/Arinya8/udbhav-2026) (`healthcare/ps3-chronic-disease-risk-detector`), collected Dec 4.


**Track:** Healthcare  
**Official PDF:** [docs/Problem Statements for Udbhav-2026 hackathon.pdf](https://github.com/Arinya8/udbhav-2026/blob/main/docs/Problem%20Statements%20for%20Udbhav-2026%20hackathon.pdf)  

## Brief (official PDF)

questionnaire (lifestyle, food, history) plus local climate/air quality, risk score for diabetes/hypertension/heart disease, personalized prevention advice, explain key factors.  

## Problem framing (F = PDF fact, A = assumption)

EARLY-RISK DETECTOR FOR CHRONIC DISEASES  
Actors: people with no symptoms yet (F implied), possibly clinicians/health workers (A).  
Trigger: silent build-up over years; detected only after symptoms (F).  
Current workflow: check-ups after symptoms, generic advice (F/A).  
Failure mechanism: lifestyle, food, climate exposure and history are never combined into one early signal (F).  
Frequency: chronic disease is common; user fills the form occasionally (A).  
Consequence: late diagnosis, avoidable complications (F).  
Constraints: simple questionnaire, climate/air-quality input, risk score for common diseases, explanations, personalized advice (F). Data is population survey data, not clinical (A).  
Symptom: late detection. Root cause: no cheap, personal early screening that uses habits and environment (A).  
Problem statement: "From a short questionnaire plus local heat/air quality, output a risk score for diabetes, hypertension and heart disease with the top factors, and show it ranks risk better than a no-model baseline on held-out data (e.g. AUC above 0.7)."  
Evidence: AUC/recall on held-out survey data, calibration, factor explanations that match known risk factors.  
Out of scope: diagnosis, treatment, wearable integration, medical claims. Show a "not medical advice" note.  

## Datasets (links verified Dec 4, ~12:40 AM IST)

PS1 Chronic-disease risk  
- CDC Diabetes Health Indicators (from BRFSS): ~253k rows, 21 features, CC BY 4.0 (recall). https://archive.ics.uci.edu/dataset/891/cdc+diabetes+health+indicators
- BRFSS annual survey, ~400k rows/yr, public domain: https://www.cdc.gov/brfss/annual_data/annual_data.htm
- NHANES (labs, diet, BP): https://wwwn.cdc.gov/nchs/nhanes/
- UCI Heart Disease: small (~900 rows) but classic: https://archive.ics.uci.edu/dataset/45/heart+disease
- Climate/air: India air quality 2015-2020, city-day CPCB data, Kaggle (~30k rows, recall): https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india . Live heat/air-quality API, free, no key, non-commercial: https://open-meteo.com/en/docs/air-quality-api

## Alternative datasets (links verified Dec 4, ~12:44 AM IST)

Chronic risk:  
- Diabetes 130-US Hospitals (100k encounters) https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008
- NHANES age-prediction subset (small, clean) https://archive.ics.uci.edu/dataset/887/national+health+and+nutrition+health+survey+2013-2014+(nhanes)+age+prediction+subset
- Stroke prediction (5k) https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset ; Chronic kidney disease https://www.kaggle.com/datasets/mansoordaku/ckdisease
- Climate/air by location: NASA POWER (free temp/humidity API, any lat/lon) https://power.larc.nasa.gov/data-access-viewer/ ; OpenAQ (global air quality, incl. India) https://openaq.org/ ; Copernicus CDS (ERA5, needs free account) https://cds.climate.copernicus.eu/

## Phase-2 feature ideas (not in the PDF; keep core PDF requirements intact)

Chronic risk  
- Rolling "what-if" sliders (reduce sugar, add 30 min walk) showing risk change
- SHAP-style per-factor bars
- Auto-fetch heat/air quality from city name (NASA POWER/OpenAQ)
- Printable prevention plan (PDF) and a trend over repeated check-ins

