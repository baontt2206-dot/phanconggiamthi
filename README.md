# QUẢN LÝ PHÂN CÔNG COI THI (OFFLINE)

Ứng dụng web chạy **100% offline** trên trình duyệt (một file `index.html` duy nhất, không cần cài đặt hay kết nối máy chủ), hỗ trợ sắp xếp lịch coi thi tự động, kiểm tra ràng buộc và xuất biên bản ký nộp bài.

---

## ✨ Tính năng nổi bật

### 1. Phân công theo Buổi thi & Chọn số Giám thị riêng theo từng Khối
* **Tùy chỉnh số Giám thị (GT) cho từng khối trong cùng môn/buổi thi:** Hỗ trợ trường hợp một buổi thi gồm nhiều khối nhưng yêu cầu số GT khác nhau (ví dụ buổi sáng thi `Văn 8,9`: **Khối 8 = 1 GT/phòng**, **Khối 9 = 2 GT/phòng**).
* Bảng phân công tự động ẩn/khóa ô Giám thị 2 đối với các khối chỉ cần 1 GT và tính chính xác tổng số lượt GT cần cho từng buổi.
* Cho phép chọn nhanh hoặc chỉnh tay từng phòng thi, tự động gắn nhãn cảnh báo ràng buộc ngay khi thay đổi.

### 2. Phân công tự động thông minh (Theo từng buổi & Toàn kỳ thi)
* **Phân công tự động (buổi này):** Xếp lịch theo **2 pha** — ưu tiên rải đủ GT1 cho toàn bộ các phòng trước, sau đó mới rải GT2 cho các phòng thuộc khối yêu cầu 2 GT.
* **Phân công tự động TẤT CẢ các buổi:** Chạy tối ưu đồng bộ toàn bộ các buổi thi cùng lúc (150 lượt thử toàn cục) để cân bằng số lượt coi và hạn chế tối đa xung đột giữa các buổi.
* **Chỉ lấy GV có dấu `(X / x)`:** Mỗi buổi thi chỉ phân công trong nhóm giáo viên được đánh dấu tham gia ở buổi đó.

### 3. Kiểm tra 4 ràng buộc chặt chẽ
1. **Con Giám thị (Ràng buộc cứng):** Không xếp GV coi phòng có con thi. Đối chiếu đúng theo loại phòng (`THUONG` kiểm tra cột *Phòng Thường*, `TATC` kiểm tra cột *Phòng TATC*).
2. **Trùng phòng vật lý cũ:** Tránh xếp 1 GV coi lại cùng một **vị trí phòng vật lý** (ví dụ `D03`, `C11`, `B13`...) đã coi ở buổi khác, kể cả khi khác khối.
3. **Trùng cặp Giám thị:** Tránh xếp 2 GV đứng chung phòng quá 1 lần trong kỳ thi.
4. **Trùng ca / thiếu dấu X:** Cảnh báo đỏ nếu GV bị phân 2 phòng trong cùng buổi, GT1 trùng GT2, hoặc GV chưa được đánh dấu `(X)` ở buổi đó.

### 4. Ma trận Đánh dấu `(X)` & Nạp nhanh từ Google Sheets / Excel
* Hỗ trợ copy trực tiếp toàn bộ bảng ma trận từ Google Sheets (bao gồm các dòng *Ngày / Buổi / Môn / Khối / Loại / Số GT/phòng*, dòng *STT | HỌ VÀ TÊN GV* và danh sách dấu `x / X`) dán vào **Tab 2**.
* Tự động đọc cấu hình số GT riêng theo khối (hỗ trợ các định dạng như `8:1, 9:2`, `K8:1, K9:2`, `1; 2`...) và tự động bỏ qua dòng tổng (`TỔNG`, `TỔNG SỐ`, `TỔNG CỘNG`) ở cuối danh sách GV.
* Nhấp trực tiếp vào từng ô trên ma trận web để bật/tắt dấu `X`, tự động cập nhật tổng số GV của từng buổi.

### 5. Tổng hợp GV dư & Xuất Biên bản ký nộp bài
* **Tab 3 (Tổng hợp & GV dư):** Liệt kê danh sách giám thị chưa phân công theo từng buổi để điều động việc khác, kèm bảng thống kê tổng số buổi đã coi của mỗi GV và xuất file `.csv`.
* **Xuất Biên bản ký nộp bài:** Tự động tách biên bản theo từng Khối trong buổi thi, giữ đúng số GT (1 hoặc 2 GV) của từng khối; hỗ trợ xem trước, **In / Lưu PDF** hoặc **Tải file Excel (`.xls`) chuẩn mẫu**.
* **Xuất bảng phân công (`.csv`):** Xuất danh sách phân công của buổi đang xem.

### 6. Lưu trữ & Sao lưu dữ liệu Offline
* Dữ liệu được tự động lưu trên trình duyệt (`localStorage`).
* Hỗ trợ **Xuất file sao lưu (`.json`)** và **Nhập file sao lưu** để chuyển dữ liệu sang máy tính khác hoặc lưu trữ qua các kỳ thi.

---

## 📋 Hướng dẫn sử dụng nhanh

1. **Kiểm tra danh mục cơ sở:**
   * **Tab 6 (`Phòng thi`):** Đã có sẵn 80 phòng mặc định (Khối 6, 7, 8, 9) kèm mã vị trí vật lý. Có thể thêm/xóa hoặc khôi phục mặc định.
   * **Tab 5 (`Con GV`):** Dán 4 cột từ Excel/Google Sheets (`Họ và tên GV | Khối | Phòng Thường | Phòng TATC`).
2. **Nạp lịch thi, Giám thị & Ma trận dấu `X`:**
   * Mở **Tab 2 (`Ma trận Đánh dấu (X)`)**, copy bảng ma trận từ Google Sheets dán vào ô nhập liệu và bấm **Nạp Ma trận Lịch thi & Dấu (X)** (hoặc nhập riêng danh sách GV ở **Tab 4** và tạo từng buổi ở **Tab 1**).
3. **Kiểm tra & Phân công:**
   * Vào **Tab 1 (`Phân công theo Buổi thi`)**, kiểm tra lại từng buổi (ngày, buổi, môn, khối, loại phòng và số GT riêng cho từng khối nếu cần).
   * Bấm **Phân công tự động TẤT CẢ các buổi** (hoặc phân công từng buổi), chỉnh tay nếu có lưu ý.
4. **Xuất kết quả:**
   * Bấm **Xuất Biên bản ký nộp bài** hoặc **Xuất bảng phân công (`.csv`)** ở Tab 1, xem thống kê GV dư ở Tab 3, và nhớ bấm **Xuất file sao lưu (`.json`)** khi hoàn tất.
