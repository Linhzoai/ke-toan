# Tab 2: Sổ Quỹ Tiền Mặt (S07-DN)

Tab **Sổ Quỹ Tiền Mặt (S07-DN)** là cuốn sổ cái ghi chép theo trình tự thời gian toàn bộ các khoản tiền mặt **đã thực sự thu vào và chi ra** tại két `TK 1111`, kèm số dư tồn quỹ sau từng dòng giao dịch.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Nếu tab *Phiếu Thu / Chi Tiền mặt* giống như xấp phiếu rời (gồm cả phiếu nháp, phiếu hủy, phiếu đã duyệt), thì **Sổ Quỹ Tiền Mặt (S07-DN)** giống như cuốn sổ cái chính thức của thủ quỹ:
- Chỉ ghi nhận các phiếu **Đã ghi sổ** (tuyệt đối không tính phiếu Nháp hay Đã hủy).
- Dòng đầu tiên cho biết đầu tháng trong két có sẵn bao nhiêu tiền (**Tồn đầu kỳ**).
- Cứ mỗi phiếu thu thì cột **Thu** cộng thêm vào **Số dư tồn**; mỗi phiếu chi thì cột **Chi** trừ bớt đi.
- Cuối sổ chốt lại **Tồn cuối kỳ** — con số này phải khớp với tiền mặt thực tế nằm trong két.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Cuối ngày hoặc cuối tháng để thủ quỹ/kế toán rà soát dòng tiền mặt vào/ra theo ngày và xuất file Excel lưu trữ theo mẫu S07-DN của Bộ Tài chính.
- **Ai được dùng:** Nhân sự có quyền xem phân hệ tài chính (thủ quỹ, kế toán, chủ doanh nghiệp).

---

## 3. Các nút & thao tác từng bước trên màn hình

1. **Chọn khoảng ngày (Từ ngày – Đến ngày)**: mặc định là tháng hiện tại. Chọn ngày bạn muốn tra cứu.
2. Bấm **Xem sổ** để tải lại dữ liệu trong khoảng ngày vừa chọn.
3. Đọc **5 thẻ tóm tắt** ngay phía trên bảng:
   - **Tồn đầu kỳ**: số tiền mặt có sẵn trước ngày bắt đầu lọc.
   - **Tổng Thu trong kỳ**: tổng cộng tiền thu vào (`+`).
   - **Tổng Chi trong kỳ**: tổng cộng tiền chi ra (`-`).
   - **Tồn cuối kỳ (TK 1111)**: `Tồn đầu kỳ + Tổng Thu - Tổng Chi`.
   - **Nháp chờ ghi sổ**: cảnh báo số lượng và tổng tiền các phiếu nháp chưa được đưa vào sổ quỹ.
4. Bấm vào bất kỳ dòng nào trong bảng sổ quỹ để mở **Chi tiết chứng từ** gốc của dòng đó.
5. Bấm **Xuất Excel S07-DN** để tải file `.xlsx` theo đúng biểu mẫu kế toán S07-DN phục vụ in ký và lưu trữ.

---

## 4. Lưu ý & lỗi thường gặp

- **"Tại sao tiền đếm thực tế trong két lại lệch với Tồn cuối kỳ trên Sổ Quỹ?"**
  Kiểm tra 2 nguyên nhân phổ biến:
  1. Còn phiếu **Nháp chờ ghi sổ** (xem thẻ cảnh báo màu vàng ngay trên sổ quỹ) chưa được kế toán bấm Ghi sổ.
  2. Có khoản chi vặt hoặc thu tiền ngoài chưa lập phiếu, hoặc kiểm đếm tiền mặt bị nhầm → Hãy chuyển sang tab [Biên bản kiểm kê quỹ](bien-ban-kiem-ke-quy.md) để đối chiếu và lập phiếu điều chỉnh.

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance:read` để xem và xuất Excel Sổ Quỹ S07-DN.*
