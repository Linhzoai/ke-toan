# Trang 3: Ngân hàng (`/app/finance/bank`)

Trang **Ngân hàng** giúp bạn theo dõi toàn bộ các tài khoản ngân hàng của công ty (Vietcombank, MBBank, Techcombank, ACB, BIDV...), ghi nhận các khoản tiền chuyển khoản vào (**Báo Có**) và chuyển khoản ra (**Ủy nhiệm chi / Báo Nợ**), đồng thời đối chiếu sổ phụ từng tài khoản.

---

## 1. Hiểu nhanh trên màn hình có gì?

### A. Thanh JetPay Open Banking (Đang trong lộ trình phát triển)
Ở đầu trang có dải **XTTech JetPay** với 3 nút (*Kết nối ngân hàng*, *Đồng bộ sao kê*, *Chuyển tiền trực tuyến*). Hiện tại đây là phần **xem trước tính năng sắp ra mắt** (Open Banking tự động). Bạn có thể bấm vào để xem thông tin hoặc đăng ký trải nghiệm sớm; còn toàn bộ nghiệp vụ quản lý số dư, Báo Có và Ủy nhiệm chi thủ công hiện tại đều hoạt động đầy đủ ở các thẻ và bảng bên dưới.

### B. Các thẻ Tài khoản Ngân hàng công ty
Mỗi tài khoản ngân hàng đã khai báo ở trang [Thiết lập → Quỹ TK 1111 & Ngân hàng](../09-thiet-lap/quy-1111-va-ngan-hang.md) sẽ hiện thành một thẻ riêng hiển thị:
- Tên ngân hàng, mã rút gọn, số tài khoản, tên chủ tài khoản, mã TK kế toán (`1121`...).
- **Số dư hiện tại** (đã ghi sổ) và **ĐK** (số dư đầu kỳ).
- Nút thao tác nhanh ngay trên thẻ: **Báo Có** (thu tiền vào TK đó), **Ủy nhiệm chi** (chi tiền từ TK đó), **Sổ TGNH** (mở thẳng sổ chi tiết của riêng TK đó).
- **Mẹo hay:** Bấm vào chính thẻ tài khoản ngân hàng (viền chuyển sang màu xanh nổi bật) để **lọc nhanh** toàn bộ danh sách chứng từ và sổ bên dưới theo đúng tài khoản đó; bấm lại lần nữa để bỏ lọc.

### C. 2 Tab con bên dưới

| Tab | Tên trên màn hình | Dùng để làm gì? | Tài liệu chi tiết |
|---|---|---|---|
| Tab 1 | **Báo Có / Ủy nhiệm chi** | Tạo mới, tìm kiếm, nhập/xuất Excel, in, ghi sổ các giao dịch thu/chi qua ngân hàng | [Xem hướng dẫn](bao-co-uy-nhiem-chi.md) |
| Tab 2 | **Sổ Tiền Gửi Ngân Hàng** | Xem sổ chi tiết phát sinh Nợ/Có và số dư từng ngân hàng để đối chiếu với sao kê ngân hàng | [Xem hướng dẫn](so-tien-gui-ngan-hang.md) |

---

## 2. Lưu ý quan trọng về Thuế khi thanh toán qua Ngân hàng

Theo quy định thuế hiện hành, các hóa đơn mua hàng hóa/dịch vụ có giá trị từ **5 triệu đồng trở lên** (ngưỡng cấu hình của hệ thống) **bắt buộc phải thanh toán không dùng tiền mặt** (tức là lập **Ủy nhiệm chi** tại trang Ngân hàng này) thì mới được khấu trừ thuế GTGT đầu vào và tính vào chi phí hợp lệ khi tính thuế TNDN.
