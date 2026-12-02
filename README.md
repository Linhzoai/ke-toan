# Hướng dẫn sử dụng Module Kế toán XTTech

Tài liệu này được viết dành cho **tất cả mọi người** trong doanh nghiệp nhôm kính — từ chủ xưởng, quản lý công trình, nhân viên văn phòng, thủ quỹ cho đến kế toán — giúp bạn hiểu và sử dụng thành thạo phân hệ **Tài chính – Kế toán** mà không cần nền tảng chuyên sâu về kế toán.

---

## 1. Module Kế toán giải quyết việc gì?

Trong thực tế vận hành xưởng nhôm kính, tiền ra vào mỗi ngày đến từ nhiều nguồn: khách hàng đặt cọc công trình, mua thanh nhôm/kính/phụ kiện, trả lương thợ, tiền điện nước, chuyển khoản ngân hàng, hoặc giữ hóa đơn đỏ để kê khai thuế.

Module Kế toán của XTTech gom toàn bộ dòng tiền đó vào **một hệ thống duy nhất** theo chuẩn pháp luật Việt Nam (**Thông tư 99/2025/TT-BTC** hoặc **Thông tư 133/2016/TT-BTC**), giúp bạn trả lời ngay 4 câu hỏi cốt lõi:

1. **Hiện tại công ty còn bao nhiêu tiền?** (Tiền mặt trong két `TK 1111` + Tiền trong từng tài khoản ngân hàng `TK 1121`)
2. **Ai đang nợ mình và mình đang nợ ai?** (Khách hàng chưa trả hết tiền công trình, nhà cung cấp nhôm kính chưa thanh toán, nhân viên đi công trình đang tạm ứng)
3. **Mỗi công trình thực sự lãi hay lỗ bao nhiêu?** (Doanh thu trừ vật tư, nhân công, chi phí xưởng phân bổ)
4. **Cuối tháng / cuối quý nộp thuế như thế nào cho đúng luật?** (Hóa đơn GTGT đầu vào/đầu ra, chi phí bị loại trừ thuế `B4`, tờ khai thuế và Báo cáo tài chính)

---

## 2. Từ điển khái niệm kế toán (dành cho người không chuyên)

Bạn chỉ cần nắm vài khái niệm đơn giản sau là có thể đọc hiểu toàn bộ module:

