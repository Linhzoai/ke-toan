# Tab 3: Phải trả Nhà cung cấp (TK 331)

Tab **Phải trả Nhà cung cấp (331)** theo dõi số tiền công ty đang còn nợ các đại lý thanh nhôm, nhà máy kính, nhà cung cấp phụ kiện, dịch vụ thuê ngoài... và phân tích tuổi nợ để lên kế hoạch thanh toán đúng hạn.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Khi xưởng nhập 1 lô thanh nhôm Xingfa trị giá `80 triệu` từ Nhà cung cấp A và mới chuyển khoản trả trước `30 triệu` → Công ty còn nợ Nhà cung cấp A là `50 triệu`.
Khoản `50 triệu` đó được theo dõi tại **Phải trả Nhà cung cấp (TK 331)**.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Hàng tuần khi lập kế hoạch chi tiền trả nhà cung cấp; cuối tháng để đối chiếu công nợ với đại lý nhôm, nhà máy kính.
- **Ai được dùng:** Kế toán công nợ, Quản lý mua hàng, Chủ doanh nghiệp có quyền xem phân hệ tài chính.

---

## 3. Các nút & thao tác từng bước trên màn hình

1. **Chọn ngày chốt (Tại ngày)**: mặc định là ngày hôm nay; có thể lùi ngày để xem công nợ tại cuối tháng/quý trước.
2. **Tìm kiếm**: nhập tên, mã hoặc số điện thoại nhà cung cấp.
3. Đọc thẻ **Tổng dư** để nắm tổng số tiền công ty đang nợ tất cả nhà cung cấp.
4. **Bấm vào một Nhà cung cấp** trên bảng để mở **Sổ chi tiết công nợ 331**: xem từng lần mua hàng ghi nợ (`Có 331`) và từng lần chi tiền trả nợ (`Nợ 331`), bấm trực tiếp vào số chứng từ để kiểm tra lại phiếu nhập/ủy nhiệm chi gốc.
5. **Xuất Excel**: tải bảng báo cáo tuổi nợ phải trả ra file `.xlsx` để gửi đối chiếu với nhà cung cấp.

---

## 4. Lưu ý & lỗi thường gặp

- **Số dư công nợ bị âm hoặc lệch:** Thường do khi lập **Ủy nhiệm chi / Phiếu chi** trả nợ nhà cung cấp, người lập quên chọn đúng **Nhà cung cấp** ở mục *Đối tượng*, hoặc chọn nhầm sang đối tượng khác, hoặc do phiếu nhập mua hàng từ Hàng chờ chưa được import và ghi sổ.
- Nhớ ưu tiên trả nợ các khoản `>= 5 triệu đồng` bằng **Ủy nhiệm chi** (chuyển khoản ngân hàng) để giữ nguyên quyền khấu trừ thuế GTGT và tính chi phí được trừ TNDN.

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance:read` để xem báo cáo tuổi nợ, xem sổ chi tiết nhà cung cấp và xuất Excel.*
