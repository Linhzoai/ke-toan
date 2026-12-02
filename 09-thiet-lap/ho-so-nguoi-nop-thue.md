# Tab 2: Hồ sơ Người nộp thuế

Tab **Hồ sơ Người nộp thuế** lưu toàn bộ thông tin pháp lý của doanh nghiệp (tên công ty, mã số thuế, địa chỉ, cơ quan thuế quản lý, kỳ kê khai) để tự động điền vào tiêu đề các file **Báo cáo tài chính** và tệp **XML nộp HTKK**.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Mọi tờ khai thuế XML hay Báo cáo tài chính khi nộp cho cơ quan thuế đều phải có phần đầu trang ghi rõ: *"Công ty nào nộp? Mã số thuế là gì? Nộp ở Chi cục Thuế nào? Kê khai theo Tháng hay theo Quý?"*.
Thay vì mỗi lần xuất file lại phải gõ tay trên phần mềm HTKK, bạn nhập sẵn **1 lần duy nhất** tại tab này.

---

## 2. Các trường thông tin cần điền

1. **Thông tin định danh doanh nghiệp:**
   - *Tên người nộp thuế (Tên doanh nghiệp đầy đủ)*
   - *Mã số thuế (MST)*
   - *Địa chỉ trụ sở đăng ký thuế*
   - *Mã tỉnh / thành phố (HTKK)* (ví dụ `01TTT` — Hà Nội, `79TTT` — TP.HCM...)
   - *Mã cơ quan thuế quản lý* và *Tên cơ quan thuế quản lý*
2. **Người ký & Liên hệ:**
   - *Người đại diện theo pháp luật* (Giám đốc)
   - *Kế toán trưởng*
   - *Người lập biểu*
   - *Số điện thoại liên hệ*, *Email nhận thông báo thuế*
3. **Kỳ kê khai mặc định:**
   - *Kỳ kê khai Thuế GTGT*: `Theo Quý` hoặc `Theo Tháng`
   - *Kỳ kê khai Thuế TNCN*: `Theo Quý` hoặc `Theo Tháng`
4. Bấm **Lưu hồ sơ** sau khi hoàn tất.

---

## 3. Lưu ý & lỗi thường gặp

- Nếu xuất file **XML HTKK** ở Trang 8 mà phần mềm HTKK báo thiếu thông tin người nộp thuế hoặc sai mã cơ quan thuế, hãy quay lại tab này kiểm tra lại *Mã số thuế*, *Mã tỉnh/thành phố* và *Mã cơ quan thuế*.

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance_setting:manage` để cập nhật Hồ sơ Người nộp thuế.*
