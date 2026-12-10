[English](README.md) · **Tiếng Việt**

# Kim Quốc

Website và trang quản lý cho Kim Quốc, cửa hàng lắp đặt và sửa chữa cửa cuốn. Ghi nhận ngày 2026-12-10.

- **Công nghệ:** một server Node không dùng thư viện ngoài, SQLite có sẵn; chạy bằng Docker.
- **Trạng thái:** đang chạy thật.

## Tính năng

| Phần | Tính năng |
| --- | --- |
| Trang khách | Dịch vụ, bảng giá, hỏi đáp, hotline, link Zalo và Facebook, form đặt lịch / nhận báo giá, metadata cho công cụ tìm kiếm và xem trước trên mạng xã hội |
| Quản lý | Đơn hàng (trạng thái, thợ, lịch hẹn, báo giá), lịch theo ngày, thợ, bảo hành, kho motor và phụ kiện, bảng giá, cài đặt cửa hàng; dùng tốt trên điện thoại |
| Đăng nhập | Một mã truy cập, hoặc mã dùng một lần sinh khi khởi động; phiên ký số 30 ngày; khóa tạm khi sai nhiều lần |

## Đã giao

Quy trình làm việc, hai hotline + Facebook, đổi tên thành Kim Quốc, đăng nhập bằng mã một lần, dọn code, đăng nhập bằng mã, sửa hướng dẫn, README, SEO (sitemap, robots, thẻ chia sẻ, dữ liệu có cấu trúc, cache), SEO nâng cao (địa chỉ site chuẩn, chặn index trang riêng, trang 404 đúng chuẩn, chuyển hướng, danh mục dịch vụ trong dữ liệu có cấu trúc, nén gzip), truyền địa chỉ site vào bản chạy thật, branch coverage khoảng 95%, script dựng clip quảng bá, header bảo mật (chặn nhúng vào site khác, HSTS), sao lưu DB tự động, giới hạn số lần gửi form đặt lịch, trang riêng cho từng dịch vụ kèm dữ liệu hỏi đáp, chọn sẵn dịch vụ trong form khi đi từ trang dịch vụ, kiểm tra sức khoẻ kèm monitor bên ngoài gửi email cho chủ shop khi site sập, và hướng dẫn khôi phục. Khóa nhánh main của repo code; thử khôi phục bản sao lưu lần đầu đạt; khách đến từ đâu và liên hệ bằng cách nào (2026-12-10).

## Việc còn mở

- Gửi sitemap lên Google Search Console; làm mới preview đã cache trên mạng xã hội.
- Báo về điện thoại mỗi khi có đơn mới (US-57): đã lên bản chạy thật ngày 2026-12-08; chủ shop bật và thử trên điện thoại thật.
- Lịch sử khách quay lại và bảo hành sắp hết hạn (US-58): đã lên bản chạy thật ngày 2026-12-08; chủ shop kiểm tra với đơn thật.
- Khách đến từ đâu và liên hệ bằng cách nào (US-105): đã lên bản chạy thật ngày 2026-12-10; chủ shop xem trang Nguồn khách trên số liệu thật sau vài ngày.
- Thử khôi phục bản sao lưu DB định kỳ (MONITOR-45; lần đầu đạt 2026-12-10).

Kế hoạch và backlog có ưu tiên: [plan.vi.md](plan.vi.md).
