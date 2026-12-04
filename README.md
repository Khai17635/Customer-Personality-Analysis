# Customer Personality Analysis

Dự án phân tích dữ liệu nhân khẩu học, hành vi mua sắm, hiệu quả chiến dịch marketing và phân cụm khách hàng dựa trên tập dữ liệu `marketing_campaign.csv` (EDA, K-Means Clustering, PCA 2D và RFM).

## Nguồn dữ liệu
- Dataset: **Customer Personality Analysis** (`marketing_campaign.csv`) trên Kaggle — [imakash3011/customer-personality-analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis).
- Tải file `marketing_campaign.csv` từ trang Kaggle ở trên và đặt vào thư mục làm việc trước khi chạy code.

## Mục tiêu dự án
- Khám phá và làm sạch dữ liệu khách hàng, thực hiện Feature Engineering (`Age`, `Children`, `Total_Spent`, `Total_Purchases`, `Total_Campaigns_Accepted`, `Has_Children`, `Seniority`).
- Phân tích phân bố đơn biến, ma trận tương quan, kênh mua sắm và cơ cấu chi tiêu theo ngành hàng.
- Phân cụm khách hàng bằng thuật toán **K-Means** (chọn `K = 4` theo Elbow Method) và trực quan hóa không gian cụm bằng **PCA 2D**.
- Đánh giá mức độ gắn kết và rủi ro rời bỏ thông qua **RFM** (`Recency`, `Frequency`, `Monetary`) và đề xuất chiến lược marketing riêng cho từng phân khúc.

## Các phân khúc khách hàng
1. **VIP / Premium**: Thu nhập cao, chi tiêu lớn, ít con.
2. **Middle-Class Online**: Thu nhập khá, ưu tiên mua sắm qua Web, ít phụ thuộc vào deals.
3. **Budget Family**: Thu nhập thấp hơn, có con, quan tâm nhiều đến ưu đãi/giảm giá.
4. **Low-Value / Passive**: Tần suất mua thấp, recency cao, nhạy cảm về giá.

## Cấu trúc nội dung chính
- **Phần 1 · Setup & EDA**: Tải dữ liệu, xử lý giá trị thiếu và ngoại lai, tạo các biến đặc trưng.
- **Phần 2 · Univariate Analysis**: Phân bố tuổi, thu nhập, tổng chi tiêu, học vấn, tình trạng hôn nhân và số con.
- **Phần 3 · Correlation Analysis**: Ma trận tương quan Pearson và mối quan hệ giữa thu nhập, tổng chi tiêu và số con.
- **Phần 4 · Campaign & Purchasing Behavior**: Tỷ lệ chấp nhận chiến dịch, so sánh kênh mua sắm (có con vs chưa có con), cơ cấu chi tiêu theo ngành hàng và thu nhập theo học vấn.
- **Phần 5 · K-Means & PCA**: Xác định số cụm tối ưu (`K = 4`), huấn luyện mô hình phân cụm và trực quan hóa bằng PCA 2D.
- **Phần 6 · Segment Profiling**: Phân bố KDE thu nhập/chi tiêu/recency, hành vi theo kênh và tỷ trọng từng phân khúc.
- **Phần 7 · RFM & Churn Risk**: Boxplot và Heatmap chuẩn hóa Z-score cho các chỉ số RFM, chiến dịch đã nhận và thâm niên khách hàng.
- **Phần 8 · Marketing Recommendations**: Infographic tóm tắt hành động đề xuất cho từng nhóm khách hàng.

## Công nghệ sử dụng
- **Ngôn ngữ**: Python
- **Nền tảng**: Google Colab
- **Xử lý dữ liệu & Machine Learning**: `pandas`, `numpy`, `scikit-learn` (`StandardScaler`, `PCA`, `KMeans`)
- **Trực quan hóa dữ liệu**: `matplotlib`, `seaborn`

## Cách chạy
1. Tải file `marketing_campaign.csv` từ [Kaggle](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis) và đặt cùng thư mục với code/notebook.
2. Cài đặt các thư viện cần thiết:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
