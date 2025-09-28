## Libraries Used

```py
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
import matplotlib.pyplot as plt
import seaborn as sns
import torch
import joblib
```

---

## Data Loading

```py
# ...code...

student_score_df = pd.read_csv("student_scores.csv")
student_score_df.info()
```

Lệnh bạn viết đang làm 2 việc chính 👇

### 1. `student_score_df = pd.read_csv("student_scores.csv")`

- Dùng **pandas** để **đọc file CSV** có tên `student_scores.csv`.
- Kết quả: dữ liệu được lưu vào một **DataFrame** tên `student_score_df`.
- DataFrame này giống như một bảng Excel trong Python (có hàng, cột, tên cột).

### 2. `student_score_df.info()`

- Hiển thị **thông tin tổng quan** về DataFrame, bao gồm:

  - Số hàng và số cột.
  - Tên các cột.
  - Kiểu dữ liệu từng cột (int, float, object...).
  - Có bao nhiêu giá trị **không null** trong mỗi cột (dùng để kiểm tra dữ liệu bị thiếu).

Ví dụ (minh họa):

```bash
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 26248 entries, 0 to 26247
Data columns (total 11 columns):
 #   Column                Non-Null Count  Dtype
---  ------                --------------  -----
 0   Hours_Studied         26248 non-null  float64
 1   Sleep_Hours           26248 non-null  float64
 2   Extracurriculars      26248 non-null  float64
 3   Health_Index          26248 non-null  float64
 4   Parental_Involvement  26248 non-null  float64
 5   Tutoring_Hours        26247 non-null  float64
 6   Internet_Usage        26247 non-null  float64
 7   Self_Study            26247 non-null  float64
 8   Attendance            26247 non-null  float64
 9   Motivation_Level      26247 non-null  float64
 10  Grades                26247 non-null  float64
dtypes: float64(11)
memory usage: 2.2 MB
```

✅ Nói ngắn gọn:

- `read_csv` = nạp dữ liệu từ file.
- `info()` = xem “profile” nhanh của dataset (rất hay dùng bước đầu tiên trong EDA).

---

## Descriptive Statistics (Thống kê mô tả)

```python

# ...code...

student_score_df.describe()
```

sẽ cho bạn **thống kê mô tả cơ bản** (descriptive statistics) của các cột số trong DataFrame.

### 📊 Kết quả thường có:

- **count**: số lượng giá trị (hữu ích để kiểm tra thiếu dữ liệu).
- **mean**: giá trị trung bình.
- **std**: độ lệch chuẩn (độ phân tán của dữ liệu).
- **min**: giá trị nhỏ nhất.
- **25% (Q1)**: phân vị 25%.
- **50% (Q2/median)**: trung vị (giá trị giữa).
- **75% (Q3)**: phân vị 75%.
- **max**: giá trị lớn nhất.

### Ví dụ (minh họa cho dataset Student Score):

