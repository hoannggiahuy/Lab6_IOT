# Lab 6 - Computer Vision as IoT Sensor

Lab này đưa camera/ảnh vào hệ thống AIoT như một cảm biến trực quan. Mục tiêu là chạy được live stream, chụp ảnh, ghi video, phát hiện chuyển động, xử lý ảnh cơ bản, ghi metadata, sinh event và quan sát trên dashboard HTML.

## 1. Cấu trúc project

```text
lab6_cv_as_iot_sensor/
├─ app.py                         # Backend FastAPI: stream, snapshot, video, motion, preprocess, metadata, event
├─ index.html                     # Dashboard web
├─ run_lab6_demo.py               # Chạy thử nhanh không cần camera thật
├─ requirements.txt               # Thư viện cần cài
├─ data/
│  ├─ raw_images/                 # Ảnh gốc
│  ├─ processed_images/           # Ảnh xử lý 4 bước
│  └─ videos/                     # Video ngắn
├─ outputs/
│  ├─ image_metadata.csv          # Metadata ảnh
│  └─ image_event_log.csv         # Event log
└─ docs/
   ├─ CAU_HOI_HIEU_BAN_CHAT.md
   ├─ CHECKLIST_NOP_BAI.md
   ├─ HUONG_DAN_CHAY_VA_QUAN_SAT.md
   ├─ PHAN_TICH_CODE_LAB6.md
   └─ RUBRIC_LAB6.md
```

## 2. Cài môi trường

### Windows PowerShell

```powershell
cd lab6_cv_as_iot_sensor
python -m venv .venv
.\.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Nếu PowerShell báo lỗi `running scripts is disabled`, chạy tạm thời:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\activate
```

### macOS / Linux / WSL

```bash
cd lab6_cv_as_iot_sensor
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 3. Chạy thử không cần camera

```bash
python run_lab6_demo.py
```

Kết quả đúng cần thấy:

```text
LOCAL_PIPELINE_TEST_PASS
```

Sau đó kiểm tra:

```text
RUN_TEST_LOG.txt
data/raw_images/
data/processed_images/
data/videos/
outputs/image_metadata.csv
outputs/image_event_log.csv
```

## 4. Chạy dashboard

```bash
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

Mở trình duyệt:

```text
http://127.0.0.1:8000/
```

Có thể mở tài liệu API:

```text
http://127.0.0.1:8000/docs
```

## 5. Cách thao tác trên dashboard

1. Nhập `0` ở ô `Camera source` nếu dùng camera laptop.
2. Bấm **Bật stream** để xem live camera.
3. Bấm **Chụp snapshot** để lưu ảnh gốc và ảnh xử lý.
4. Bấm **Ghi video 5s** để tạo video trong `data/videos/`.
5. Bấm **Phát hiện chuyển động và chụp ảnh** để tạo event motion.
6. Có thể dùng **Upload ảnh có sẵn** nếu không dùng camera.
7. Quan sát bảng metadata và event log trên dashboard.

Nếu không có camera, chương trình tự dùng **SIMULATED CAMERA STREAM**, nên bài lab vẫn chạy được.

## 6. Sản phẩm nộp bài

- Ảnh chụp dashboard tại `http://127.0.0.1:8000/`.
- Ảnh chụp live stream hoặc stream mô phỏng.
- Ảnh chụp snapshot/upload ảnh và ảnh xử lý bốn bước.
- File `outputs/image_metadata.csv`.
- File `outputs/image_event_log.csv`.
- Ít nhất một ảnh trong `data/raw_images/`.
- Ít nhất một ảnh trong `data/processed_images/`.
- Video ngắn trong `data/videos/` nếu chức năng ghi video chạy được.
- Báo cáo ngắn trong `docs/CAU_HOI_HIEU_BAN_CHAT.md`.
