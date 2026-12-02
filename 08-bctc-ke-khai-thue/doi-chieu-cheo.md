# Tab 5: Đối chiếu chéo

Tab **Đối chiếu chéo** đóng vai trò "người gác cổng nghiêm ngặt": tự động kiểm tra khớp số liệu giữa các tờ khai thuế, BCTC và Sổ cái trước khi cho phép duyệt và xuất file nộp cơ quan thuế.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Trước khi nộp báo cáo cho cơ quan thuế, kế toán sợ nhất là tình trạng **"số trên tờ khai một đằng, số trên sổ cái một nẻo"** (ví dụ: Bảng kê thuế GTGT báo thuế đầu vào là `20 triệu`, nhưng Sổ cái `TK 1331` lại ghi `22 triệu`; hoặc Tổng Tài sản trên `B01-DN` lệch với Tổng Nguồn vốn).

Hệ thống đặt sẵn các **Cổng kiểm soát (Reconciliation Gates — RC)** tự động so sánh 2 con số đó:
- Nếu **Chênh lệch = 0** → Cổng báo **Khớp (Passed)** màu xanh.
- Nếu **Chênh lệch ≠ 0** → Cổng báo **Lỗi / Chưa khớp (Failed)** màu đỏ và **chặn cứng không cho Duyệt hay Xuất file** cho tới khi bạn sửa hết lệch!

---

## 2. Các cổng đối chiếu chính đang kiểm tra

- **RC-01**: Cân đối Bảng CĐKT `B01-DN` (*Tổng Tài sản = Tổng Nguồn vốn*).
- **RC-02**: Khớp Lợi nhuận trên `B01-DN [421]` với `B02-DN [60]` và bút toán kết chuyển `911`.
- **RC-03**: Khớp Tiền cuối kỳ trên Lưu chuyển tiền tệ `B03-DN [70]` với Sổ quỹ `111` + Ngân hàng `112` + Tiền đang chuyển `113`.
- **RC-05**: Khớp Quyết toán TNDN `03/TNDN` với Sổ chi phí không được trừ `B4` & Dự toán `8211`.
- **RC-06**: Khớp Tờ khai `05/KK-TNCN` với Sổ cái `TK 334 / 3335`.
- Cùng các cổng đối chiếu giữa Tờ khai `01/GTGT` và Bảng kê / Sổ cái `1331`, `33311`.

*(Lưu ý: Với các mẫu BCTC năm chưa được tính toán/kích hoạt trong kỳ đang chọn, hệ thống hiển thị ô giữ chỗ cho biết cổng kiểm tra đó sẽ tự động chạy khi lập BCTC năm).*

---

## 3. Thao tác khi phát hiện cổng báo đỏ (Chưa khớp)

1. Mở tab **Đối chiếu chéo** để xem danh sách các cổng đang báo đỏ.
2. Trên mỗi thẻ lỗi, hệ thống hiển thị rõ:
   - **Giá trị kỳ vọng / Tờ khai**
   - **Giá trị đối chiếu / Sổ cái**
   - **Số tiền Chênh lệch** và thông báo nguyên nhân gợi ý.
3. Bấm nút **Đi tới nguồn lệch** ngay trên thẻ lỗi → Hệ thống tự động đưa bạn nhảy thẳng sang đúng trang nguồn (ví dụ trang *Thuế & Hóa đơn ĐT*, *Tổng hợp & Khóa sổ*...) để xử lý chứng từ bị thiếu/sai.
4. Sau khi sửa xong nguồn lệch, quay lại bấm **Tính lại** và **Đối chiếu** lại cho tới khi toàn bộ cổng chuyển sang màu xanh.

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance_statutory:read` để xem bảng đối chiếu chéo; cần `finance_statutory:prepare` để bấm chạy lại đối chiếu.*
