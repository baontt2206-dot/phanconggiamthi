# 📋 Hệ Thống Phân Công Giám Thị Coi Thi (Offline)

Ứng dụng web chạy **hoàn toàn Offline** (chỉ gồm 1 file `.html` duy nhất, không cần cài đặt phần mềm, không cần kết nối Internet), hỗ trợ lập lịch phân công coi thi nhiều buổi, tự động kiểm tra ràng buộc và xuất **Biên bản ký nộp bài** chuẩn mẫu Excel.

---

## ✨ Tính năng nổi bật

1. **Chạy Offline 100%:** Mở trực tiếp bằng trình duyệt (Chrome, Microsoft Edge, Cốc Cốc, Firefox...).
2. **Quản lý nhiều Buổi / Ca thi:** Lưu và theo dõi lịch sử phân công xuyên suốt cả kỳ kiểm tra.
3. **Tối ưu 3 ràng buộc tự động:**
   - ❌ **Không phân công giám thị coi phòng có con mình đang thi** (hỗ trợ cả *Phòng Thường* và *Phòng TATC*).
   - ❌ **Không xếp 2 giám thị đứng chung cặp 2 lần** trong cùng kỳ thi.
   - ❌ **Không xếp giám thị coi lại phòng thi đã coi** ở các buổi trước đó.
   - ⚖️ Tự động cân bằng số buổi coi thi giữa các giáo viên.
4. **Thống kê Giám thị dư / chưa phân công:** Tự động liệt kê danh sách giáo viên còn dư theo từng buổi thi để điều động làm công việc khác (tương đương bảng tổng hợp trên Google Sheets).
5. **Chỉnh sửa thủ công thông minh:** Cho phép đổi tay bất kỳ vị trí nào, gợi ý `[Dư]` ngay đầu danh sách và cảnh báo màu đỏ/vàng tức thì nếu vi phạm ràng buộc.
6. **Xuất Biên bản ký nộp bài chuẩn mẫu:** Tách sẵn theo từng Khối thi, hỗ trợ **In/Lưu PDF** trực tiếp hoặc **Tải file Excel (`.xls`)** giữ nguyên font *Times New Roman*, kẻ khung và tiêu đề.

---

## 🚀 Hướng dẫn cài đặt & mở ứng dụng

### Cách 1: Tải về máy tính dùng Offline (Khuyên dùng)
1. Tải file `phan_cong_giam_thi.html` (và file dữ liệu sao lưu `.json` nếu có) về máy tính.
2. Nhấp đúp chuột vào file `phan_cong_giam_thi.html` để mở bằng trình duyệt web.

### Cách 2: Bàn giao cho đồng nghiệp khác máy
Do ứng dụng chạy offline và lưu dữ liệu trên trình duyệt của từng máy, khi chuyển giao sang máy khác cần gửi kèm **2 file**:
- `phan_cong_giam_thi.html`
- `sao_luu_coi_thi.json` *(xuất ra từ máy gốc)*

Trên máy mới: mở file `.html` → bấm nút **`Nhập file sao lưu`** ở góc trên bên phải → chọn file `.json` để khôi phục toàn bộ dữ liệu.

---

## 📖 Quy trình sử dụng chi tiết (5 bước)

### Bước 1: Kiểm tra Danh sách Phòng thi (Tab 5)
- Hệ thống đã **nạp sẵn 80 phòng thi mặc định** (Khối 6: 14 phòng, Khối 7: 21 phòng, Khối 8: 21 phòng, Khối 9: 24 phòng).
- Nếu có thay đổi phòng thi hoặc vị trí, vào **Tab 5 (`Danh sách Phòng`)** để thêm/xóa hoặc bấm **`Khôi phục 80 phòng mặc định`**.

### Bước 2: Nhập Danh sách Giám thị (Tab 3)
1. Mở file Excel / Google Sheet chứa danh sách giáo viên.
2. Bôi đen cột **Họ và tên GV** (hoặc 2 cột `STT` và `Họ và tên GV`), nhấn `Ctrl + C`.
3. Sang **Tab 3 (`Danh sách Giám thị`)**, dán (`Ctrl + V`) vào ô nhập nhanh và bấm **`+ Thêm vào danh sách`** *(hoặc **`Thay thế toàn bộ`** nếu nhập mới từ đầu)*.

### Bước 3: Nhập Danh sách Con Giáo viên (Tab 4)
1. Mở sheet **Con giáo viên** trong file Google Sheet (gồm 4 cột theo đúng thứ tự: `Họ và tên GV | Khối | Phòng Thường | Phòng TATC`).
2. Bôi đen toàn bộ vùng dữ liệu 4 cột này, nhấn `Ctrl + C`.
3. Sang **Tab 4 (`Con Giáo viên`)**, dán (`Ctrl + V`) vào ô nhập nhanh và bấm **`+ Thêm vào danh sách`**.

> 💡 **Lưu ý cực kỳ quan trọng:** Họ và tên giáo viên ở **Tab 3** và **Tab 4** (kể cả ký hiệu đi kèm như `(T)`, `(V)`...) phải **giống nhau hoàn toàn** để hệ thống nhận diện chính xác khi kiểm tra trùng phòng con.

