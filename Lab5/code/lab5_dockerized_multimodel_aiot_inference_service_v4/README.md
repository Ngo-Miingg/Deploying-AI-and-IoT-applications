# Lab 5 V4 Code - Dockerized Multi-Model AIoT Inference Service

Project nay dong goi mot AI inference service cho AIoT bang FastAPI va Docker. Service ho tro hai nhom input: telemetry JSON va anh upload.

## Muc tieu

- Chay AI service local truoc khi dong goi Docker.
- Test endpoint sensor: `/detect-anomaly`, `/forecast`, `/predict-risk`.
- Test endpoint vision: `/classify-image`, `/classify-image-annotated`.
- Test giao dien upload anh: `/classify-image-demo`.
- Build Docker image va chay container bang Docker Compose.
- Quan sat Docker Desktop Images, Containers va Logs.

## Model anh

Project dung SqueezeNet ONNX pretrained ImageNet-1K de demo phan loai anh 1000 class. Model khong duoc commit san de giu repo gon.

Tai model:

```powershell
python scripts\download_vision_model.py
```

Sau khi tai, can co:

```text
models/vision/squeezenet1.1-7.onnx
models/vision/imagenet_classes.txt
```

## Cau truc

```text
lab5_dockerized_multimodel_aiot_inference_service_v4/
|-- app/
|-- docs/
|-- models/
|-- optional_examples/
|-- outputs/
|-- sample_images/
|-- sample_requests/
|-- scripts/
|-- tests/
|-- Dockerfile
|-- docker-compose.yml
|-- requirements.txt
`-- RUN_GUIDE.md
```

## Chay local

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python scripts\download_vision_model.py
uvicorn app.main:app --reload
```

Mo:

```text
http://127.0.0.1:8000/health
http://127.0.0.1:8000/docs
http://127.0.0.1:8000/classify-image-demo
```

## Chay Docker

```powershell
docker build -t lab5-aiot-inference:v4 .
docker compose up --build
```

Dung service:

```powershell
docker compose down
```

## Smoke test

```powershell
python scripts\smoke_test_local.py
```

Ket qua mong doi:

```text
LOCAL_PIPELINE_TEST_PASS
```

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
- Anh `/classify-image-demo` local sau khi upload anh.
- Anh Docker Desktop Images.
- Anh Docker Desktop Containers Running.
- Anh Docker Desktop Logs.
- Anh Swagger `/docs` khi chay container.
- Anh `/classify-image-demo` khi chay container.
- File log trong `outputs/`.
- Bang so sanh chay local va Docker.
