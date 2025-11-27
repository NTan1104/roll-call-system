# Hệ thống điểm danh bằng mã vạch thẻ sinh viên

Ứng dụng Flask cho phép:

- Tải danh sách sinh viên từ Excel (.xls) và lưu vào bộ nhớ.
- Lưu trạng thái điểm danh vào SQLite.
- Quét ảnh thẻ sinh viên, phát hiện vùng mã vạch (YOLO) và giải mã barcode (pyzbar) để đối chiếu MSSV.
- Xuất báo cáo điểm danh ra Excel (.xlsx).

## 1) Kiến trúc nhanh

- Backend: Flask (app.py).
- Lưu trữ: SQLite (data/attendance.db).
- Xử lý file: pandas (đọc .xls), openpyxl (ghi .xlsx).
- Thị giác máy tính:
  - YOLO (ultralytics) phát hiện vùng barcode trên ảnh.
  - pyzbar giải mã barcode trong vùng được cắt ra.

Endpoints chính:

- GET /                   → Trang giao diện đơn giản.
- POST /upload_excel      → Tải file Excel danh sách SV (.xls).
- GET  /get_students      → Trả JSON danh sách + trạng thái.
- POST /mark_attendance   → Ghi điểm danh theo MSSV.
- GET  /get_stats         → Thống kê số lượng.
- GET  /export_full       → Tải báo cáo điểm danh (.xlsx).
- POST /reset_data        → Xóa dữ liệu.
- POST /scan              → Nhận ảnh, phát hiện/giải mã barcode, trả MSSV.

## 2) Yêu cầu hệ thống

- Windows 64-bit, Python 3.9–3.11 (khuyến nghị dùng Conda).
- Môi trường mạng để cài gói.
- Tệp mô hình YOLO: my_model.pt (đặt cạnh app.py).

Lưu ý Excel:

- File .xls với header ở dòng 13 (tức header=12 trong pandas).
- Cột tối thiểu: STT, MSSV, Ho_dem, Ten, Gioi_tinh, Ngay_sinh.
- ![1764263856952](image/README/1764263856952.png)

## 3) Cài đặt

Tạo môi trường (Conda, Windows) hoặc không:

```powershell
conda create -n roll_call_system python=3.10 -y
conda activate roll_call_system
```

Cài gói Python. Do cần đọc .xls bằng pandas + xlrd cũ:

```powershell
pip install -r requirements.txt
```

## 4) Chạy ứng dụng

```powershell
python app.py
```

Mặc định chạy tại http://127.0.0.1:5000/

## 5) Sử dụng

1) Tải danh sách sinh viên

- Mở trang chủ (/) → chọn file .xls → Upload.
- Ứng dụng đọc dữ liệu bắt đầu từ dòng 13 (header=12), các cột sẽ được map:
  STT, MSSV, Ho_dem, Ten, Gioi_tinh, Ngay_sinh.
- Dữ liệu lưu trong bộ nhớ (student_data) và DB chỉ lưu MSSV đã điểm danh.

2) Quét ảnh để điểm danh

- Gửi POST /scan với form-data: image=@<đường-dẫn-ảnh>
  Ví dụ (PowerShell/curl):
  ```powershell
  curl -F "image=@D:\path\to\card.jpg" http://127.0.0.1:5000/scan
  ```
- Luồng xử lý:
  - YOLO phát hiện vùng barcode → cắt ROI → pyzbar.decode → lấy chuỗi số MSSV.
  - Đối chiếu với danh sách đã tải từ Excel.
- Phản hồi mẫu:
  - {"status":"present","student_id":"22646851","name":"Họ Tên"}  → Có trong danh sách.
  - {"status":"not_found","student_id":"..."}                     → Barcode đọc được nhưng không có trong danh sách.
  - {"status":"no_barcode"}                                      → Không tìm thấy barcode trong ảnh.

3) Xem dữ liệu

- GET /get_students → JSON danh sách + trạng thái + thời gian.
- GET /get_stats     → JSON thống kê.

4) Ghi điểm danh thủ công

- POST /mark_attendance với JSON: {"mssv":"22646851"}.
- Thời gian được lưu và trả về theo định dạng dd/MM/yyyy HH:mm:ss.

5) Xuất báo cáo

- GET /export_full  → Tải file danh_sach_diem_danh.xlsx.

6) Reset dữ liệu

- POST /reset_data  → Xóa attendance trong DB và xóa file Excel gốc (nếu có).

## 6) Ghi chú quan trọng

- Chỉ nên upload .xls khi đang dùng pandas==2.3.3+ xlrd==2.0.2
- Nếu muốn hỗ trợ .xlsx, cần sửa app.py để đọc bằng engine="openpyxl".
- pyzbar trên Windows bắt buộc có libzbar-64.dll và libiconv.dll. Nếu lỗi “Could not find module 'libzbar-64.dll'”:
  - Kiểm tra lại vị trí DLL, đúng kiến trúc (64-bit) và thêm os.add_dll_directory nếu cần.
- Thư mục data phải tồn tại trước khi chạy để SQLite tạo file DB.
- Route /start_camera không có trong app.py. Nếu frontend gọi route đó sẽ nhận 404.

## 7) Kiểm thử nhanh

- Sau khi Upload Excel:
  ```powershell
  curl http://127.0.0.1:5000/get_stats
  curl http://127.0.0.1:5000/get_students
  ```
- Quét ảnh:
  ```powershell
  curl -F "image=@D:\test\card.jpg" http://127.0.0.1:5000/scan
  ```

## 8) Cấu hình

- CONF_THRESH trong app.py: ngưỡng tin cậy của YOLO khi xác định vùng barcode.
- my_model.pt: mô hình YOLO tùy biến để phát hiện barcode. Nếu chưa có, có thể dùng ảnh cắt tay vùng barcode và gọi thẳng pyzbar.decode lên toàn ảnh (chất lượng có thể kém hơn).

---

Mọi thắc mắc khi cài gói, lỗi đọc Excel (.xls) hay lỗi DLL của pyzbar/ZBar, hãy kiểm tra lại “Ghi chú quan trọng” và phần cài đặDLL.

## 9) Video demo

![Demo](demo.gif)
