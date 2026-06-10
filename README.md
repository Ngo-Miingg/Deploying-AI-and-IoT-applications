# Deploying AI and IoT Applications

Repo nay tong hop cac bai lab cua mon Deploying AI and IoT Applications. Moi lab duoc dat trong mot thu muc rieng de de theo doi, chay lai va nop bai.

## Gioi thieu nhanh

| Lab | Thu muc | Noi dung chinh | Ket qua dau ra |
| --- | --- | --- | --- |
| Lab 2 | [Lab2](Lab2/) | Lam quen public dataset, xu ly du lieu IoT va deploy baseline model | Tai lieu lab va anh ket qua tren Kaggle |
| Lab 3 | [Lab3](Lab3/) | Anomaly Detection va Event Intelligence cho chuoi thoi gian IoT | Model anomaly, event log, FastAPI endpoint `/detect-anomaly` |
| Lab 4 | [Lab4](Lab4/) | Forecasting va Predictive Analytics tren du lieu IoT | Model forecast, forecast log, FastAPI endpoint `/forecast` |
| Lab 5 | [Lab5](Lab5/) | Dong goi multi-model AIoT inference service bang Docker | FastAPI service, Dockerfile, Docker Compose, image classification demo |
| Lab 6 | [Lab6](Lab6/) | Computer Vision as IoT Sensor voi camera stream, motion scoring va YOLO detection | Dashboard realtime, bounding box nguoi/dong vat, event log co cooldown |

## Cach dung repo

1. Mo tung thu muc lab de doc README rieng.
2. Tao virtual environment rieng cho lab co code Python.
3. Cai dependencies bang file `requirements.txt` trong thu muc project cua lab.
4. Chay script/notebook theo huong dan cua tung lab.

Vi du tao moi truong Python:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r path\to\requirements.txt
```

## Cau truc repo

```text
Deploying-AI-and-IoT-applications/
|-- Lab2/
|-- Lab3/
|-- Lab4/
|-- Lab5/
|-- Lab6/
|-- .gitignore
`-- README.md
```

## Ghi chu quan trong

- Cac file archive submission (`.zip`), cache Python, checkpoint notebook va file tam da duoc loai khoi repo.
- File model YOLO (`*.pt`) khong commit len repo; lan dau chay Lab6, Ultralytics se tu tai model theo lua chon tren UI.
- Mot so file model nho, dataset mau, figure va output can thiet duoc giu lai de co the demo/chay lai nhanh.
- Moi lab co README rieng o thu muc goc cua lab; Lab5 da duoc de project truc tiep trong `Lab5/` de mo/chay nhanh hon.
