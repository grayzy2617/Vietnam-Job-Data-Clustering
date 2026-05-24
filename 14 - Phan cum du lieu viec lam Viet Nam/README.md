# ĐỒ ÁN CUỐI KỲ MÔN KHOA HỌC DỮ LIỆU
**Nhóm 14**
**Đề tài:** Phân cụm bộ dữ liệu việc làm Việt Nam (Vietnamese Job Descriptions)

## 1. Cấu trúc thư mục
Đồ án được tổ chức theo đúng quy chế môn học:
```text
14 - Phan cum du lieu viec lam Viet Nam/
│
├── data/
│   ├── raw_data_train.csv     # 90% dữ liệu gốc (HuggingFace)
│   ├── raw_data_test.csv      # 10% dữ liệu gốc để test
│   ├── clean_data_train.csv   # Dữ liệu train đã làm sạch
│   └── clean_data_test.csv    # Dữ liệu test đã làm sạch
│
├── models/
│   ├── tfidf_vectorizer.pkl   # Mô hình TF-IDF NLP ngôn ngữ tự nhiên
│   └── kmeans_model.pkl       # Mô hình phân cụm MiniBatch KMeans
│
├── training.ipynb             # Notebook huấn luyện (Data split, Clean, EDA, NLP, Train)
├── testing.ipynb              # Notebook kiểm thử (Load Test data & đánh giá 10 mẫu model)
├── demo_10_samples.html       # Bảng kết quả phân loại 10 mẫu ngẫu nhiên
└── README.md                  # Hướng dẫn chạy code
```
*(Lưu ý: Các thư mục `data/` và `models/` nếu chưa có thì các script sẽ tự động lấy dữ liệu trên cùng thư mục gốc).*

## 2. Hướng dẫn cài đặt thư viện
Yêu cầu hệ thống: Python 3.8 trở lên.
Mở Terminal tại thư mục này và chạy các lệnh sau:
```bash
pip install pandas
pip install scikit-learn
pip install datasets
pip install matplotlib
pip install seaborn
pip install joblib
```

## 3. Thứ tự thực thi mã nguồn
Để tái tạo lại kết quả của dự án, vui lòng chạy các file theo thứ tự sau:

**Bước 1: Chạy `training.ipynb` (Dùng VS Code hoặc Jupyter Notebook)**
- File này sẽ tự động tải dataset `tinixai/vietnamese-job-descriptions` từ HuggingFace (~588k dòng).
- Bóc tách 90% Train và 10% Test để chống Data Leakage.
- Làm sạch cột mức lương (Regex), chuyển tiền tệ sang `Triệu VNĐ/tháng`.
- Tiền xử lý NLP (Hợp nhất tiêu đề, mô tả, yêu cầu) bằng `TF-IDF`.
- Huấn luyện `MiniBatchKMeans` với số cụm `k=8`, trích xuất các Keywords quan trọng.
- Export các file model `*.pkl` và data làm sạch `*.csv`.

**Bước 2: Chạy `testing.ipynb`**
- File này load model `*.pkl` mà tập `training.ipynb` vừa tạo ra.
- Load `clean_data_test.csv`.
- Gán nhãn thủ công dựa trên phân tích từ khoá.
- Trích xuất ngẫu nhiên 10 mẫu, chạy hàm `predict()`.
- Hiển thị DataFrame trực quan và xuất ra `demo_10_samples.html`.

## 4. Ghi chú về thuật toán
Đề tài sử dụng `MiniBatchKMeans` thay cho `KMeans` truyền thống nhằm xử lý linh hoạt tập Big Data Text cực lớn (>500.000 dòng) mà không gây tràn bộ nhớ RAM (Out-of-Memory), đồng thời bảo đảm tính hội tụ để gom nhóm ngữ nghĩa của thông tin tuyển dụng thực tế.
