# Tab 2: Bảng kê GTGT Đầu vào / Ra

Tab **Bảng kê GTGT Đầu vào / Ra** tổng hợp toàn bộ hóa đơn mua vào và bán ra theo tháng hoặc quý, tính ra con số quan trọng nhất của thuế GTGT: **Kỳ này phải nộp thuế GTGT hay còn được khấu trừ chuyển sang kỳ sau?**

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Thuế GTGT (VAT) hoạt động theo cơ chế **"Thuế bán ra trừ Thuế mua vào"**:
- **GTGT Đầu ra (Bán ra):** Tiền thuế bạn thu hộ Nhà nước khi xuất hóa đơn bán cửa/công trình cho khách (ví dụ: `30 triệu`).
- **GTGT Đầu vào được khấu trừ (Mua vào):** Tiền thuế bạn đã trả trước khi mua thanh nhôm, kính có hóa đơn hợp lệ (ví dụ: `22 triệu`).
- **Kết quả:** `30 triệu - 22 triệu = 8 triệu` → Công ty **phải nộp `8 triệu`** tiền thuế GTGT kỳ này.
- Nếu Đầu vào lớn hơn Đầu ra (ví dụ nhập lô hàng lớn đầu năm `40 triệu`, bán ra mới `30 triệu`) → Công ty **chưa phải nộp**, còn dư `10 triệu` **chuyển sang kỳ sau** trừ tiếp!

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Hàng tháng hoặc cuối quý, trước khi lập tờ khai **01/GTGT** để rà soát xem hóa đơn đầu vào/ra đã đủ và đúng chưa.
- **Ai được dùng:** Kế toán thuế, Kế toán trưởng, Chủ doanh nghiệp có quyền xem phân hệ tài chính.

---

## 3. Các nút & thao tác từng bước trên màn hình

1. Chọn **Năm**, **Kỳ kê khai** (`Theo Tháng` hoặc `Theo Quý`), và chọn **Tháng** / **Quý** cụ thể.
2. Đọc **4 thẻ tổng hợp** phía trên:
   - **GTGT Đầu vào được khấu trừ**: tổng tiền thuế của các hóa đơn mua vào hợp lệ.
   - **GTGT Đầu vào không ĐK khấu trừ**: tổng tiền thuế của các hóa đơn mua vào nhưng không đủ điều kiện khấu trừ (ví dụ trả tiền mặt quá ngưỡng hoặc không phục vụ SXKD).
   - **GTGT Đầu ra phải kê khai**: tổng tiền thuế GTGT trên các hóa đơn bán ra.
   - **Thuế GTGT phải nộp trong kỳ** *(hoặc **Còn được khấu trừ chuyển kỳ sau**)*: kết quả đối trừ cuối cùng.
3. Chuyển đổi qua lại giữa bảng **Hóa đơn Đầu vào** và **Hóa đơn Đầu ra** ngay trên bảng kê để dò từng tờ hóa đơn (bấm vào số chứng từ liên kết để mở chi tiết phiếu thu/chi nếu cần).
4. Bấm **Xuất Excel Bảng kê (3 Sheets)** để tải về file Excel gồm 3 sheet (Tổng hợp, Bảng kê Mua vào, Bảng kê Bán ra) phục vụ đối chiếu với phần mềm HTKK của Tổng cục Thuế.

---

## 4. Lưu ý & lỗi thường gặp

- **"Hóa đơn tôi vừa nhập ở Tab 1 nhưng lại rơi vào mục 'Không ĐK khấu trừ'?"**
  Kiểm tra lại tờ hóa đơn đó:
  1. Ô tích **Đủ ĐK khấu trừ** trong chi tiết hóa đơn có đang bị bỏ tích không?
  2. Hóa đơn có bị gắn vào một phiếu chi tiền mặt `>= 5 triệu đồng` không? (Thanh toán tiền mặt từ ngưỡng quy định trở lên sẽ mất quyền khấu trừ GTGT).
- Nhớ kiểm tra **Trạng thái hóa đơn** là `Hợp lệ / Đang dùng` để đảm bảo tính đúng vào bảng kê.

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance:read` để xem và xuất Excel Bảng kê GTGT.*
