# Trang 9: Thiết lập kế toán (`/app/finance/settings`)

Trang **Thiết lập kế toán** là nơi cài đặt bộ khung nền tảng cho toàn bộ phân hệ Tài chính – Kế toán. Thông thường, bạn chỉ cần thiết lập kỹ **một lần lúc mới bắt đầu dùng hệ thống** (và cập nhật bổ sung khi mở thêm tài khoản ngân hàng, mua máy móc mới hoặc đổi mẫu định khoản).

---

## 1. Thứ tự cài đặt khuyên dùng cho doanh nghiệp mới

1. Vào Tab 1 (**Chế độ Kế toán & Kiểm soát**): Chọn Thông tư (`TT99` hoặc `TT133`), bấm nút **Khởi tạo dữ liệu kế toán chuẩn** (để hệ thống tự tạo sẵn Cây tài khoản, Khoản mục chi phí, Mẫu định khoản nhanh), và nhập **Số dư đầu kỳ**.
2. Vào Tab 2 (**Hồ sơ Người nộp thuế**): Điền Tên công ty, Mã số thuế, Địa chỉ, Kỳ kê khai thuế GTGT/TNCN (tháng hay quý).
3. Vào Tab 3 (**Cấu hình Năm & Tiêu thức 627**): Chọn cách phân bổ chi phí chung (`621+622`, `621`, hoặc `622`), thuế suất TNDN và số liệu năm trước (nếu có).
4. Vào Tab 6 (**Quỹ TK 1111 & Ngân hàng**): Thêm các tài khoản ngân hàng của công ty.
5. Vào Tab 8 (**Tài sản cố định**): Khai báo máy móc, xe cộ, thiết bị hiện có để chạy khấu hao hàng tháng.

---

## 2. Danh sách 9 tab trong trang

| Tab | Tên trên màn hình | Dùng để làm gì? | Tài liệu chi tiết |
|---|---|---|---|
| Tab 1 | **Chế độ Kế toán & Kiểm soát** | Chọn Thông tư 99/133, ngưỡng chi tiền mặt, quy tắc Người lập ≠ Người ghi sổ, khởi tạo dữ liệu mẫu & số dư đầu kỳ | [Xem hướng dẫn](che-do-ke-toan-kiem-soat.md) |
| Tab 2 | **Hồ sơ Người nộp thuế** | Nhập MST, tên công ty, cơ quan thuế, kỳ kê khai GTGT/TNCN để in lên BCTC và xuất XML HTKK | [Xem hướng dẫn](ho-so-nguoi-nop-thue.md) |
| Tab 3 | **Cấu hình Năm & Tiêu thức 627** | Chọn tiêu thức phân bổ chi phí chung theo từng năm tài chính, tham số thuế TNDN & số liệu so sánh năm trước | [Xem hướng dẫn](cau-hinh-nam-tieu-thuc-627.md) |
| Tab 4 | **Hệ thống Tài khoản (Cây TK)** | Xem, tìm kiếm, thêm/sửa tài khoản kế toán phân cấp và quy tắc bắt buộc theo dõi chi tiết (KH, NCC, Công trình...) | [Xem hướng dẫn](he-thong-tai-khoan.md) |
| Tab 5 | **Mẫu Định khoản Nhanh** | Quản lý các "Lý do Thu/Chi thường gặp" giúp người không chuyên chọn 1 lần là tự điền sẵn Nợ/Có | [Xem hướng dẫn](mau-dinh-khoan-nhanh.md) |
| Tab 6 | **Quỹ TK 1111 & Ngân hàng** | Khai báo các tài khoản ngân hàng của công ty và xem quy tắc 1 Quỹ tiền mặt TK 1111 duy nhất | [Xem hướng dẫn](quy-1111-va-ngan-hang.md) |
| Tab 7 | **Khoản mục Chi phí** | Phân loại các khoản chi phí/thu nhập (NVL, Nhân công, SX chung, Thuê ngoài, Bán hàng, Quản lý) để lên báo cáo P&L | [Xem hướng dẫn](khoan-muc-chi-phi.md) |
| Tab 8 | **Tài sản cố định** | Khai báo, điều chỉnh nguyên giá, thanh lý máy móc/thiết bị và đối soát số dư `211 / 214` | [Xem hướng dẫn](tai-san-co-dinh.md) |
| Tab 9 | **Nhật ký Kiểm toán (Audit Log)** | Xem lại toàn bộ lịch sử các thao tác nhạy cảm (bỏ ghi sổ, mở khóa kỳ, khóa cứng thuế, đổi tiêu thức...) | [Xem hướng dẫn](nhat-ky-kiem-toan.md) |

> **Lưu ý về phân quyền:** Hầu hết các tab Thiết lập yêu cầu quyền Quản trị thiết lập kế toán (`finance_setting:manage`), riêng tab **Tài sản cố định** chỉ cần quyền quản lý TSCĐ (`finance_asset:manage`) nên Kế toán vẫn vào khai báo máy móc được mà không cần quyền sửa thiết lập hệ thống.
