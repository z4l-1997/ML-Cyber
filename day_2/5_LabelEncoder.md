**Label Encoder**

## 🔹 Label Encoding là gì?

- **LabelEncoder** (trong `sklearn.preprocessing`) chuyển các giá trị phân loại (chuỗi) thành **số nguyên**.
- Mỗi nhãn (category) sẽ được ánh xạ thành một số duy nhất.

Ví dụ:

```python
from sklearn.preprocessing import LabelEncoder
import pandas as pd

df = pd.DataFrame({"education": ["Bachelors", "Masters", "PhD", "Bachelors", "PhD"]})

encoder = LabelEncoder()
df["education_encoded"] = encoder.fit_transform(df["education"])

print(df)
```

👉 Kết quả:

| education | education_encoded |
| --------- | ----------------- |
| Bachelors | 0                 |
| Masters   | 1                 |
| PhD       | 2                 |
| Bachelors | 0                 |
| PhD       | 2                 |

## 🔹 So sánh với OneHotEncoder

- **LabelEncoder**:

  - Gán mỗi nhãn → 1 số nguyên.
  - Gọn nhẹ, chỉ thêm 1 cột mới.
  - Nhưng có nhược điểm: mô hình có thể **hiểu sai quan hệ thứ bậc** (nghĩ `PhD=2` > `Masters=1` > `Bachelors=0`).

- **OneHotEncoder**:

  - Mỗi nhãn → 1 cột nhị phân (0/1).
  - Không làm sai lệch quan hệ giữa các nhãn.
  - Nhưng có thể tạo ra **rất nhiều cột** nếu nhãn quá nhiều.

## 🔹 Khi nào dùng cái nào?

- **LabelEncoder** → khi biến phân loại thực sự có **thứ bậc** (Ordinal), ví dụ: `Low < Medium < High`.
- **OneHotEncoder** → khi biến phân loại là **nominal** (không có thứ bậc), ví dụ: `color = red, green, blue`.

👉 Trong bài toán Logistic Regression với **Adult Income dataset**, ta nên dùng **OneHotEncoder** chứ không dùng LabelEncoder, vì các biến phân loại (`workclass`, `occupation`, …) **không có thứ bậc tự nhiên**.
