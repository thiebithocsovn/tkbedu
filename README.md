# TKB EDU · AITHEROVA

Bản thử nghiệm v0.1 — ứng dụng xếp thời khóa biểu chạy trực tiếp trong trình duyệt, không cần backend hoặc API key.

## Mở ứng dụng

- [Mã nguồn index.html](index.html)
- [GitHub Pages dự kiến](https://thiebithocsovn.github.io/tkbedu/) — cần bật Pages trong Settings trước.
- Hoặc tải index.html và mở bằng Chrome/Edge.

Bật GitHub Pages: **Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save**.

## Cách dùng

1. Chọn loại trường (Tiểu học, THCS, liên cấp, THPT, GDTX), tuần, ngày học, số tiết sáng/chiều/tối.
2. Tải mẫu CSV hoặc dùng dữ liệu minh họa. Nhập phân công hoặc lịch cũ theo cấu trúc:
   `lop,mon,giaovien,so_tiet,phong,tiet_cu,khoa,chi_xep`.
   Mỗi tiết cũ cần một dòng có số tiết = 1. Dùng mã giáo viên duy nhất; dấu + biểu thị lớp ghép hoặc nhiều giáo viên/phòng. Không dùng dấu phẩy trong trường dữ liệu.
3. Nhập các giờ cấm, ví dụ `G:GV01,2-S1 2-S2`. Mã tiết gồm thứ, buổi S/C/T, số tiết. Có thể giới hạn khung giờ cho từng phân công ở cột chi_xep.
4. Kiểm tra dữ liệu, xếp lịch, xem theo lớp/GV/phòng. Bấm tiết đã xếp để chuyển sang mã tiết khác; bộ kiểm định sẽ chặn xung đột. Tiết khóa không được chuyển.
5. Xem báo cáo và lịch thay đổi; xuất CSV (mở bằng Excel) hoặc in PDF bằng trình duyệt. Có thể lưu trên thiết bị hoặc sao lưu JSON.

## Thuật toán hiện tại

Backtracking có kiểm tra miền khả thi, chọn biến MRV và branch-and-bound theo chi phí thay đổi lịch cũ. Tài nguyên lớp, GV, phòng phải không trùng tại cùng khung giờ. Kiểm định riêng sau xếp lịch; lịch chỉ được xuất khi không có lỗi cứng theo mô hình hiện tại.

- OPTIMAL: đã chứng minh tối ưu theo mục tiêu đang dùng.
- FEASIBLE: có nghiệm hợp lệ, chưa chứng minh tối ưu.
- INFEASIBLE: không tồn tại nghiệm trong mô hình đã khai báo (tìm kiếm hoàn tất hoặc miền rỗng).
- UNKNOWN: chưa tìm được nghiệm hoặc vượt giới hạn tìm kiếm; không đồng nghĩa vô nghiệm.

Kiểm thử lõi lúc tạo bản: 4/4 ca nhỏ đạt (giữ tiết khóa, di chuyển tối thiểu, phát hiện trùng GV, xung đột giờ cấm). Chưa kiểm thử giao diện trên trình duyệt hoặc dữ liệu toàn trường.

## Phạm vi và hạn chế

- Dùng một cấu hình thời gian chung; lựa chọn cấp học là cấu hình nhãn, chưa phải 5 bộ nghiệp vụ đầy đủ. Chưa xử lý giờ thực tế khác nhau giữa các cấp, nhóm môn lựa chọn chồng lấn, di chuyển điểm trường, giới hạn tải/số tiết liên tiếp, ưu tiên sư phạm hoặc dạy thay.
- Nhập CSV/TSV chuẩn hóa và JSON dự án; chưa đọc Word/Excel/PDF/ảnh trực tiếp.
- Không có LLM/AI Agent hoặc OR-Tools CP-SAT trong bản này. GitHub Pages là hosting tĩnh; backend cần dịch vụ riêng nếu triển khai các thành phần đó.
- Giới hạn tìm kiếm 2,2 giây / 120.000 nút, tối đa 1.500 sự kiện; chưa benchmark quy mô lớn. Không bảo đảm thời gian chạy hoặc tỷ lệ giữ lịch cũ.
- Chỉ lưu cục bộ; không có đăng nhập, phân quyền hoặc đồng bộ nhiều thiết bị.
- Không đưa dữ liệu giáo viên thật lên repository công khai.

## Hướng nâng cấp

Document Engine (Word/Excel/PDF/ảnh), mô hình thời gian theo cấp/điểm trường, thư viện ràng buộc cấu hình, CP-SAT backend, AI Agent phân tích yêu cầu có xác nhận, kiểm thử dữ liệu thực tế, phân quyền và xuất XLSX nhiều sheet.
