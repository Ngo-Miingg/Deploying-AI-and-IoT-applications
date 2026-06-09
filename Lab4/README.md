# Lab 4 - Forecasting va Predictive Analytics cho du lieu IoT

Lab 4 chuyen tu cau hoi "he thong co bat thuong khong?" sang cau hoi "gia tri sap toi co the la bao nhieu va rui ro van hanh la gi?". Bai lab xay dung pipeline forecasting tu feature thoi gian, model du bao, log ket qua va API `/forecast`.

## Muc tieu

- Su dung dataset UCI Appliances Energy Prediction.
- Tao lag feature va rolling feature cho chuoi thoi gian.
- Train baseline forecasting, machine-learning model va advanced boosting demo.
- Tao `forecast_log.csv` voi risk level va recommendation.
- Deploy FastAPI endpoint `/forecast`.

## Thu muc quan trong

```text
Lab4/
|-- Lab4_extracted.txt
|-- code/
|   `-- lab4_aiot_forecasting_predictive_analytics_uci_appliances/
|       |-- src/
|       |-- data/
|       |-- models/
|       |-- outputs/
|       |-- figures/
|       |-- notebooks/
|       `-- README.md
`-- submission_package/
```

## Chay nhanh

```powershell
cd Lab4\code\lab4_aiot_forecasting_predictive_analytics_uci_appliances
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python src\download_data.py
python src\train_forecast.py
python src\plot_results.py
python src\test_api_local.py
```

Chay API:

```powershell
uvicorn src.app:app --reload
```

Mo Swagger UI tai:

```text
http://127.0.0.1:8000/docs
```

## Ket qua can thay

- `models/forecast_model_bundle_v1.joblib`
- `outputs/forecast_metrics.json`
- `outputs/forecast_test_predictions.csv`
- `outputs/forecast_log.csv`
- `figures/forecast_vs_actual.png`
- `figures/forecast_error_over_time.png`
- `figures/model_comparison_mae.png`
- API `/forecast` tra ve `predicted_value`, `risk_level`, `recommendation`, `safety_note`

Doc huong dan chi tiet trong [README code](code/lab4_aiot_forecasting_predictive_analytics_uci_appliances/README.md).
