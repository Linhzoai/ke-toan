# Tab 1: Tổng quan kỳ

Tab **Tổng quan kỳ** là "bảng theo dõi tiến độ nộp báo cáo" của kỳ thuế/BCTC đang chọn: liệt kê đầy đủ các mẫu tờ khai hoặc BCTC cần làm, hạn nộp theo quy định, trạng thái hiện tại và kết quả đối chiếu chéo.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Mỗi cuối quý hoặc cuối năm, kế toán thường sợ nhất là **quên nộp một tờ khai** hoặc **xuất nhầm bản cũ khi sổ sách vừa sửa**.
Tab **Tổng quan kỳ** gom hết các đầu việc phải làm trong kỳ thành một bảng checklist duy nhất:
- Thấy ngay mẫu nào *Chưa lập*, mẫu nào *Đang nháp*, mẫu nào *Lỗi thời* (cần tính lại vì có chứng từ mới sửa), mẫu nào *Đã duyệt / Đã xuất / Đã nộp*.
- Thấy ngay cột đối chiếu báo **Khớp** (xanh) hay **Cần KT** (đỏ).
- Bấm nút thao tác ngay trên từng dòng mà không cần nhảy qua nhảy lại nhiều màn hình.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Vào mùa kê khai thuế (đầu tháng/đầu quý mới hoặc cuối năm) để kiểm soát tiến độ toàn bộ hồ sơ của kỳ.
- **Ai được dùng:** Kế toán thuế, Kế toán trưởng, Chủ doanh nghiệp có quyền xem/lập/duyệt báo cáo thuế.

---

## 3. Các nút & thao tác từng bước trên màn hình

Trên từng dòng của bảng Checklist, các nút sẽ tự động hiện đúng theo trạng thái hiện tại và quyền của bạn:

1. **Lập hồ sơ** *(hoặc **Tính lại** nếu đã lập)*: hệ thống đọc toàn bộ dữ liệu Sổ cái, Hóa đơn GTGT và Bảng kê TNCN của kỳ đang chọn để tính ra các chỉ tiêu trên tờ khai / BCTC.
2. **Chi tiết**: mở thẳng sang tab [Tờ khai thuế](to-khai-thue.md) hoặc [BCTC (TT99)](bctc-tt99.md) đúng mẫu biểu đó để xem từng dòng chỉ tiêu.
3. **Đối chiếu**: chạy các cổng kiểm tra chéo (ví dụ đối chiếu tờ khai với Sổ cái/Bảng kê) để xác nhận số liệu khớp `100%`.
4. **Duyệt**: *(dành cho người có quyền duyệt)* chỉ mở khi hồ sơ đã **Đối chiếu Khớp** và **không bị lỗi thời**. Sau khi duyệt, hồ sơ sẵn sàng để xuất file nộp.
5. **Xuất**: tải về file Excel bản xuất chính thức (với các mẫu đã bật xuất Excel).
6. **Đánh dấu đã nộp**: sau khi nộp xong lên cổng Thuế điện tử / HTKK, bấm nút này để nhập **Số tham chiếu / Mã giao dịch nộp thuế** và khóa cứng hồ sơ lại.
7. **Lập bổ sung** *(cho `01/GTGT`, `05/KK-TNCN`, `03/TNDN`)*: khi đã nộp tờ khai chính thức rồi nhưng phát hiện sai sót cần khai bổ sung, tạo bản *Bổ sung lần 1, 2...*.

---

## 4. Lưu ý & lỗi thường gặp

- **Có cảnh báo hồ sơ "Lỗi thời (Stale)":** Nghĩa là sau lúc bạn bấm *Lập hồ sơ*, có ai đó đã ghi sổ hoặc sửa chứng từ/hóa đơn trong kỳ đó. Chỉ cần bấm **Tính lại** và **Đối chiếu** lại là hết lỗi thời.
- **Nút Duyệt không bấm được:** Kiểm tra 2 điều kiện: (1) Đã bấm **Đối chiếu** và cột đối chiếu đã lên màu xanh **Khớp** chưa? (2) Tài khoản của bạn có quyền duyệt tờ khai (`finance_tax:approve_filing`) hay không?

---
*Ghi chú phân quyền kỹ thuật: `finance_statutory:read` (xem), `finance_statutory:prepare` (lập/tính lại/đối chiếu/lập bổ sung), `finance_tax:approve_filing` (duyệt), `finance_statutory:export` (xuất), `finance_tax:mark_filed` (đánh dấu đã nộp).*
