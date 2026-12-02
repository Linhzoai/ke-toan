# Tab 1: Lãi / Lỗ Công trình (Project P&L)

Tab **Lãi / Lỗ Công trình** là báo cáo được chủ xưởng nhôm kính và quản lý dự án quan tâm nhất: cho biết **mỗi công trình thu được bao nhiêu, tốn hết bao nhiêu tiền nhôm, kính, nhân công, gia công thuê ngoài, chi phí chung và cuối cùng lãi thực tế bao nhiêu đồng (bao nhiêu %)**.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Báo giá cho khách `200 triệu` không có nghĩa là công trình đó lãi nhiều — phải trừ đi:
- Tiền thanh nhôm, kính, phụ kiện xuất cho công trình (`NVL trực tiếp`).
- Tiền công thợ sản xuất & lắp đặt (`Nhân công`).
- Tiền điện nước xưởng, khấu hao máy móc phân bổ sang (`Chi phí SX chung`).
- Tiền thuê ngoài (ép góc, sơn tĩnh điện, thuê cẩu...) và các chi phí khác gắn cho công trình.

Tab này cộng hết các khoản đó theo từng công trình, giúp bạn thấy ngay công trình nào **lãi cao**, công trình nào **bị đội chi phí** hoặc **có nhiều chi phí không hóa đơn (B4)**.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Hàng tuần khi theo dõi tiến độ chi phí công trình, và sau khi nghiệm thu/chốt sổ tháng để đánh giá hiệu quả từng hợp đồng.
- **Ai được dùng:** Chủ doanh nghiệp, Quản lý dự án, Kế toán có quyền xem phân hệ tài chính.

---

## 3. Các nút & thao tác từng bước trên màn hình

1. Ở thanh trên cùng, chọn khoảng thời gian (**Tháng này**, **Quý này**, **Năm nay** hoặc tự chọn ngày) và chế độ xem (**Toàn bộ Sổ Tài chính** / **Chỉ chi phí được trừ thuế** / **Chỉ chi phí không HĐ B4**).
2. *(Tùy chọn)* Gõ tên/mã công trình/khách hàng vào ô **Tìm công trình**, hoặc chọn đích danh 1 công trình ở ô **Công trình**.
3. **Khoan sâu (Drill-down) từng con số:** Trên bảng P&L, khi bạn bấm trực tiếp vào con số Doanh thu hoặc từng nhóm Chi phí của một công trình, một ngăn kéo chi tiết sẽ mở ra liệt kê **từng phiếu thu/chi/nhập xuất** cấu thành nên con số đó — bấm tiếp vào số chứng từ để xem phiếu gốc!
4. Bấm **Xuất Excel P&L** để tải báo cáo Lãi/Lỗ công trình ra file `.xlsx`.

---

## 4. Lưu ý & lỗi thường gặp

- **"Công trình đã chi nhiều tiền mua vật tư nhưng trên báo cáo P&L lại không thấy cộng chi phí?"**
  Kiểm tra lại các phiếu chi / phiếu xuất kho đó:
  1. Phiếu đã được **Ghi sổ cái** chưa?
  2. Khi lập phiếu, người lập có chọn **gắn đúng Công trình** đó ở dòng định khoản hoặc đầu phiếu chưa? Nếu để trống công trình thì khoản chi sẽ không chảy vào báo cáo P&L của công trình đó.
  3. Với chi phí xưởng chung (`627 / 154`), bạn cần chạy [Phân bổ chi phí chung](../05-tong-hop-khoa-so/phan-bo-chi-phi-chung.md) cuối tháng thì chi phí chung mới được chia vào từng công trình.

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance:read` để xem báo cáo P&L, khoan sâu chứng từ và xuất Excel.*