| index | Hours_Studied       | Sleep_Hours         | Extracurriculars    | Health_Index        | Parental_Involvement | Tutoring_Hours      | Internet_Usage      | Self_Study          | Attendance          | Motivation_Level    | Grades              |
| ----- | ------------------- | ------------------- | ------------------- | ------------------- | -------------------- | ------------------- | ------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| count | 26248\.0            | 26248\.0            | 26248\.0            | 26248\.0            | 26248\.0             | 26247\.0            | 26247\.0            | 26247\.0            | 26247\.0            | 26247\.0            | 26247\.0            |
| mean  | 5\.516787470586605  | 5\.4861588341577985 | 5\.519553942574565  | 5\.509340085155651  | 5\.503644815394285   | 5\.534458783101343  | 5\.49096016433073   | 5\.478848575709213  | 5\.495569354515626  | 5\.4969256448112755 | 52\.32900605890842  |
| std   | 2\.599301674689194  | 2\.5989827615031365 | 2\.597792420300977  | 2\.5893930243073897 | 2\.6076550590005545  | 2\.6019577498066586 | 2\.5888315444512986 | 2\.597509533604536  | 2\.6050920048661337 | 2\.589633580344313  | 17\.95859133675585  |
| min   | 1\.0000430074824682 | 1\.0001506263214126 | 1\.0001047127982954 | 1\.0000758899017388 | 1\.0000591479784182  | 1\.0002361776380255 | 1\.0000206836435628 | 1\.0000503293051397 | 1\.0004380301817883 | 1\.000131459603614  | -5\.397729679729946 |
| 25%   | 3\.282038623471093  | 3\.2186635572501876 | 3\.267073577365863  | 3\.2622242805489203 | 3\.2246577046261917  | 3\.2795208639951    | 3\.2653901804347836 | 3\.2201232640776087 | 3\.232248266341502  | 3\.25029094262786   | 39\.72532044201053  |
| 50%   | 5\.532090864794724  | 5\.502765916977402  | 5\.511152223252154  | 5\.521289505591701  | 5\.525878811691731   | 5\.550707380797629  | 5\.446258986632078  | 5\.483813641957152  | 5\.49038818790889   | 5\.502470260533443  | 52\.42259290691575  |
| 75%   | 7\.767668839538007  | 7\.726909452507411  | 7\.772792378532724  | 7\.727157045442835  | 7\.751224147690009   | 7\.801690689282232  | 7\.72989437267352   | 7\.726401979607603  | 7\.762144444102813  | 7\.73281127947576   | 64\.92624266459572  |
| max   | 9\.998765985432335  | 9\.998939384113571  | 9\.999799958292389  | 9\.999249064886508  | 9\.99981335276778    | 9\.99887589227164   | 9\.99974932631184   | 9\.999904463435932  | 9\.99932344149859   | 9\.999928380726692  | 108\.60298856240708 |

✅ Tóm lại: `describe()` giúp bạn **nhìn nhanh toàn cảnh dữ liệu số học** → kiểm tra phân phối, outlier, giá trị cực trị.

---

## Quick Data Preview (xem xét dữ liệu nhanh)

```python

# ...code...

student_score_df.head()
```

sẽ hiển thị **5 dòng đầu tiên** trong DataFrame (mặc định là 5, nhưng bạn có thể truyền số khác, ví dụ `.head(10)` để lấy 10 dòng).

### 📊 Ví dụ với dataset Student Score:

| index | Hours_Studied       | Sleep_Hours         | Extracurriculars    | Health_Index        | Parental_Involvement | Tutoring_Hours     | Internet_Usage      | Self_Study          | Attendance         | Motivation_Level    | Grades              |
| ----- | ------------------- | ------------------- | ------------------- | ------------------- | -------------------- | ------------------ | ------------------- | ------------------- | ------------------ | ------------------- | ------------------- |
| 0     | 4\.370861069626263  | 9\.556428757689243  | 7\.587945476302646  | 6\.387926357773329  | 2\.404167763981929   | 2\.403950683025824 | 1\.5227525095137953 | 8\.795585311974417  | 6\.41003510568888  | 7\.372653200164409  | 45\.00691417180496  |
| 1     | 1\.185260448662222  | 9\.72918866945795   | 8\.491983767203795  | 2\.9110519961044856 | 2\.636424704863906   | 2\.650640588680904 | 3\.73818018663584   | 5\.72280788469014   | 4\.887505167779041 | 3\.621062261782377  | 30\.91830957819912  |
| 2     | 6\.506676052501415  | 2\.2554447458683766 | 3\.629301836816963  | 4\.297256589643226  | 5\.104629857953324   | 8\.066583652537123 | 2\.797064039425237  | 5\.628109945722504  | 6\.331731119758382 | 1\.4180537144799796 | 66\.20249184193409  |
| 3     | 6\.467903667112945  | 2\.534717113185624  | 1\.5854643368675156 | 9\.53996983528      | 9\.690688297671034   | 8\.275576133048151 | 3\.741523922560336  | 1\.8790490260574548 | 7\.158097238609412 | 4\.961372443656412  | 61\.7233965687723   |
| 4     | 2\.0983441136030097 | 5\.456592191001432  | 1\.3094966900369656 | 9\.18388361870904   | 3\.3290198344001523  | 6\.962700559185838 | 3\.8053996848046983 | 5\.680612190600297  | 5\.920392514089517 | 2\.6636900997297435 | 37\.405994946255085 |

