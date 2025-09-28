# Linear Regression (hồi quy tuyến tính)

là một trong những thuật toán cơ bản nhất, nên có cả ưu điểm **rất dễ dùng** và nhược điểm **không linh hoạt**.

## ✅ Ưu điểm

1. **Đơn giản, dễ hiểu, dễ triển khai**

   - Công thức tuyến tính, dễ giải thích cho người không chuyên.
   - Có thể nhanh chóng tạo baseline để so sánh với mô hình phức tạp hơn.

2. **Tốc độ huấn luyện nhanh**

   - Với dữ liệu nhỏ đến trung bình, huấn luyện gần như tức thì.
   - Không đòi hỏi nhiều tài nguyên tính toán.

3. **Dễ giải thích (Interpretability)**

   - Các hệ số (w_i) cho thấy tầm quan trọng và hướng tác động của từng biến độc lập đến kết quả.
   - Ví dụ: “Diện tích tăng 1 m² thì giá nhà tăng trung bình 10 triệu”.

4. **Tốt với quan hệ tuyến tính**

   - Khi dữ liệu thực sự có quan hệ tuyến tính giữa đầu vào và đầu ra, Linear Regression hoạt động rất hiệu quả.

## ❌ Nhược điểm

1. **Giả định tuyến tính quá mạnh**

   - Nếu mối quan hệ thực tế phi tuyến (non-linear), mô hình sẽ dự đoán kém.

2. **Nhạy cảm với ngoại lệ (outliers)**

   - Một vài điểm dữ liệu bất thường có thể làm lệch hẳn mô hình.

3. **Giả định về dữ liệu**

   - Các giả định như: phân phối chuẩn của sai số, phương sai đồng nhất (homoscedasticity), không đa cộng tuyến… thường khó thỏa mãn trong dữ liệu thực tế.

4. **Khó mở rộng cho quan hệ phức tạp**

   - Nếu muốn mô hình hóa quan hệ phi tuyến, phải thêm biến đa thức (polynomial features) hoặc chuyển sang mô hình khác (Tree-based, Neural Network).

5. **Không xử lý tốt dữ liệu lớn và nhiều chiều** nếu không có regularization (dễ overfitting, đa cộng tuyến).

👉 Tóm lại:

- **Linear Regression phù hợp** khi: dữ liệu nhỏ, quan hệ tuyến tính, cần mô hình dễ hiểu, dùng như baseline.
- **Không phù hợp** khi: dữ liệu phi tuyến, nhiều outliers, cần mô hình dự đoán phức tạp & chính xác cao.
