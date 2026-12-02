# Trang 1: Tổng quan tài chính (`/app/finance`)

Trang **Tổng quan tài chính** là "bảng đồng hồ xe" của cả bộ phận tài chính – kế toán. Ngay khi mở vào phân hệ Kế toán, bạn sẽ nhìn thấy toàn bộ bức tranh sức khỏe tài chính của doanh nghiệp trong kỳ đang chọn mà không cần mở từng sổ chi tiết.

> Trang này **không có tab con** — mọi thông tin quan trọng được trình bày trên một màn hình duy nhất.

---

## 1. Hiểu nhanh trang này để làm gì?

Hãy hình dung mỗi sáng chủ xưởng hoặc kế toán muốn kiểm tra nhanh:
- *Trong két còn bao nhiêu tiền mặt? Trong ngân hàng còn bao nhiêu?*
- *Tháng này đã thu/chi bao nhiêu, khách hàng còn nợ bao nhiêu, mình nợ nhà cung cấp nhôm kính bao nhiêu?*
- *Có bao nhiêu phiếu nhân viên mới lập nháp mà kế toán chưa bấm ghi sổ?*
- *Có khoản chi tiền mặt nào vượt ngưỡng 5 triệu đồng gây rủi ro mất khấu trừ thuế không?*

Tất cả câu trả lời đều nằm ở trang **Tổng quan tài chính**.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Đầu ngày để nắm số dư tiền; trong ngày để tạo nhanh Phiếu Thu, Phiếu Chi hoặc Chứng từ kế toán; cuối tuần/cuối tháng để rà soát các hàng chờ còn tồn.
- **Ai được dùng:** Mọi nhân sự có quyền **Xem phân hệ tài chính**. Các nút **+ Phiếu Thu**, **+ Phiếu Chi**, **+ Chứng từ Kế toán** chỉ hiện với người có quyền tạo chứng từ; khung **Nhắc hạn Kê khai Thuế** chỉ hiện với người có quyền xem thuế/BCTC.

---

## 3. Các khu vực & thao tác trên màn hình

### Thanh tiêu đề & Nút thao tác nhanh (trên cùng)
- **Nhãn chế độ kế toán** (ví dụ `TT99` hoặc `TT133`): cho biết doanh nghiệp đang hạch toán theo Thông tư nào.
- **+ Phiếu Thu** / **+ Phiếu Chi**: mở nhanh biểu mẫu **Chế độ Xưởng** để lập phiếu thu/chi tiền mặt trong vài giây.
- **+ Chứng từ Kế toán**: mở biểu mẫu **Chế độ Kế toán** (đầy đủ dòng Nợ/Có, hóa đơn, công trình).
- **Làm mới**: tải lại toàn bộ số liệu mới nhất trên màn hình.

### Bộ lọc kỳ & Nhắc hạn kê khai thuế
- **Từ ngày – Đến ngày**: mặc định là từ đầu tháng đến cuối tháng hiện tại. Đổi khoảng ngày để xem doanh thu, chi phí và biểu đồ theo kỳ bạn muốn.
- **Khung Nhắc hạn Kê khai Thuế Quý**: hiển thị số hồ sơ thuế **Chưa đối chiếu**, số hồ sơ **Lỗi thời** (do có chứng từ mới phát sinh sau khi tính tờ khai) và **Hạn nộp** dự kiến, kèm nút **Mở BCTC & Thuế** để nhảy thẳng sang trang xử lý.

### Lưới 6 thẻ KPI & 2 thẻ tóm tắt Quỹ – Thuế TNDN
Bạn có thể **bấm trực tiếp vào từng thẻ KPI** để nhảy thẳng đến trang chi tiết tương ứng:

