# Lab 5 - Dockerized Multi-Model AIoT Inference Service

Lab 5 dong goi cac chuc nang inference AIoT thanh mot FastAPI service co the chay local hoac bang Docker. Service ho tro input telemetry JSON va anh upload, giup minh hoa cach dua nhieu model vao mot ung dung trien khai.

## Muc tieu

- Chay AI inference service local bang FastAPI.
- Test cac endpoint sensor: `/detect-anomaly`, `/forecast`, `/predict-risk`.
- Test endpoint anh: `/classify-image`, `/classify-image-annotated`.
- Build Docker image va chay container.
- Quan sat container, logs va output khi chay bang Docker Compose.

## Thu muc quan trong

```text
Lab5/
`-- code/
    `-- lab5_dockerized_multimodel_aiot_inference_service_v4/
        |-- app/
        |-- docs/
        |-- sample_requests/
        |-- sample_images/
        |-- scripts/
        |-- tests/
        |-- Dockerfile
        |-- docker-compose.yml
        `-- README.md
```

## Chay nhanh local

```powershell
cd Lab5\code\lab5_dockerized_multimodel_aiot_inference_service_v4
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python scripts\download_vision_model.py
uvicorn app.main:app --reload
```

Mo cac URL:

```text
http://127.0.0.1:8000/health
http://127.0.0.1:8000/docs
http://127.0.0.1:8000/classify-image-demo
```

## Chay bang Docker

```powershell
docker build -t lab5-aiot-inference:v4 .
docker compose up --build
```

Dung service:

```powershell
docker compose down
```

## Ket qua can thay

- `/health` tra ve trang thai service.
- Swagger UI hien thi day du endpoint sensor va vision.
- Upload anh tai `/classify-image-demo` co ket qua phan loai.
- Docker Desktop hien image/container/logs khi service dang chay.
- `outputs/` ghi lai log inference.

Doc huong dan chi tiet trong [README code](code/lab5_dockerized_multimodel_aiot_inference_service_v4/README.md).
