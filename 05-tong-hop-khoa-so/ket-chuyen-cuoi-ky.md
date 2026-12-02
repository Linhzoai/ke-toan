# Tab 4: Kết chuyển Cuối kỳ (911 → 4212)

Tab **Kết chuyển Cuối kỳ** thực hiện bước tổng kết doanh thu và chi phí trong tháng để tính ra **Lãi hoặc Lỗ trước thuế**, rồi đưa kết quả đó sang tài khoản Lợi nhuận chưa phân phối (`TK 4212`).

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Hãy tưởng tượng các tài khoản Doanh thu (`511, 515, 711`) và Chi phí (`632, 641, 642, 811...`) giống như các xô đong tiền của **riêng tháng đó**:
- Cuối tháng, kế toán đổ hết nước từ xô Doanh thu và xô Chi phí vào một cái cân chung gọi là **TK 911 (Xác định kết quả kinh doanh)**.
- Cân xong: Doanh thu nhiều hơn Chi phí → **Lãi**; ngược lại → **Lỗ**.
- Phần Lãi/Lỗ đó được chuyển sang **TK 4212 (Lợi nhuận chưa phân phối)**, còn các xô doanh thu/chi phí quay về `0` để sang tháng mới đong tiếp từ đầu!
- Đồng thời, hệ thống tính luôn **Dự toán thuế TNDN** dựa trên những khoản chi phí không được trừ (**B4**) trong tháng.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Cuối mỗi tháng, sau khi đã hoàn tất ghi sổ chứng từ, chạy khấu hao TSCĐ và phân bổ chi phí chung 627/154.
- **Ai được dùng:** Kế toán (cần quyền ghi sổ cái).

---

## 3. Các nút & thao tác từng bước trên màn hình

1. Chọn **Năm tài chính** và **Tháng kết chuyển** (mã kỳ hiển thị dạng `KC-YYYY-MM`).
2. *(Tùy chọn)* Chọn **Ngày ghi sổ** (mặc định cuối tháng) và **Diễn giải tùy chỉnh**.
3. Tích chọn **Tự động Ghi sổ cái (Post GL) ngay sau khi sinh chứng từ kết chuyển** (mặc định đang bật — nếu tắt thì chứng từ kết chuyển sinh ra ở dạng Nháp).
4. Bấm **Xem trước Kết chuyển**:
   - Kiểm tra 3 ô tổng hợp: *Tổng Doanh thu & Thu nhập*, *Tổng Chi phí & Giá vốn*, *Lãi / Lỗ trước thuế (911 → 4212)* và số tiền điều chỉnh *B4*.
   - Kiểm tra bảng chi tiết từng tài khoản loại `5, 6, 7, 8`, chiều kết chuyển (`Nợ → Có 911` hoặc `Có → Nợ 911`), tính hợp lệ thuế (`B4`) và dự toán thuế TNDN.
5. Bấm **Chạy Kết chuyển 911 → 4212** và xác nhận.

---

## 4. Lưu ý & lỗi thường gặp

- **Nút "Chạy Kết chuyển 911 → 4212" bị khóa không bấm được?** Kiểm tra 3 lý do sau (hệ thống hiện thông báo đỏ ngay trên màn hình):
  1. Trong tháng còn **chi phí chung 627 / 154 chưa phân bổ** → Sang tab [Phân bổ chi phí chung](phan-bo-chi-phi-chung.md) chạy phân bổ trước.
  2. Tháng đó **đã bị Khóa kỳ** → Sang tab [Khóa kỳ Kế toán](khoa-ky-ke-toan.md) mở khóa tạm thời nếu thực sự cần kết chuyển lại.
  3. Tài khoản của bạn không có quyền ghi sổ (`finance_voucher:post`).
- **Chạy lại kết chuyển khi phát hiện sót phiếu:** Nếu tháng vẫn đang mở (chưa khóa kỳ) và bạn bổ sung thêm hóa đơn/phiếu thu chi, chỉ cần quay lại tab này bấm **Chạy Kết chuyển** lần nữa — hệ thống tự động hủy bộ chứng từ kết chuyển cũ và lập bộ mới theo số liệu mới nhất.

---
*Ghi chú phân quyền kỹ thuật: `finance:read` (xem trước), `finance_voucher:post` (chạy kết chuyển 911 → 4212).*
