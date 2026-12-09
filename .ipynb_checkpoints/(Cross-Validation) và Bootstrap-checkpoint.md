# Xác thực chéo (Cross-Validation) và Bootstrap

## Phần 1: Xác thực chéo (Cross-Validation)

**Xác thực chéo** (Cross-Validation – CV) là kỹ thuật lấy mẫu lại (resampling) dùng để **đánh giá hiệu suất** của mô hình học máy một cách đáng tin cậy hơn, bằng cách chia dữ liệu thành nhiều phần và luân phiên sử dụng chúng cho việc huấn luyện và kiểm tra.

### 1. Tại sao cần xác thực chéo?

* **Giảm sự phụ thuộc vào may rủi:** Nếu chỉ chia dữ liệu thành một tập Train và một tập Test cố định, kết quả đánh giá có thể biến động mạnh tùy thuộc vào cách phân chia ngẫu nhiên.

* **Ước lượng ổn định hơn:** Xác thực chéo giúp ước lượng **lỗi kiểm tra** (test error – sai số trên dữ liệu chưa từng thấy) một cách ổn định và ít thiên lệch hơn.

* **Tối ưu cho tập dữ liệu vừa và nhỏ:** Tận dụng tối đa dữ liệu hiện có cho cả việc học lẫn việc đánh giá khi số lượng mẫu không quá lớn.

### 2. Các phương pháp xác thực chéo phổ biến

#### 2.1. Validation Set Approach (Cách tiếp cận tập kiểm định)

* Chia ngẫu nhiên dữ liệu thành $2$ phần độc lập: tập huấn luyện (Train, ví dụ $70\%$) và tập kiểm định (Validation, $30\%$).

* Huấn luyện mô hình trên tập Train và đánh giá lỗi trên tập Validation.

* **Nhược điểm:**
  * Kết quả ước lượng lỗi có thể thay đổi đáng kể tùy thuộc vào lần chia ngẫu nhiên.
  * Lãng phí dữ liệu huấn luyện do mô hình chỉ được học trên một phần tập dữ liệu gốc (dễ dẫn đến ước lượng lỗi cao hơn thực tế).

#### 2.2. Leave-One-Out Cross-Validation (LOOCV)

* Với tập dữ liệu gồm $n$ quan sát, mỗi lần lặp chỉ giữ lại đúng **$1$ quan sát** làm tập kiểm tra và dùng $n - 1$ quan sát còn lại để huấn luyện.

* Lặp lại quy trình này $n$ lần để mọi quan sát đều được kiểm tra, sau đó lấy trung bình lỗi.

* **Ưu điểm:** Sử dụng gần như toàn bộ dữ liệu để huấn luyện ($n - 1$ mẫu) nên độ chệch (bias) rất thấp và không có yếu tố ngẫu nhiên khi chia tập.

* **Nhược điểm:** Chi phí tính toán cực kỳ lớn (phải huấn luyện mô hình $n$ lần) và phương sai (variance) của ước lượng cao do các tập huấn luyện gần như trùng lặp nhau.

#### 2.3. $k$-Fold Cross-Validation (Phổ biến nhất)

* Chia ngẫu nhiên tập dữ liệu thành **$k$ phần (fold) có kích thước bằng nhau** (thông thường chọn $k = 5$ hoặc $k = 10$).

* Ở mỗi lần lặp thứ $i$ ($i = 1, \dots, k$):
  * Dùng phần thứ $i$ làm tập kiểm tra (Validation/Test).
  * Dùng $k - 1$ phần còn lại để huấn luyện mô hình.

* Kết quả đánh giá cuối cùng là **trung bình cộng** sai số của cả $k$ lần chạy:
  

  $$
  \text{CV}_{(k)} = \frac{1}{k} \sum_{i=1}^{k} \text{Err}_i
  $$

**Minh họa quy trình $5$-Fold Cross-Validation:**

```text
Lần 1: Test = Fold 1 | Train = Fold 2 + Fold 3 + Fold 4 + Fold 5
Lần 2: Test = Fold 2 | Train = Fold 1 + Fold 3 + Fold 4 + Fold 5
...
Lần 5: Test = Fold 5 | Train = Fold 1 + Fold 2 + Fold 3 + Fold 4
→ Kết quả cuối cùng = Trung bình cộng của 5 lần đánh giá
```

