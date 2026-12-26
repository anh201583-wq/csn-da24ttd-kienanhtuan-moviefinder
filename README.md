# MovieFinder — Ứng dụng tra cứu thông tin phim

- **Đề tài:** Tìm hiểu và ứng dụng Javascript trong xây dựng ứng dụng tra cứu thông tin phim
- **Sinh viên thực hiện:** Kiên Anh Tuấn — **MSSV:** 110124208 — **Lớp:** DA24TTD
- **Giảng viên hướng dẫn:** TS. Đoàn Phước Miền
- **Nguồn dữ liệu:** TMDB API (kết nối qua `fetch`, xử lý dữ liệu JSON)

## Cấu trúc thư mục
- `Poster/`: Poster giới thiệu đồ án
- `Progress-report/`: Báo cáo tiến độ thực hiện đồ án
- `Slide/`: Slide thuyết trình báo cáo
- `Src/`: Mã nguồn HTML5, CSS3, Bootstrap và JavaScript
- `Thesis/`: Báo cáo đồ án chính (.docx, .pdf)
- `README.md`: Tài liệu giới thiệu và hướng dẫn sử dụng
- `.gitignore`: Danh sách file/thư mục loại trừ khỏi Git

## Chức năng chính
- Tìm kiếm phim theo từ khóa và lọc theo thể loại, năm phát hành, điểm đánh giá
- Xem danh sách phim phổ biến/quan tâm và trang chi tiết từng phim
- Xử lý thông báo khi lỗi kết nối hoặc không tải được dữ liệu từ TMDB API

## Hướng dẫn chạy dự án
1. Tải hoặc clone repository về máy.
2. Mở thư mục `Src/` bằng **VS Code**.
3. Chạy file HTML bằng tiện ích **Live Server** (tránh mở thẳng file gây lỗi đường dẫn/CORS).
4. Lưu ý mạng: nếu gặp tình trạng nhà mạng chặn truy cập TMDB API khi kiểm thử, kiểm tra lại cấu hình DNS (ví dụ `1.1.1.1`).

## Tiến độ thực hiện (12/10/2026 – 20/12/2026)
- **Tuần 1:** Tìm hiểu JavaScript, API, JSON và khảo sát TMDB API
- **Tuần 2:** Thiết kế giao diện trang chủ, bộ lọc, trang chi tiết và liên hệ
- **Tuần 3:** Tích hợp `fetch` tới TMDB API, hiển thị dữ liệu và xử lý lỗi
- **Tuần 4:** Kiểm thử, sửa lỗi, hoàn thiện giao diện và báo cáo