✅ Ý nghĩa:

- Giúp bạn **xem nhanh dữ liệu thô** sau khi load từ CSV.
- Kiểm tra xem dữ liệu có đúng cấu trúc mong muốn không (tên cột, kiểu dữ liệu, giá trị).

---

## Correlation Matrix (Ma trận tương quan)

```python
# ...code...

plt.figure(figsize=(12, 6))
sns.heatmap(student_score_df.corr(), annot=True, cmap="coolwarm")
plt.show()
```

### 🔎 Giải thích từng dòng:

```python
plt.figure(figsize=(12, 6))
```

- Tạo một khung hình mới với kích thước 12 x 6 inch.
- Giúp biểu đồ rộng, dễ nhìn.

```python
sns.heatmap(student_score_df.corr(), annot=True, cmap="coolwarm")
```

- `student_score_df.corr()`: tính hệ số tương quan **Pearson** giữa các cột số (trả về ma trận).
- `sns.heatmap(...)`: vẽ biểu đồ dạng bản đồ nhiệt (heatmap).
- `annot=True`: hiển thị giá trị số ngay trong từng ô.
- `cmap="coolwarm"`: dùng thang màu xanh → trắng → đỏ để phân biệt giá trị âm – dương.

```python
plt.show()
```

- Hiển thị biểu đồ ra màn hình.

### 📊 Ý nghĩa trong dataset Student Score:

- Vì dữ liệu chỉ có 2 cột số: `Hours Studied` và `Exam Score`, heatmap sẽ là ma trận 2x2:

|                   | Hours Studied | Exam Score |
| ----------------- | ------------- | ---------- |
| **Hours Studied** | 1.0           | ~0.97      |
| **Exam Score**    | ~0.97         | 1.0        |

- Con số ~0.97 (rất gần 1) nghĩa là **mối tương quan tuyến tính rất mạnh**: học nhiều giờ hơn → điểm cao hơn.

✅ Tóm lại: lệnh này giúp bạn **xác nhận rằng mối quan hệ giữa giờ học và điểm số gần như tuyến tính**, nên dùng **Linear Regression** là hợp lý.

### Ví dụ kết quả trực quan:

![](../imgs/student_score_1.png)

## 📊 Cách đọc heatmap:

- **Màu đỏ** → tương quan dương mạnh (giá trị gần +1).
- **Màu xanh** → tương quan âm mạnh (giá trị gần –1).
- **Giá trị gần 0** → hầu như không có mối liên hệ tuyến tính.
- Đường chéo = 1.0 (vì mỗi biến luôn tương quan hoàn toàn với chính nó).

## 🔎 Giải thích các cặp quan trọng trong kết quả của bạn:

- **Hours_Studied ↔ Grades = 0.72**
  → Tương quan dương mạnh: học càng nhiều giờ thì điểm càng cao.
  → Đây là **yếu tố quan trọng nhất** trong dataset này.

- **Self_Study ↔ Grades = 0.44**
  → Tương quan dương vừa phải: tự học có tác động tích cực đến điểm số.

- **Parental_Involvement ↔ Grades = 0.29**
  → Tương quan dương yếu: sự quan tâm của phụ huynh có ảnh hưởng nhưng không mạnh.

- **Tutoring_Hours ↔ Grades = 0.22**
  → Tương quan dương yếu: đi học thêm có giúp tăng điểm nhưng không rõ rệt.

- **Internet_Usage ↔ Grades = –0.29**
  → Tương quan âm yếu: dùng Internet nhiều có thể làm điểm giảm.

- **Sleep_Hours, Extracurriculars, Attendance, Motivation_Level ↔ Grades ≈ 0**
  → Gần như không ảnh hưởng tuyến tính đến điểm số trong dataset này.

## ✅ Tóm lại:

- **Biến quan trọng nhất**: Hours_Studied.
- **Các biến có ảnh hưởng vừa**: Self_Study, Parental_Involvement.
- **Biến ảnh hưởng tiêu cực**: Internet_Usage.
- **Các biến khác**: ít hoặc không có mối quan hệ tuyến tính đáng kể.

---

###

