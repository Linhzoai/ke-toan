# Tab 3: Phân bổ chi phí chung (627 / 154)

Tab **Phân bổ chi phí chung** chia đều các khoản chi phí dùng chung toàn xưởng (chưa gắn cho công trình cụ thể nào) sang từng công trình đang thi công trong tháng, giúp báo cáo Lãi/Lỗ của mỗi công trình phản ánh đúng chi phí thực tế.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Trong tháng, xưởng nhôm kính thi công 2 công trình:
- **Công trình A** (chi phí vật tư + nhân công trực tiếp hết `80 triệu`).
- **Công trình B** (chi phí vật tư + nhân công trực tiếp hết `20 triệu`).

Ngoài ra, xưởng tốn thêm `10 triệu` tiền điện nước xưởng, tiền thuê mặt bằng xưởng, khấu hao máy cắt nhôm, lương quản đốc... Những khoản này không thể tách riêng ngay từ đầu cho nhà anh A hay nhà chị B, nên kế toán đưa vào "rổ chung" (**TK 627** theo TT99 hoặc **TK 154 chung** theo TT133).

Cuối tháng, bấm vào tab này, hệ thống sẽ tự chia `10 triệu` chi phí chung đó vào giá vốn 2 công trình theo tỷ lệ (ví dụ theo chi phí trực tiếp: Công trình A chịu `80%` = `8 triệu`, Công trình B chịu `20%` = `2 triệu`).
Đặc biệt, hệ thống **tách riêng 2 phần**: phần chi phí chung *Có HĐ hợp lệ* và phần *Không HĐ (B4)* để không làm lẫn lộn số thuế TNDN của công trình!

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Cuối tháng, **sau khi** đã chạy xong [Khấu hao TSCĐ](khau-hao-tscd.md) và nhập hết chi phí xưởng trong tháng; và **trước khi** chạy [Kết chuyển cuối kỳ](ket-chuyen-cuoi-ky.md).
- **Ai được dùng:** Kế toán (cần quyền ghi sổ để bấm thực thi phân bổ).

---

## 3. Các nút & thao tác từng bước trên màn hình

1. Kiểm tra nhãn **Tiêu thức phân bổ** ở góc phải (cấu hình cố định theo năm tại [Trang 9 → Cấu hình Năm & Tiêu thức 627](../09-thiet-lap/cau-hinh-nam-tieu-thuc-627.md)):
   - *Theo tổng chi phí trực tiếp (621 + 622)*
   - *Theo chi phí nguyên vật liệu trực tiếp (TK 621)*
   - *Theo chi phí nhân công trực tiếp (TK 622)*
2. Chọn **Năm tài chính** và **Tháng**. *(Nếu kỳ này còn TSCĐ chưa chạy khấu hao, màn hình sẽ hiện cảnh báo nhắc bạn chạy khấu hao trước).*
3. *(Tùy chọn)* Nhập **Ngày ghi sổ** (mặc định cuối tháng) và **Diễn giải**.
4. Bấm **Xem trước Phân bổ**:
   - Xem tổng rổ chi phí chung chờ phân bổ (chia làm 2 nhóm: *Được trừ thuế* và *Không HĐ / B4*).
   - Xem bảng tỷ lệ và số tiền phân bổ dự kiến vào `TK 154` của từng công trình.
5. Bấm **Chạy Phân bổ** và xác nhận → Hệ thống tự động tạo và ghi sổ chứng từ phân bổ sang từng công trình.

---

## 4. Lưu ý & lỗi thường gặp

- **Không thấy rổ chi phí chung (`Tổng = 0`):** Nghĩa là mọi chi phí trong tháng đã được gắn thẳng vào từng công trình ngay lúc lập phiếu, hoặc bạn chưa chạy Khấu hao TSCĐ, hoặc chưa ghi sổ các phiếu chi xưởng.
- **Nếu bỏ qua bước này thì sao?** Ở tab tiếp theo (*Kết chuyển Cuối kỳ 911 → 4212*), hệ thống sẽ **chặn không cho kết chuyển** nếu phát hiện trong tháng vẫn còn số dư chi phí chung `627 / 154 chung` chưa phân bổ hết!

---
*Ghi chú phân quyền kỹ thuật: `finance:read` (xem trước), `finance_voucher:post` (chạy phân bổ chi phí chung).*
