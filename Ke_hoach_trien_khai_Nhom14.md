# KẾ HOẠCH TRIỂN KHAI DỰ ÁN KHDL - NHÓM 14
**Đề tài:** Phân cụm bộ dữ liệu việc làm Việt Nam (TINIX)

> **Quy ước trạng thái:**
> - [ ] : Chưa hoàn thành
> - [~] : Đang làm (In progress)
> - [x] : Đã hoàn thành (Done)

---

## GIAI ĐOẠN 1: KHỞI TẠO & THU THẬP DỮ LIỆU (SETUP & DATA COLLECTION)
- [x] Tạo thư mục theo chuẩn quy chế: `14 - Phan cum du lieu viec lam Viet Nam` (hoặc tên tương tự theo đề tài).
- [x] Tải toàn bộ dataset từ HuggingFace (`tinixai/vietnamese-job-descriptions`).
- [x] Phân chia ngẫu nhiên dữ liệu ban đầu thành 90% Train và 10% Test.
- [x] Export 2 file thô vào thư mục bài nộp: `raw_data_train.csv` và `raw_data_test.csv`.

## GIAI ĐOẠN 2: LÀM SẠCH VÀ TIỀN XỬ LÝ (DATA CLEANING)
- [x] Lọc bỏ các dòng chứa giá trị lương không hợp lệ ("Thỏa thuận", "Đang cập nhật", "0 VND",...).
- [x] Xử lý cột `salary`: 
  - Tách số và quy đổi đơn vị (VND, USD -> Triệu VNĐ).
  - Tính trung bình cộng của các khoảng lương (VD: 20-30 -> 25) để thành Lương kỳ vọng.
- [x] Lưu các file dữ liệu sạch: `clean_data_train.csv` và `clean_data_test.csv`.
*(Lưu ý: Mọi code của giai đoạn 1, 2, 3 và 4 sẽ nằm trong file `training.ipynb`)*

## GIAI ĐOẠN 3: TRÍCH XUẤT ĐẶC TRƯNG VĂN BẢN (FEATURE ENGINEERING)
- [x] Tổng hợp đặc trưng: Tạo cột mới bằng cách **ghép (concatenate) 3 cột: `job_title` + `job_description` + `requirements`** (Theo đề xuất của AI để đủ context mà vẫn tránh nhiễu từ phần phúc lợi chung chung).
- [x] Làm sạch văn bản (NLP Tiếng Việt): Hạ chữ thường, loại bỏ dấu câu, loại bỏ Stopword Tiếng Việt,...
- [x] Biến đổi văn bản thành Vector toán học sử dụng phương pháp **TF-IDF**.
- [x] (Tùy chọn) Giảm chiều dữ liệu (SVD / PCA) để tăng tốc độ tính toán cho mô hình.
- [x] Trực quan hoá sự phân bố dữ liệu (lương, ngành nghề) của tập Train và Test để kiểm tra Data Shift (kết quả dùng cho Báo cáo phần 2.2).

## GIAI ĐOẠN 4: HUẤN LUYỆN MÔ HÌNH PHÂN CỤM (MODELING)
- [x] Khởi tạo mô hình phân cụm (MiniBatch K-Means).
- [x] Thử nghiệm với nhiều số lượng cụm (K = 5, 10, 15, 20...) và trực quan hoá bằng biểu đồ *Elbow Method* hoặc *Silhouette Score* để chọn số cụm tối ưu.
- [x] Trích xuất các **Top Keywords (Từ khóa quan trọng nhất)** của từng cụm dựa vào trọng số TF-IDF.
- [x] Dựa vào từ khóa và mức lương trung bình của cụm -> Chuyên gia (Người) tự **gán Nhãn** cho mỗi cụm (VD: "Tuyển dụng IT cấp trung", "Bán hàng lương cơ bản",...).

## GIAI ĐOẠN 5: KIỂM THỬ VÀ DEMO KẾT QUẢ (TESTING & DEMO)
- [x] Áp dụng bộ biến đổi TF-IDF và Mô hình K-Means đã huấn luyện lên tập Test (10%).
- [x] Viết đoạn code bốc ngẫu nhiên **10 mẫu từ tập Test**.
- [x] Hiển thị một DataFrame dễ nhìn thể hiện: [Tên Job] | [Từ khóa] | [Cụm dự đoán] | [Nhãn cụm] (Code nằm trong file `testing.ipynb`).

## GIAI ĐOẠN 6: BÁO CÁO VÀ TÀI LIỆU (REPORTING & DOCUMENTATION)
- [ ] File `README.md`: Hướng dẫn cài đặt thư viện (`pip install ...`) và thứ tự chạy file.
- [ ] File Báo cáo `.docx -> .pdf`: Bám sát vào 6 mục đúng định dạng của giáo viên (tổng hợp 15-20 trang, hình ảnh biểu đồ rõ nét, không chèn source code).
- [ ] File Slide `.pdf` (Presentation): Rút trích các insights dữ liệu, hình ảnh cụm, và bảng 10 mẫu test để thuyết trình trong 15 phút.

## GIAI ĐOẠN 7: ĐÓNG GÓI BÀI TẬP VÀ KIỂM TRA CHÉO (FINAL CHECK)
- [ ] Kiểm tra tổng quát cấu trúc thư mục đúng chuẩn: `14 - Phan cum du lieu viec lam Viet Nam`.
- [ ] Kiểm tra lỗi rò rỉ dữ liệu (Data Leakage) giữa Train và Test.
- [ ] Đối chiếu PDF với bản Word (ko lỗi bookmark / mục lục).
- [ ] Nén thư mục vào file Zip (nếu được phép) và chờ Link nộp bài trên MS Teams lúc 21h ngày 26/5/2026.