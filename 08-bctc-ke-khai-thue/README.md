# Trang 8: BCTC & Kê khai Thuế (`/app/finance/statutory`)

Trang **BCTC & Kê khai Thuế** là nơi tổng hợp dữ liệu kế toán thành các **Tờ khai thuế** (GTGT, TNCN, Quyết toán TNDN) và bộ **Báo cáo tài chính (BCTC)** theo chuẩn Thông tư 99/2025/TT-BTC và quy định kê khai thuế (TT80 / TT89), kèm tính năng đối chiếu chéo tự động và xuất Excel / XML nộp HTKK.

---

## 1. Quy trình 5 bước của một kỳ nộp thuế / lập BCTC

Để đảm bảo số liệu nộp cho cơ quan thuế chính xác tuyệt đối, mọi hồ sơ trong trang này đều đi theo vòng đời khép kín:

```mermaid
flowchart LR
    S1["1. Lập hồ sơ / Tính lại<br/>(Lấy số liệu từ Sổ cái & Hóa đơn)"] --> S2["2. Đối chiếu chéo<br/>(Chạy các cổng kiểm tra RC)"]
    S2 -- "Khớp 100%" --> S3["3. Duyệt hồ sơ<br/>(Kế toán trưởng / Giám đốc)"]
    S3 --> S4["4. Xuất Excel / XML HTKK<br/>(Kèm mã kiểm toàn vẹn SHA-256)"]
    S4 --> S5["5. Đánh dấu Đã nộp<br/>(Khóa cứng & lưu mã tham chiếu)"]
```

> **Lưu ý về trạng thái "Lỗi thời (Stale)":** Nếu bạn đã tính tờ khai xong nhưng sau đó quay lại thêm/sửa chứng từ hay hóa đơn của kỳ đó, hệ thống tự động gắn nhãn **Lỗi thời** để cảnh báo bạn bấm **Tính lại** trước khi duyệt và xuất file!

---

## 2. Danh sách 6 tab trong trang

| Tab | Tên trên màn hình | Dùng để làm gì? | Tài liệu chi tiết |
|---|---|---|---|
| Tab 1 | **Tổng quan kỳ** | Bảng checklist toàn bộ tờ khai và BCTC phải nộp trong kỳ, hạn nộp, trạng thái và các nút thao tác nhanh | [Xem hướng dẫn](tong-quan-ky.md) |
| Tab 2 | **Tờ khai thuế** | Lập chi tiết Mẫu `01/GTGT`, `05/KK-TNCN`, `03/TNDN` & PL `03-1A`, xem nguồn gốc từng chỉ tiêu và lập tờ khai bổ sung | [Xem hướng dẫn](to-khai-thue.md) |
| Tab 3 | **Bảng kê TNCN** | Tổng hợp thu nhập, giảm trừ gia cảnh, bảo hiểm và thuế TNCN khấu trừ của từng nhân viên/thợ vãng lai để lên tờ khai `05/KK-TNCN` | [Xem hướng dẫn](bang-ke-tncn.md) |
| Tab 4 | **BCTC (TT99)** | Lập và kiểm tra 5 biểu mẫu BCTC chuẩn: `B01-DN`, `B02-DN`, `B03-DN`, `B09-DN` và `S06-DN (CĐTK)` | [Xem hướng dẫn](bctc-tt99.md) |
| Tab 5 | **Đối chiếu chéo** | Bảng kiểm tra các cổng đối chiếu tự động (`RC-01` đến `RC-06`), chỉ rõ điểm lệch và nhảy thẳng về chứng từ gốc | [Xem hướng dẫn](doi-chieu-cheo.md) |
| Tab 6 | **Lịch sử bản xuất** | Tải lại file Excel, xem trước & xuất XML nộp HTKK, kiểm tra mã SHA-256 và bật/tắt cấu hình xuất của từng mẫu | [Xem hướng dẫn](lich-su-ban-xuat.md) |

---

## 3. Bộ chọn kỳ ở đầu trang

Ở thanh đầu trang, bạn chọn **Năm**, **Loại kỳ** (`Theo Quý`, `Theo Tháng`, hoặc `Theo Năm (BCTC & QT)`) và **Tháng / Quý** tương ứng. Toàn bộ 6 tab bên dưới sẽ hiển thị dữ liệu đúng theo kỳ đang chọn.
