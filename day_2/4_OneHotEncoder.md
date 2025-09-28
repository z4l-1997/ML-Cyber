# **OneHotEncoder** 👇

### 🔹 Vấn đề cần giải quyết

- Các cột **categorical (chuỗi, phân loại)** như `sex`, `workclass`, `education`… không thể đưa trực tiếp vào mô hình Logistic Regression (hoặc các mô hình ML khác), vì chúng không hiểu được “chuỗi”.
- Nếu ta gán nhãn bằng số (`male=0`, `female=1`), mô hình có thể **hiểu sai quan hệ thứ bậc** (nghĩ rằng `female > male`, trong khi đây chỉ là nhãn).

### 🔹 Giải pháp: One-Hot Encoding

- Với mỗi **giá trị duy nhất** trong cột, tạo ra **một cột mới** (dummy variable).
- Gán giá trị **1** nếu dòng thuộc loại đó, **0** nếu không.

Ví dụ cột `education` có 3 giá trị:

```
["Bachelors", "Masters", "PhD"]
```

Sau One-Hot Encoding →

| education_Bachelors | education_Masters | education_PhD |
| ------------------- | ----------------- | ------------- |
| 1                   | 0                 | 0             |
| 0                   | 1                 | 0             |
| 0                   | 0                 | 1             |

### 🔹 Trong sklearn `OneHotEncoder` có vài tham số hay dùng:

- `sparse_output=False` → trả về dạng **mảng đầy đủ (dense)**, tiện để chuyển sang DataFrame.
- `drop="first"` → bỏ cột đầu tiên để tránh **đa cộng tuyến (multicollinearity)** (vd: chỉ cần 2 cột thay vì 3, vì cột bị bỏ có thể suy ra từ 2 cột còn lại).
- `handle_unknown="ignore"` → nếu gặp giá trị chưa xuất hiện khi `fit`, sẽ bỏ qua thay vì báo lỗi.

👉 Tóm lại:
**OneHotEncoder giúp biến dữ liệu phân loại thành dạng số (0/1) để mô hình ML có thể học được mà không làm sai lệch quan hệ giữa các nhãn.**

---

### 📌 Ví dụ với một DataFrame nhỏ:

```python
import pandas as pd
from sklearn.preprocessing import OneHotEncoder

# DataFrame toy dataset
data = {
    "education": ["Bachelors", "Masters", "PhD", "Bachelors", "PhD"],
    "workclass": ["Private", "Self-emp", "Government", "Private", "Government"]
}
df = pd.DataFrame(data)
print("Dữ liệu gốc:")
print(df)

# OneHotEncoder
encoder = OneHotEncoder(sparse_output=False)
one_hot = encoder.fit_transform(df[["education", "workclass"]])

# Đưa kết quả về DataFrame
encoded_cols = encoder.get_feature_names_out(["education", "workclass"])
one_hot_df = pd.DataFrame(one_hot, columns=encoded_cols)

print("\nSau khi One-Hot Encoding:")
print(one_hot_df)
```

### 📊 Kết quả:

**Dữ liệu gốc**

| education | workclass  |
| --------- | ---------- |
| Bachelors | Private    |
| Masters   | Self-emp   |
| PhD       | Government |
| Bachelors | Private    |
| PhD       | Government |

**Sau khi One-Hot Encoding**

| education_Bachelors | education_Masters | education_PhD | workclass_Government | workclass_Private | workclass_Self-emp |
| ------------------- | ----------------- | ------------- | -------------------- | ----------------- | ------------------ |
| 1                   | 0                 | 0             | 0                    | 1                 | 0                  |
| 0                   | 1                 | 0             | 0                    | 0                 | 1                  |
| 0                   | 0                 | 1             | 1                    | 0                 | 0                  |
| 1                   | 0                 | 0             | 0                    | 1                 | 0                  |
| 0                   | 0                 | 1             | 1                    | 0                 | 0                  |

👉 Như vậy, mỗi giá trị chuỗi ban đầu đã được chuyển thành cột nhị phân **0/1**.
