# Lab 5 - Dockerized Multi-Model AIoT Inference Service

Lab 5 dong goi cac chuc nang inference AIoT thanh mot FastAPI service co the chay local hoac bang Docker. Service ho tro input telemetry JSON va anh upload, giup minh hoa cach dua nhieu model vao mot ung dung trien khai.

Project Lab5 duoc dat truc tiep trong thu muc `Lab5/` de mo, chay local va build Docker nhanh hon.

## Muc tieu

- Chay AI inference service local bang FastAPI.
- Test cac endpoint sensor: `/detect-anomaly`, `/forecast`, `/predict-risk`.
- Test endpoint anh: `/classify-image`, `/classify-image-annotated`.
- Test giao dien tong hop 3 nhom inference: `/demo`.
- Test giao dien upload anh: `/classify-image-demo`.
- Build Docker image va chay container.
- Quan sat Docker Desktop Images, Containers va Logs.
- So sanh cach chay local va cach chay bang Docker.

## Cau truc thu muc

```text
Lab5/
|-- app/
|-- docs/
|-- models/
|   `-- vision/
|-- optional_examples/
|-- outputs/
|-- sample_images/
|-- sample_requests/
|-- scripts/
|-- tests/
|-- .dockerignore
|-- Dockerfile
|-- docker-compose.yml
|-- requirements.txt
|-- RUN_GUIDE.md
|-- RUN_TEST_LOG.txt
`-- README.md
```

## Model anh

Project dung SqueezeNet ONNX pretrained ImageNet-1K de demo phan loai anh 1000 class. Model khong duoc commit san de giu repo gon.

Tai model:

```powershell
cd Lab5
python scripts\download_vision_model.py
```

Sau khi tai, can co:

```text
models/vision/squeezenet1.1-7.onnx
models/vision/imagenet_classes.txt
```

## Chay nhanh local

```powershell
cd Lab5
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
http://127.0.0.1:8000/demo
http://127.0.0.1:8000/classify-image-demo
```

## Giao dien demo truc quan

Mo:

```text
http://127.0.0.1:8000/demo
```

Trang nay dung de demo ca 3 nhom inference trong cung mot UI:

- `Telemetry anomaly detection`: goi `/detect-anomaly`, tra `anomaly_score`, `severity`, `decision`.
- `Forecast and risk recommendation`: goi `/forecast` va `/predict-risk`, tra `predicted_value`, `risk_level`, `recommendation`.
- `Image classification`: goi `/classify-image`, tra top-k class va confidence.

Khi demo truoc giang vien, nen mo `/demo` de cho thay service nay khong chi co phan upload anh, ma la multi-model AIoT inference service gom telemetry JSON va image upload.

## Chay bang Docker

```powershell
cd Lab5
docker build -t lab5-aiot-inference:v4 .
docker compose up --build
```

Dung service:

```powershell
docker compose down
```

## Smoke test

```powershell
cd Lab5
python scripts\smoke_test_local.py
```

Ket qua mong doi:

```text
LOCAL_PIPELINE_TEST_PASS
```

## Ket qua can thay

- `/health` tra ve trang thai service.
- Swagger UI hien thi day du endpoint sensor va vision.
- `/demo` test duoc anomaly, forecast/risk va image classification tren cung mot trang.
- Upload anh tai `/classify-image-demo` co ket qua phan loai.
- Docker Desktop hien image/container/logs khi service dang chay.
- `outputs/` ghi lai log inference.

## Tai lieu bo sung

- `RUN_GUIDE.md`
- `docs/HUONG_DAN_CHAY_VA_QUAN_SAT.md`
- `docs/DUONG_DI_MODEL_TRONG_THUC_TE.md`
- `docs/docker_environment_comparison.md`
- `docs/docker_desktop_gui_beginner.md`
- `docs/docker_ubuntu_engine_beginner.md`
- `docs/model_formats_for_students.md`
- `docs/submission_checklist_v4.md`

## San pham can nop

- Anh `/health` local.
- Anh `/demo` local sau khi test 3 nhom inference.
- Anh `/classify-image-demo` local sau khi upload anh.
- Anh Docker Desktop Images.
- Anh Docker Desktop Containers Running.
- Anh Docker Desktop Logs.
- Anh Swagger `/docs` khi chay container.
- Anh `/demo` khi chay container.
- Anh `/classify-image-demo` khi chay container.
- File log trong `outputs/`.
- Bang so sanh chay local va Docker.
