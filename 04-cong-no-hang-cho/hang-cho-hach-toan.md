# Tab 1: Hàng chờ hạch toán (Bán tự động)

Tab **Hàng chờ hạch toán** tập hợp các chứng từ phát sinh từ các bộ phận khác (Dự án, Kho, Đặt kính, Bảng lương) đang chờ kế toán kiểm tra và chuyển thành chứng từ kế toán chính thức.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Hãy tưởng tượng bàn làm việc của kế toán có một **Khay hồ sơ chờ duyệt**:
- Khi nhân viên kinh doanh ghi nhận khách thanh toán đợt 1 trên Dự án → 1 dòng xuất hiện ở đây (*Thu tiền hợp đồng dự án*).
- Khi thủ kho nhập nhôm hoặc xuất vật tư cho công trình → 1 dòng xuất hiện (*Phiếu nhập / xuất kho vật tư*).
- Khi đặt lô kính cường lực từ nhà máy → 1 dòng xuất hiện (*Đơn đặt kính nhà máy*).
- Khi nhân sự chốt lương tháng → 1 dòng xuất hiện (*Bảng lương & Chấm công*).

Kế toán xem danh sách này và bấm **Import nhanh** (nếu gợi ý của hệ thống đã chuẩn) hoặc **Cấu hình & Import** (để chỉnh lại tài khoản/ngân hàng/hóa đơn trước khi tạo phiếu).

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Hàng ngày hoặc 2–3 ngày một lần, và bắt buộc xử lý hết trước khi khóa sổ cuối tháng để số liệu kho, dự án và kế toán khớp nhau.
- **Ai được dùng:** Kế toán (cần quyền tạo chứng từ để nhập từ hàng chờ).

---

## 3. Các nút & thao tác từng bước trên màn hình

### Bước 1: Tìm và lọc hồ sơ trong hàng chờ
- **Ô tìm kiếm**: tìm theo mã nguồn, tên đối tác, công trình hoặc nội dung.
- **Bộ lọc (FilterDrawer)**: lọc theo **Nguồn chứng từ** (`Thu tiền hợp đồng dự án`, `Phiếu nhập / xuất kho vật tư`, `Đơn đặt kính nhà máy`, `Bảng lương & Chấm công`) và khoảng ngày phát sinh.
- **Trạng thái hiển thị**: chuyển giữa `Chờ hạch toán` (mặc định) và `Tất cả (Gồm đã import)` để xem lại các mục đã từng chuyển sang chứng từ.

### Bước 2: Chuyển hồ sơ thành chứng từ kế toán
Mỗi dòng trên bảng hiển thị nguồn gốc, số tiền và gợi ý của hệ thống (có HĐ GTGT hay Không HĐ `627/642 — B4`):
- **Cách 1 — Import nhanh:** Khi mọi thông tin hệ thống gợi ý (loại phiếu, tài khoản Nợ/Có, ngân hàng, khoản mục, hóa đơn) đã đúng, bấm nút nạp nhanh trên dòng đó → Hệ thống tạo ngay một **chứng từ nháp** (hoặc tự ghi sổ nếu bạn có quyền và công ty không bật tách quyền Người lập ≠ Người ghi sổ).
- **Cách 2 — Cấu hình trước khi Import:** Mở ngăn kéo cấu hình của dòng đó để chọn lại:
  - Loại chứng từ (`Phiếu thu`, `Báo Có`, `Phiếu chi`, `Ủy nhiệm chi`, `Chứng từ nghiệp vụ khác`...)
  - Tài khoản ngân hàng (nếu thu/chi qua ngân hàng)
  - Tài khoản Nợ, Tài khoản Có, Khoản mục chi phí, Mẫu định khoản
  - Trạng thái Có Hóa đơn GTGT hay không
  - Sau đó bấm xác nhận tạo chứng từ.

### Bước 3: Kiểm tra lại chứng từ vừa tạo
Với mục đã import, bạn có thể bấm trực tiếp vào **Số chứng từ** mới sinh để mở **Chi tiết chứng từ** kiểm tra và bấm **Ghi sổ cái** (nếu đang là Nháp).

---

## 4. Luồng chạy ngầm

```mermaid
flowchart LR
    S["Dự án / Kho / Đơn kính / Bảng lương"] --> Q["Hàng chờ hạch toán<br/>(Chờ hạch toán)"]
    Q -- "Import nhanh hoặc Cấu hình" --> V["Chứng từ kế toán<br/>(Nháp hoặc Đã ghi sổ)"]
    V -- "Ghi sổ cái" --> GL["Sổ Cái, Công nợ & Lãi lỗ Công trình"]
```

---

## 5. Lưu ý & lỗi thường gặp

- **Nhãn "Không HĐ (627/642 — B4)" trên dòng hàng chờ:** Hệ thống cảnh báo trước rằng chứng từ nguồn này chưa có hóa đơn GTGT hợp lệ. Nếu thực tế bạn có giữ hóa đơn đỏ (ví dụ hóa đơn kính nhà máy), hãy mở **Cấu hình & Import** để bật sang *Có HĐ GTGT* hoặc bổ sung hóa đơn ở trang Thuế.
- **Không thấy dòng nào dù bên Kho vừa nhập hàng:** Kiểm tra xem ô trạng thái lọc đang để *Chờ hạch toán* hay *Tất cả*, hoặc kiểm tra lại bên Kho phiếu nhập đó đã được xác nhận hoàn tất chưa.

---
*Ghi chú phân quyền kỹ thuật: `finance:read` (xem hàng chờ), `finance_voucher:create` (import thành chứng từ), `finance_voucher:post` (tự động ghi sổ nếu tắt chế độ Người lập ≠ Người ghi sổ).*
