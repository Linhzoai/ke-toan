# Tab 6: Lịch sử bản xuất

Tab **Lịch sử bản xuất** lưu trữ danh sách các tờ khai và BCTC trong kỳ, cho phép bạn tải lại file Excel, xem trước và xuất file **XML chuẩn HTKK**, kiểm tra mã toàn vẹn **SHA-256**, và quản lý công tắc cho phép xuất của từng mẫu biểu.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

- **Xuất Excel**: dùng để in ấn, lưu trữ nội bộ hoặc gửi sếp xem.
- **Xuất XML HTKK**: file định dạng `.xml` đúng chuẩn phần mềm Hỗ trợ kê khai (HTKK) của Tổng cục Thuế, bạn tải về và nạp thẳng vào HTKK / cổng Thuế điện tử để ký số nộp mà không cần gõ tay lại.
- **Mã kiểm toàn vẹn (SHA-256)**: giống như "dấu vân tay số" của file đã xuất — giúp chứng minh sau này rằng file nộp cơ quan thuế và file lưu trên XTTech khớp nhau từng ký tự, không bị ai chỉnh sửa ngầm.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Sau khi tờ khai/BCTC đã được **Duyệt**, bạn vào đây để tải Excel hoặc xuất XML nộp HTKK; hoặc khi cần tải lại bản đã xuất trước đó.
- **Ai được dùng:** Kế toán thuế, Kế toán trưởng (riêng phần bật/tắt công tắc cấu hình mẫu biểu dùng chung chỉ dành cho quản trị nền tảng có quyền quản lý mẫu tờ khai).

---

## 3. Các nút & thao tác từng bước trên màn hình

### A. Bảng Lịch sử bản xuất & Xuất XML HTKK
Trên mỗi dòng hồ sơ trong kỳ:
1. Bấm nút **Tải Excel** để xuất/tải lại file `.xlsx`.
2. Bấm **Xem trước XML** để kiểm tra nội dung thẻ XML trước khi tải xuống.
3. Bấm **Xuất XML HTKK** để tải tệp `.xml` nộp thuế.

> **Điều kiện để xuất được XML HTKK:**
> - Hồ sơ **không** ở trạng thái *Lỗi thời (Stale)*.
> - Hồ sơ đã được **Duyệt** (hoặc *Đã xuất* / *Đã nộp*).
> - Mẫu biểu đó đã được bật công tắc **Xuất XML**.
> - Riêng `05/KK-TNCN`: cổng đối chiếu **RC-06** (khớp `TK 334/3335`) phải đạt trạng thái **Khớp**.
> Nếu thiếu bất kỳ điều kiện nào, hệ thống sẽ hiện rõ lý do đang chặn ngay trên dòng đó.

### B. Bảng Cấu hình Mẫu biểu (bên dưới)
Hiển thị danh sách các mẫu biểu (`01_GTGT`, `05_KK_TNCN`, `03_TNDN`, `B01_DN`...) kèm công tắc bật/tắt **Xuất Excel** và **Xuất XML** *(chỉ chỉnh được bởi quản trị viên có quyền quản lý mẫu tờ khai)*.

---
*Ghi chú phân quyền kỹ thuật: `finance_statutory:read` (xem lịch sử), `finance_statutory:export` (tải Excel, xem trước & xuất XML HTKK), `finance_form_config:manage` (bật/tắt công tắc cấu hình mẫu biểu).*
