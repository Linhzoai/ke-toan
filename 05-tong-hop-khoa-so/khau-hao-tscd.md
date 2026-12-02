# Tab 2: Khấu hao TSCĐ (211 / 214)

Tab **Khấu hao TSCĐ** tự động tính toán giá trị hao mòn hàng tháng của máy móc, thiết bị sản xuất nhôm kính, xe tải chở hàng, phần mềm... và sinh ra 1 chứng từ khấu hao tổng hợp cho cả tháng.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Giả sử xưởng mua một chiếc **máy cắt nhôm 2 đầu CNC** trị giá `120 triệu đồng`, dự kiến dùng trong `5 năm` (`60 tháng`).
Thay vì tính toàn bộ `120 triệu` vào chi phí của riêng tháng mua (làm tháng đó lỗ nặng, các tháng sau lại lãi giả), kế toán chia đều ra mỗi tháng `2 triệu đồng` (`120 triệu / 60 tháng`).
Mỗi tháng bạn vào tab này bấm chạy khấu hao 1 lần → Hệ thống tự tính `2 triệu` cho máy cắt nhôm (cùng tất cả tài sản khác đang dùng) và cộng vào chi phí của tháng đó.

> **Thứ tự bắt buộc:** Phải chạy **Khấu hao TSCĐ** *trước* khi chạy **Phân bổ chi phí chung (627 / 154)**, vì tiền khấu hao máy móc sản xuất ở xưởng sẽ chảy vào `TK 627` (hoặc `TK 154` theo TT133) để tiếp tục phân bổ cho các công trình.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Mỗi tháng một lần vào cuối tháng, sau khi đã khai báo đầy đủ các Tài sản cố định mới mua trong tháng (tại [Trang 9 → Tài sản cố định](../09-thiet-lap/tai-san-co-dinh.md)).
- **Ai được dùng:** Kế toán (cần quyền ghi sổ để thực thi chạy khấu hao; mọi người có quyền xem có thể xem trước và xem lịch sử các kỳ đã chạy).

---

## 3. Các nút & thao tác từng bước trên màn hình

1. **Chọn Năm tài chính và Tháng khấu hao** cần tính.
2. *(Tùy chọn)* Chọn **Ngày ghi sổ** (mặc định là ngày cuối cùng của tháng đó) và nhập **Diễn giải** nếu muốn thay đổi nội dung mặc định (`Khấu hao TSCĐ T.../...`).
3. Bấm **Xem trước Khấu hao**:
   - Hệ thống liệt kê chi tiết từng Tài sản cố định đủ điều kiện tính khấu hao trong tháng, số tiền khấu hao kỳ này, tài khoản chi phí (`627` / `6414` / `6424` theo TT99 hoặc `154` / `6421` / `6422` theo TT133) và tài khoản hao mòn (`2141` / `2142` / `2143`).
   - Hệ thống kiểm tra luôn xem tháng đó đã từng chạy khấu hao chưa, hoặc tháng trước đã chạy chưa (tránh nhảy cóc kỳ).
4. Kiểm tra bảng xem trước xong, bấm **Chạy Khấu hao** và xác nhận → Hệ thống tự động tạo và ghi sổ 1 chứng từ tổng hợp (`KH`).
5. **Xem lịch sử & Hủy kỳ khấu hao**: danh sách các kỳ khấu hao đã chạy nằm ngay bên dưới. Bấm vào số chứng từ để xem chi tiết bút toán; nếu phát hiện thiếu tài sản cần khai báo lại, bạn có thể bấm hủy kỳ khấu hao (khi tháng đó chưa bị khóa sổ).

---

## 4. Lưu ý & lỗi thường gặp

- **"Bấm Xem trước nhưng không thấy máy móc mới mua hiện lên?"**
  Kiểm tra lại phần khai báo tài sản tại [Trang 9 → Tài sản cố định](../09-thiet-lap/tai-san-co-dinh.md): tài sản phải có trạng thái đang sử dụng, có **Ngày bắt đầu tính khấu hao** nằm trong hoặc trước tháng đang chạy, và **Giá trị còn lại > 0**.
- **Không chạy được tháng 5 khi chưa chạy tháng 4:** Hệ thống yêu cầu chạy khấu hao nối tiếp tuần tự từng tháng để đảm bảo hao mòn lũy kế và giá trị còn lại không bị nhảy cóc.

---
*Ghi chú phân quyền kỹ thuật: `finance:read` (xem trước, xem lịch sử), `finance_voucher:post` (chạy khấu hao và hủy kỳ khấu hao).*
