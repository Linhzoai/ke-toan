# Tab 1: Phiếu Thu / Chi Tiền mặt

Đây là nơi ghi nhận hàng ngày mọi khoản thu và chi bằng tiền mặt tại két công ty.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Mỗi lần két tiền mặt nhận tiền từ khách/nhân viên hoàn ứng hoặc chi tiền mua vật tư/trả tiền xe/tạm ứng thợ, bạn cần lập một **Phiếu Thu** hoặc **Phiếu Chi** tại đây.

- Phiếu mới lập mặc định có thể ở trạng thái **Nháp** (chưa làm thay đổi số tiền trong sổ quỹ, dùng để kiểm tra hoặc chờ duyệt).
- Khi kế toán bấm **Ghi sổ**, phiếu chuyển sang trạng thái **Đã ghi sổ** và số dư két `TK 1111` lập tức được cập nhật.
- Ví dụ: Anh A đi mua silicone và ốc vít hết `450.000đ` → Lập **Phiếu chi tiền mặt** ở *Chế độ Xưởng*, chọn lý do có sẵn, chụp ảnh hóa đơn bán lẻ đính kèm, bấm **Lưu nháp** → Thủ quỹ giao tiền và bấm **Thủ quỹ xác nhận** → Kế toán kiểm tra rồi bấm **Ghi sổ**.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Ngay khi phát sinh giao dịch thu/chi tiền mặt trong ngày, hoặc khi cần nhập hàng loạt phiếu từ file Excel cũ.
- **Ai được dùng:**
  - Nhân viên / Xưởng / Thủ quỹ: tạo phiếu nháp, in phiếu, xác nhận thủ quỹ.
  - Kế toán: sửa phiếu nháp, ghi sổ cái, bỏ ghi sổ (nếu có quyền), nhập/xuất Excel, xóa phiếu nháp.
  - Quản lý / Kế toán trưởng: bấm **Duyệt nội bộ** đối với các khoản chi không có hóa đơn GTGT.

---

## 3. Các nút & thao tác từng bước trên màn hình

### A. Tìm kiếm, Lọc và Thao tác hàng loạt
- **Ô tìm kiếm**: nhập số phiếu (VD `PT-...`, `PC-...`), tên người nhận/nộp hoặc nội dung diễn giải.
- **Bộ lọc (FilterDrawer)**: lọc theo:
  - *Loại phiếu*: `Phiếu thu` / `Phiếu chi`
  - *Trạng thái*: `Nháp` / `Đã ghi sổ` / `Đã hủy`
  - *Hóa đơn GTGT*: `Có Hóa đơn GTGT` / `Không có Hóa đơn`
  - *Thuế (B4)*: `Được trừ thuế` / `Không được trừ (B4)`
  - *Khoảng ngày*: từ ngày – đến ngày.
- **Xuất Excel**: xuất danh sách phiếu tiền mặt ra file `.xlsx`.
- **Nhập Excel**: tải file mẫu `.xlsx`, điền nhiều phiếu cùng lúc (nhiều dòng cùng *Số phiếu* sẽ tự gộp thành 1 phiếu; nếu để trống *Số phiếu* hệ thống tự cấp số), tải file lên để xem trước, sửa trực tiếp các ô báo lỗi trên bảng, xử lý trùng số (nếu có) rồi bấm **Duyệt nhập** (tạo thành các phiếu **Nháp**).
- **Xóa hàng loạt**: chọn nhiều phiếu đang ở trạng thái **Nháp** để xóa cùng lúc (phiếu *Đã ghi sổ* hoặc *Đã hủy* không thể xóa hàng loạt).

### B. Tạo mới Phiếu Thu / Chi
1. Bấm nút **+ Phiếu Thu** hoặc **+ Phiếu Chi** ở góc trên bên phải trang.
2. Chọn **Chế độ Xưởng (Nhanh)** (cho người mới) hoặc **Chế độ Kế toán (Đầy đủ)**.
3. Điền ngày, lý do/mẫu định khoản, đối tượng, công trình (nếu có), số tiền, tích chọn *Có Hóa đơn GTGT* nếu có hóa đơn, nhập diễn giải và đính kèm ảnh chứng từ.
4. Bấm **Lưu nháp** (hoặc **Lưu & Ghi sổ** nếu được phép).

