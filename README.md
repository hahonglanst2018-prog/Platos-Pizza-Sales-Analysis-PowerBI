# Platos-Pizza-Sales-Analysis-PowerBI
Đồ án kết thúc khóa Data: Phân tích doanh thu &amp; xây dựng Dashboard quản trị Plato's Pizza 2015 bằng Power BI.
# 🍕 Phân Tích Dữ Liệu Bán Hàng & Xây Dựng Dashboard Quản Trị Plato’s Pizza (2015)

**Đồ án kết thúc khóa học Data Analytics — Lớp DX16 (S.O.C Institute)**  
* **Học viên thực hiện:** Hà Hồng Quang  
* **Công cụ sử dụng:** Power BI Desktop, Power Query, DAX, Excel  

---

## 📌 1. Tổng Quan Dự Án
Dự án phân tích toàn bộ **48.620 dòng giao dịch** (tương ứng **21.350 đơn hàng** và **49.574 chiếc bánh**) của cửa hàng Plato’s Pizza trong năm 2015 nhằm giải quyết bài toán tối ưu vận hành bếp, quản trị tồn kho nguyên liệu và gia tăng giá trị đơn hàng trung bình (AOV).

### Mô hình dữ liệu (Data Model - Star Schema)
Dữ liệu thô được làm sạch qua **Power Query** và chuẩn hóa thành mô hình quan hệ 5 bảng gồm:
* `pizza_sales` (Fact Table): Lưu trữ giao dịch bán hàng chi tiết và cột tách giờ `Order Hour`.
* `Date`: Bảng lịch chuẩn 365 ngày (năm 2015) phục vụ phân tích chuỗi thời gian và `PREVIOUSMONTH`.
* `Dim_Orders`: Phân nhóm quy mô giỏ hàng (`1 bánh`, `2-3 bánh`, `4+ bánh`).
* `Dim_Ingredients`: Tách chuỗi nguyên liệu thành từng dòng độc lập (91 biến thể bánh) tránh trùng lặp doanh thu.
* `Measures_`: Hệ thống 8 chỉ số DAX cốt lõi (`Total Revenue`, `AOV`, `Revenue MoM %`, `Menu Performance Tier`, `% Peak Hour Revenue`...).

---

## 📊 2. Trực Quan Hóa Dashboard (3 Trang)

### Trang 1: Executive Overview (Tổng quan điều hành)
![Executive Overview](01_Executive_Overview.png)

### Trang 2: Product & Menu Strategy (Chiến lược sản phẩm & Thực đơn)
![Product & Menu Strategy](02_Product_and_Menu_Strategy.png)

### Trang 3: Time & Operations (Thời gian & Vận hành bếp)
![Time & Operations](03_Time_and_Operations.png)

---

## 💡 3. Các Phát Hiện & Đề Xuất Trọng Tâm (Key Insights)
1. **Tối ưu danh mục kích cỡ (Menu Engineering):** Cỡ **L** dẫn đầu doanh thu ($375,3K), trong khi cỡ **XXL** chỉ bán được 28 bánh/năm ($1,0K) gây lãng phí vận hành $\rightarrow$ *Đề xuất cắt bỏ cỡ XXL và bổ sung cỡ M/L cho món bán chạy The Big Meat Pizza (hiện chỉ có cỡ S).*
2. **Thúc đẩy giá trị giỏ hàng (AOV):** Đơn mua lẻ 1 bánh chiếm **38,0%** tổng đơn nhưng chỉ mang về **16,4%** doanh thu (AOV $16,52) $\rightarrow$ *Triển khai Combo Mix & Match 2 bánh giảm 25–30% bánh thứ hai (ưu tiên cặp Hawaiian + Thai Chicken và BBQ Chicken + Pepperoni).*
3. **Lấp đầy khoảng trống công suất:** 4 giờ vàng (`12–13h` và `17–18h`) chiếm **48,1%** doanh thu, trong khi khung `14–16h` và ngày Chủ nhật sụt giảm sâu $\rightarrow$ *Áp dụng Happy Hour khung 14h–16h, Combo Gia đình ngày Chủ nhật và điều phối ca bếp theo Heatmap.*

---

## 📂 4. Cấu Trúc Tài Liệu
* `Bài Báo Cáo.docx`: Báo cáo phân tích chi tiết quy trình làm sạch, Data Model, công thức DAX và 9 insight.
* `Dashboard.pbix`: File báo cáo tương tác Power BI gồm 3 trang liên kết.
* `Data Model - Pizza Sales.xlsx`: Bộ dữ liệu bán hàng Plato's Pizza năm 2015.
* `01_Executive_Overview.png`, `02_Product_and_Menu_Strategy.png`, `03_Time_and_Operations.png`: Hình ảnh xuất trực tiếp từ 3 trang Dashboard.
