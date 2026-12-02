# Tab 3: Cấu hình Năm & Tiêu thức 627

Tab **Cấu hình Năm & Tiêu thức 627** thiết lập các tham số cố định theo từng **năm tài chính**, quan trọng nhất là **Tiêu thức phân bổ chi phí chung (`TK 627 / 154`)** và các số dư chuyển tiếp đầu năm cho báo cáo thuế.

---

## 1. Hiểu nhanh các tham số theo từng năm

1. **Chọn Năm tài chính** ở đầu tab để cấu hình riêng cho năm đó.
2. **Tiêu thức phân bổ chi phí chung (TK 627 / 154) \*:** chọn 1 trong 3 cách chia tiền chi phí xưởng chung vào giá thành từng công trình:
   - *Theo tổng chi phí trực tiếp (`621 + 622`)* — khuyên dùng cho xưởng nhôm kính (cân bằng giữa vật tư và công thợ).
   - *Theo chi phí nguyên vật liệu trực tiếp (`TK 621`)* — chia theo công trình nào tốn nhiều nhôm kính hơn.
   - *Theo chi phí nhân công trực tiếp (`TK 622`)* — chia theo công trình nào tốn nhiều công thợ hơn.
   > **Lưu ý:** Theo chuẩn kế toán, tiêu thức này nên giữ nhất quán cả năm. Nếu **đổi tiêu thức giữa năm**, hệ thống bắt buộc bạn nhập **Lý do tối thiểu 5 ký tự** để ghi vào Nhật ký Kiểm toán và gắn nhãn *Đã đổi tiêu thức giữa năm* phục vụ thuyết minh BCTC.
3. **Thuế suất TNDN áp dụng (%)**: mặc định `20%` (dùng để dự toán thuế TNDN trên Tổng quan và Bảng kê B4).
4. **Doanh thu năm trước**, **Lỗ kết chuyển từ các năm trước**, **Thuế GTGT còn được khấu trừ kỳ trước chuyển sang (Chỉ tiêu [22])**: nhập nếu doanh nghiệp mới bắt đầu dùng XTTech và có số liệu chuyển tiếp từ năm trước.
5. **Số liệu so sánh năm trước (Comparative Baselines)**: bấm nút mở bảng nhập số dư cột "Năm trước" cho Bảng Cân đối kế toán (`B01-DN`) và Kết quả kinh doanh (`B02-DN`) khi xuất BCTC năm đầu tiên dùng phần mềm.

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance_setting:manage` hoặc `finance_period:lock` để lưu cấu hình năm tài chính.*
