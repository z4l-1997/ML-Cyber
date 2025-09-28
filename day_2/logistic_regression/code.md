## https://colab.research.google.com/drive/1QKysDDlddvnA7C9s7VgdRLazKYvFYx3A?authuser=0#scrollTo=Zzr8eRlKQjhu

---

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

- **pandas (pd)** 👉 Dùng để **xử lý và phân tích dữ liệu dạng bảng** (DataFrame, Series).
- **numpy (np)** 👉 Cung cấp **công cụ tính toán số học nhanh** (mảng nhiều chiều, ma trận, toán học tuyến tính).
- **matplotlib.pyplot (plt)** 👉 Thư viện **vẽ biểu đồ trực quan** (line, bar, scatter…).
- **seaborn (sns)** 👉 Xây dựng trên matplotlib, giúp **vẽ biểu đồ đẹp hơn, trực quan hơn**, đặc biệt cho dữ liệu thống kê.

👉 Tóm lại: `pandas` (dữ liệu) + `numpy` (toán) + `matplotlib` (vẽ) + `seaborn` (vẽ đẹp & thống kê).

---

```python
df = pd.read_csv("income.csv")  # đọc dữ liệu từ file CSV vào DataFrame
df.info()                       # xem thông tin tổng quát
```

👉 Kết quả `df.info()` sẽ cho bạn:

- **Số dòng và số cột** (ví dụ: 32561 entries, 15 columns).
- **Tên các cột**.
- **Kiểu dữ liệu** của từng cột (int, float, object…).
- **Số giá trị non-null** (để biết cột nào bị thiếu dữ liệu).
- **Dung lượng bộ nhớ** DataFrame đang chiếm.

---

```python
df.shape        # trả về (số_dòng, số_cột) của DataFrame
df.head()       # mặc định hiện 5 dòng đầu tiên
df.sample(10)   # lấy ngẫu nhiên 10 dòng bất kỳ trong DataFrame
```

👉 Ý nghĩa:

- **`shape`**: biết kích thước dữ liệu (bao nhiêu quan sát, bao nhiêu thuộc tính).
- **`head()`**: xem dữ liệu ở những dòng đầu, giúp hình dung cấu trúc.
- **`sample(n)`**: xem dữ liệu ngẫu nhiên, tránh chỉ nhìn dòng đầu (tránh bias).

## 📊 Đây là bước **khám phá dữ liệu ban đầu (EDA)** để hiểu dữ liệu trước khi phân tích hoặc huấn luyện mô hình.

---

```python
df[df == "?"] = np.nan
```

👉 Ý nghĩa:

- Trong nhiều bộ dữ liệu, giá trị thiếu thường không được ghi là `NaN` mà bằng ký hiệu khác (ở đây là `"?"`).
- Lệnh này sẽ **thay thế tất cả giá trị `"?"` trong DataFrame thành `np.nan`** (chuẩn missing value trong Python).

🔎 Vì sao làm vậy?

- Để sau này dễ xử lý dữ liệu thiếu (`df.isnull().sum()`, `fillna()`, `dropna()`, …).
- Các thư viện ML (như sklearn) không hiểu `"?"`, nhưng hiểu `NaN`.

---

```python
for col in ["workclass", "occupation", "native.country"]:
    df[col].fillna(df[col].mode()[0], inplace=True)
```

👉 Ý nghĩa:

- Với mỗi cột trong danh sách (`workclass`, `occupation`, `native.country`):

  - **`df[col].mode()[0]`**: lấy giá trị xuất hiện nhiều nhất (mode) trong cột đó.
  - **`fillna(..., inplace=True)`**: điền giá trị mode vào tất cả ô bị thiếu (`NaN`).

📌 Lý do chọn **mode**:

- Đây là các cột dạng **categorical (phân loại)**.
- Mode (giá trị phổ biến nhất) là lựa chọn hợp lý để thay thế giá trị bị thiếu.

✅ Sau bước này, 3 cột trên sẽ không còn `NaN`.
📊 Bạn có thể kiểm tra lại:

```python
df.isnull().sum()
```

---

Lệnh:

```python
df.isnull().sum()
```

👉 Nó sẽ trả về số lượng **giá trị bị thiếu (`NaN`) trên từng cột**.

