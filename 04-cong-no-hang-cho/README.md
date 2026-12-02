# Trang 4: Công nợ & Hàng chờ (`/app/finance/debts`)

Trang **Công nợ & Hàng chờ** là cầu nối giữa bộ phận vận hành (Kinh doanh/Dự án, Kho vật tư, Đặt kính, Nhân sự tính lương) với Kế toán, đồng thời là nơi theo dõi toàn bộ số tiền **ai đang nợ mình** và **mình đang nợ ai**.

---

## 1. Trang này gồm những tab nào?

| Tab | Tên trên màn hình | Dùng để làm gì? | Tài liệu chi tiết |
|---|---|---|---|
| Tab 1 | **Hàng chờ hạch toán (Bán tự động)** | Nhận các giao dịch thu/chi/nhập kho/đặt kính/bảng lương từ các phân hệ khác đẩy sang, bấm 1 nút để biến thành chứng từ kế toán | [Xem hướng dẫn](hang-cho-hach-toan.md) |
| Tab 2 | **Phải thu Khách hàng (131)** | Xem danh sách khách hàng còn nợ tiền công trình, phân tích tuổi nợ quá hạn và xem chi tiết từng lần thu/ghi nợ | [Xem hướng dẫn](phai-thu-khach-hang.md) |
| Tab 3 | **Phải trả Nhà cung cấp (331)** | Xem danh sách nhà cung cấp nhôm, kính, phụ kiện mà công ty còn nợ, phân tích tuổi nợ đến hạn trả | [Xem hướng dẫn](phai-tra-nha-cung-cap.md) |
| Tab 4 | **Tạm ứng Nhân viên (141)** | Theo dõi từng nhân viên / đội thợ đã tạm ứng bao nhiêu tiền đi công trình, đã hoàn ứng bao nhiêu và còn phải thu hồi bao nhiêu | [Xem hướng dẫn](tam-ung-nhan-vien.md) |

---

## 2. Tại sao lại có "Hàng chờ hạch toán"?

Trong XTTech, bộ phận kinh doanh thu tiền hợp đồng trên trang Dự án, thủ kho làm phiếu nhập/xuất kho, bộ phận sản xuất đặt kính nhà máy, nhân sự chốt bảng lương — nếu kế toán phải gõ tay lại toàn bộ từ đầu thì rất mất thời gian và dễ sai sót.

Vì vậy, các phân hệ khác sẽ đẩy dữ liệu sang **Hàng chờ hạch toán**. Kế toán chỉ việc vào kiểm tra lại tài khoản Nợ/Có, hóa đơn GTGT và bấm xác nhận là hệ thống sinh ngay chứng từ kế toán (không phải nhập lại số tiền hay tên khách hàng).
