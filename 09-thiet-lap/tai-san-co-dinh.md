# Tab 8: Tài sản cố định

Tab **Tài sản cố định** là nơi khai báo, theo dõi, điều chỉnh giá trị và thanh lý toàn bộ máy móc, thiết bị sản xuất nhôm kính, phương tiện vận tải, nhà xưởng, phần mềm có giá trị lớn và sử dụng lâu dài của công ty.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Một chiếc máy cắt nhôm `120 triệu`, xe tải giao hàng `450 triệu`, hay máy CNC giá `300 triệu` không phải là vật tư tiêu hao hết trong một công trình — chúng là **Tài sản cố định (TSCĐ)**.
Bạn khai báo thông tin của từng tài sản ở tab này **1 lần khi mua về** (hoặc khi nhập danh sách tài sản cũ lúc mới dùng phần mềm), sau đó hàng tháng chỉ cần sang [Trang 5 → Khấu hao TSCĐ](../05-tong-hop-khoa-so/khau-hao-tscd.md) bấm chạy khấu hao tự động.

---

## 2. Các khu vực & thao tác trên màn hình

### A. Khung Đối soát & 4 Thẻ Thống kê
- **Bảng đối soát TSCĐ ↔ Sổ cái (211 / 214)**: kiểm tra nhanh xem tổng nguyên giá và hao mòn lũy kế của danh sách tài sản có khớp với số dư trên Sổ cái hay không (có nút mở nhanh bảng **Số dư đầu kỳ** nếu bị lệch).
- **4 thẻ thống kê**: *Số tài sản* (đang dùng / đã thanh lý), *Tổng nguyên giá*, *Hao mòn lũy kế* (kèm số tài sản đã hết khấu hao), *Giá trị còn lại*.

### B. Tìm kiếm, Lọc & Thao tác trên từng tài sản
- **Tìm kiếm & Bộ lọc**: tìm theo mã hoặc tên tài sản; lọc theo *Nhóm tài sản*, *Nhóm sử dụng* (Sản xuất / Bán hàng / Quản lý), *Trạng thái* và *Tình trạng khấu hao*.
- **+ Khai báo TSCĐ**: nhập mã, tên, nhóm tài sản, bộ phận sử dụng (để hệ thống biết khấu hao chảy vào `627/154`, `641` hay `642`), nguyên giá, hao mòn ban đầu (nếu là tài sản đang dùng từ trước), ngày ghi tăng, ngày bắt đầu khấu hao, số tháng khấu hao.
- **Thao tác trên từng dòng tài sản** (bấm vào dòng để xem ngăn kéo Chi tiết lịch sử):
  - **Sửa**: cập nhật thông tin tài sản khi chưa phát sinh điều chỉnh khóa.
  - **Điều chỉnh**: nâng cấp, sửa chữa lớn làm thay đổi *Nguyên giá* hoặc *Thời gian khấu hao* (có lưu lịch sử điều chỉnh).
  - **Thanh lý**: ghi nhận bán/nhượng bán/hủy tài sản khi không dùng nữa.
  - **Hủy thanh lý**: khôi phục lại trạng thái trước khi thanh lý nếu bấm nhầm.
  - **Xóa**: xóa tài sản nhập nhầm (chỉ dùng được khi tài sản chưa chạy khấu hao).

---

## 3. Lưu ý & lỗi thường gặp

- Khai báo TSCĐ xong nhớ kiểm tra **Ngày bắt đầu khấu hao** và **Tài khoản chi phí khấu hao** (`627` cho máy móc ở xưởng, `642` cho thiết bị văn phòng) để cuối tháng tiền khấu hao chảy đúng nơi khi phân bổ giá thành.
- Mọi thao tác tạo, sửa, xóa, điều chỉnh, thanh lý TSCĐ đều được ghi lại trong [Nhật ký Kiểm toán](nhat-ky-kiem-toan.md).

---
*Ghi chú phân quyền kỹ thuật: `finance:read` (xem, đối soát), `finance_asset:manage` (khai báo, sửa, điều chỉnh, thanh lý, hủy thanh lý, xóa TSCĐ).*
