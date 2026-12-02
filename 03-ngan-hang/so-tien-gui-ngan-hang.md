# Tab 2: Sổ Tiền Gửi Ngân Hàng

Tab **Sổ Tiền Gửi Ngân Hàng** hiển thị chi tiết từng dòng thu/chi đã ghi sổ và số dư lũy kế của tài khoản tiền gửi ngân hàng (`TK 1121`), dùng để đối chiếu từng con số với bảng sao kê tải về từ ngân hàng.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Mỗi cuối tuần hoặc cuối tháng, kế toán tải file sao kê từ ứng dụng ngân hàng (Vietcombank, Techcombank, MBBank...) về và mở tab **Sổ Tiền Gửi Ngân Hàng** để dò từng dòng xem:
- Số dư đầu kỳ trên phần mềm có khớp với sao kê đầu tháng không?
- Tất cả các khoản tiền khách chuyển vào (`Phát sinh Nợ`) và công ty chuyển ra (`Phát sinh Có`) đã được ghi nhận đủ và ghi sổ chưa?
- Số dư cuối kỳ trên phần mềm có trùng khớp `100%` với số dư thực tế trong tài khoản ngân hàng không?

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Hàng tuần hoặc cuối tháng trước khi khóa sổ kế toán, để đối chiếu sao kê từng tài khoản ngân hàng.
- **Ai được dùng:** Kế toán, Kế toán trưởng, Chủ doanh nghiệp có quyền xem phân hệ tài chính.

---

## 3. Các nút & thao tác từng bước trên màn hình

1. **Lọc theo TK Ngân hàng**: chọn `Tất cả TK 1121` để xem gộp, hoặc chọn đích danh một tài khoản ngân hàng cụ thể (hoặc bấm nút **Sổ TGNH** trên thẻ ngân hàng ở đầu trang để tự chọn sẵn).
2. **Từ ngày – Đến ngày**: chọn khoảng thời gian khớp với tờ sao kê ngân hàng cần đối chiếu (mặc định là tháng hiện tại).
3. Bấm **Xem sổ** để cập nhật dữ liệu.
4. Kiểm tra **4 ô tổng hợp** phía trên bảng:
   - **Số dư đầu kỳ (Nợ)**: số tiền trong tài khoản ngân hàng trước ngày bắt đầu lọc.
   - **Tổng Thu (Phát sinh Nợ)**: tổng tiền đã ghi sổ chảy vào tài khoản (`+`).
   - **Tổng Chi (Phát sinh Có)**: tổng tiền đã ghi sổ chảy ra khỏi tài khoản (`-`).
   - **Số dư cuối kỳ**: số dư sau khi cộng thu trừ chi.
5. Bấm vào từng dòng trong bảng để mở **Chi tiết chứng từ** gốc nếu thấy con số cần kiểm tra.
6. Bấm **Xuất Excel TGNH** để xuất file `.xlsx` lưu trữ đối chiếu.

---

## 4. Lưu ý & lỗi thường gặp

- **Số dư cuối kỳ trên phần mềm lệch so với sao kê ngân hàng thực tế:**
  1. Kiểm tra lại tab [Báo Có / Ủy nhiệm chi](bao-co-uy-nhiem-chi.md) xem có chứng từ nào đang ở trạng thái **Nháp** chưa bấm Ghi sổ không.
  2. Kiểm tra xem có khoản **phí chuyển khoản, phí SMS Banking, lãi tiền gửi cuối tháng** trên sao kê ngân hàng mà kế toán quên chưa nhập phiếu hay chưa.
  3. Kiểm tra **Số dư đầu kỳ** khi mới bắt đầu dùng phần mềm đã nhập đúng cho từng tài khoản ngân hàng chưa (xem tại [Trang 5 → Số dư đầu kỳ](../05-tong-hop-khoa-so/chung-tu-tong-hop.md)).

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance:read` để xem và xuất Excel Sổ Tiền Gửi Ngân Hàng.*
