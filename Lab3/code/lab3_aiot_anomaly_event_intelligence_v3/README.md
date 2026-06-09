# Lab 3 Code - Anomaly Detection va Event Intelligence

Project nay hien thuc pipeline phat hien bat thuong cho chuoi thoi gian IoT, tu dataset public den model, event log va FastAPI deployment.

## Khac gi so voi Lab 2?

- Lab 2 tap trung vao data pipeline: lam sach du lieu, quan sat dataset va tao baseline.
- Lab 3 tap trung vao event pipeline: bien ket qua model thanh `event_type`, `severity`, `decision` va `anomaly_event_log.csv`.

Luon xu ly chinh:

```text
Clean telemetry
-> feature window
-> anomaly model
-> anomaly_score
-> threshold
-> event_type
-> severity
-> alert / safety decision
-> anomaly_event_log.csv
-> API /detect-anomaly
```

## Dataset

Dataset public: Numenta Anomaly Benchmark (NAB)

- File: `ambient_temperature_system_failure.csv`
- Source: https://github.com/numenta/NAB/tree/master/data/realKnownCause
- Raw file: https://raw.githubusercontent.com/numenta/NAB/master/data/realKnownCause/ambient_temperature_system_failure.csv
- Label windows: https://raw.githubusercontent.com/numenta/NAB/master/labels/combined_windows.json

Neu khong co Internet, project dung sample trong `data/`.

## Cau truc

```text
lab3_aiot_anomaly_event_intelligence_v3/
|-- data/
|-- diagrams/
|-- figures/
|-- models/
|-- notebooks/
|-- outputs/
|-- src/
|   |-- app.py
|   |-- download_data.py
|   |-- plot_results.py
|   |-- test_api.py
|   |-- test_api_local.py
|   |-- train_anomaly.py
|   `-- utils.py
|-- requirements.txt
`-- run_all.py
```

## Cai dat

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Chay pipeline

```powershell
python src\download_data.py
python src\train_anomaly.py
python src\plot_results.py
python src\test_api_local.py
```

Hoac chay tong hop:

```powershell
python run_all.py
```

## Chay notebook

```powershell
jupyter notebook notebooks\01_anomaly_detection_event_intelligence.ipynb
```

## Deploy FastAPI

```powershell
uvicorn src.app:app --reload
```

Mo:

```text
http://127.0.0.1:8000/docs
```

Test endpoint khi API dang chay:

```powershell
python src\test_api.py
```

## Checklist hoan thanh

- Notebook chay het khong loi.
- Co `outputs/iforest_metrics.json`.
- Co `outputs/autoencoder_metrics.json`.
- Co `outputs/anomaly_event_log.csv`.
- Co it nhat 2 bieu do trong `figures/`.
- API `/health` tra ve `model_loaded: true`.
- API `/detect-anomaly` tra ve anomaly score, severity va decision.
