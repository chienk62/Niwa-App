# BJT Niwa – App Android

Bản app Android của web BJT Niwa. App chạy toàn bộ trang web ngay trong máy (không cần mở claude.ai).

## Cách 1: Tạo file APK bằng GitHub (không cần cài gì)

1. Tạo tài khoản GitHub (miễn phí) nếu chưa có, rồi tạo một repository mới, ví dụ `bjt-niwa-android`.
2. Giải nén file zip này và tải **toàn bộ** nội dung lên repository (nút *Add file → Upload files*), giữ nguyên cấu trúc thư mục, kể cả thư mục `.github`.
3. Vào tab **Actions** của repository. Bản dựng *Build APK* sẽ tự chạy (khoảng 3–5 phút). Nếu chưa chạy, chọn *Build APK → Run workflow*.
4. Khi bản dựng có dấu ✓ xanh, bấm vào nó, kéo xuống mục **Artifacts**, tải **BJT-Niwa-apk** (file zip chứa `app-debug.apk`).
5. Chép `app-debug.apk` vào điện thoại hoặc máy tính bảng Android, mở file để cài. Nếu máy hỏi, cho phép *Cài ứng dụng không rõ nguồn gốc* cho trình quản lý file.

## Cách 2: Dùng Android Studio

1. Cài Android Studio (bản mới nhất).
2. *File → Open*, chọn thư mục `bjt-niwa-android`, đợi Gradle tải xong.
3. Cắm điện thoại (bật *USB debugging*) rồi bấm ▶ **Run**, hoặc *Build → Build APK(s)* để lấy file APK trong `app/build/outputs/apk/debug/`.

## App làm được gì (bản 3.0)

- Đầy đủ chức năng của web bjt-niwa.vercel.app: thẻ đã tạo, bộ thẻ có sẵn, chép chính tả (ô chữ theo từng từ), điền từ, **luyện đề JLPT**, **JSTQB** (lộ trình 42 ngày, nội dung học, thuật ngữ Nhật–Việt–Anh, luyện tập, thi thử), tổng hợp lỗi Study4, khu vườn, kế hoạch.
- **Đăng nhập cùng tài khoản với bản web**: thẻ, khu vườn, kế hoạch, kết quả làm bài… đồng bộ qua database chung.
- **Nhập Excel chạy được không cần mạng** (bộ đọc Excel có sẵn trong app).
- **Nút loa** dùng giọng đọc (Text-to-Speech) của Android. Nếu máy chưa có giọng tiếng Nhật: *Cài đặt → Chuyển văn bản thành giọng nói*, tải thêm gói tiếng Nhật.
- **Từ vựng trên thanh thông báo, màn hình khoá và ô nổi** trên các app khác.
- Nút **Back** của Android: đóng cửa sổ đang mở, thoát trang chép chính tả / làm đề (bài làm dở được lưu), về trang thẻ, rồi mới thoát app.

## Khác với bản web

- File đề luyện đề (PDF/TXT/MP3), bài chép chính tả PDF, API key Gemini/OpenRouter và phiên Study4 chỉ lưu trong app trên máy đó, cần nhập lại trong app.
- Không có nhận diện giọng nói (Luyện nói) vì WebView Android không hỗ trợ.
- Phông chữ đẹp (Google Fonts), đọc PDF và đồng bộ cần mạng.

## Cập nhật app sau này

Khi web có bản mới: tải file HTML mới, đổi tên thành `index.html`, thay vào `app/src/main/assets/` (chèn lại đoạn `<script>` nối giọng đọc Android ngay sau thẻ `<title>` và đổi dòng tải Excel thành `s.src = 'xlsx.full.min.js'`), tăng `versionCode` trong `app/build.gradle.kts`, rồi dựng lại APK.
