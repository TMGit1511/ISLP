Dưới đây là bản tóm tắt bài viết **"Data Preprocessing in Python"** trên [GeeksforGeeks](https://www.geeksforgeeks.org/):

### Tổng quan

**Data Preprocessing (Tiền xử lý dữ liệu)** là bước đầu tiên và cốt lõi trong mọi quy trình phân tích dữ liệu hoặc [Machine Learning](https://www.geeksforgeeks.org/machine-learning/machine-learning/). Mục tiêu là làm sạch, biến đổi và tổ chức dữ liệu thô để đảm bảo tính chính xác, nhất quán và sẵn sàng cho việc huấn luyện mô hình — giúp mô hình học được các quy luật có ý nghĩa thay vì nhiễu, tăng độ chính xác dự đoán, rút ngắn thời gian tính toán và hỗ trợ phân tích khám phá dữ liệu (EDA) hiệu quả hơn.

---

### Quy trình 8 bước triển khai bằng Python

1. **Import thư viện và tải dữ liệu:** Chuẩn bị môi trường với các thư viện [pandas](https://www.geeksforgeeks.org/pandas/introduction-to-pandas-in-python/), [numpy](https://www.geeksforgeeks.org/numpy/python-numpy/), [scikit-learn](https://www.geeksforgeeks.org/machine-learning/learning-model-building-scikit-learn-python-machine-learning-library/), [matplotlib](https://www.geeksforgeeks.org/python/python-introduction-matplotlib/) và [seaborn](https://www.geeksforgeeks.org/python/introduction-to-seaborn-python/), sau đó nạp tập dữ liệu mẫu (`diabetes.csv`).
2. **Kiểm tra cấu trúc và dữ liệu thiếu:** Dùng `df.info()` để xem kích thước, kiểu dữ liệu, số giá trị không rỗng và `df.isnull().sum()` để đếm số lượng giá trị thiếu ở từng cột.
3. **Thống kê mô tả và trực quan hóa ngoại lệ (Outliers):** Dùng `df.describe()` để xem các chỉ số thống kê (trung bình, độ lệch chuẩn, min/max, tứ phân vị) và vẽ biểu đồ hộp (`boxplot`) để phát hiện các điểm dữ liệu bất thường.
4. **Loại bỏ ngoại lệ bằng phương pháp IQR:** Tính khoảng tứ phân vị ($IQR = Q_3 - Q_1$), xác định ngưỡng dưới ($Q_1 - 1.5 \times IQR$) và ngưỡng trên ($Q_3 + 1.5 \times IQR$), sau đó lọc giữ lại các giá trị nằm trong khoảng hợp lệ (ví dụ trên cột `Insulin`).
5. **Phân tích tương quan (Correlation Analysis):** Sử dụng `df.corr(numeric_only=True)` và biểu đồ nhiệt (`seaborn.heatmap`) để đánh giá mức độ liên hệ giữa các đặc trưng với biến mục tiêu (`Outcome`).
6. **Trực quan hóa phân phối biến mục tiêu:** Vẽ biểu đồ tròn (`plt.pie()`) để kiểm tra tỷ lệ cân bằng giữa các lớp của biến mục tiêu (`Diabetes` và `Not Diabetes`).
7. **Tách biến đặc trưng (Features) và biến mục tiêu (Target):** Tách tập dữ liệu thành các biến độc lập đầu vào `X` (bỏ cột `Outcome`) và biến phụ thuộc đầu ra `y` (cột `Outcome`).
8. **Co giãn đặc trưng (Feature Scaling):** Đưa các đặc trưng về cùng một thang đo chung:
* **Normalization (Min-Max Scaling):** Dùng `MinMaxScaler` để đưa giá trị về khoảng `[0, 1]` (phù hợp với k-NN, mạng nơ-ron).
* **Standardization:** Dùng `StandardScaler` để chuẩn hóa dữ liệu về phân phối có trung bình bằng `0` và độ lệch chuẩn bằng `1` (phù hợp với các đặc trưng có phân phối chuẩn).



---

### Lợi ích chính

* Làm sạch và tổ chức dữ liệu thô, loại bỏ nhiễu và dữ liệu không liên quan để dự đoán chính xác hơn.
* Xử lý ngoại lệ và đặc trưng dư thừa, giúp giảm hiện tượng học vẹt (overfitting).
* Co giãn dữ liệu giúp giảm thời gian tính toán và tăng tốc độ huấn luyện mô hình.
* Chuyển đổi dữ liệu sang định dạng tương thích với các thuật toán học máy.