**Machine Learning (ML)** là **một lĩnh vực rộng**, xử lý dữ liệu ở nhiều dạng khác nhau, không chỉ bảng hay chuỗi thời gian.

### 1. Các dạng dữ liệu chính mà ML thường xử lý

- **Tabular data (dữ liệu dạng bảng)**:

  - Các dòng là mẫu (record), các cột là đặc trưng (features).
  - Ví dụ: dữ liệu khách hàng (tuổi, thu nhập, lịch sử mua hàng).
  - Các thuật toán: Linear/Logistic Regression, Random Forest, XGBoost, LightGBM...

- **Time Series (chuỗi thời gian)**:

  - Dữ liệu có yếu tố thời gian, thứ tự rất quan trọng.
  - Ví dụ: giá cổ phiếu, dự báo nhu cầu điện, cảm biến IoT.
  - Thuật toán: ARIMA, LSTM, Temporal Fusion Transformer, Prophet...

- **Text (ngôn ngữ tự nhiên)**:

  - Ví dụ: phân tích cảm xúc, dịch máy, chatbot.
  - Dùng NLP và các mô hình transformer (BERT, GPT).

- **Image (ảnh)**:

  - Ví dụ: nhận diện khuôn mặt, chẩn đoán y tế từ X-quang.
  - Dùng CNN, Vision Transformer.

- **Audio/Video**:

  - Ví dụ: nhận dạng giọng nói, phát hiện sự kiện trong video.
  - Kết hợp CNN, RNN, transformer, diffusion models.

### 2. Vậy ML có “chuyên” về dạng bảng và time series không?

- **Dữ liệu bảng (tabular)**: là dạng phổ biến nhất trong các ứng dụng truyền thống (tài chính, ngân hàng, bảo hiểm, y tế).
- **Chuỗi thời gian (time series)**: cũng rất quan trọng, đặc biệt trong dự báo.
- Tuy nhiên, ML **không giới hạn** ở hai loại này. Với sự phát triển của deep learning, ML đã mở rộng mạnh sang **text, hình ảnh, âm thanh, video** và cả **dữ liệu đa modal (kết hợp nhiều loại)**.
