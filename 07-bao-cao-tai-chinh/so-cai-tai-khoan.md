# Tab 3: Sổ Cái Tài khoản (S03b-DN)

Tab **Sổ Cái Tài khoản (S03b-DN)** hiển thị danh sách từng bút toán đã ghi sổ của một tài khoản kế toán cụ thể (hoặc tất cả tài khoản) kèm tài khoản đối ứng và số dư lũy kế sau mỗi dòng.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Nếu Bảng Cân đối Phát sinh ở Tab 2 chỉ cho bạn xem **con số tổng** (ví dụ cuối tháng `TK 642` tốn `35 triệu`), thì **Sổ Cái S03b-DN** trả lời câu hỏi: *"`35 triệu` đó gồm những khoản chi cụ thể nào, ngày nào, ai nhận, có hóa đơn hay bị loại B4?"*

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Khi cần dò tìm nguồn gốc số liệu của bất kỳ tài khoản nào (từ bảng Cân đối phát sinh bấm nhảy sang, hoặc tự mở tra cứu), và khi cần in/xuất sổ cái lưu trữ theo mẫu S03b-DN.
- **Ai được dùng:** Kế toán, Kế toán trưởng, Chủ doanh nghiệp có quyền xem phân hệ tài chính.

---

## 3. Các nút & thao tác từng bước trên màn hình

1. Chọn **Tài khoản** muốn xem sổ cái (hoặc để `Tất cả tài khoản`).
2. *(Tùy chọn)* Chọn khoảng ngày và **Chế độ xem sổ** (`Toàn bộ Sổ Tài chính`, `Chỉ chi phí được trừ thuế`, `Chỉ chi phí không HĐ B4`) ở thanh đầu trang.
3. Gõ từ khóa vào ô **Tìm bút toán sổ cái** (số chứng từ, tài khoản đối ứng, diễn giải, tên đối tác).
4. Xem **4 ô tóm tắt** (*Đầu kỳ*, *Phát sinh Nợ*, *Phát sinh Có*, *Cuối kỳ*) và từng dòng bút toán trong bảng (mỗi dòng có cột **Hợp lệ thuế** cho biết `Được trừ thuế` hay `Loại trừ B4`).
5. Bấm vào nút xem chi tiết trên từng dòng để mở ngăn kéo **Chi tiết chứng từ** gốc.
6. Bấm **Xuất Excel S03b-DN** để tải file `.xlsx` theo chuẩn sổ cái S03b-DN.

---

## 4. Lưu ý & lỗi thường gặp

- Khi lọc ở chế độ **Chỉ chi phí được trừ thuế** hoặc **Chỉ chi phí không HĐ (B4)**, bảng sẽ chỉ hiển thị phần phát sinh thuộc nhóm thuế bạn đang lọc — hãy chuyển về **Toàn bộ Sổ Tài chính** nếu muốn đối chiếu số dư tổng với Bảng Cân đối phát sinh.

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance:read` để xem và xuất Excel Sổ cái S03b-DN.*
