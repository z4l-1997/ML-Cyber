Trong **Machine Learning (ML)**, người ta thường phân loại thành các nhóm chính sau:

1. **Supervised Learning (Học có giám sát)**

   - Dữ liệu huấn luyện có **đầu vào (input)** và **nhãn (output/label)**.
   - Mục tiêu: học một hàm ánh xạ từ input → output.
   - Bài toán thường gặp:

     - **Classification (Phân loại)**: dự đoán nhãn rời rạc (VD: phân loại email spam/không spam).
     - **Regression (Hồi quy)**: dự đoán giá trị liên tục (VD: dự đoán giá nhà).

2. **Unsupervised Learning (Học không giám sát)**

   - Dữ liệu **chỉ có đầu vào**, không có nhãn.
   - Mục tiêu: tìm cấu trúc tiềm ẩn hoặc nhóm trong dữ liệu.
   - Bài toán thường gặp:

     - **Clustering (Phân cụm)**: gom nhóm dữ liệu giống nhau (VD: phân nhóm khách hàng).
     - **Dimensionality Reduction (Giảm chiều dữ liệu)**: nén dữ liệu xuống không gian nhỏ hơn (VD: PCA).

3. **Semi-Supervised Learning (Học bán giám sát)**

   - Dữ liệu gồm cả **ít mẫu có nhãn** và **nhiều mẫu không nhãn**.
   - Hữu ích khi gán nhãn dữ liệu rất tốn kém (VD: y học, xử lý ngôn ngữ tự nhiên).

4. **Reinforcement Learning (Học tăng cường)**

   - Mô hình (agent) **tương tác với môi trường** và học cách ra quyết định để tối đa hóa **reward (phần thưởng)**.
   - Ứng dụng: game (AlphaGo), robot, xe tự lái.

5. **Self-Supervised Learning (Học tự giám sát)** _(xu hướng mới)_

   - Tự tạo ra nhãn từ chính dữ liệu thô (VD: che một phần câu và yêu cầu mô hình đoán lại).
   - Được dùng nhiều trong NLP (GPT, BERT) và thị giác máy tính.

---

## Generative AI trong Machine Learning

Generative AI là một nhánh **đặc biệt** trong Machine Learning, tập trung vào việc **tạo ra dữ liệu mới** thay vì chỉ dự đoán hay phân loại.

Cụ thể:

### 1. Khái niệm

- Generative AI = **AI sinh tạo**, cho phép máy tính học từ dữ liệu và sau đó **sinh ra dữ liệu mới có đặc điểm tương tự** dữ liệu huấn luyện.
- Khác với mô hình truyền thống (discriminative model) chỉ học phân loại (A hay B), Generative model học **phân phối dữ liệu** và có thể tạo ra mẫu mới.

### 2. Các phương pháp phổ biến trong Generative AI

- **Generative Adversarial Networks (GANs)**: gồm hai mạng (Generator & Discriminator) “đấu” nhau để tạo dữ liệu thật nhất có thể (VD: Deepfake).
- **Variational Autoencoders (VAEs)**: học cách nén dữ liệu thành latent space rồi sinh ngược lại.
- **Diffusion Models** (DALL·E 2, Stable Diffusion): khử nhiễu dần dần để tạo hình ảnh từ “nhiễu ngẫu nhiên”.
- **Transformer-based models**: GPT, LLaMA, Gemini, Claude... sinh văn bản, code, nhạc.

### 3. Ứng dụng

- **Ngôn ngữ**: viết văn bản, dịch, sinh code (ChatGPT, Copilot).
- **Hình ảnh**: vẽ tranh, thiết kế (DALL·E, MidJourney, Stable Diffusion).
- **Âm thanh / Nhạc**: tổng hợp giọng nói, sáng tác nhạc.
- **Video**: tạo video ngắn, hoạt hình.
- **Y học**: thiết kế thuốc, protein.

### 4. Vị trí trong Machine Learning

- Generative AI thường thuộc **Unsupervised, Semi-supervised hoặc Self-supervised learning** vì nó học từ dữ liệu thô để tái tạo phân phối.
- Nó **không phải một loại riêng biệt** như supervised/unsupervised, mà là **ứng dụng/hướng đi** dựa trên các kỹ thuật mô hình sinh (generative models).
