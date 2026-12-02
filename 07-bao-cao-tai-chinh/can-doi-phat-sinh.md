# Tab 2: Bảng Cân đối Phát sinh (CĐPS)

Tab **Bảng Cân đối Phát sinh (CĐPS)** liệt kê toàn bộ các tài khoản kế toán cùng số dư đầu kỳ, tổng phát sinh tăng/giảm trong kỳ và số dư cuối kỳ, đồng thời kiểm tra nhanh nguyên tắc vàng của kế toán: **Tổng Nợ = Tổng Có**.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Hãy hình dung Bảng Cân đối Phát sinh giống như **bảng tổng kết tất cả các "ngăn tủ tiền và nợ"** của công ty trong một tháng/năm:
- Ngăn `1111` (Tiền mặt) đầu tháng có bao nhiêu, trong tháng vào/ra bao nhiêu, cuối tháng còn bao nhiêu.
- Ngăn `1121` (Ngân hàng), `131` (Khách nợ), `331` (Nợ nhà cung cấp), `152/154` (Vật tư/Dở dang), `511` (Doanh thu), `642` (Chi phí quản lý)... tương tự.
- Ở dòng tổng cuối bảng, phần mềm kiểm tra tự động 3 cặp **Đầu kỳ Nợ = Đầu kỳ Có**, **Phát sinh Nợ = Phát sinh Có**, **Cuối kỳ Nợ = Cuối kỳ Có** và hiện thẻ xanh **Cân đối Nợ = Có**.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Cuối tháng/quý/năm để kiểm tra tổng thể sổ sách trước khi khóa sổ hoặc lập Báo cáo tài chính.
- **Ai được dùng:** Kế toán tổng hợp, Kế toán trưởng, Chủ doanh nghiệp có quyền xem phân hệ tài chính.

---

## 3. Các nút & thao tác từng bước trên màn hình

1. Chọn khoảng ngày báo cáo ở đầu trang (Tháng này, Quý này, Năm nay...).
2. **Tìm tài khoản**: gõ mã tài khoản (VD `131`, `627`) hoặc tên tài khoản để tìm nhanh.
3. Công tắc **Hiện TK không có phát sinh**: mặc định tắt để bảng gọn gàng (chỉ hiện các tài khoản có số dư hoặc có phát sinh). Bật lên nếu bạn muốn xem toàn bộ cây tài khoản kể cả các tài khoản bằng `0`.
4. Kiểm tra thẻ trạng thái **Cân đối Nợ = Có** (màu xanh) hoặc **Cần kiểm tra cân đối Nợ/Có** (màu vàng).
5. **Mở nhanh Sổ cái từ 1 dòng tài khoản:** Bấm vào biểu tượng mở **Sổ cái** ở cột cuối cùng của một dòng tài khoản bất kỳ → Hệ thống tự chuyển sang tab [Sổ Cái Tài khoản (S03b-DN)](so-cai-tai-khoan.md) và lọc sẵn đúng tài khoản đó!
6. Bấm **Xuất Excel CĐPS** để tải bảng cân đối phát sinh ra file `.xlsx`.

---

## 4. Lưu ý & lỗi thường gặp

- **"Nếu thẻ báo 'Cần kiểm tra cân đối Nợ/Có' thì nguyên nhân do đâu?"**
  Thường là do **Số dư đầu kỳ** nhập vào chưa cân giữa Tổng Dư Nợ và Tổng Dư Có. Hãy kiểm tra lại bước nhập Số dư đầu kỳ tại [Trang 5 → Chứng từ Tổng hợp](../05-tong-hop-khoa-so/chung-tu-tong-hop.md).

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance:read` để xem và xuất Excel CĐPS.*