### C. Thao tác trên từng dòng phiếu (hoặc bên trong Chi tiết chứng từ)
Bấm vào một dòng phiếu để mở ngăn kéo **Chi tiết chứng từ** với đầy đủ các nút:
- **In chứng từ**: in mẫu Phiếu Thu / Phiếu Chi theo chuẩn Thông tư đang áp dụng (TT99 hoặc TT133).
- **Duyệt nội bộ**: hiện với phiếu *không có hóa đơn GTGT*, giúp quản lý xác nhận khoản chi nội bộ này là hợp lệ về mặt quản trị (phải nhập ghi chú duyệt).
- **Thủ quỹ xác nhận**: hiện với phiếu thu/chi tiền mặt chưa xác nhận — xác nhận thủ quỹ đã thực sự nhận hoặc xuất tiền mặt khỏi két.
- **Sửa phiếu**: chỉ dùng được khi phiếu đang là **Nháp**.
- **Ghi sổ cái**: đưa phiếu vào Sổ cái và Sổ quỹ S07-DN.
- **Bỏ ghi sổ**: nếu phiếu đã ghi sổ bị sai, người có quyền bấm *Bỏ ghi sổ* và nhập **lý do** (tối thiểu theo quy định, hệ thống sẽ ghi vào Nhật ký kiểm toán) để đưa phiếu về lại **Nháp** rồi mới sửa hoặc hủy.
- **Hủy phiếu (Void)**: đánh dấu phiếu là *Đã hủy* (giữ lại dấu vết số phiếu, không tính vào sổ).

---

## 4. Luồng chạy ngầm sau khi thao tác

1. Khi bấm **Lưu nháp**: phiếu được lưu vào danh sách với số phiếu tự sinh; ảnh đính kèm được lưu trữ; **chưa** ảnh hưởng đến số dư quỹ `TK 1111` hay báo cáo lãi/lỗ.
2. Khi bấm **Ghi sổ cái**:
   - Hệ thống kiểm tra kỳ kế toán của ngày ghi sổ có bị khóa hay chưa.
   - Kiểm tra quy tắc *Người lập ≠ Người ghi sổ* (nếu bật).
   - Kiểm tra cân đối tổng Nợ = tổng Có.
   - Sinh bút toán vào Sổ Cái và Sổ Quỹ S07-DN; đồng thời nếu phiếu chi tiền mặt `>= 5.000.000đ` (hoặc cộng dồn trong ngày vượt ngưỡng), hệ thống bật cảnh báo thanh toán không dùng tiền mặt và đánh dấu loại trừ **B4** khi tính thuế TNDN.
   - Nếu kỳ đó đã từng lập tờ khai thuế/BCTC trước đó, tờ khai sẽ được đánh dấu **Lỗi thời** để kế toán biết cần tính lại.

---

## 5. Lưu ý & lỗi thường gặp

- **Không thấy nút "Lưu & Ghi sổ" hoặc nút bị mờ:** Do công ty đang bật chế độ **Người lập ≠ Người ghi sổ** tại trang Thiết lập, hoặc tài khoản của bạn không có quyền ghi sổ. Hãy bấm **Lưu nháp** và báo kế toán ghi sổ giúp.
- **Cảnh báo chi tiền mặt ≥ 5 triệu đồng:** Luật thuế không cho khấu trừ thuế GTGT đầu vào và không tính chi phí được trừ TNDN nếu thanh toán tiền mặt từ ngưỡng quy định (hệ thống mặc định cảnh báo từ 5 triệu đồng). Với các khoản chi lớn cho nhà cung cấp, nên chuyển sang **Trang Ngân hàng** lập *Ủy nhiệm chi*.
- **Không sửa/xóa được phiếu:** Phiếu đang ở trạng thái *Đã ghi sổ* hoặc thuộc kỳ đã khóa sổ. Phải mở khóa kỳ (nếu đã khóa) và bấm **Bỏ ghi sổ** trước khi sửa.

---
*Ghi chú phân quyền kỹ thuật: `finance:read` (xem/xuất), `finance_voucher:create` (tạo/nhập Excel), `finance_voucher:update` (sửa/hủy), `finance_voucher:delete` (xóa nháp), `finance_voucher:cashier_confirm` (thủ quỹ xác nhận), `finance_voucher:approve_non_invoice` (duyệt nội bộ không HĐ), `finance_voucher:post` (ghi sổ), `finance_voucher:unpost` (bỏ ghi sổ).*
