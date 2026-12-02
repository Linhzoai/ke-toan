# Tab 1: Hóa đơn ĐT & Đọc XML (GDT)

Tab **Hóa đơn ĐT & Đọc XML (GDT)** giúp bạn lưu trữ toàn bộ hóa đơn đầu vào (mua nhôm, kính, phụ kiện, điện nước, dịch vụ) và hóa đơn đầu ra (xuất cho khách hàng), đặc biệt hỗ trợ **đọc tự động file `.xml`** chuẩn Tổng cục Thuế mà không phải gõ tay.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Khi nhà cung cấp gửi email cho bạn hóa đơn điện tử, thường có 2 file: file `.pdf` (để người đọc) và file `.xml` (file dữ liệu gốc chuẩn Tổng cục Thuế).
Thay vì ngồi nhìn file PDF rồi gõ tay từng chữ Tên công ty, Mã số thuế, Ký hiệu, Số hóa đơn, Tiền trước thuế, Thuế suất `8%` hay `10%`, bạn chỉ cần **chọn file `.xml`** thả vào XTTech — hệ thống sẽ tự đọc hết toàn bộ thông tin trong 1 giây!

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Hàng ngày/hàng tuần khi nhận được hóa đơn mua hàng của nhà cung cấp hoặc khi xuất hóa đơn bán hàng cho khách; hoặc nhập hàng loạt từ bảng kê Excel hóa đơn.
- **Ai được dùng:** Kế toán thuế, Kế toán thanh toán.

---

## 3. Các nút & thao tác từng bước trên màn hình

### A. Thêm hóa đơn mới bằng Đọc XML (Khuyên dùng)
1. Bấm nút **Đọc XML HĐĐT** ở thanh công cụ (hoặc bấm **+ Thêm hóa đơn** rồi chọn tải XML bên trong biểu mẫu).
2. Chọn tệp `.xml` từ máy tính.
3. Hệ thống tự bóc tách và điền sẵn:
   - *Loại hóa đơn*: Đầu vào (`1331`) / Đầu ra (`33311`)
   - *Mẫu số, Ký hiệu, Số hóa đơn, Ngày hóa đơn*
   - *Mã số thuế, Tên đối tác, Địa chỉ* (tự gợi ý khớp với Khách hàng / Nhà cung cấp sẵn có trong hệ thống)
   - *Tiền chưa thuế, Thuế suất (`0%`, `5%`, `8%`, `10%`, `KCT`, `KKNT`), Tiền thuế GTGT, Tổng tiền thanh toán* (hỗ trợ cả hóa đơn có nhiều mức thuế suất)
   - *Cảnh báo tự động*: báo nếu hóa đơn bị **trùng số** đã tồn tại hoặc có sai lệch cần kiểm tra.
4. Kiểm tra các ô **Tài khoản thuế** (mặc định `1331` / `33311`), **Chỉ tiêu tờ khai GTGT**, tích **Được trừ / Đủ điều kiện khấu trừ**, chọn **Trạng thái** (`Hợp lệ / Đang dùng`, `Điều chỉnh`, `Thay thế`, `Đã hủy`) và bấm **Lưu**.

### B. Tìm kiếm, Lọc, Nhập/Xuất Excel & Kiểm tra cảnh báo
- **Hộp cảnh báo hóa đơn thiếu thanh toán không dùng tiền mặt / lỗi**: nếu có hóa đơn đầu vào giá trị lớn hoặc cần rà soát trong quý, hệ thống sẽ hiện cảnh báo kèm nút mở nhanh sang trang BCTC & Kê khai Thuế.
- **Tìm kiếm & Bộ lọc**: lọc theo *Loại HĐ* (`Đầu vào` / `Đầu ra`), *Thuế suất*, *Khấu trừ* (`Đủ ĐK khấu trừ` / `Không được khấu trừ`), *Trạng thái* và *Khoảng ngày hóa đơn*.
- **Xuất Excel / Nhập Excel / Xóa hàng loạt**: hỗ trợ tải file mẫu bảng kê hóa đơn Excel để nhập nhiều hóa đơn cùng lúc.
- **Liên kết chứng từ**: cột chứng từ trên bảng cho biết hóa đơn đã gắn với Phiếu chi / Ủy nhiệm chi / Báo Có nào chưa; bấm vào số chứng từ để mở chi tiết.

---

## 4. Lưu ý & lỗi thường gặp

- **"Tôi bấm Đọc XML nhưng báo trùng hóa đơn đã tồn tại?"**
  Tờ hóa đơn cùng Ký hiệu, Số hóa đơn và Mã số thuế người bán đã được nhập trước đó rồi (có thể do ai đó đã nhập khi lập Ủy nhiệm chi). Hãy tìm kiếm lại số hóa đơn đó trong bảng thay vì tạo trùng.
- **Hóa đơn bị hủy hoặc bị thay thế:** Nếu nhà cung cấp xuất hóa đơn mới thay thế/điều chỉnh hóa đơn cũ, đừng xóa mất dấu vết nếu không cần — hãy mở hóa đơn cũ chuyển trạng thái sang **Đã hủy** hoặc **Thay thế** và nhập hóa đơn mới vào.

---
*Ghi chú phân quyền kỹ thuật: `finance:read` (xem/xuất), `finance_voucher:create` (thêm/đọc XML/nhập Excel), `finance_voucher:update` (sửa), `finance_voucher:delete` (xóa), `finance_statutory:read` (xem cảnh báo hóa đơn từ hệ thống kê khai).*