| Thuật ngữ trên màn hình | Hiểu nôm na bằng ngôn ngữ đời thường | Ví dụ thực tế xưởng nhôm kính |
|---|---|---|
| **Sổ Tài chính hợp nhất** | Hệ thống chỉ dùng **1 bộ sổ duy nhất** cho cả quản trị nội bộ và thuế (không tách 2 sổ), phân biệt bằng nhãn *Có HĐ* / *Không HĐ*. | Chi tiền mua ốc vít ngoài chợ (không hóa đơn) và mua nhôm có hóa đơn đỏ đều ghi chung vào 1 sổ quỹ, nhưng hệ thống tự đánh dấu phần nào được tính chi phí thuế. |
| **Chứng từ / Phiếu** | Tờ giấy (dạng điện tử) ghi lại 1 lần thu tiền, chi tiền, hoặc điều chỉnh sổ sách. | Phiếu thu cọc công trình nhà anh Minh; Ủy nhiệm chi trả tiền cho Nhà cung cấp kính A. |
| **Nháp / Đã ghi sổ / Đã hủy** | **Nháp**: mới tạo để lưu tạm, chưa cộng trừ vào số dư tiền hay báo cáo.<br>**Đã ghi sổ**: đã chốt chính thức, số dư két/ngân hàng/công nợ lập tức thay đổi.<br>**Đã hủy**: hủy bỏ chứng từ sai, không tính vào sổ. | Nhân viên xưởng tạo Phiếu chi **Nháp** mua vật tư 500.000đ. Chiều kế toán kiểm tra đúng mới bấm **Ghi sổ** thì quỹ tiền mặt mới giảm đi 500.000đ. |
| **Người lập ≠ Người ghi sổ** | Quy tắc kiểm tra chéo (Maker–Checker): người tạo phiếu không tự bấm Ghi sổ được, phải có người thứ hai kiểm tra và ghi sổ. | Thủ quỹ tạo phiếu chi tiền mặt (Lưu nháp) → Kế toán trưởng kiểm tra chứng từ rồi bấm Ghi sổ. *(Có thể bật/tắt ở trang Thiết lập)* |
| **Tài khoản (TK) & Nợ / Có** | Mã số dùng để phân loại túi tiền và nguồn tiền. Ví dụ: `1111` = Tiền mặt, `1121` = Tiền ngân hàng, `131` = Khách nợ mình, `331` = Mình nợ nhà cung cấp, `141` = Tạm ứng nhân viên. | Khi ghi **Nợ 1111 / Có 131**: Tiền mặt tăng lên (`1111`) do Khách hàng trả bớt nợ (`131`). Chế độ Xưởng tự điền sẵn Nợ/Có cho bạn, không cần nhớ mã! |
| **Có HĐ GTGT / Không HĐ** | Giao dịch có kèm Hóa đơn điện tử hợp lệ hay không. | Mua thanh nhôm của đại lý có file XML hóa đơn điện tử → **Có HĐ**. Thuê xe ba gác chở hàng trả tiền mặt không hóa đơn → **Không HĐ**. |
| **Chỉ tiêu B4 (Không được trừ thuế TNDN)** | Chi phí thực tế công ty có bỏ tiền ra, nhưng cơ quan thuế **không chấp nhận** trừ khi tính thuế Thu nhập doanh nghiệp (do thiếu hóa đơn hợp lệ, hoặc chi tiền mặt từ ngưỡng quy định trở lên mà không chuyển khoản). | Mua vật tư 6 triệu đồng mà trả tiền mặt (vượt ngưỡng 5 triệu quy định chuyển khoản) → Tiền trong két vẫn giảm 6 triệu, nhưng cuối năm phần 6 triệu này bị đưa vào **B4** để tính thuế TNDN. |
| **Kỳ kế toán & Khóa kỳ** | Mỗi tháng là 1 "kỳ". **Khóa kỳ** giống như khóa két sổ sách tháng đó lại để không ai sửa/thêm/xóa lùi ngày làm lệch báo cáo đã chốt. | Chốt xong sổ tháng 10 thì khóa kỳ tháng 10; từ đó không ai lỡ tay sửa phiếu của tháng 10 được nữa. |
| **Chế độ TT99 / TT133** | Hai bộ quy định mẫu sổ và mã tài khoản của Bộ Tài chính (**TT99/2025** cho DN vừa & lớn, **TT133/2016** cho DN nhỏ & vừa). | Doanh nghiệp chọn 1 lần ở trang Thiết lập, hệ thống tự đổi tên tài khoản và mẫu Báo cáo tài chính tương ứng. |

---

## 3. Quy trình làm việc tổng thể từ ngày thường đến cuối kỳ

```mermaid
flowchart LR
    A["1. Thiết lập ban đầu<br/>(Trang 9)"] --> B["2. Hàng ngày: Thu / Chi<br/>Tiền mặt (Trang 2)<br/>Ngân hàng (Trang 3)<br/>Hóa đơn XML (Trang 6)"]
    B --> C["3. Hạch toán từ Dự án / Kho<br/>Hàng chờ & Công nợ (Trang 4)"]
    C --> D["4. Cuối tháng: Chốt sổ<br/>Khấu hao → Phân bổ 627 →<br/>Kết chuyển 911 → Khóa kỳ (Trang 5)"]
    D --> E["5. Xem Báo cáo & Nộp thuế<br/>Lãi lỗ công trình (Trang 7)<br/>Tờ khai & BCTC (Trang 8)"]
```

---

## 4. Bản đồ 9 trang trong Module Kế toán