```python
# ...code...

X = student_score_df[["Hours_Studied", "Parental_Involvement", "Tutoring_Hours", "Internet_Usage", "Self_Study"]]
y = student_score_df["Grades"]
```

Rất tốt 👌. Đoạn code bạn vừa viết là bước **chuẩn bị dữ liệu đầu vào (features) và đầu ra (target)** cho mô hình Machine Learning.

### 🔎 Giải thích chi tiết:

```python
X = student_score_df[["Hours_Studied", "Parental_Involvement", "Tutoring_Hours", "Internet_Usage", "Self_Study"]]
```

- Bạn chọn ra **5 cột** từ DataFrame làm **features (đặc trưng)**:

  - `Hours_Studied` → số giờ học.
  - `Parental_Involvement` → mức độ quan tâm của phụ huynh.
  - `Tutoring_Hours` → số giờ học thêm.
  - `Internet_Usage` → thời gian dùng Internet.
  - `Self_Study` → thời gian tự học.

- Đây là biến độc lập (input) mà mô hình sẽ học từ đó để dự đoán điểm số.
- `X` sẽ là một **ma trận 2D**: mỗi hàng = 1 học sinh, mỗi cột = 1 đặc trưng.

```python
y = student_score_df["Grades"]
```

- Đây là **biến mục tiêu (target)**: cột `Grades` (điểm số).
- `y` là một **vector 1D**: chứa nhãn (điểm số) của từng học sinh.

### 📌 Sau bước này:

- `X.shape` → (số_học_sinh, 5)
- `y.shape` → (số_học_sinh,)

