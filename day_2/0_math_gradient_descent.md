# Gradient Descent

## 1. Ý tưởng trực quan

- Gradient Descent (GD) là một **thuật toán tối ưu** để tìm giá trị nhỏ nhất của một hàm số (thường là **hàm mất mát** trong Machine Learning).
- Ý tưởng: Nếu bạn đang đứng trên một ngọn núi (hàm số), và muốn xuống **thung lũng thấp nhất**, bạn cần đi **xuống theo hướng dốc nhất** → chính là **ngược hướng gradient**.

## 2. Toán học cơ bản

Giả sử ta có hàm số nhiều biến:

[
f(\mathbf{x}) \quad \text{với } \mathbf{x} \in \mathbb{R}^n
]

- **Gradient** của ( f ) tại điểm (\mathbf{x}) là vector đạo hàm riêng:

[
\nabla f(\mathbf{x}) = \left( \frac{\partial f}{\partial x_1}, \frac{\partial f}{\partial x_2}, \dots, \frac{\partial f}{\partial x_n} \right)
]

- Gradient chỉ hướng **tăng nhanh nhất** của hàm.
- Do đó, để **giảm** giá trị hàm, ta cập nhật (\mathbf{x}) theo hướng ngược lại:

[
\mathbf{x}_{k+1} = \mathbf{x}_k - \eta , \nabla f(\mathbf{x}_k)
]

Trong đó:

- (k): số lần lặp (iteration),
- (\eta > 0): **learning rate** (tốc độ học).

## 3. Ví dụ 1 biến (đơn giản)

Giả sử ( f(x) = x^2 ).

- Đạo hàm: ( f'(x) = 2x ).
- Cập nhật theo Gradient Descent:

[
x_{k+1} = x_k - \eta \cdot 2x_k = (1 - 2\eta) x_k
]

Nếu (0 < \eta < 1), dãy ({x_k}) sẽ dần tiến về 0 (min của hàm).

## 4. Hình dung trực quan

- Gradient giống như “độ dốc” của đồ thị.
- Nếu bước quá **ngắn** (η nhỏ) → hội tụ chậm.
- Nếu bước quá **dài** (η lớn) → có thể vượt qua điểm min, thậm chí **phân kỳ**.

## 5. Biến thể của Gradient Descent

- **Batch Gradient Descent**: dùng toàn bộ dữ liệu để tính gradient.
- **Stochastic Gradient Descent (SGD)**: cập nhật theo từng điểm dữ liệu.
- **Mini-batch Gradient Descent**: thỏa hiệp giữa hai cách trên.
- Các cải tiến: Momentum, AdaGrad, RMSProp, Adam,…
