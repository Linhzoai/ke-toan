# Tab 4: Hệ thống Tài khoản (Cây TK)

Tab **Hệ thống Tài khoản** hiển thị toàn bộ danh sách tài khoản kế toán dạng **cây phân cấp** (từ tài khoản cha cấp 1 đến tài khoản chi tiết cấp 2, cấp 3), cho phép tìm kiếm, thêm mới hoặc tùy chỉnh tài khoản theo nhu cầu thực tế của xưởng.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Hệ thống tài khoản giống như **tủ hồ sơ có nhiều ngăn lớn, bên trong lại chia thành các ngăn nhỏ**:
- Ngăn lớn `112` (*Tiền gửi ngân hàng* — **TK Tổng hợp / Nhóm cha**, chỉ dùng để cộng gộp xem báo cáo, **không** hạch toán thẳng vào đây).
- Ngăn nhỏ `1121` (*Tiền Việt Nam* — **TK Chi tiết / Hạch toán được**, dùng để chọn khi lập phiếu).

Ngoài ra, mỗi tài khoản có thể gắn các nhãn **Theo dõi chi tiết** (viết tắt trên bảng):
- `KH` (Khách hàng), `NCC` (Nhà cung cấp), `NV` (Nhân viên), `CT` (Công trình), `KM` (Khoản mục chi phí), `NH` (Tài khoản ngân hàng), `VT` (Vật tư).
Ví dụ: `TK 131` gắn nhãn `KH` + `CT` nghĩa là khi chọn `131` trên chứng từ, hệ thống sẽ nhắc/yêu cầu chọn tên Khách hàng để lên đúng bảng công nợ!

---

## 2. Các nút & thao tác trên màn hình

- **Tìm kiếm & Bộ lọc**: tìm theo số hiệu TK hoặc tên TK; lọc theo *Phân loại* (`Tài sản`, `Nợ phải trả`, `Vốn chủ sở hữu`, `Doanh thu & Thu nhập`, `Chi phí & Giá vốn`, `Xác định KQKD`), *Hạch toán* (`TK Chi tiết` / `TK Tổng hợp`), *Trạng thái* (`Đang sử dụng` / `Ngừng theo dõi`).
- **Mở rộng hết / Thu gọn hết**: mở hoặc đóng toàn bộ cây tài khoản chỉ với 1 lần bấm.
- **+ Thêm tài khoản** *(hoặc bấm thêm tài khoản con ngay trên 1 tài khoản cha)*: tạo thêm tài khoản chi tiết mới (ví dụ tách `11211` cho Vietcombank, `11212` cho MBBank nếu muốn).
- **Sửa / Xóa**: chỉnh sửa tên, tính chất Dư Nợ/Dư Có, cờ theo dõi chi tiết, hoặc xóa tài khoản chưa phát sinh chứng từ.

---

## 3. Lưu ý & lỗi thường gặp

- **"Khi lập chứng từ tôi gõ mã TK `111` hoặc `112` nhưng không chọn được?"**
  Vì `111` và `112` là **TK Tổng hợp (Nhóm cha)**. Bạn phải chọn tài khoản chi tiết con bên trong là `1111` hoặc `1121`.
- Không nên xóa các tài khoản gốc chuẩn của Thông tư 99/133; nếu không dùng tài khoản nào, chỉ cần sửa sang trạng thái **Ngừng theo dõi**.

---
*Ghi chú phân quyền kỹ thuật: `finance:read` (xem cây tài khoản), `finance_setting:manage` (thêm, sửa, xóa tài khoản).*
