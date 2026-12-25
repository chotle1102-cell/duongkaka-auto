# duongkaka auto — SAP RPA & Google Sheets

Ứng dụng web tĩnh (HTML/CSS/JS thuần, chạy offline không cần cài đặt hay CDN) giúp cấu hình luồng tự động hóa SAP GUI, kiểm tra/đẩy dữ liệu lên Google Sheets và xuất bộ script chạy thật trên Windows.

## Tính năng chính
- **Bảng chạy luồng tự động**: Quản lý bật/tắt, thêm/sửa/xóa luồng, khai báo nhanh Link Google Sheets (tự tách Sheet ID), Link Web App Apps Script (`/exec`), User/Path SAP và mô phỏng chạy từng bước.
- **Job & Bước thao tác**: Tùy chỉnh trình tự thao tác (`T-Code`, `Nhập mã`, `Phím`, `Click / Tọa độ`, `Dán List`, `Chờ màn hình`, `Xuất Excel`, `Đồng bộ GGS`) và danh sách dán nhanh `List 1`.
- **Đồng bộ Google Sheets (GGS)**: Quản lý tác vụ đồng bộ, nút **Test kết nối (GET)**, **Gửi dòng test (POST)** và kéo thả file **`.csv` / `.tsv`** đẩy thẳng lên Google Sheets từ trình duyệt.
- **Tài khoản & Popup**: Quản lý tài khoản SAP (mặc định không lưu mật khẩu vào `localStorage`), quy tắc xử lý hộp thoại popup và tùy chọn an toàn khi chạy AutoIt.
- **Xuất mã tự động (3 file dùng thật)**:
  - `duongkaka_auto.au3` — AutoIt v3 script (hỗ trợ phím nóng `PAUSE` tạm dừng / `ESC` dừng khẩn cấp).
  - `Code.gs` — Google Apps Script Web App (`doGet` health check, `LockService`, tùy chọn `SHARED_TOKEN`, hỗ trợ `clear_keep_header` / `append_last_row` / `replace_all`).
  - `upload_to_ggs.ps1` — PowerShell đọc `.xlsx` (qua Excel COM) hoặc `.csv`/`.tsv` và đẩy thẳng UTF-8 JSON lên Web App `/exec`.

## Cách sử dụng nhanh
1. Mở trang web GitHub Pages (hoặc tải `index.html` mở trực tiếp bằng Chrome/Edge).
2. Vào tab **Xuất mã tự động → `Code.gs`**, copy mã dán vào **Google Sheet → Tiện ích mở rộng → Apps Script**.
3. Chọn **Deploy → New deployment → Web app** (*Execute as: Me*, *Who has access: Anyone*) → copy URL `/exec`.
4. Quay lại tab **Bảng chạy luồng**, dán **Link Google Sheets** và **Link `/exec`** vào khung *Cấu hình nhanh* (tự lưu trên trình duyệt).
5. Vào tab **Đồng bộ GGS** bấm **Test kết nối (GET)** / **Gửi dòng test (POST)** để xác nhận ghi thành công.
6. Để tự động hóa **SAP GUI → Excel → Google Sheets** trên Windows, tải `duongkaka_auto.au3` và `upload_to_ggs.ps1` đặt chung 1 thư mục, nhấn **`F5`** trong SciTE để chạy thử hoặc **`Ctrl+F7`** biên dịch thành `.exe`.

## Bảo mật
- Mã nguồn **không chứa** mật khẩu, token hay Google Sheet ID cá nhân.
- Cấu hình lưu cục bộ trên trình duyệt (`localStorage`) của từng máy; mặc định **không** lưu mật khẩu SAP.
