# Trang 7: Báo cáo tài chính (`/app/finance/reports`)

Trang **Báo cáo tài chính** là nơi tổng hợp số liệu từ toàn bộ chứng từ đã ghi sổ để trả lời cho ban giám đốc và kế toán các câu hỏi lớn: *Công trình nào lãi nhất? Số dư tất cả tài khoản có cân không? Tiền mặt/ngân hàng thực sự ra vào thế nào theo từng tháng? Tài sản cố định hiện còn bao nhiêu?*

---

## 1. Bộ lọc chung ở đầu trang

Ngay phía trên các tab có thanh lọc dùng chung cho báo cáo:
- **Từ ngày – Đến ngày** kèm 3 nút chọn nhanh: **Tháng này**, **Quý này**, **Năm nay**.
- **Chế độ xem sổ** *(áp dụng cho Lãi/Lỗ Công trình và Sổ cái S03b-DN)*:
  - **Toàn bộ Sổ Tài chính**: xem 100% số liệu thực tế (cả có hóa đơn và không hóa đơn).
  - **Chỉ chi phí được trừ thuế**: chỉ lọc các giao dịch có hóa đơn hợp lệ, đủ điều kiện trừ thuế TNDN.
  - **Chỉ chi phí không HĐ (B4)**: chỉ lọc các khoản chi không có hóa đơn hoặc bị loại trừ B4.
- Nếu tài khoản của bạn có quyền xem BCTC & Thuế, có thêm nút lối tắt sang trang [BCTC & Kê khai Thuế](../08-bctc-ke-khai-thue/README.md).

---

## 2. Danh sách 5 tab báo cáo

| Tab | Tên trên màn hình | Dùng để làm gì? | Tài liệu chi tiết |
|---|---|---|---|
| Tab 1 | **Lãi / Lỗ Công trình (Project P&L)** | Xem doanh thu, giá vốn NVL/nhân công/SX chung/thuê ngoài và lợi nhuận ròng của từng công trình nhôm kính | [Xem hướng dẫn](lai-lo-cong-trinh.md) |
| Tab 2 | **Bảng Cân đối Phát sinh (CĐPS)** | Kiểm tra tổng hợp Đầu kỳ – Phát sinh – Cuối kỳ của toàn bộ tài khoản kế toán và kiểm tra cân bằng `Nợ = Có` | [Xem hướng dẫn](can-doi-phat-sinh.md) |
| Tab 3 | **Sổ Cái Tài khoản (S03b-DN)** | Xem nhật ký chi tiết từng bút toán của một tài khoản bất kỳ theo chuẩn mẫu S03b-DN | [Xem hướng dẫn](so-cai-tai-khoan.md) |
| Tab 4 | **Lưu chuyển Dòng tiền (Cashflow)** | Xem biểu đồ và bảng tổng hợp tiền thu vào / chi ra (tiền mặt + ngân hàng) theo từng tháng hoặc từng ngày | [Xem hướng dẫn](luu-chuyen-dong-tien.md) |
| Tab 5 | **Tài sản cố định (Sổ, Khấu hao, Đối soát)** | Xem sổ tài sản cố định, bảng tính khấu hao nhiều tháng và đối soát khớp sổ tài sản với Sổ cái `211 / 214` | [Xem hướng dẫn](bao-cao-tai-san-co-dinh.md) |
