# Lab 3 - Anomaly Detection va Event Intelligence cho AIoT

Lab 3 xay dung pipeline phat hien bat thuong tren chuoi thoi gian IoT. Bai lab khong chi dung o diem anomaly score, ma tiep tuc bien ket qua model thanh event, severity, decision va API phuc vu trien khai.

## Muc tieu

- Su dung dataset public NAB `ambient_temperature_system_failure.csv`.
- Train va danh gia Isolation Forest cung autoencoder demo.
- Tao `anomaly_event_log.csv` tu ket qua model.
- Deploy model bang FastAPI voi endpoint `/detect-anomaly`.
- Hieu su khac nhau giua test model va deploy model.

## Thu muc quan trong

```text
Lab3/
|-- Lab_3_Anomaly_Detection_Event_Intelligence_AIOT_v3.pdf
|-- code/
|   `-- lab3_aiot_anomaly_event_intelligence_v3/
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
cd Lab3\code\lab3_aiot_anomaly_event_intelligence_v3
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python src\download_data.py
python src\train_anomaly.py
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

- `models/anomaly_model_bundle_iforest_v2.joblib`
- `outputs/iforest_metrics.json`
- `outputs/autoencoder_metrics.json`
- `outputs/anomaly_event_log.csv`
- `figures/anomaly_detection_result.png`
- `figures/anomaly_score_over_time.png`
- API `/health` tra ve `model_loaded: true`
- API `/detect-anomaly` tra ve `anomaly_score`, `is_anomaly`, `event_type`, `severity`, `decision`

Doc huong dan chi tiet trong [README code](code/lab3_aiot_anomaly_event_intelligence_v3/README.md).