- Nếu kết quả toàn `0` → không còn missing values (tốt, dữ liệu sạch).
- Nếu vẫn còn số > 0 → vẫn có cột chưa xử lý thiếu dữ liệu.

📌 Thông thường sau bước này ta:

- Với **cột phân loại (categorical)**: dùng `mode` (như bạn đã làm).
- Với **cột số (numeric)**: thường dùng `mean` hoặc `median`.
- Hoặc có thể **xóa dòng/cột** nếu thiếu quá nhiều.

---

Câu lệnh:

```python
df["income"].unique()
```

👉 Ý nghĩa:

- Trả về **tất cả giá trị duy nhất** (unique values) trong cột `income`.
- Đây chính là **nhãn mục tiêu** cho mô hình Logistic Regression.

📌 Với dataset “Income” (Adult dataset), thường ta sẽ thấy:

- `<=50K`
- `>50K`

Tức là một bài toán **phân loại nhị phân** (binary classification).

---

```python
X = df.drop(["income"], axis=1)   # features (biến độc lập)
y = df["income"].map({"<=50K": 0, ">50K": 1})  # target (biến phụ thuộc, nhãn 0/1)
```

👉 Ý nghĩa:

- **`X`**: chứa toàn bộ đặc trưng (feature) để dự đoán thu nhập, ngoại trừ cột `income`.
- **`y`**: cột mục tiêu, được ánh xạ thành giá trị nhị phân (0 = thu nhập <=50K, 1 = thu nhập >50K).

📌 Đây là bước quan trọng để chuẩn bị dữ liệu cho Logistic Regression, vì mô hình chỉ hiểu **số**, không hiểu chuỗi.

---

```python
from sklearn.preprocessing import OneHotEncoder
```

Ta dùng **`OneHotEncoder`** từ `sklearn` để mã hoá các biến phân loại (categorical).

👉 Kết quả: tất cả cột categorical đã được biến thành **0/1**, dữ liệu hoàn toàn số → Logistic Regression có thể học được.

---

Lệnh của bạn:

```python
categorical_columns = X.select_dtypes(include="object").columns.tolist()
categorical_columns
```

👉 Ý nghĩa:

- `X.select_dtypes(include="object")`: chọn ra tất cả các cột có kiểu dữ liệu `object` (chuỗi → biến phân loại).
- `.columns.tolist()`: lấy danh sách tên các cột đó thành **list**.

📌 Kết quả in ra sẽ là một list kiểu:

```python
['workclass', 'education', 'marital.status', 'occupation',
 'relationship', 'race', 'sex', 'native.country']
```

(đúng với dataset **Adult Income**).

## ➡️ Đây là bước cần thiết để ta biết cột nào sẽ **One-Hot Encode** trước khi train Logistic Regression.

---

Câu lệnh:

```python
encoder = OneHotEncoder(sparse_output=False)
```

👉 Ý nghĩa:

- Tạo một **OneHotEncoder** từ `sklearn`.
- `sparse_output=False`: kết quả trả về sẽ là **mảng numpy (dense array)** thay vì sparse matrix (thưa thớt). Điều này tiện để ghép vào DataFrame.

---

## Giải thích đoạn code

```python
one_hot_encoded = encoder.fit_transform(X[categorical_columns])
one_hot_df = pd.DataFrame(
    one_hot_encoded,
    columns=encoder.get_feature_names_out(categorical_columns)
)
one_hot_df.head()
```

- `encoder.fit_transform(...)`: học các giá trị hạng mục trong các cột phân loại và **biến mỗi hạng mục thành cột 0/1**.
- `get_feature_names_out(...)`: trả về **tên cột mới** sau mã hoá (vd: `workclass_Private`, `education_Bachelors`, …).
- `pd.DataFrame(..., columns=..., index=...)`: (bạn chưa truyền `index`, nhưng nhờ `sparse_output=False` nên vẫn ổn; tốt nhất nên gắn `index=X.index` để **giữ hàng thẳng hàng** với `X` gốc).
- `one_hot_df.head()`: xem 5 dòng đầu của ma trận one-hot.

> Gợi ý nhỏ: để an toàn về chỉ số hàng, dùng
> `one_hot_df = pd.DataFrame(one_hot_encoded, columns=..., index=X.index)`

---
