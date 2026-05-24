# TƯ VẤN TỪ GÓC ĐỘ AI ENGINEER (CHIẾN LƯỢC TỐI ƯU & TRADE-OFF)

Chào bạn, dựa trên kinh nghiệm triển khai các bài toán thực tế với dữ liệu lớn và các yêu cầu khắt khe của môi trường học thuật, dưới đây là chiến lược tôi đề xuất cho đồ án này. Trong Machine Learning, không có giải pháp nào là hoàn hảo 100%, mỗi quyết định đều có sự đánh đổi (Trade-off).

## 1. Xử lý cột lương (Salary) - Tiền xử lý dữ liệu
- **Chiến lược đề xuất:** 
  - Regex để bóc tách số liệu: Chuyển đổi "26 - 36 triệu" thành `(26+36)/2 = 31`.
  - Quy đổi tiền tệ: Chuyển ngoại tệ ("4000 usd") sang VNĐ (nhân tỉ giá 25.5) để chuẩn hóa về đơn vị "Triệu VNĐ".
  - Với giá trị "Đang cập nhật" hoặc "Thỏa thuận": **Nên LOẠI BỎ (Drop) thay vì Điền khuyết (Impute).**
- **Trade-off (Sự đánh đổi):**
  - *Nếu Impute (Điền bằng trung vị theo ngành):* Giữ được lượng data khổng lồ, nhưng tạo ra sự "giả tạo" (bias) trong phân phối dữ liệu, dẫn đến cụm bị méo mó. (Đặc biệt mức lương Thỏa thuận thường rơi vào 2 thái cực: Thực tập sinh không lương HOẶC Quản lý cấp cao lương cực khủng, lấy trung bình sẽ sai bét).
  - *Nếu Drop:* Mất một lượng lớn dữ liệu (có thể mất 30-40% dataset). **Tuy nhiên**, với bộ dữ liệu ban đầu >600,000 dòng, dù bỏ đi 50% ta vẫn còn >300,000 dòng. Con số này vượt xa mức >1000 mẫu mà giảng viên yêu cầu, đảm bảo dữ liệu đưa vào mô hình là **hoàn toàn chất lượng và thực tế (Ground Truth chân thực)**.

## 2. Trích xuất đặc trưng (Feature Engineering) cho Văn bản
- **Chiến lược đề xuất:** Sử dụng **TF-IDF** (có loại bỏ Stopwords tiếng Việt) + kết hợp **TruncatedSVD** (Phương pháp LSA) để giảm chiều dữ liệu. 
- **Trade-off:**
  - *TF-IDF vs. Transformers (PhoBERT):* PhoBERT hiểu ngữ nghĩa cực kỳ ấn tượng (hiểu "ReactJS" và "VueJS" đều là frontend). Tuy nhiên, chạy PhoBERT embedding cho >300,000 dòng văn bản dài yêu cầu GPU siêu mạnh và thời gian chạy tính bằng ngày. Trong khi thời gian thi có hạn, máy tính cá nhân sẽ bị tràn RAM.
  - *Sự tối ưu của TF-IDF đối với bài toán này:* Yêu cầu đề bài là *"đưa ra thuộc tính chung (phổ biến) để tự gán nhãn cho cụm"*. TF-IDF giúp ta rất dễ dàng truy xuất ngược lại **các từ khóa quan trọng nhất** của một cụm (nhờ trọng số ma trận), từ đó GÁN NHÃN dễ dàng giải thích trước hội đồng. PhoBERT là một "hộp đen", rất khó để in ra từ khóa đại diện.

## 3. Lựa chọn thuật toán Phân cụm (Clustering)
- **Chiến lược đề xuất:** Sử dụng **MiniBatch K-Means**.
- **Trade-off:**
  - K-Means thông thường hoặc các thuật toán xịn như DBSCAN, Agglomerative Hierarchical yêu cầu tính cự ly giữa tất cả các cặp điểm (độ phức tạp $O(N^2)$ hoặc $O(N^3)$). Với 300,000 dòng, máy tính của bạn gần như chắc chắn sẽ bị đứng (Out of Memory).
  - K-Means giả định cụm có hình cầu và kích thước tương đương, có thể không bắt được các cụm phức tạp. 
  - *Cách khắc phục:* Chạy **MiniBatch K-Means** (chia nhỏ data để train), tốc độ cực nhanh, huấn luyện xong trong vài phút. Để chứng minh với giảng viên tính khoa học, ta sẽ chạy vòng lặp tìm `K` (ví dụ từ 5 đến 20) và vẽ đồ thị **Elbow Method (Inertia)** để chọn số cụm tốt nhất.

## 4. Cách thức Demo 10 mẫu test cho Slide thuyết trình
- **Chiến lược đề xuất:** Ta sẽ viết một đoạn code Python xuất dữ liệu dưới dạng Pandas Styled DataFrame (Bảng format HTML đẹp mắt) trực tiếp trong file `testing.ipynb`. Bảng sẽ gồm các cột:
  1. `Vị trí công việc (Job Title)`
  2. `Ngành nghề (Industry)`
  3. `Mức lương (Salary)`
  4. `Từ khóa trích xuất (Top Keywords)`
  5. `Cụm dự đoán (Predicted Cluster - Đánh số)`
  6. **`Nhãn tự gán (Cluster Label - Tên gọi cụm)`**
- **Tại sao?** Giảng viên không có mặt lúc chấm code, họ đánh giá cao tính trực quan trực tiếp trên Slide và Jupyter. Xuất ra 1 bảng đẹp giúp bạn dễ dàng chụp màn hình dán vào Slide, vừa đáp ứng yêu cầu "Demo", vừa dễ dàng minh họa tính hợp lý của model.

---
**=> KẾT LUẬN CỦA AI ENGINEER:**
Đây là bài toán thi cuối kì chú trọng vào **khả năng phân tích, tiền xử lý và giải thích kết quả** hơn là cố đấm ăn xôi dùng mô hình Deep Learning quá sức. 
Sự kết hợp: **Lọc nhiễu Lương + TF-IDF (hiểu từ khóa) + MiniBatch K-Means + Phân tích Silhouette/Elbow** là phương pháp An toàn nhất, Nhẹ máy nhất, và Giải thích mượt mà nhất. Đảm bảo điểm A nếu làm báo cáo phân tích sâu sắc.

Bạn đọc qua, nếu đồng ý khóa hướng đi này, chúng ta sẽ bắt tay vào tiền xử lý các file bằng code thực tế ngay lập tức!