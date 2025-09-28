# 📊 Tiến hóa các mô hình ML

### 🟦 Giai đoạn 1: Nền tảng (1950s – 1980s)

- **Linear Regression (1805, phổ biến từ 1950s)** → dự đoán giá trị liên tục.
- **Logistic Regression (1940s, dùng nhiều từ 1970s)** → phân loại nhị phân.
  👉 Dùng nhiều trong **kinh tế lượng, thống kê, khoa học xã hội**.

### 🟩 Giai đoạn 2: Cây quyết định & Ensemble (1980s – 2000s)

- **Decision Tree (CART, ID3, C4.5)** → mô hình phân loại trực quan, không cần giả định tuyến tính.
- **Random Forest (2001)** → nhiều cây ghép lại để giảm overfitting.
- **Gradient Boosting (1999–2000s)** → cải thiện dần dự đoán bằng boosting.
  👉 Rất mạnh trong **bài toán tabular (bảng dữ liệu)**: tài chính, bảo hiểm, marketing.

### 🟨 Giai đoạn 3: Kernel & Margin-based (1990s – 2010s)

- **SVM (Support Vector Machine, 1992)** → phân loại tối ưu biên.
- **Kernel Methods** → xử lý quan hệ phi tuyến tốt.
  👉 Dùng nhiều trong NLP & thị giác máy tính thời kỳ trước deep learning.

### 🟥 Giai đoạn 4: Deep Learning bùng nổ (2010s – nay)

- **Neural Network (ý tưởng từ 1940s, nhưng bùng nổ sau 2012)**

  - CNN (2012, ImageNet) → xử lý ảnh.
  - RNN, LSTM (1990s, bùng nổ 2010s) → xử lý chuỗi, ngôn ngữ.
  - Transformer (2017) → nền tảng của ChatGPT, BERT, LLaMA…
    👉 Dữ liệu phi cấu trúc (ảnh, âm thanh, văn bản) → **Deep Learning gần như thống trị**.

### 🟪 Giai đoạn 5: AI tổng hợp (2020s – nay)

- **Large Language Models (LLM): GPT, Claude, Gemini…**
- **Generative AI (GAN, Diffusion, Transformers)** → tạo ảnh, video, âm thanh.
  👉 ML truyền thống vẫn dùng cho tabular data, nhưng **AI hiện đại thiên về deep learning + generative AI**.

# 🎯 Tóm tắt trực quan

```
Linear/Logistic Regression (1950s)
   ↓
Decision Trees, Random Forest, Boosting (1980s–2000s)
   ↓
SVM, Kernel methods (1990s–2010s)
   ↓
Deep Learning: CNN, RNN, Transformer (2010s–nay)
   ↓
Generative AI, LLM (2020s–nay)
```

👉 Linear/Logistic Regression **vẫn tồn tại và dùng nhiều trong dữ liệu nhỏ & cần minh bạch**, nhưng **không phải “vũ khí chính” khi dữ liệu lớn, phức tạp**.