| Thẻ KPI | Ý nghĩa | Bấm vào sẽ mở trang |
|---|---|---|
| **Quỹ Tiền mặt (TK 1111)** | Tiền mặt thực tế đã ghi sổ trong két | Quỹ tiền mặt (TK 1111) |
| **Tiền gửi Ngân hàng (112)** | Tổng số dư đã ghi sổ của các tài khoản ngân hàng | Ngân hàng |
| **Doanh thu kỳ** | Tổng doanh thu ghi nhận trong khoảng ngày đang lọc | Báo cáo tài chính |
| **Chi phí kỳ** | Tổng chi phí ghi nhận trong khoảng ngày đang lọc | Báo cáo tài chính |
| **Phải thu KH (TK 131)** | Tổng tiền khách hàng còn nợ công ty | Công nợ → Phải thu 131 |
| **Phải trả NCC (TK 331)** | Tổng tiền công ty còn nợ nhà cung cấp | Công nợ → Phải trả 331 |

Ngay bên dưới 6 thẻ KPI là 2 bảng tóm tắt:
1. **Quỹ Tiền mặt TK 1111 & Ngân hàng**: hiển thị số dư Quỹ tiền mặt (kèm số lượng và giá trị phiếu **nháp** chưa ghi sổ nếu có), **Tổng vốn bằng tiền (1111 + 112)** và số dư chi tiết từng tài khoản ngân hàng.
2. **Lãi / Lỗ Kế toán & Dự toán Thuế TNDN**: hiển thị *Lợi nhuận kế toán*, *Chi phí không được trừ B4*, *Thuế TNDN ước tính*, *Thu nhập chịu thuế*, *NVL/Dở dang không HĐ* và thẻ cảnh báo **Thuế mất khấu trừ ước tính** do thiếu hóa đơn hoặc chi tiền mặt vượt ngưỡng.

### Biểu đồ Dòng tiền (Thu / Chi)
Biểu đồ cột/đường thể hiện tiền thu vào và chi ra theo từng mốc thời gian trong kỳ đang chọn, giúp nhận biết giai đoạn nào chi nhiều (nhập nhôm/kính lô lớn) hay thu nhiều (quyết toán công trình).

### Hàng chờ xử lý, Cảnh báo Thuế & Chứng từ gần đây
- **Cột trái (Hàng chờ & Cảnh báo):**
  - *Phiếu Tiền mặt Nháp chờ ghi sổ*: bấm để sang trang Quỹ tiền mặt duyệt/ghi sổ.
  - *Chứng từ Nháp chờ Kế toán ghi sổ*: bấm để kiểm tra hóa đơn GTGT và ghi Sổ cái.
  - *Hàng chờ bán tự động (HĐ / Kho / Kính)*: bấm để sang trang Công nợ & Hàng chờ nạp nhanh chứng từ từ hợp đồng/kho/đơn kính/bảng lương.
  - *Cảnh báo phiếu chi tiền mặt lớn*: nếu xuất hiện hộp màu đỏ, tức là có phiếu chi tiền mặt `>= 5 triệu đồng` (ngưỡng thanh toán không dùng tiền mặt) cần kiểm tra lại tại trang Thuế & HĐĐT để xử lý chỉ tiêu B4.
- **Cột phải (Chứng từ phát sinh gần đây):** danh sách các phiếu mới nhất (Số CT, Ngày, Loại/Diễn giải, nhãn `Có HĐ`/`Không HĐ`, nhãn thuế `Được trừ`/`B4`, Số tiền, Trạng thái). Bấm vào bất kỳ dòng nào để mở ngăn kéo **Chi tiết chứng từ**.

---

## 4. Lưu ý & lỗi thường gặp

- **"Tại sao tôi vừa lập Phiếu Thu/Chi xong mà số dư Quỹ tiền mặt trên Tổng quan chưa tăng/giảm?"**
  Vì bạn mới bấm **Lưu nháp**. Số dư quỹ và các chỉ số KPI chỉ cộng/trừ các chứng từ đã ở trạng thái **Đã ghi sổ**. Hãy kiểm tra mục *Phiếu Tiền mặt Nháp chờ ghi sổ* và thực hiện Ghi sổ.
- **Số liệu Doanh thu / Chi phí kỳ phụ thuộc vào ô Từ ngày – Đến ngày**: nếu thấy số bằng `0`, hãy kiểm tra lại khoảng ngày bộ lọc trên đầu trang.

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance:read` để vào trang; `finance_voucher:create` để thấy các nút tạo phiếu nhanh; `finance_statutory:read` để thấy nhắc hạn kê khai thuế.*
