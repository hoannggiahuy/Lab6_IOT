# Câu hỏi hiểu bản chất Lab 6

## 1. Vì sao camera có thể được xem là một cảm biến trong hệ thống AIoT?

Camera có thể được xem là một cảm biến vì nó thu nhận dữ liệu từ môi trường thực tế. Thay vì đo một giá trị số như nhiệt độ hoặc độ ẩm, camera thu nhận hình ảnh hoặc chuỗi frame video. Từ ảnh đó, hệ thống có thể phân tích để tạo ra thông tin vận hành như có chuyển động, ảnh quá tối, có người đi qua hoặc có sự kiện bất thường.

## 2. Ảnh khác telemetry số ở những điểm nào?

Telemetry số thường là dữ liệu dạng bảng hoặc chuỗi thời gian, ví dụ nhiệt độ = 32°C, độ ẩm = 70%. Ảnh là dữ liệu không cấu trúc, gồm rất nhiều pixel. Một ảnh chứa nhiều thông tin hơn nhưng cũng nặng hơn, khó xử lý hơn và cần các bước tiền xử lý như resize, grayscale, threshold hoặc edge trước khi phân tích.

## 3. Vì sao cần lưu metadata cho mỗi ảnh?

Metadata giúp hệ thống biết thông tin mô tả của ảnh, ví dụ ảnh được chụp lúc nào, từ camera nào, kích thước bao nhiêu, độ sáng thế nào, đường dẫn ảnh gốc và ảnh xử lý ở đâu. Nhờ metadata, hệ thống có thể quản lý, tra cứu và kiểm tra lại dữ liệu ảnh dễ hơn.

## 4. Vì sao không nên chỉ lưu ảnh mà không ghi `device_id` và `timestamp`?

Nếu chỉ lưu ảnh mà không có `device_id` và `timestamp`, ta sẽ không biết ảnh đó đến từ camera nào và được chụp vào thời điểm nào. Khi có sự cố hoặc cần phân tích lịch sử, hệ thống sẽ rất khó truy vết. Trong hệ thống AIoT, thời gian và nguồn thiết bị là hai thông tin quan trọng để biến ảnh thành dữ liệu có ý nghĩa.

## 5. Resize, grayscale, threshold và edge làm thay đổi ảnh như thế nào?

- Resize: thay đổi kích thước ảnh để giảm dung lượng và chuẩn hóa đầu vào.
- Grayscale: chuyển ảnh màu thành ảnh xám để giảm số kênh màu và dễ xử lý hơn.
- Threshold: chuyển ảnh xám thành ảnh nhị phân đen/trắng, giúp tách vùng sáng và vùng tối.
- Edge: phát hiện đường biên/cạnh của vật thể trong ảnh, thường dùng thuật toán Canny.

## 6. Motion capture có phải object detection không? Vì sao?

Motion capture không phải object detection. Motion capture chỉ so sánh sự khác nhau giữa các frame để biết có chuyển động hay không. Nó không biết vật thể đang chuyển động là người, xe, con vật hay đồ vật. Object detection thì cần mô hình AI để nhận diện loại vật thể và thường trả về class, confidence và bounding box.

## 7. Khi camera quá tối, event nào nên được sinh ra?

Khi camera quá tối, hệ thống nên sinh event `LOW_LIGHT`. Event này cảnh báo rằng ảnh có độ sáng thấp, có thể làm giảm chất lượng quan sát và ảnh hưởng đến kết quả nhận diện ở các bước AI sau này.

## 8. Nếu stream IP camera không truy cập được, hệ thống cần có cơ chế dự phòng nào?

Hệ thống cần có cơ chế stream mô phỏng hoặc fallback frame. Nhờ đó, sinh viên vẫn có thể kiểm tra được pipeline xử lý ảnh, metadata, event log và dashboard ngay cả khi camera thật hoặc IP camera không hoạt động.

## 9. Dashboard giúp kiểm tra pipeline ảnh tốt hơn việc chỉ xem file CSV như thế nào?

Dashboard cho phép quan sát trực quan live stream, ảnh gốc, ảnh xử lý bốn bước, metadata và event log cùng lúc. Nếu chỉ xem CSV, ta chỉ thấy dữ liệu dạng chữ và số, khó biết ảnh thực tế có đúng không, xử lý ảnh có lỗi không hoặc dashboard có nhận được ảnh mới không.

## 10. Lab 6 chuẩn bị dữ liệu gì cho Lab 7 Object Detection?

Lab 6 chuẩn bị ảnh gốc, ảnh đã xử lý, metadata và event log. Đây là nền tảng để Lab 7 tích hợp mô hình AI nhận diện vật thể. Ở Lab 7, ảnh từ Lab 6 có thể được đưa vào mô hình object detection để sinh ra class, confidence, bounding box và visual event chi tiết hơn.