Bạn đã sẵn sàng cho bước tiếp theo là:
👉 **chia dữ liệu train/test (`train_test_split`) và huấn luyện mô hình (LinearRegression`)**.

---

```python

# ...code...
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

### 🔎 Giải thích từng tham số:

- **`X, y`**:

  - `X`: ma trận đặc trưng (features).
  - `y`: biến mục tiêu (labels/target).

- **`test_size=0.2`**:

  - 20% dữ liệu sẽ được dùng để kiểm thử (test set).
  - 80% còn lại dùng để huấn luyện (train set).
  - Nếu dataset có 100 học sinh → 80 train, 20 test.

- **`random_state=42`**:

  - “hạt giống ngẫu nhiên” để đảm bảo việc chia dữ liệu **luôn tái lặp được**.
  - Nếu không đặt `random_state`, mỗi lần chạy sẽ có cách chia khác nhau.

### 📌 Sau lệnh này bạn sẽ có:

- `X_train`: đặc trưng của tập huấn luyện.
- `X_test`: đặc trưng của tập kiểm thử.
- `y_train`: nhãn của tập huấn luyện.
- `y_test`: nhãn của tập kiểm thử.

✅ Ý nghĩa:

- Mô hình học trên **train set**.
- Sau đó kiểm tra hiệu quả dự đoán trên **test set** (để đánh giá tổng quát, tránh overfitting).

---

```python
# ...code...
linear_model = LinearRegression()
linear_model.fit(X_train, y_train)
```

### 🔎 Giải thích từng dòng:

```python
linear_model = LinearRegression()
```

- Tạo một **đối tượng mô hình Linear Regression** từ thư viện `sklearn.linear_model`.
- Mặc định mô hình sẽ tìm tham số ( w ) (hệ số/weights) và ( b ) (hệ số chặn/intercept) sao cho **sai số bình phương nhỏ nhất** (OLS – Ordinary Least Squares).

```python
linear_model.fit(X_train, y_train)
```

- **Huấn luyện mô hình** bằng dữ liệu huấn luyện:

  - `X_train`: các đặc trưng (Hours_Studied, Parental_Involvement, …).
  - `y_train`: nhãn (Grades).

- Sau khi chạy xong, mô hình sẽ tính ra:

  - **Các hệ số (coefficients)** → mức độ ảnh hưởng của mỗi feature đến điểm số.
  - **Intercept (bias)** → điểm số khi tất cả feature = 0.

### 📌 Sau bước này bạn có thể:

- Xem hệ số của từng feature:

  ```python
  linear_model.coef_
  ```

- Xem intercept:

  ```python
  linear_model.intercept_
  ```

- Dùng mô hình dự đoán trên dữ liệu mới:

  ```python
  y_pred = linear_model.predict(X_test)
  ```

---

## Dự đoán

```python
# ...code...
y_pred = linear_model.predict(X_test)
y_pred
```

### 🔎 Ý nghĩa từng dòng:

```python
y_pred = linear_model.predict(X_test)
```

- `linear_model`: là mô hình hồi quy tuyến tính (LinearRegression) mà bạn đã **fit** với dữ liệu huấn luyện.
- `.predict(X_test)`: dùng mô hình đã học để **dự đoán giá trị y** (Grades) cho tập kiểm thử (X_test).
- Kết quả: `y_pred` là một **mảng numpy 1D**, chứa điểm số mà mô hình dự đoán.

```python
y_pred
```

- In ra mảng kết quả dự đoán.
- Ví dụ (minh họa):

  ```
  array([75.4, 62.1, 55.3, 89.7, 44.2])
  ```

  Mỗi giá trị tương ứng với **dự đoán điểm số của một học sinh trong X_test**.

### ✅ Tóm lại:

- Đây là bước **dùng mô hình để suy luận (inference)**.
- Sau khi có `y_pred`, bạn nên so sánh với `y_test` (giá trị thật) để đánh giá độ chính xác của mô hình.

---

### 🔎 Các hàm bạn import có ý nghĩa gì?

```python
# ...code...

from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
```

- **`mean_absolute_error(y_test, y_pred)` (MAE)**

  - Sai số tuyệt đối trung bình.
  - Dễ hiểu: trung bình dự đoán lệch bao nhiêu điểm so với thực tế.
  - Đơn vị giống với biến mục tiêu (ở đây là “điểm số”).

- **`mean_squared_error(y_test, y_pred)` (MSE)**

  - Sai số bình phương trung bình.
  - Nhạy với các outlier (sai số lớn bị phóng đại do bình phương).

- **`mean_squared_error(y_test, y_pred, squared=False)` (RMSE)**

  - Căn bậc hai của MSE.
  - Dễ diễn giải hơn vì đơn vị giống với biến mục tiêu.

- **`r2_score(y_test, y_pred)` (R²)**

  - Hệ số xác định.
  - Cho biết mô hình giải thích được bao nhiêu % phương sai của dữ liệu.
  - Giá trị:

    - 1.0 → mô hình hoàn hảo.
    - 0.0 → mô hình không tốt hơn trung bình.
    - < 0 → mô hình còn tệ hơn cả việc đoán trung bình.

👉 Sau bước này, bạn có thể viết code đánh giá như sau:

```python
mae = mean_absolute_error(y_test, y_pred)
mse = mean_squared_error(y_test, y_pred)
rmse = mean_squared_error(y_test, y_pred, squared=False)
r2 = r2_score(y_test, y_pred)

print("MAE:", mae)
print("MSE:", mse)
print("RMSE:", rmse)
print("R² Score:", r2)
```

✅ Tóm lại: bước này sẽ giúp bạn biết **mô hình Linear Regression dự đoán điểm số sinh viên tốt đến mức nào**.

---

```python
# ...code...

mae = mean_absolute_error(y_test, y_pred)
mse = mean_squared_error(y_test, y_pred) # Loss
rmse = np.sqrt(mse)
r2 = r2_score(y_test, y_pred) # Accuracy
```

Đoạn code này chính là bước **tính các chỉ số đánh giá mô hình hồi quy**.

### 🔎 Giải thích chi tiết:

```python
mae = mean_absolute_error(y_test, y_pred)
```

- **MAE (Mean Absolute Error)**
- Sai số tuyệt đối trung bình.
- Trung bình dự đoán lệch bao nhiêu điểm so với thực tế.

---

```python
mse = mean_squared_error(y_test, y_pred) # Loss
```

- **MSE (Mean Squared Error)**
- Sai số bình phương trung bình.
- Thường được dùng như **Loss function** trong huấn luyện mô hình hồi quy.

```python
rmse = np.sqrt(mse)
```

- **RMSE (Root Mean Squared Error)**
- Lấy căn bậc hai của MSE.
- Đơn vị giống với biến mục tiêu (điểm số), dễ hiểu hơn.

```python
r2 = r2_score(y_test, y_pred) # Accuracy
```

- **R² (Coefficient of Determination)**
- Cho biết mô hình giải thích được bao nhiêu % phương sai của dữ liệu.
- Gần giống “độ chính xác” trong phân loại, nhưng dùng cho hồi quy.

### 📌 Ví dụ kết quả (giả sử):

```
MAE: 3.5
MSE: 20.4
RMSE: 4.5
R²: 0.87
```

➡️ Nghĩa là mô hình dự đoán điểm số trung bình lệch khoảng **3.5 – 4.5 điểm**, và giải thích được **87% biến thiên của dữ liệu**.

---

```python
# ...code...

print(f"Model Accuracy: {r2}")
```

Đoạn này là bước cuối để **in ra độ chính xác (R² Score) của mô hình** 👇

### 🔎 Ý nghĩa:

- In ra giá trị **R² (Coefficient of Determination)** đã tính ở bước trước.
- `r2` thể hiện mô hình giải thích được bao nhiêu % sự biến thiên trong dữ liệu:

  - **1.0** → mô hình hoàn hảo.
  - **~0.8 – 0.9** → mô hình dự đoán khá tốt.
  - **0.5 – 0.7** → mô hình chấp nhận được, nhưng có thể cải thiện.
  - **< 0** → mô hình tệ, dự đoán còn kém hơn cả giá trị trung bình.

### 📌 Ví dụ kết quả in ra:

```
Model Accuracy: 0.872
```

👉 Nghĩa là mô hình Linear Regression giải thích được khoảng **87.2% phương sai của điểm số sinh viên**.

✅ Tóm lại: lệnh này in ra “độ chính xác” (theo nghĩa hồi quy), giúp bạn đánh giá mô hình có **học tốt hay chưa**.

---

```python
# ...code...

joblib.dump(linear_model, "student_scores_model.pkl")
```

### 🔎 Cách hoạt động:

- **`linear_model`** → mô hình Linear Regression bạn đã train xong.
- **`"student_scores_model.pkl"`** → tên file lưu trên ổ cứng (đuôi `.pkl` thường dùng cho pickle/joblib).
- Sau khi chạy, file này sẽ được tạo trong thư mục làm việc.

### 📌 Lợi ích:

- Tiết kiệm thời gian: không phải train lại mỗi lần chạy code.
- Tiện triển khai: có thể load file mô hình này vào ứng dụng web/app để dự đoán trực tiếp.

### 🔎 Cách load lại mô hình sau này:

```python
loaded_model = joblib.load("student_scores_model.pkl")
y_pred_new = loaded_model.predict(X_test)
```

✅ Tóm lại: bạn vừa **đóng gói mô hình** để tái sử dụng – đây là một bước quan trọng trước khi triển khai ML vào thực tế.

---

Chuẩn rồi bạn 👍, đến đây là **trọn vẹn một pipeline Machine Learning cơ bản** với bài toán **Student Scores**.

---

## 📝 Tóm tắt toàn bộ quy trình bạn đã làm:

1. **Import thư viện**: pandas, numpy, sklearn, matplotlib, seaborn, torch, joblib.
2. **Load dữ liệu** (`read_csv`) và khám phá (`info()`, `describe()`, `head()`).
3. **Phân tích dữ liệu**: heatmap để xem tương quan giữa các biến.
4. **Chọn features và target**: `X` (Hours_Studied, Parental_Involvement, …), `y` (Grades).
5. **Chia dữ liệu** train/test: `train_test_split`.
6. **Huấn luyện mô hình**: Linear Regression.
7. **Dự đoán**: `predict(X_test)`.
8. **Đánh giá mô hình**: MAE, MSE, RMSE, R².
9. **In kết quả**: `print(f"Model Accuracy: {r2}")`.
10. **Lưu mô hình**: `joblib.dump(...)` để tái sử dụng.

## ✅ Kết quả học được

- Bạn đã hiểu **Linear Regression** dự đoán điểm số dựa trên nhiều yếu tố.
- Đã biết cách **đánh giá mô hình** bằng các chỉ số chuẩn.
- Đã biết cách **lưu mô hình** để triển khai sau này.
