# Trang 5: Tổng hợp & Khóa sổ (`/app/finance/closing`)

Trang **Tổng hợp & Khóa sổ** là nơi thực hiện các nghiệp vụ kế toán tổng hợp (không liên quan trực tiếp đến thu/chi tiền ngay tại két hay ngân hàng) và là **trạm chốt sổ cuối tháng** theo đúng thứ tự kế toán chuẩn.

---

## 1. Thứ tự chốt sổ cuối tháng chuẩn (Rất quan trọng!)

Cuối mỗi tháng, kế toán chỉ cần đi lần lượt qua các tab từ trái sang phải theo sơ đồ dưới đây:

```mermaid
flowchart LR
    T1["1. Nhập đủ Chứng từ PKT<br/>& kiểm tra Số dư đầu kỳ"] --> T2["2. Chạy Khấu hao TSCĐ<br/>(211 / 214)"]
    T2 --> T3["3. Phân bổ Chi phí chung<br/>(627 / 154 sang từng công trình)"]
    T3 --> T4["4. Kết chuyển Cuối kỳ<br/>(911 → 4212 tính Lãi/Lỗ)"]
    T4 --> T5["5. Khóa kỳ Kế toán<br/>(Chặn sửa lùi ngày)"]
```

---

## 2. Danh sách 5 tab trong trang

| Tab | Tên trên màn hình | Dùng để làm gì? | Tài liệu chi tiết |
|---|---|---|---|
| Tab 1 | **Chứng từ Tổng hợp (PKT) & Giá thành** | Quản lý phiếu kế toán (bút toán bù trừ, hoàn ứng, điều chỉnh, phân bổ...) và nhập **Số dư đầu kỳ** | [Xem hướng dẫn](chung-tu-tong-hop.md) |
| Tab 2 | **Khấu hao TSCĐ (211 / 214)** | Tự động tính tiền hao mòn máy móc, xe cộ, nhà xưởng trong tháng và ghi chứng từ khấu hao | [Xem hướng dẫn](khau-hao-tscd.md) |
| Tab 3 | **Phân bổ chi phí chung (627 / 154)** | Chia đều các khoản chi phí xưởng chung (điện nước xưởng, khấu hao máy chung, lương quản đốc...) vào giá vốn từng công trình | [Xem hướng dẫn](phan-bo-chi-phi-chung.md) |
| Tab 4 | **Kết chuyển Cuối kỳ (911 → 4212)** | Gom toàn bộ doanh thu và chi phí trong tháng để tính ra Lãi hoặc Lỗ cuối kỳ | [Xem hướng dẫn](ket-chuyen-cuoi-ky.md) |
| Tab 5 | **Khóa kỳ Kế toán** | Đóng khóa tháng đã chốt sổ để không ai sửa đổi được nữa, hoặc khóa cứng khi đã nộp tờ khai thuế | [Xem hướng dẫn](khoa-ky-ke-toan.md) |