| STT | Tên trang trên menu | Đường dẫn | Dùng để làm gì? | Tần suất dùng |
|---|---|---|---|---|
| 1 | [Tổng quan tài chính](01-tong-quan/README.md) | `/app/finance` | Xem nhanh tiền còn bao nhiêu, công nợ, lãi/lỗ, cảnh báo thuế & việc đang chờ xử lý | Hàng ngày |
| 2 | [Quỹ tiền mặt (TK 1111)](02-quy-tien-mat/README.md) | `/app/finance/cash` | Lập phiếu thu/chi tiền mặt, xem Sổ quỹ S07-DN và lập Biên bản kiểm kê két cuối ngày/tháng | Hàng ngày |
| 3 | [Ngân hàng](03-ngan-hang/README.md) | `/app/finance/bank` | Theo dõi số dư từng tài khoản ngân hàng, lập Báo Có (tiền vào), Ủy nhiệm chi (tiền ra), xem Sổ TGNH | Hàng ngày |
| 4 | [Công nợ & Hàng chờ](04-cong-no-hang-cho/README.md) | `/app/finance/debts` | Nhận chứng từ đẩy sang từ Dự án/Kho/Bảng lương; theo dõi nợ Khách hàng (131), Nhà cung cấp (331), Tạm ứng NV (141) | Hàng ngày / Tuần |
| 5 | [Tổng hợp & Khóa sổ](05-tong-hop-khoa-so/README.md) | `/app/finance/closing` | Nhập chứng từ tổng hợp, chạy khấu hao TSCĐ, phân bổ chi phí chung 627/154, kết chuyển 911→4212 và khóa sổ tháng | Cuối tháng |
| 6 | [Thuế & Hóa đơn ĐT](06-thue-hoa-don-dt/README.md) | `/app/finance/tax` | Đọc file XML hóa đơn điện tử, xem bảng kê thuế GTGT đầu vào/ra, kiểm tra danh sách chi phí bị loại trừ B4 | Hàng tuần / Tháng |
| 7 | [Báo cáo tài chính](07-bao-cao-tai-chinh/README.md) | `/app/finance/reports` | Xem Lãi/Lỗ từng công trình, Bảng Cân đối phát sinh, Sổ cái S03b-DN, Lưu chuyển dòng tiền, Sổ TSCĐ | Tuần / Tháng / Quý |
| 8 | [BCTC & Kê khai Thuế](08-bctc-ke-khai-thue/README.md) | `/app/finance/statutory` | Tính tờ khai 01/GTGT, 05/KK-TNCN, 03/TNDN, lập BCTC chuẩn TT99, đối chiếu chéo & xuất Excel/XML HTKK | Quý / Năm |
| 9 | [Thiết lập kế toán](09-thiet-lap/README.md) | `/app/finance/settings` | Cài đặt Thông tư, MST công ty, cây tài khoản, mẫu định khoản nhanh, TK ngân hàng, TSCĐ & xem nhật ký kiểm toán | Lúc mới dùng / Khi thay đổi |

---

## 5. Ai được xem và làm gì?

Phân quyền của module Kế toán được cấu hình tại trang **Phân quyền → Vai trò** (`/app/access/roles`). Tùy vai trò của bạn trong công ty:

- **Nhân viên / Kỹ thuật / Xưởng / Kinh doanh**: thường chỉ được xem hoặc **Tạo phiếu nháp** (ví dụ tạo phiếu chi tiền mặt nhanh ở Chế độ Xưởng), không tự ghi sổ cái.
- **Thủ quỹ**: có thêm nút **Thủ quỹ xác nhận** trên phiếu thu/chi tiền mặt và lập **Biên bản kiểm kê quỹ**.
- **Kế toán**: kiểm tra hóa đơn, **Ghi sổ cái**, xử lý Hàng chờ, Thuế, Khấu hao, Phân bổ, Kết chuyển, Lập tờ khai và BCTC.
- **Kế toán trưởng / Giám đốc / Admin**: duyệt chi nội bộ không hóa đơn, **Bỏ ghi sổ**, **Khóa / Mở khóa kỳ**, duyệt tờ khai, thay đổi **Thiết lập kế toán**.
