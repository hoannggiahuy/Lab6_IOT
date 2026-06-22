# 📷 LAB 6: Computer Vision as IoT Sensor

## 1. Giới thiệu & Mục tiêu

Lab 6 đưa camera và hình ảnh vào hệ thống AIoT dưới vai trò là một **Cảm biến trực quan (Visual Sensor)**. Thay vì chỉ nhận các thông số nhiệt độ/độ ẩm thông thường, hệ thống giờ đây có năng lực "nhìn" và trích xuất dữ liệu từ môi trường xung quanh.

**Mục tiêu của hệ thống:**
* Xử lý luồng hình ảnh trực tiếp (Live stream).
* Chụp ảnh tự động (Snapshot) và ghi hình (Video recording).
* Phát hiện chuyển động (Motion detection).
* Thực hiện tiền xử lý ảnh cơ bản (Image preprocessing).
* Trích xuất và ghi nhận siêu dữ liệu (Metadata logging).
* Sinh các sự kiện cảnh báo (Event generation) từ dữ liệu hình ảnh.
* Giám sát toàn bộ luồng trực quan thông qua Web Dashboard (HTML).

---

## 2. Cấu trúc Mã nguồn (Directory Tree)

Hệ thống được thiết kế tối giản nhưng bao quát toàn bộ pipeline xử lý thị giác máy tính:

```text
lab6_cv_iot_sensor/
├── app.py              # Backend FastAPI: Quản lý stream, snapshot, video, phát hiện chuyển động, tiền xử lý, metadata và event.
├── index.html          # Giao diện Web Dashboard: Hiển thị stream, upload ảnh, và bảng giám sát metadata/event.
├── run_lab6_demo.py    # Kịch bản chạy thử nghiệm nhanh: Giả lập môi trường mà không cần kết nối phần cứng camera thật.
└── requirements.txt    # Danh sách các thư viện phụ thuộc.
3. Hướng dẫn Khởi chạy (Quick Start)
Thực hiện các lệnh sau trên terminal để khởi tạo môi trường và chạy dự án:

Bước 1: Khởi tạo và kích hoạt môi trường ảo

Bash
python -m venv .venv

# Đối với Windows:
.venv\Scripts\activate

# Đối với macOS/Linux/WSL:
source .venv/bin/activate
Bước 2: Cài đặt thư viện

Bash
pip install -r requirements.txt
Bước 3: Chạy script mô phỏng camera và khởi động Server

Bash
python run_lab6_demo.py
uvicorn app:app --reload --host 0.0.0.0 --port 8000
Bước 4: Truy cập Giao diện Giám sát
Mở trình duyệt web và truy cập vào các đường dẫn sau:

Dashboard Giám sát: http://127.0.0.1:8000/

Tài liệu API (Swagger UI): http://127.0.0.1:8000/docs

4. Dữ liệu Đầu ra & Giám sát (Outputs to Observe)
Sau khi hệ thống vận hành và bạn tương tác trên Dashboard (upload ảnh, bật/tắt luồng live stream), hãy kiểm tra không gian làm việc. Các thư mục và tệp sau sẽ tự động được sinh ra để lưu vết hệ thống:

📂 Lưu trữ hình ảnh & video
data/raw_images/: Lưu trữ các ảnh gốc thu thập từ thao tác upload, snapshot hoặc trigger từ chuyển động.

data/processed_images/: Lưu trữ các hình ảnh đã qua tổng hợp 4 bước tiền xử lý (grayscale, blur, v.v.).

data/videos/: Chứa các đoạn video clip ngắn được ghi lại từ phần cứng camera hoặc luồng stream mô phỏng.

📄 Nhật ký Hệ thống (Logs)
outputs/image_metadata.csv: Bảng lưu trữ siêu dữ liệu của hình ảnh (kích thước, định dạng, dung lượng, thời gian tạo).

outputs/image_event_log.csv: Bảng lưu vết các sự kiện (events) được sinh ra từ việc phân tích hình ảnh/camera (ví dụ: phát hiện có chuyển động).

🌐 Dashboard Trực quan
Truy cập http://127.0.0.1:8000/ để quan sát toàn cảnh: Live stream, đối chiếu ảnh gốc - ảnh xử lý, và theo dõi trực tiếp bảng sự kiện/metadata được cập nhật liên tục.
