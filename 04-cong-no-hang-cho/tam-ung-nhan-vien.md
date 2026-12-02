# Tab 4: Tạm ứng Nhân viên (TK 141)

Tab **Tạm ứng Nhân viên (141)** theo dõi từng nhân viên hoặc đội thợ lắp đặt đã nhận tạm ứng bao nhiêu tiền, đã nộp hóa đơn/hoàn lại tiền thừa bao nhiêu, và hiện tại **còn giữ bao nhiêu tiền chưa quyết toán**.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Đội thợ đi lắp đặt công trình ở tỉnh xa, công ty ứng trước cho anh Nam `5.000.000đ` để đổ xăng, ăn ở và mua vật tư phát sinh.
- Lúc ứng tiền: ghi nhận anh Nam đã tạm ứng `5.000.000đ` (**Nợ TK 141**).
- Khi anh Nam về, đưa hóa đơn xăng xe/ăn ở hết `4.200.000đ` (lập **Chứng từ hoàn ứng**, ghi **Có TK 141**) và nộp lại tiền mặt thừa `800.000đ` (lập **Phiếu thu hoàn ứng**, ghi **Có TK 141**).
- Lúc này cột **Còn phải thu hồi** của anh Nam về `0đ` — hoàn tất tạm ứng!

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Trước khi duyệt tạm ứng đợt mới cho nhân viên/đội thợ (để xem người đó còn nợ tạm ứng cũ chưa hoàn hay không), và cuối tháng để thúc đẩy quyết toán tạm ứng trước khi khóa sổ.
- **Ai được dùng:** Kế toán thanh toán, Thủ quỹ, Quản lý, Chủ doanh nghiệp có quyền xem phân hệ tài chính.

---

## 3. Cấu trúc màn hình & cách theo dõi

Màn hình chia làm 2 phần song song để bạn vừa xem **con số tổng theo từng người**, vừa xem **từng phiếu phát sinh**:

1. **Thanh tìm kiếm & Thẻ tổng:**
   - Gõ tên nhân viên, tên đội thợ hoặc số chứng từ để lọc nhanh cả 2 bảng.
   - Thẻ **Còn nợ tạm ứng 141** hiển thị tổng số tiền nhân viên toàn công ty đang cầm chưa hoàn ứng (từ đầu năm đến ngày hiện tại).
2. **Bảng bên trái — Tổng hợp theo Nhân viên / Đội thợ:**
   - Liệt kê từng nhân sự với 3 cột tiền: **Đã tạm ứng**, **Đã hoàn ứng**, **Còn phải thu hồi**.
3. **Bảng bên phải — Danh sách chứng từ liên quan đến Nhân viên:**
   - Hiển thị tất cả phiếu chi tạm ứng, phiếu thu hoàn ứng, chứng từ quyết toán tạm ứng gắn với nhân viên. Bấm vào từng phiếu để mở **Chi tiết chứng từ**.

---

## 4. Lưu ý & lỗi thường gặp

- **"Tôi đã chi tiền cho nhân viên đi công tác nhưng không thấy tên nhân viên đó hiện ở bảng bên trái?"**
  Kiểm tra lại Phiếu chi đó:
  1. Phiếu đã được **Ghi sổ** chưa? (Bảng tổng hợp bên trái lấy từ Sổ cái `TK 141` đã ghi sổ).
  2. Phiếu có hạch toán đúng vào **TK 141** và chọn đúng **Đối tượng = Nhân viên** đó chưa? Nếu người lập gõ tên tay vào ô *Người nhận* mà không chọn từ danh sách Nhân viên thì hệ thống không gom được theo từng người.

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance:read` để xem theo dõi tạm ứng nhân viên TK 141.*