### Bước 4: Tạo Buổi thi & Phân công (Tab 1)
1. Nhập **Tên trường** và **Tiêu đề kỳ kiểm tra** (thông tin này dùng chung để in trên mọi biên bản).
2. Bấm **`+ Thêm buổi thi mới`** (hoặc sửa buổi đang có) và điền:
   - **Ngày thi**, **Buổi** (`SÁNG` / `CHIỀU`), **Môn thi**, **Thời gian làm bài**.
   - **Số GT / phòng:** Chọn `1 Giám thị` hoặc `2 Giám thị`.
   - **Loại phòng:** Chọn `Phòng Thường` (mặc định) hoặc `Phòng TATC` (nếu là buổi thi có sử dụng phòng Tiếng Anh tăng cường).
   - **Khối thi:** Tích chọn các khối thi trong buổi đó (ví dụ: Khối `8`, hoặc Khối `6` và `7`).
3. *(Tùy chọn)* Bấm nút **`Chọn GV tham gia coi buổi này`** để bỏ tích những giáo viên nghỉ phép hoặc không coi thi buổi đó (tương đương đánh dấu `X` trên Google Sheet).
4. Bấm **`Phân công tự động (tối ưu 3 ràng buộc)`**.
5. **Chỉnh sửa thủ công (nếu cần):** Bấm trực tiếp vào ô tên giám thị trong bảng để đổi người.
   - Các giáo viên chưa có phòng sẽ được gắn chữ **`[Dư]`** và đưa lên đầu danh sách để dễ chọn.
   - Cột **Kiểm tra ràng buộc** sẽ báo **`Hợp lệ`** (màu xanh) hoặc cảnh báo ngay nếu có vi phạm.

### Bước 5: Xem Tổng hợp & Xuất Biên bản (Tab 2 & Tab 1)
- **Xem GV dư / chưa phân công:** Vào **Tab 2 (`Tổng hợp & GV chưa phân công`)** để xem danh sách giáo viên còn dư theo từng buổi và tổng số buổi đã coi của mỗi giáo viên. Có thể bấm **`Xuất Excel (.csv)`** hoặc **`In bảng tổng hợp`**.
- **Xuất Biên bản ký nộp bài:** Quay lại **Tab 1**, bấm nút **`Xuất Biên bản ký nộp bài`**:
  - Bấm **`In / Lưu PDF`** để in trực tiếp ra giấy A4 (hệ thống tự tách trang riêng cho từng Khối).
  - Hoặc bấm **`Tải file Excel (.xls) chuẩn mẫu`** để tải về file Excel chỉnh sửa thêm nếu cần.

---

## ⚠️ Các lưu ý quan trọng khi vận hành

1. **Sao lưu dữ liệu thường xuyên:**
   - Dữ liệu hiện tại được lưu tự động trong bộ nhớ trình duyệt (`localStorage`) của máy tính đang dùng.
   - **Không xóa lịch sử/cache trình duyệt (Site data)** khi chưa xuất sao lưu, nếu không dữ liệu sẽ bị mất.
   - Luôn bấm **`Xuất file sao lưu (.json)`** sau khi chốt lịch xong để lưu trữ dự phòng và chuyển cho đồng nghiệp.

2. **Thứ tự phân công khi có nhiều buổi thi:**
   - Nên tạo danh sách các buổi thi và bấm phân công lần lượt theo trình tự thời gian.
   - Nếu sửa lại kết quả của buổi trước sau khi đã phân công buổi sau, bạn có thể vào buổi sau kiểm tra lại cột *Kiểm tra ràng buộc* hoặc bấm phân công lại cho buổi sau.

3. **Cảnh báo khi mở file Excel (`.xls`) tải về từ ứng dụng:**
   - Khi mở file `Bien_ban_ky_nop_bai_....xls`, Microsoft Excel có thể hiện thông báo: *"The file format and extension of '...' don't match..."*.
   - Đây là thông báo bình thường của Excel đối với file xuất dạng bảng HTML. Bạn chỉ cần bấm **`Yes` (Có)**, file sẽ mở ra bình thường với đầy đủ định dạng, đường viền và font *Times New Roman*.

4. **Lỗi hiển thị khi mở file `.csv` bằng Excel:**
   - Nếu mở trực tiếp file `.csv` bằng cách nhấp đúp mà bị lỗi cột, hãy mở Excel → chọn tab **Data → From Text/CSV** → chọn file `.csv` (mã hóa `65001: Unicode (UTF-8)`).

5. **Cảnh báo dùng chung phòng vật lý:**
   - Khi tích chọn nhiều Khối cùng lúc trong 1 buổi thi (ví dụ Khối 6 và Khối 9), nếu hai khối có sử dụng trùng mã phòng vật lý (như `D03`, `C01`...), hệ thống sẽ hiện khung thông báo màu vàng để bạn kiểm tra tránh xếp nhầm 2 khối cùng phòng vào chung 1 ca thi.

---

## 📁 Cấu trúc thư mục gợi ý trên GitHub

```text
├── phan_cong_giam_thi.html   # File ứng dụng chính (mở bằng trình duyệt)
├── sao_luu_coi_thi.json      # File dữ liệu mẫu / dữ liệu đã nhập (tùy chọn)
└── README.md                 # Tài liệu hướng dẫn sử dụng này
```