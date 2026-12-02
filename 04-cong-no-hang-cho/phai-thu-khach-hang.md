# Tab 2: Phải thu Khách hàng (TK 131)

Tab **Phải thu Khách hàng (131)** cho bạn biết chính xác tại một ngày bất kỳ, **những khách hàng nào đang nợ tiền công ty**, tổng số tiền là bao nhiêu và khoản nợ đó đã quá hạn bao lâu (tuổi nợ).

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Khi bàn giao hoặc xuất hóa đơn cho công trình nhà chị Lan trị giá `100 triệu`, chị Lan mới chuyển cọc `60 triệu` → Chị Lan còn nợ lại `40 triệu`.
Con số `40 triệu` đó chính là **Phải thu Khách hàng (TK 131)**.

Tab này không chỉ liệt kê tổng nợ `40 triệu` mà còn chia thành các cột **Tuổi nợ** (ví dụ: trong hạn, quá hạn 1–30 ngày, 31–60 ngày, 61–90 ngày, trên 90 ngày) để chủ xưởng và bộ phận kinh doanh biết ngay ai đang nợ lâu nhất để đi thu hồi tiền.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Hàng tuần để đôn đốc thu hồi công nợ khách hàng; cuối tháng để đối chiếu công nợ với khách hàng hoặc kiểm tra số dư `TK 131`.
- **Ai được dùng:** Kế toán công nợ, Quản lý dự án/Kinh doanh, Chủ doanh nghiệp có quyền xem phân hệ tài chính.

---

## 3. Các nút & thao tác từng bước trên màn hình

1. **Chọn ngày chốt số liệu (Tại ngày)**: mặc định là ngày hôm nay. Bạn có thể chọn một ngày trong quá khứ (ví dụ cuối tháng trước) để xem tại ngày đó khách còn nợ bao nhiêu.
2. **Tìm kiếm**: gõ tên khách hàng, mã khách hàng hoặc số điện thoại.
3. Xem thẻ **Tổng dư** ngay dưới thanh tìm kiếm: hiển thị tổng số tiền phải thu `TK 131` (tính từ 100% các chứng từ **Đã ghi sổ** trên Sổ Tài chính).
4. **Xem chi tiết Sổ đối chiếu của 1 khách hàng**: bấm trực tiếp vào dòng của khách hàng trên bảng → Cửa sổ **Sổ chi tiết công nợ** mở ra, liệt kê đầy đủ từng chứng từ ghi nợ và từng lần khách thanh toán, kèm số dư tăng/giảm theo ngày. Bấm vào số chứng từ trong sổ để xem chi tiết phiếu thu/báo có/hóa đơn gốc.
5. **Xuất Excel**: bấm nút **Xuất Excel** để tải bảng tổng hợp tuổi nợ phải thu ra file `.xlsx`.

---

## 4. Lưu ý & lỗi thường gặp

- **"Khách hàng vừa chuyển khoản trả nợ rồi nhưng trên bảng Phải thu 131 vẫn chưa trừ?"**
  Kiểm tra 2 việc:
  1. Phiếu **Báo Có NH** hoặc **Phiếu Thu** đã chọn đúng **Đối tượng = Khách hàng đó** và hạch toán vào `TK 131` chưa?
  2. Phiếu thu đó đã ở trạng thái **Đã ghi sổ** chưa? (Nếu vẫn còn là *Nháp* thì số nợ trên `131` chưa giảm).

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance:read` để xem báo cáo tuổi nợ, xem sổ chi tiết đối tượng và xuất Excel.*