### 3. Đánh đổi Bias – Variance khi lựa chọn $k$

| Giá trị $k$ | Độ chệch (Bias) | Phương sai (Variance) | Chi phí tính toán | Khuyến nghị sử dụng |
| :--- | :--- | :--- | :--- | :--- |
| $k = n$ (LOOCV) | Rất thấp | Cao | Rất cao | Ít dùng (trừ khi $n$ rất nhỏ hoặc có công thức tính nhanh) |
| $k = 5$ hoặc $k = 10$ | Cân bằng tốt | Trung bình | Chấp nhận được | **Tiêu chuẩn và phổ biến nhất** |
| $k$ nhỏ (ví dụ $k = 2$) | Cao hơn | Thấp hơn | Nhanh | Ít dùng do thiếu dữ liệu huấn luyện |

> **Thực tế:** Hai mức $k = 5$ và $k = 10$ được chứng minh qua thực nghiệm là điểm cân bằng tối ưu giữa độ chệch (bias), phương sai (variance) và thời gian tính toán.

### 4. Ứng dụng chính của Cross-Validation

* **Ước lượng sai số tổng quát hóa:** Đánh giá khả năng dự đoán thực tế của một mô hình trên dữ liệu mới.

* **Lựa chọn mô hình (Model Selection):** So sánh công bằng hiệu suất giữa các thuật toán khác nhau (như Logistic Regression, LDA, QDA, Random Forest...) trên cùng một bộ phân chia dữ liệu.

* **Tinh chỉnh siêu tham số (Hyperparameter Tuning):** Tìm ra bộ tham số tối ưu, ví dụ như hệ số phạt $\lambda$ trong hồi quy Ridge/Lasso, số lượng láng giềng $K$ trong KNN, hoặc độ sâu của cây quyết định.

### 5. Những lưu ý quan trọng trong thực hành

* **Không dùng CV để tạo mô hình cuối cùng:** Cross-Validation chỉ dùng để *đánh giá* và *lựa chọn* cấu hình mô hình. Sau khi chốt được mô hình và siêu tham số tốt nhất, ta cần huấn luyện lại mô hình đó trên **toàn bộ dữ liệu** trước khi triển khai thực tế.

* **Tránh rò rỉ dữ liệu (Data Leakage):** Mọi bước tiền xử lý (chuẩn hóa dữ liệu, chọn đặc trưng, xử lý mất cân bằng...) phải được thực hiện *bên trong* từng vòng lặp trên tập Train, tuyệt đối không tính toán trên toàn bộ dữ liệu trước khi chia fold.

* **Dữ liệu chuỗi thời gian (Time Series):** Không được xáo trộn ngẫu nhiên các fold vì sẽ làm phá vỡ trật tự thời gian; thay vào đó phải dùng kỹ thuật **Time Series Split** (huấn luyện trên quá khứ, kiểm tra trên tương lai).

---

## Phần 2: Sự khác biệt giữa Cross-Validation và Bootstrap

Cả **Cross-Validation** và **Bootstrap** đều là những kỹ thuật lấy mẫu lại (resampling) nền tảng trong thống kê và học máy, nhưng mục đích sử dụng và cơ chế vận hành có sự khác biệt rõ rệt.

### 1. Khác biệt về mục tiêu cốt lõi

| Tiêu chí | Cross-Validation (CV) | Bootstrap |
| :--- | :--- | :--- |
| **Mục tiêu chính** | Ước lượng **lỗi dự đoán** (test error) của mô hình. | Ước lượng **độ biến thiên** (sai số chuẩn, khoảng tin cậy) của một tham số/thống kê. |
| **Câu hỏi giải quyết** | *"Mô hình này dự đoán chính xác đến mức nào trên dữ liệu mới?"* | *"Ước lượng này (ví dụ hệ số hồi quy $\hat{\beta}$) ổn định và đáng tin cậy đến mức nào?"* |
| **Ứng dụng điển hình** | Đánh giá, so sánh mô hình và tinh chỉnh siêu tham số. | Tính sai số chuẩn (standard error), xây dựng khoảng tin cậy, kiểm định giả thuyết. |

