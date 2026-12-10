[English](README.md) · **Tiếng Việt**

# Hoàng Bảo Kim

Website và trang quản lý cho Hoàng Bảo Kim, dịch vụ tiệc cưới lưu động. Ghi nhận ngày 2026-12-10.

- **Công nghệ:** worker serverless kèm cơ sở dữ liệu SQL ở edge; trang tĩnh được build vào worker; web app cài được, có hàng đợi khi mất mạng.
- **Trạng thái:** đang chạy thật; tự deploy khi nhánh main thay đổi.

## Tính năng

| Phần | Tính năng |
| --- | --- |
| Trang khách | Dịch vụ, thực đơn có ảnh món, bản đồ chỉ đường, link gọi/Zalo, form đặt tiệc, mục hỏi đáp chủ quán tự sửa; nội dung render ở server và dữ liệu có cấu trúc cho tìm kiếm và xem trước trên mạng xã hội; tải nhanh trên điện thoại |
| Quản lý | Tổng quan, khách, thực đơn, cài đặt; thống kê khách liên hệ theo nguồn (gọi, Zalo, bản đồ, báo giá) |
| Nhân công | Phiếu công theo tiệc, danh bạ người phụ, nghề và đơn giá, tổng công, tiền công, đã trả, còn nợ theo tháng |
| Danh thiếp | Danh thiếp hai mặt sẵn sàng in và ảnh giới thiệu cho mạng xã hội, sinh ngay trong trình duyệt từ cài đặt và ảnh món |
| Quảng bá | Clip giới thiệu dọc về các tính năng chính |

## Đã giao

Thiết kế lại, SEO, tính tiền công, danh thiếp, domain riêng, ảnh chia sẻ ngang cho Facebook/Zalo, mục hỏi đáp chủ quán tự sửa, trang chủ nhanh hơn trên điện thoại, báo ngay cho công cụ tìm kiếm (IndexNow), đo khách liên hệ theo nguồn, phông chữ tự host và ảnh bìa nhẹ hơn, căn giữa thanh tab trang quản lý, clip quảng bá mới (thêm cảnh nhân công và danh thiếp), test tự động cho worker, header bảo mật (chặn nhúng vào site khác, HSTS), giới hạn 5 yêu cầu báo giá mỗi người trong 10 phút; tất cả đã deploy.

## Việc còn mở

- Mã QR trên danh thiếp (TASK-18): chủ đồng ý; đã làm xong, đang review (2026-12-08).
- Mỗi tháng xem khách tìm thấy site và liên hệ qua kênh nào (US-47): đã merge phần xem theo tháng (2026-12-08), lên bản chạy thật ngày 2026-12-12; cài Search Console vẫn do chủ làm.
- Sao lưu cơ sở dữ liệu hằng tuần và thử khôi phục (TASK-59): đã cài ngày 2026-12-10; lần chạy tự động đầu tiên 2026-12-13.
- Tiền cọc và số còn nợ của các tiệc đã chốt trên một lịch (US-60) và tách worker thành module (TASK-62): cả hai đã merge ngày 2026-12-08, lên bản chạy thật khi deploy tự động chạy lại ngày 2026-12-12; sau đó kiểm tra US-60 trên dữ liệu thật lần đầu. Lãi từng tiệc và từng tháng (US-61) cũng đã merge ngày 2026-12-08 và lên bản chạy thật cùng lúc.

Kế hoạch và backlog có ưu tiên: [plan.vi.md](plan.vi.md).
