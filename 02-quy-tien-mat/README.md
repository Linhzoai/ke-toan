# Trang 2: Quỹ tiền mặt — TK 1111 (`/app/finance/cash`)

Trang **Quỹ tiền mặt (TK 1111)** quản lý toàn bộ dòng tiền mặt thực tế ra vào két của doanh nghiệp — từ lúc lập phiếu thu/chi, thủ quỹ kiểm nhận, kế toán ghi sổ cho đến lúc đối chiếu tiền mặt thực tế trong két cuối ngày/cuối tháng.

> **Nguyên tắc quan trọng:** Hệ thống sử dụng **1 Quỹ Tiền mặt hợp nhất duy nhất** gắn với `TK 1111` (không chia nhiều két VP/Xưởng rời rạc). Tiền chi có hóa đơn đỏ hay không hóa đơn đều đi qua cùng một Sổ Quỹ này và được phân biệt bằng trạng thái *Có HĐ GTGT* / *Loại trừ B4*.

---

## 1. Cấu trúc các tab trong trang

Trang Quỹ tiền mặt có dải số dư tóm tắt ở đầu trang (*Số dư Quỹ hiện tại đã ghi sổ*, *Thu trong tháng*, *Chi trong tháng*, *Số phiếu nháp chờ ghi sổ*) và **3 tab con**:

| Tab | Tên trên màn hình | Dùng để làm gì? | Tài liệu chi tiết |
|---|---|---|---|
| Tab 1 | **Phiếu Thu / Chi Tiền mặt** | Tạo mới, tìm kiếm, nhập/xuất Excel, in, xác nhận thủ quỹ và ghi sổ các phiếu thu/chi tiền mặt | [Xem hướng dẫn](phieu-thu-chi.md) |
| Tab 2 | **Sổ Quỹ Tiền Mặt (S07-DN)** | Xem nhật ký tiền mặt đã ghi sổ theo chuẩn mẫu S07-DN, kiểm tra tồn đầu – thu – chi – tồn cuối và xuất Excel | [Xem hướng dẫn](so-quy-s07-dn.md) |
| Tab 3 | **Biên bản kiểm kê quỹ** | Đếm từng mệnh giá tiền trong két, so sánh với số dư sổ sách và lập phiếu xử lý chênh lệch nếu thừa/thiếu tiền | [Xem hướng dẫn](bien-ban-kiem-ke-quy.md) |

---

## 2. Hai chế độ lập chứng từ: Chế độ Xưởng & Chế độ Kế toán

Khi bấm **+ Phiếu Thu** hoặc **+ Phiếu Chi** ở góc trên bên phải trang, cửa sổ **Lập chứng từ Kế toán / Phiếu Thu Chi** sẽ mở ra với 2 chế độ chuyển đổi ở trên cùng:

### Chế độ Xưởng (Nhanh) — Dành cho người không chuyên kế toán
Chỉ cần điền các thông tin rất đời thường:
1. **Loại phiếu tiền mặt**: `Phiếu thu tiền mặt` hoặc `Phiếu chi tiền mặt`.
2. **Ngày chi / thu**: ngày thực tế phát sinh giao dịch.
3. **Lý do Thu / Chi thường gặp**: chọn từ danh sách mẫu có sẵn (ví dụ: *Chi mua phụ kiện nhôm kính*, *Thu tiền mặt khách hàng*, *Tạm ứng nhân viên đi lắp đặt*...). Hệ thống sẽ tự động gán tài khoản Nợ/Có ngầm bên dưới cho bạn!
4. **Công trình / Dự án** (nếu lý do có yêu cầu gắn công trình), **Đối tượng** (Khách hàng / Nhà cung cấp / Nhân viên / Khác).
5. **Số tiền (VNĐ)** (hệ thống tự đọc thành chữ để kiểm tra tránh gõ nhầm số 0).
6. Ô tích **Có Hóa đơn GTGT hợp lệ**: tích nếu có hóa đơn đỏ. Nếu là phiếu chi **không có hóa đơn** hoặc chi tiền mặt từ **5 triệu đồng trở lên**, hệ thống sẽ hiện khung cảnh báo rõ tác động đến thuế (`Chỉ tiêu B4`).
7. **Diễn giải** & **Đính kèm ảnh/tệp chứng từ** (chụp ảnh hóa đơn bán lẻ, giấy biên nhận).

### Chế độ Kế toán (Đầy đủ) — Dành cho kế toán chuyên môn
Cho phép nhập chi tiết nhiều dòng định khoản (`TK Nợ` / `TK Có`), tách riêng dòng tiền gốc và dòng thuế GTGT, gắn từng dòng cho công trình/phòng ban/khoản mục chi phí, liên kết hoặc tạo trực tiếp **Hóa đơn GTGT điện tử** ngay trong phiếu.

---

## 3. Luồng xử lý chuẩn một Phiếu Thu / Chi

```mermaid
flowchart LR
    A["Nhân viên / Thủ quỹ<br/>Lập phiếu (Lưu nháp)"] --> B{"Khoản chi không HĐ?"}
    B -- Có --> C["Quản lý bấm<br/>Duyệt nội bộ"]
    B -- Không / Phiếu thu --> D["Thủ quỹ bấm<br/>Thủ quỹ xác nhận"]
    C --> D
    D --> E["Kế toán bấm<br/>Ghi sổ cái"]
    E --> F["Tiền cộng/trừ vào<br/>Sổ Quỹ S07-DN & BCTC"]
```

> Lưu ý: Tùy cài đặt **Người lập ≠ Người ghi sổ** tại trang Thiết lập:
> - Nếu đang **bật**, người tạo phiếu chỉ bấm được **Lưu nháp**, phải có người thứ hai kiểm tra và bấm **Ghi sổ cái**.
> - Nếu đang **tắt** và bạn có quyền ghi sổ, bạn có thể bấm **Lưu & Ghi sổ** ngay lúc tạo phiếu.