### 2. Cơ chế hoạt động

* **Cross-Validation ($k$-Fold):**
  * Phân chia tập dữ liệu gốc thành $k$ phần **không giao nhau** (lấy mẫu *không hoàn lại*).
  * Mỗi phần lần lượt đóng vai trò làm tập kiểm tra đúng $1$ lần và tham gia vào tập huấn luyện $k - 1$ lần.

* **Bootstrap:**
  * Lấy mẫu ngẫu nhiên **có hoàn lại** (with replacement) từ tập dữ liệu gốc gồm $n$ quan sát để tạo ra $B$ tập dữ liệu mới (bootstrap samples), mỗi tập cũng có kích thước bằng $n$.
  * Do có hoàn lại, trong mỗi tập bootstrap sẽ có những quan sát xuất hiện nhiều lần và khoảng $\approx 36.8\%$ quan sát không xuất hiện lần nào (gọi là tập **Out-of-Bag – OOB**).
  * Tính toán đại lượng thống kê trên từng tập bootstrap, sau đó đo lường độ phân tán của $B$ kết quả thu được.

### 3. Bảng so sánh chi tiết

| Đặc điểm | Cross-Validation | Bootstrap |
| :--- | :--- | :--- |
| **Phương thức lấy mẫu** | Không hoàn lại (phân hoạch tập hợp). | Có hoàn lại (with replacement). |
| **Kích thước tập huấn luyện** | Nhỏ hơn dữ liệu gốc (bằng $\dfrac{k-1}{k} n$). | Bằng đúng kích thước dữ liệu gốc ($n$). |
| **Dữ liệu kiểm tra (bị bỏ ra)** | Cố định theo từng fold. | Tập Out-of-Bag (OOB), thay đổi ngẫu nhiên qua mỗi lần lặp. |
| **Ước lượng lỗi dự đoán** | Rất chuẩn xác và phổ biến. | Có thể dùng OOB error (như trong Random Forest), nhưng ít phổ biến hơn cho các mô hình đơn lẻ. |
| **Ước lượng độ không chắc chắn** | Hạn chế. | Rất mạnh (tính trực tiếp sai số chuẩn và khoảng tin cậy). |
| **Chi phí tính toán** | Thường nhẹ hơn ($k = 5$ hoặc $10$ lần lặp). | Thường nặng hơn (cần lặp lại $B = 100$ đến $1000+$ lần). |
| **Độ chệch ước lượng lỗi** | Thấp (với $k = 5$ hoặc $10$). | Ước lượng lỗi trên tập huấn luyện truyền thống thường hơi lạc quan do trùng lặp mẫu. |

### 4. Khi nào nên chọn phương pháp nào?

* **Chọn Cross-Validation** khi bạn cần:
  * Đánh giá hiệu suất dự đoán tổng quát của mô hình trên dữ liệu chưa biết.
  * So sánh nhiều thuật toán khác nhau (ví dụ: LDA so với Logistic Regression hay Random Forest).
  * Tìm bộ siêu tham số tối ưu cho mô hình.

* **Chọn Bootstrap** khi bạn cần:
  * Đo lường độ tin cậy và tính ổn định của một ước lượng tham số (ví dụ: hệ số $\beta$ trong mô hình hồi quy có biến động mạnh nếu dữ liệu thay đổi nhẹ hay không).
  * Xây dựng khoảng tin cậy cho những đại lượng thống kê phức tạp mà công thức giải tích khó thiết lập (như trung vị, tỷ số phương sai, hay chỉ số AUC).

### 5. Tóm tắt

* **Cross-Validation** (*"Chia để kiểm tra"*): Tập trung vào đánh giá **hiệu suất dự đoán** của mô hình.
* **Bootstrap** (*"Lấy mẫu lại có hoàn lại"*): Tập trung vào định lượng **độ không chắc chắn** của các ước lượng thống kê.

Trong khoa học dữ liệu hiện đại, hai kỹ thuật này thường bổ trợ cho nhau: dùng **Cross-Validation** để chọn mô hình tối ưu nhất, và dùng **Bootstrap** để đánh giá độ tin cậy của các tham số hoặc khoảng dự đoán từ mô hình đó.