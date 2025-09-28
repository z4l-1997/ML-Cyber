# **Student Score**

là một ví dụ kinh điển trong **Machine Learning nhập môn**, thường dùng để minh họa cách mô hình học dự đoán.

## https://colab.research.google.com/drive/1MbMA9PtMw00XzHZEyYHL7gAk80TzdA2r

## 🔎 Bài toán Student Score là gì?

- **Mục tiêu**: dự đoán điểm thi (Exam Score) của sinh viên dựa trên số giờ học (Hours Studied).
- Đây là một dạng **Simple Linear Regression** (hồi quy tuyến tính đơn).

## 🧩 Mô tả bài toán

- Dataset mẫu thường có dạng:

| Hours Studied | Exam Score |
| ------------- | ---------- |
| 2.5           | 21         |
| 5.1           | 47         |
| 3.2           | 27         |
| 8.5           | 75         |
| 3.5           | 30         |
| 9.2           | 88         |
| 5.5           | 60         |
| ...           | ...        |

- Mối quan hệ giữa **Hours Studied** và **Exam Score** gần như **tuyến tính**: học càng nhiều giờ thì điểm càng cao.

## ⚙️ Mô hình

- Công thức hồi quy tuyến tính:

[
y = w \cdot x + b
]

Trong đó:

- (y) = điểm số dự đoán.
- (x) = số giờ học.
- (w), (b) = tham số (slope & intercept) được học từ dữ liệu bằng **Gradient Descent** hoặc **OLS (Ordinary Least Squares)**.

## 📌 Ý nghĩa của bài toán

- Rất hay được dùng để **giới thiệu khái niệm Machine Learning**: từ dữ liệu → mô hình → dự đoán.
- Đơn giản, trực quan, dễ vẽ đồ thị.
- Có thể mở rộng sang **Multiple Linear Regression** (dự đoán điểm dựa trên nhiều yếu tố: giờ học, giờ ngủ, tham gia lớp, ...).
