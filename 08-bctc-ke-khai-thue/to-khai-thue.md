# Tab 2: Tờ khai thuế

Tab **Tờ khai thuế** cho phép bạn xem, chỉnh sửa các chỉ tiêu cho phép nhập tay, kiểm tra nguồn gốc từng con số và duyệt/xuất 3 mẫu tờ khai thuế trọng yếu của doanh nghiệp.

---

## 1. Các mẫu tờ khai hỗ trợ

1. **Mẫu 01/GTGT — Tờ khai Thuế GTGT khấu trừ**: tổng hợp doanh thu bán ra, thuế GTGT đầu ra, hóa đơn mua vào được khấu trừ, thuế GTGT kỳ trước chuyển sang (`Chỉ tiêu [22]`) và số thuế phải nộp hoặc còn khấu trừ.
2. **Mẫu 05/KK-TNCN — Tờ khai Khấu trừ Thuế TNCN**: tổng hợp số lượng người lao động, tổng thu nhập chịu thuế và số thuế TNCN đã khấu trừ trong tháng/quý (lấy từ tab [Bảng kê TNCN](bang-ke-tncn.md)).
3. **Mẫu 03/TNDN & PL 03-1A — Quyết toán Thuế TNDN**: tổng hợp kết quả kinh doanh cả năm, tự động cộng các khoản chi phí loại trừ **Chỉ tiêu B4** và tính số thuế TNDN phải nộp cả năm.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Cuối tháng/quý (với `01/GTGT`, `05/KK-TNCN`) và cuối năm (với `03/TNDN`).
- **Ai được dùng:** Kế toán thuế, Kế toán trưởng.

---

## 3. Các nút & thao tác từng bước trên màn hình

1. Chọn **Mẫu tờ khai thuế** ở ô chọn trên cùng (bên cạnh có các thẻ trạng thái, nhãn `TT80` / `TT89`, phiên bản `HTKK` mục tiêu và `Bổ sung lần ...` nếu là tờ khai bổ sung).
2. Nếu có chỉ tiêu cho phép nhập/điều chỉnh tay (ví dụ điều chỉnh tăng/giảm kỳ trước), bạn sửa trực tiếp trên bảng chỉ tiêu rồi bấm **Tính lại** (hoặc **Lập hồ sơ**) để lưu và tính lại toàn bộ các chỉ tiêu phụ thuộc.
3. **Khoan sâu nguồn gốc chỉ tiêu (Drill-down):** Bấm vào một dòng chỉ tiêu bất kỳ để mở ngăn kéo xem con số đó được cộng từ những hóa đơn GTGT, dòng Sổ cái hay dòng Bảng kê TNCN nào; bấm tiếp vào số chứng từ để kiểm tra phiếu gốc.
4. Nếu đang làm **Tờ khai bổ sung**, có thể mở bảng **So sánh chênh lệch bổ sung** để thấy chính xác từng chỉ tiêu thay đổi bao nhiêu so với bản gốc trước đó.
5. Thực hiện tuần tự các nút: **Đối chiếu** → **Duyệt** → **Xuất Excel** (hoặc sang tab [Lịch sử bản xuất](lich-su-ban-xuat.md) để xuất **XML HTKK**).

---

## 4. Lưu ý & lỗi thường gặp

- **Chỉ tiêu `[22]` (Thuế GTGT còn được khấu trừ kỳ trước chuyển sang) trên `01/GTGT`:** Nếu doanh nghiệp mới chuyển từ phần mềm cũ sang dùng XTTech từ giữa năm, nhớ nhập số dư `[22]` đầu kỳ tại [Trang 9 → Cấu hình Năm & Tiêu thức 627](../09-thiet-lap/cau-hinh-nam-tieu-thuc-627.md).
- Khi tờ khai đã ở trạng thái **Đã nộp** (`filed`), biểu mẫu sẽ bị khóa chỉnh sửa; nếu phát hiện sai, bấm **Lập bổ sung** để tạo tờ khai bổ sung thay vì sửa trực tiếp lên bản đã nộp.

---
*Ghi chú phân quyền kỹ thuật: `finance_statutory:read` (xem), `finance_statutory:prepare` (tính lại, đối chiếu, lập bổ sung), `finance_tax:approve_filing` (duyệt), `finance_statutory:export` (xuất).*
