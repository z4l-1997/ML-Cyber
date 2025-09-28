# Logistic Regression

cũng là một trong những mô hình nền tảng trong Machine Learning. Mình sẽ liệt kê **ưu điểm** và **nhược điểm** để bạn thấy rõ:

## ✅ Ưu điểm

1. **Đơn giản, dễ hiểu**

   - Công thức gọn, dễ cài đặt.
   - Kết quả đầu ra là **xác suất**, trực quan cho việc ra quyết định (ví dụ: “khách hàng có 80% khả năng rời bỏ”).

2. **Tốc độ nhanh**

   - Huấn luyện và dự đoán nhanh, phù hợp với dữ liệu vừa và nhỏ.

3. **Giải thích được**

   - Hệ số ( w_i ) cho biết mức độ ảnh hưởng của từng biến đến log-odds.
   - Dễ dùng cho các lĩnh vực cần tính minh bạch (tài chính, y tế).

4. **Hoạt động tốt với dữ liệu tuyến tính**

   - Nếu có quan hệ gần tuyến tính giữa input và xác suất output, Logistic Regression có thể rất hiệu quả.

5. **Ít overfitting hơn khi regularization**

   - Thêm L1/L2 regularization giúp chống overfitting và chọn đặc trưng.

## ❌ Nhược điểm

1. **Giả định tuyến tính trong log-odds**

   - Mô hình chỉ mô tả quan hệ tuyến tính giữa input và log-odds của output.
   - Nếu dữ liệu có quan hệ phi tuyến phức tạp, Logistic Regression sẽ kém hiệu quả.

2. **Không phù hợp với dữ liệu lớn và nhiều chiều**

   - Với dữ liệu cực lớn hoặc có nhiều đặc trưng phức tạp, Logistic Regression thường yếu hơn các mô hình hiện đại (XGBoost, Neural Net).

3. **Nhạy cảm với outliers**

   - Outliers có thể kéo mạnh đường phân chia (decision boundary).

4. **Khó mở rộng cho multi-class phức tạp**

   - Logistic Regression bản chất là nhị phân (0/1).
   - Có thể mở rộng (One-vs-Rest, Softmax Regression), nhưng với nhiều lớp phức tạp thì mô hình khác (Random Forest, Neural Net) thường tốt hơn.

5. **Cần xử lý dữ liệu trước**

   - Logistic Regression nhạy với scale của dữ liệu, cần chuẩn hóa (standardization).
   - Không tự động phát hiện đặc trưng phi tuyến hay tương tác giữa biến.

## 🎯 Tóm lại

- **Phù hợp:** khi bạn cần một mô hình **nhanh, đơn giản, dễ giải thích, dữ liệu vừa và có tính tuyến tính**.
- **Không phù hợp:** khi dữ liệu **phi tuyến phức tạp, nhiều chiều, cần độ chính xác cao hơn**.

---

👉 Bạn có muốn mình so sánh nhanh **Logistic Regression vs các mô hình phân loại mạnh hơn (Random Forest, XGBoost, SVM, Neural Net)** giống như mình đã làm với Linear Regression không?
