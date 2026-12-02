# Tab 7: Khoản mục Chi phí

Tab **Khoản mục Chi phí** quản lý các danh mục phân loại chi tiết dòng tiền thu/chi (như *Thanh nhôm định hình*, *Kính cường lực*, *Phụ kiện kim khí*, *Nhân công lắp đặt*, *Điện nước xưởng*, *Tiếp khách*, *Văn phòng phẩm*...) để phân tích giá thành và lên báo cáo **Lãi / Lỗ Công trình**.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Tài khoản kế toán cho biết **bản chất kế toán** (ví dụ `TK 642`), nhưng chủ xưởng thường muốn biết cụ thể hơn: *Tháng này tốn bao nhiêu tiền điện nước? Bao nhiêu tiền xăng xe? Bao nhiêu tiền thuê cẩu?*
Đó chính là vai trò của **Khoản mục Chi phí**: mỗi khoản mục được gắn sẵn vào một **Nhóm khoản mục** chuẩn:
- *Nguyên vật liệu trực tiếp*
- *Nhân công trực tiếp*
- *Chi phí sản xuất chung*
- *Thuê ngoài / Gia công*
- *Chi phí bán hàng*
- *Chi phí quản lý doanh nghiệp*
- *Chi phí khác*

Nhờ đó, báo cáo [Lãi / Lỗ Công trình](../07-bao-cao-tai-chinh/lai-lo-cong-trinh.md) mới tách rõ được từng cột chi phí cho bạn xem!

---

## 2. Các nút & thao tác trên màn hình

- **Tìm kiếm & Bộ lọc**: tìm theo Mã KM hoặc Tên khoản mục; lọc theo *Loại dòng* (`Khoản chi phí`, `Khoản thu nhập`, `Thu & Chi`) và *Nhóm khoản mục*.
- **+ Thêm khoản mục** / **Sửa** / **Xóa**:
  - Nhập *Mã KM*, *Tên khoản mục*, *Loại dòng*, *Nhóm khoản mục*.
  - Chọn mặc định *Được trừ* hay *Loại B4* (ví dụ khoản mục chi phí tiếp khách không hóa đơn hoặc phạt vi phạm có thể đặt mặc định là `Loại B4`).
  - Bật/tắt trạng thái *Đang dùng* / *Ngưng*.

---
*Ghi chú phân quyền kỹ thuật: `finance:read` (xem), `finance_setting:manage` (thêm, sửa, xóa khoản mục chi phí).*
