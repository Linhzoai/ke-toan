# Tab 4: BCTC (TT99)

Tab **BCTC (TT99)** tổng hợp toàn bộ sổ sách kế toán của doanh nghiệp thành bộ **Báo cáo tài chính chuẩn Thông tư 99/2025/TT-BTC**, phục vụ nộp cơ quan thuế cuối năm, vay vốn ngân hàng hoặc báo cáo cổ đông.

---

## 1. Các biểu mẫu Báo cáo tài chính hỗ trợ

1. **Mẫu B01-DN — Báo cáo Tình hình tài chính (Cân đối kế toán)**: cho biết tại thời điểm cuối kỳ, doanh nghiệp có bao nhiêu **Tài sản** (tiền, công nợ phải thu, hàng tồn kho, máy móc) và **Nguồn vốn** (nợ phải trả, vốn góp, lợi nhuận để lại). Nguyên tắc bắt buộc: `Tổng Tài sản = Tổng Nguồn vốn`.
2. **Mẫu B02-DN — Báo cáo Kết quả hoạt động kinh doanh**: cho biết doanh thu, giá vốn, chi phí bán hàng/quản lý, lợi nhuận kế toán, chi phí thuế TNDN và **Lợi nhuận sau thuế** trong kỳ.
3. **Mẫu B03-DN — Báo cáo Lưu chuyển tiền tệ (Trực tiếp)**: phân tích dòng tiền thu/chi theo 3 luồng: *Hoạt động kinh doanh*, *Hoạt động đầu tư*, *Hoạt động tài chính*.
4. **Mẫu B09-DN — Thuyết minh Báo cáo tài chính**: bản giải trình chi tiết các chính sách kế toán và số liệu bổ sung cho B01/B02/B03.
5. **Mẫu S06-DN — Bảng Cân đối Tài khoản**: bảng tổng hợp số dư và phát sinh của các tài khoản theo chuẩn BCTC.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Cuối năm tài chính (chọn loại kỳ ở đầu trang là **Theo Năm (BCTC & QT)**) hoặc cuối quý khi cần kiểm tra sức khỏe tài chính chuẩn BCTC.
- **Ai được dùng:** Kế toán tổng hợp, Kế toán trưởng, Giám đốc.

---

## 3. Các nút & thao tác từng bước trên màn hình

1. Ở bộ chọn kỳ trên đầu trang, chọn **Năm** và loại kỳ **Theo Năm (BCTC & QT)** (hoặc Quý).
2. Chọn **Mẫu Báo cáo tài chính** cần xem (`B01-DN`, `B02-DN`, `B03-DN`, `B09-DN`, `S06-DN`).
3. *(Với B01-DN, B02-DN, B03-DN)* Có công tắc **Ẩn chỉ tiêu = 0 theo TT99**: bật lên để bảng báo cáo gọn gàng, chỉ hiện các dòng có số liệu; tắt đi nếu muốn xem toàn bộ danh mục chỉ tiêu kể cả dòng bằng `0`.
4. *(Riêng với B03-DN)* Có nút **Gán mã dòng tiền cho chứng từ (Backfill Cashflow)** nếu bạn muốn hệ thống tự động phân loại lại mã lưu chuyển tiền tệ cho các chứng từ thu/chi cũ trước khi tính `B03-DN`.
5. Bấm **Lập hồ sơ / Tính lại** → Kiểm tra từng chỉ tiêu (có thể bấm vào từng dòng để **khoan sâu** xem số liệu lấy từ tài khoản/chứng từ nào) → Bấm **Đối chiếu** → **Duyệt** → **Xuất Excel**.

---

## 4. Lưu ý & lỗi thường gặp

- **Trước khi lập BCTC năm**, đảm bảo đã hoàn tất [Kết chuyển cuối kỳ (911 → 4212)](../05-tong-hop-khoa-so/ket-chuyen-cuoi-ky.md) cho đủ 12 tháng trong năm! Nếu chưa kết chuyển hết các tài khoản doanh thu/chi phí về `4212`, Bảng Cân đối kế toán `B01-DN` sẽ không cân (`Tổng Tài sản ≠ Tổng Nguồn vốn`).
- Nếu chưa từng nhập **Số liệu so sánh năm trước** khi mới dùng hệ thống, bạn có thể nhập cột đầu năm/năm trước tại [Trang 9 → Cấu hình Năm & Tiêu thức 627](../09-thiet-lap/cau-hinh-nam-tieu-thuc-627.md) (mục *Số liệu so sánh*).

---
*Ghi chú phân quyền kỹ thuật: `finance_statutory:read` (xem), `finance_statutory:prepare` (tính lại, backfill dòng tiền, đối chiếu), `finance_tax:approve_filing` (duyệt), `finance_statutory:export` (xuất).*
