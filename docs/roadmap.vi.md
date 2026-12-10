[English](roadmap.md) · **Tiếng Việt**

# Roadmap

Ghi nhận ngày 2026-12-10. Bây giờ = đang làm hoặc làm ngay; Tiếp theo = sau khi phần Bây giờ xong; Sau này = cần quyết định hoặc phụ thuộc trước. Yêu cầu nằm trong các issue được link; thứ tự trong từng sản phẩm ở `products/<product>/plan.vi.md`; ưu tiên và trạng thái cập nhật trên một bảng nội bộ (private).

## Bây giờ

| Sản phẩm | Việc | Vì sao làm ngay |
| --- | --- | --- |
| PrintLab (ưu tiên số một) | [US-90](https://github.com/dungphanx/personal-workspace/issues/90) chủ sở hữu in thử trọn vẹn với công cụ cắt figure, [US-89](https://github.com/dungphanx/personal-workspace/issues/89) dịch vụ liên tục tự thiết kế mẫu in, [US-76](https://github.com/dungphanx/personal-workspace/issues/76) số liệu tìm kiếm hằng tháng (đầu tháng 1) | Phần nền nội dung đã ra từ 2026-11-30 đến 2026-12-02: ô tóm tắt khi in, một thương hiệu, xác nhận email, bộ sưu tập tự sửa, nhật ký in, số liệu nội dung và email tóm tắt hằng tháng. Công cụ cắt figure (2026-12-06) là công cụ mà app của hãng máy in không có; cần một lần in thật để chứng minh trước khi quảng bá. Mẫu thiết kế mới giúp thư viện lớn lên mà không tốn thêm thời gian viết |
| Evergrove | [TASK-5](https://github.com/dungphanx/personal-workspace/issues/5) Chọn codebase đi tiếp | Bản thử nghiệm tiếp tục lớn lên trong khi nền tảng đã có ADR; chọn càng muộn càng tốn, và địa chỉ chạy liên tục (US-44) đang chờ việc này |
| Kim Quốc | [TASK-13](https://github.com/dungphanx/personal-workspace/issues/13) Search Console; chủ shop xem [US-105](https://github.com/dungphanx/personal-workspace/issues/105) nguồn khách trên số liệu thật | Main đã khóa và lần thử khôi phục đầu tiên đạt (2026-12-10); trang dịch vụ mới cần được index |
| Hoàng Bảo Kim | [US-60](https://github.com/dungphanx/personal-workspace/issues/60) tiền cọc và số còn nợ, [US-61](https://github.com/dungphanx/personal-workspace/issues/61) lãi từng tiệc, [US-47](https://github.com/dungphanx/personal-workspace/issues/47) liên hệ theo tháng và [TASK-62](https://github.com/dungphanx/personal-workspace/issues/62) tách module lên bản chạy thật ngày 2026-12-12; review [TASK-18](https://github.com/dungphanx/personal-workspace/issues/18) mã QR trên danh thiếp | Tất cả đã merge ngày 2026-12-08; deploy tự động chạy lại ngày 2026-12-12, sau đó kiểm tra trên dữ liệu thật |
| Hollies | Chạy thử app native trên điện thoại thật, rồi bản lên kho cho Android và iOS; đưa hướng dẫn sử dụng ra công khai | Font theo thiết kế và màn Cài đặt đầy đủ đã xong (2026-12-10); app native chưa chạy trên điện thoại thật, và hướng dẫn phải công khai trước khi người khác dùng |

## Tiếp theo

| Sản phẩm | Việc |
| --- | --- |
| PrintLab | [US-4](https://github.com/dungphanx/personal-workspace/issues/4) danh mục MyMiniFactory |
| Evergrove | [US-44](https://github.com/dungphanx/personal-workspace/issues/44) Địa chỉ ổn định, chạy liên tục; [TASK-6](https://github.com/dungphanx/personal-workspace/issues/6) đưa bản thử nghiệm lên remote quản lý mã nguồn; [US-7](https://github.com/dungphanx/personal-workspace/issues/7) Đăng nhập Google / email đã xác minh |
| Kim Quốc | [MONITOR-45](https://github.com/dungphanx/personal-workspace/issues/45) Thử khôi phục bản sao lưu DB định kỳ (lần đầu đạt 2026-12-10) |
| Hoàng Bảo Kim | [US-47](https://github.com/dungphanx/personal-workspace/issues/47) Cài Search Console cho báo cáo hằng tháng (chủ làm); phần xem theo tháng đã merge, lên bản chạy thật 2026-12-12 |

## Sau này

| Sản phẩm | Việc | Chờ |
| --- | --- | --- |
| PrintLab | [US-2](https://github.com/dungphanx/personal-workspace/issues/2) Môi trường cloud | Có người dùng trên địa chỉ public đầu tiên |
| PrintLab | [US-33](https://github.com/dungphanx/personal-workspace/issues/33) người dùng đăng mẫu tham số; [US-43](https://github.com/dungphanx/personal-workspace/issues/43) app mobile trên kho ứng dụng (cả hai hoãn) | Phần nội dung đã chạy; app cần có giá trị nội dung trước |
| Model Crawler | Quyền tải file MakerWorld và MyMiniFactory | Đăng ký OAuth app MyMiniFactory (PrintLab US-4) |
| Evergrove | [US-8](https://github.com/dungphanx/personal-workspace/issues/8) Hồ sơ mộ và giữ chỗ trên nền tảng, [TASK-9](https://github.com/dungphanx/personal-workspace/issues/9) web và mobile | Quyết định codebase |
| Hollies | Xác nhận mục tiêu thói quen và thông tin việc học | Chủ quyết |
