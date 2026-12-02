# Tab 5: Khóa kỳ Kế toán

Tab **Khóa kỳ Kế toán** hiển thị bảng 12 tháng trong năm và cho phép **Khóa sổ từng tháng** để bảo vệ số liệu đã chốt, hoặc **Khóa cứng** khi doanh nghiệp đã nộp tờ khai thuế cho cơ quan thuế.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Sau khi kế toán đã làm báo cáo tháng 9 gửi cho giám đốc xong xuôi, điều nguy hiểm nhất là vài tuần sau có nhân viên lỡ tay tạo nhầm một phiếu chi ghi ngày `25/09` hoặc sửa lại một phiếu cũ của tháng 9 — làm lệch toàn bộ báo cáo đã gửi!

**Khóa kỳ** giống như việc **khóa ổ khóa cho cuốn sổ tháng 9**:
- **Đang mở**: mọi người vẫn được lập, sửa, ghi sổ, hủy chứng từ có ngày ghi sổ trong tháng đó.
- **Đã khóa sổ**: không ai sửa, xóa, ghi sổ hay bỏ ghi sổ được chứng từ của tháng đó nữa (nếu cực kỳ cần thiết vẫn có thể mở khóa nhưng bắt buộc phải ghi lý do để lưu vết).
- **Đã nộp tờ khai thuế (Khóa cứng)**: mức bảo vệ cao nhất sau khi đã gửi tờ khai lên cơ quan thuế.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Sau khi đã hoàn tất kết chuyển 911 và đối chiếu xong sổ quỹ/ngân hàng/công nợ của tháng đó; và khi đã nộp xong tờ khai thuế tháng/quý.
- **Ai được dùng:** Kế toán trưởng hoặc Quản lý/Admin có quyền **Khóa, mở khóa kỳ kế toán**.

---

## 3. Các nút & thao tác từng bước trên màn hình

1. Chọn **Năm** cần quản lý (12 dòng tương ứng từ Tháng 01 đến Tháng 12).
2. Nếu muốn khóa hoặc mở khóa, có thể gõ ghi chú vào ô **Lý do khóa / mở khóa kỳ**:
   - Bấm **Khóa kỳ** trên dòng tháng muốn chốt → Xác nhận → Tháng đó chuyển sang trạng thái đã khóa.
   - Bấm **Mở khóa** trên dòng tháng đang khóa → **Bắt buộc nhập lý do tối thiểu 5 ký tự** → Mọi lần mở khóa đều được ghi lại vĩnh viễn vào [Nhật ký Kiểm toán](../09-thiet-lap/nhat-ky-kiem-toan.md).
3. **Đánh dấu Đã nộp tờ khai thuế (Khóa cứng)**:
   - Bấm nút đánh dấu nộp thuế trên dòng tháng tương ứng, nhập **Số tham chiếu tờ khai thuế** và ghi chú → Tháng đó được khóa cứng theo mốc đã nộp thuế (cũng được ghi vào Nhật ký Kiểm toán).

---

## 4. Lưu ý & lỗi thường gặp

- **"Tại sao tôi không tạo/ghi sổ được phiếu cho ngày hôm qua?"**
  Hãy kiểm tra xem tháng của ngày đó có đang bị **Khóa sổ** ở tab này không. Nếu vừa sang đầu tháng mới mà tháng cũ đã khóa sớm, cần liên hệ Kế toán trưởng mở khóa hoặc chuyển ngày ghi sổ sang kỳ đang mở.
- Việc **Mở khóa kỳ** luôn để lại dấu vết ai mở, mở lúc nào và lý do là gì trong Nhật ký Kiểm toán để phục vụ kiểm tra nội bộ.

---
*Ghi chú phân quyền kỹ thuật: `finance:read` (xem trạng thái 12 tháng), `finance_period:lock` (khóa kỳ, mở khóa kỳ, đánh dấu đã nộp tờ khai thuế).*
