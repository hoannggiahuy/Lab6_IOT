# Báo cáo ngắn Lab 6 - Computer Vision as IoT Sensor

## 1. Mục tiêu

Lab 6 xây dựng một pipeline thị giác máy tính trong hệ thống AIoT. Camera hoặc ảnh upload được xem như một cảm biến trực quan. Dữ liệu ảnh được đưa qua các bước: stream, snapshot, xử lý ảnh, ghi metadata, sinh event và hiển thị trên dashboard.

## 2. Luồng xử lý chính

```text
Camera / Upload ảnh
→ Frame ảnh
→ Lưu ảnh gốc
→ Xử lý ảnh: resize, grayscale, threshold, edge
→ Ghi metadata vào image_metadata.csv
→ Sinh event vào image_event_log.csv
→ Hiển thị trên dashboard
```

## 3. Kết quả chạy thử

Khi chạy `python run_lab6_demo.py`, chương trình tạo dữ liệu mô phỏng không cần camera thật. Kết quả cần thấy là:

```text
LOCAL_PIPELINE_TEST_PASS
```

Các thư mục và file sinh ra:

- `data/raw_images/`: ảnh gốc.
- `data/processed_images/`: ảnh xử lý bốn bước.
- `data/videos/`: video ngắn.
- `outputs/image_metadata.csv`: metadata ảnh.
- `outputs/image_event_log.csv`: event log.

## 4. Ý nghĩa metadata và event

Metadata mô tả thông tin của ảnh như `image_id`, `device_id`, `timestamp`, `source_type`, kích thước, độ sáng và đường dẫn lưu ảnh. Event mô tả điều có ý nghĩa vận hành sinh ra từ ảnh, ví dụ `IMAGE_PROCESSED`, `LOW_LIGHT`, `VIDEO_RECORDED`, `MOTION_DETECTED` hoặc `NO_SIGNIFICANT_MOTION`.

## 5. Kết luận

Lab 6 chưa tập trung nhận diện vật thể mà tập trung vào đường đi của dữ liệu ảnh trong hệ thống AIoT. Lab này giúp chuẩn bị dữ liệu đầu vào cho Lab 7, nơi mô hình object detection có thể nhận diện vật thể và sinh ra class, confidence, bounding box.
