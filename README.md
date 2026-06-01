# Khai Thác Dữ Liệu (Data Mining)

Repository tổng hợp bài tập thực hành, bài tập lớn và tài liệu môn **Khai Thác Dữ Liệu (KTDL)**.

- **Sinh viên:** 22280073
- **Cấu trúc:** 9 tuần bài tập thực hành (BTTH) + 3 bài tập lớn (BTLT) + đề bài (PDF) + dữ liệu (CSV/`.data`).
- Mỗi tuần gồm một **Jupyter Notebook** (phần code) và một **báo cáo Word** (phần trình bày, nhận xét).

---

## 📁 Cấu trúc thư mục

```
Data_Mining/
├── BTTH_KTDL_22280073_Tuan{1..9}/      # Bài thực hành từng tuần
│   ├── Bài tập Data Mining Tuần X.ipynb #   Notebook code
│   └── Báo Cáo ... Tuần X.docx          #   Báo cáo
├── BTTH_KTDL_22280073_Tuan{1..9}.zip   # Bản nén của các thư mục tuần
├── KTDL_Tuan{1..9}.pdf                 # Đề bài thực hành từng tuần
├── BTLT_KTDL_22280073_Lan{1,2,3}.docx  # Bài tập lớn (3 đợt)
├── data.csv                            # Mall Customers (phân cụm)
├── data(Tuần 1).csv                    # Dữ liệu nhân viên (tiền xử lý)
├── data(Tuần 4 & 5).csv                # Dữ liệu giao dịch (luật kết hợp)
├── data(Tuần 6).csv                    # Điểm 2D có nhãn cụm
└── arrhythmia.data                     # UCI Arrhythmia dataset
```

---

## 📚 Nội dung theo tuần

| Tuần | Chủ đề | Nội dung chính | Thư viện / công cụ |
|------|--------|----------------|--------------------|
| **1** | Tiền xử lý dữ liệu | Khám phá, làm sạch dữ liệu, xử lý giá trị thiếu (`SimpleImputer`), chuẩn hóa (`StandardScaler`), rời rạc hóa (`KBinsDiscretizer`), giảm chiều (PCA) | `pandas`, `numpy`, `scikit-learn`, `ucimlrepo`, `matplotlib` |
| **2** | Độ đo tương đồng | Độ đo **overlap** và độ đo **tần suất xuất hiện ngược (inverse occurrence frequency)** cho dữ liệu phân loại; tìm láng giềng gần nhất | `scikit-learn` (`NearestNeighbors`), `collections.Counter` |
| **3** | Độ đo khoảng cách chuỗi | **Edit distance**, **LCSS distance**, **DTW distance** (cài đặt thủ công) | `numpy` |
| **4** | Luật kết hợp – Apriori | Thuật toán **Apriori**, sinh tập phổ biến và luật kết hợp | `mlxtend` (`apriori`, `association_rules`, `TransactionEncoder`) |
| **5** | Luật kết hợp – Vertical Apriori / ECLAT | Thuật toán **Vertical Apriori (ECLAT)** | `pyECLAT`, `itertools` |
| **6** | Phân cụm phân hoạch | **K-Means** và **K-Medians** (cài đặt thủ công + trực quan hóa) | `numpy`, `pandas`, `matplotlib` |
| **7** | Phân cụm phân cấp | **Hierarchical clustering**: single / complete / average linkage; tự cài đặt và so sánh với thư viện, vẽ dendrogram | `scipy`, `scikit-learn` (`AgglomerativeClustering`), `seaborn` |
| **8** | Phân cụm mềm | **Gaussian Mixture Model (GMM)** đối chiếu với K-Means | `scikit-learn` (`GaussianMixture`, `KMeans`), `seaborn` |
| **9** | Phân lớp | **Support Vector Machine (SVM)** với các kernel khác nhau; phân lớp trên dữ liệu UCI | `scikit-learn` (`SVC`, `PCA`), `scipy`, `ipywidgets` |

---

## 🗂️ Dữ liệu

| Tệp | Mô tả |
|-----|-------|
| `data(Tuần 1).csv` | Dữ liệu nhân viên (`ID, First/Last Name, Age, Gender, Department, Salary, Date of Joining`) — dùng cho tiền xử lý. |
| `data(Tuần 4 & 5).csv` | Dữ liệu giao dịch dạng giỏ hàng (`Wine, Chips, Bread, Butter, Milk, Apple`) — dùng cho luật kết hợp. |
| `data(Tuần 6).csv` | Tập điểm 2D `(x, y)` kèm nhãn `cluster` — dùng cho phân cụm. |
| `data.csv` | Mall Customers (`CustomerID, Genre, Age, Annual Income, Spending Score`) — dùng cho phân cụm. |
| `arrhythmia.data` | Bộ dữ liệu **UCI Arrhythmia** (chẩn đoán rối loạn nhịp tim) — dùng cho phân lớp/độ đo. |

---

## ⚙️ Cài đặt & chạy

Yêu cầu **Python 3.8+** và Jupyter Notebook/Lab.

```bash
# (Khuyến nghị) tạo môi trường ảo
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS/Linux

# Cài đặt các thư viện cần thiết
pip install numpy pandas scikit-learn matplotlib seaborn scipy \
            mlxtend pyECLAT ucimlrepo ipywidgets jupyter
```

Chạy notebook của tuần cần xem:

```bash
jupyter notebook "BTTH_KTDL_22280073_Tuan1/Bài tập Data Mining Tuần 1.ipynb"
```

> 💡 Một số notebook tải dữ liệu trực tiếp từ kho UCI qua `ucimlrepo.fetch_ucirepo`, nên cần kết nối mạng ở lần chạy đầu.

---

## 📝 Bài tập lớn (BTLT)

- `BTLT_KTDL_22280073_Lan1.docx`
- `BTLT_KTDL_22280073_Lan 2.docx`
- `BTLT_KTDL_22280073_Lan 3.docx`

Ba đợt bài tập lớn trình bày dưới dạng văn bản Word.

---

## 📄 Đề bài

Đề bài thực hành gốc của từng tuần được lưu trong các tệp `KTDL_Tuan{1..9}.pdf`.
