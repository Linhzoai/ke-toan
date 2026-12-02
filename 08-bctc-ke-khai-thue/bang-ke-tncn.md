# Tab 3: Bảng kê TNCN

Tab **Bảng kê TNCN** là nơi lập danh sách chi tiết thu nhập và thuế Thu nhập cá nhân (TNCN) đã khấu trừ cho từng nhân viên và thợ vãng lai trong kỳ, làm dữ liệu đầu vào cho **Tờ khai 05/KK-TNCN**.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Để kê khai thuế TNCN cho Nhà nước, cơ quan thuế không chỉ cần con số tổng, mà cần biết rõ **ai đã nhận thu nhập, mã số thuế/CCCD là gì, thuộc nhóm hợp đồng nào, được giảm trừ bản thân/người phụ thuộc/bảo hiểm bao nhiêu và bị khấu trừ bao nhiêu tiền thuế**:
- **HĐLĐ ≥ 3 tháng (Lũy tiến)**: nhân viên chính thức ký hợp đồng dài hạn, được tính giảm trừ gia cảnh (`11 triệu` bản thân + người phụ thuộc + bảo hiểm) trước khi tính thuế theo biểu lũy tiến.
- **Vãng lai / < 3 tháng (10%)**: thợ thời vụ, thợ lắp đặt ngoài nhận công nhật/khoán từ `2 triệu/lần` trở lên (khấu trừ `10%` nếu không có cam kết).
- **Không cư trú (20%)**: cá nhân không cư trú tại Việt Nam.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Hàng tháng hoặc hàng quý trước khi bấm tính **Tờ khai 05/KK-TNCN**.
- **Ai được dùng:** Kế toán tiền lương / Kế toán thuế, Kế toán trưởng.

---

## 3. Các nút & thao tác từng bước trên màn hình

Bạn có **3 cách** để đưa dữ liệu vào Bảng kê TNCN:

1. **Cách 1 — Đồng bộ từ Sổ cái (TK 334 / 3335):** Bấm nút đồng bộ để hệ thống tự kéo số liệu chi lương (`TK 334`) và thuế TNCN đã hạch toán (`TK 3335`) trong kỳ vào bảng kê.
2. **Cách 2 — Nhập từ Excel:** Mở hộp thoại nhập Excel, tải file mẫu bảng lương/TNCN, điền danh sách nhân sự và tải lên.
3. **Cách 3 — Thêm hoặc sửa trực tiếp trên bảng:**
   - Thêm dòng mới hoặc chỉnh sửa trực tiếp các cột: *Họ tên*, *MST*, *CCCD/CMND*, *Loại hợp đồng*, *Thu nhập chịu thuế*, *Giảm trừ bản thân*, *Số người phụ thuộc & Tiền giảm trừ*, *Bảo hiểm*, *Giảm trừ khác*, *Thuế TNCN đã khấu trừ*.
   - Hệ thống tự động trừ các khoản giảm trừ để ra **Thu nhập tính thuế**.
4. Sau khi chỉnh sửa xong, **bắt buộc bấm nút Lưu bảng kê** để lưu lại dữ liệu trước khi sang Tab 2 bấm *Tính lại* tờ khai `05/KK-TNCN`.

---

## 4. Lưu ý & lỗi thường gặp

- **"Tôi đã sửa số tiền trên Bảng kê TNCN nhưng qua Tờ khai 05/KK-TNCN vẫn thấy số cũ?"**
  Kiểm tra 2 bước: (1) Bạn đã bấm **Lưu** trên Bảng kê TNCN chưa? (2) Sau khi lưu bảng kê, bạn đã bấm **Tính lại** trên tờ khai `05/KK-TNCN` chưa?
- Đừng quên kiểm tra cổng đối chiếu **RC-06** (khớp `05/KK-TNCN` với Sổ cái `TK 334 / 3335`): nếu bảng kê lệch với tiền thuế đã hạch toán trên `TK 3335`, hệ thống sẽ chặn không cho xuất XML tờ khai `05/KK-TNCN`.

---
*Ghi chú phân quyền kỹ thuật: `finance_statutory:read` (xem), `finance_statutory:prepare` (đồng bộ GL, nhập Excel, lưu bảng kê TNCN).*
