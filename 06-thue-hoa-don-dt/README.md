# Trang 6: Thuế & Hóa đơn ĐT (`/app/finance/tax`)

Trang **Thuế & Hóa đơn ĐT** là trung tâm quản lý hóa đơn giá trị gia tăng (GTGT) điện tử, tính toán tiền thuế GTGT được khấu trừ hay phải nộp hàng tháng/quý, và theo dõi riêng các khoản chi phí bị loại trừ thuế thu nhập doanh nghiệp (**Chỉ tiêu B4**).

---

## 1. Trang này gồm 3 tab nào?

| Tab | Tên trên màn hình | Dùng để làm gì? | Tài liệu chi tiết |
|---|---|---|---|
| Tab 1 | **Hóa đơn ĐT & Đọc XML (GDT)** | Lưu trữ hóa đơn đầu vào/đầu ra, tải file `.xml` hóa đơn điện tử để tự đọc thông tin và đối chiếu với chứng từ | [Xem hướng dẫn](hoa-don-dt-doc-xml.md) |
| Tab 2 | **Bảng kê GTGT Đầu vào / Ra** | Xem bảng tổng hợp tiền hàng, tiền thuế GTGT mua vào (`1331`) và bán ra (`33311`), biết tháng/quý này phải nộp thuế GTGT hay được khấu trừ tiếp | [Xem hướng dẫn](bang-ke-gtgt.md) |
| Tab 3 | **Chi phí Loại trừ TNDN (B4)** | Liệt kê tất cả các khoản chi không có hóa đơn hợp lệ hoặc chi tiền mặt `>= 5 triệu`, tính ra số tiền thuế TNDN phải đóng thêm (mất khấu trừ) | [Xem hướng dẫn](chi-phi-loai-tru-b4.md) |

---

## 2. Mối liên hệ giữa Hóa đơn ĐT và Phiếu Thu/Chi

- Một tờ **Hóa đơn điện tử** (tệp `.xml` do bên bán gửi hoặc bên mình xuất) là bằng chứng hợp pháp với cơ quan thuế.
- Một **Phiếu chi / Ủy nhiệm chi** là bằng chứng dòng tiền thực tế trả ra.
- Trong XTTech, bạn có thể **nhập hóa đơn ở trang Thuế này rồi gắn vào chứng từ**, HOẶC **đọc file XML trực tiếp ngay khi đang lập chứng từ kế toán** ở trang Tiền mặt / Ngân hàng. Khi hóa đơn đã gắn với chứng từ thanh toán, mọi con số lên Bảng kê GTGT và Tờ khai thuế sẽ tự động khớp nhau.
