[English](README.md) · **Tiếng Việt**

# PrintLab

Nền tảng cho người dùng máy in 3D: thư viện mô hình tham số, xem trước và tùy chỉnh 3D, tải STL, sinh G-code, in qua USB hoặc mạng, tài khoản, chia sẻ, bình luận, gắn sao và danh mục mô hình phổ biến. Ghi nhận ngày 2026-12-10.

## Kiến trúc

```
web / app ─► website (Next.js) ─┬─ /backend ─► API (Go, GraphQL + REST) ─┐
                                 └─ /auth    ─► dịch vụ danh tính (Go) ───┴─► MongoDB
```

| Thành phần | Vai trò | Công nghệ |
| --- | --- | --- |
| API | GraphQL cho tính năng app, REST cho file STL/G-code, crawler mô hình | Go |
| Dịch vụ danh tính | Đăng nhập dùng lại được: email/mật khẩu, Google, ví Ethereum; JWT ngắn hạn, refresh token xoay vòng, JWKS công khai | Go |
| Website | Thư viện, studio 3D, trang mô hình, máy in, chia sẻ, yêu thích; tiếng Việt + Anh, sáng/tối | Next.js, React, three.js |
| App mobile | Thư viện, yêu thích, máy in mạng, tài khoản | Flutter |
| Deploy | Docker Compose, manifest Kubernetes, Terraform | |

Dịch vụ danh tính không gắn với sản phẩm nào và được [Evergrove](../evergrove/README.vi.md) dùng lại.

## Tính năng và trạng thái

| Tính năng | Trạng thái |
| --- | --- |
| Mẫu tham số cắt ra G-code ở server (bình xoắn, chậu có gân, chao đèn gợn sóng); năm mẫu khác sinh ở trình duyệt | Xong |
| Lưu thiết kế; tải lên/tải về STL và G-code | Xong |
| Máy in mạng (OctoPrint, Klipper/Moonraker): trạng thái, gửi file, in | Xong |
| In USB từ trình duyệt (Web Serial), có máy in giả lập | Xong (chỉ web) |
| Chia sẻ mô hình kèm giấy phép, bình luận, gắn sao, yêu thích | Xong |
| Danh mục mô hình phổ biến từ Thingiverse và MyMiniFactory | Đã làm; MyMiniFactory cần OAuth app với địa chỉ HTTPS công khai |
| Đăng nhập email, Google, ví Ethereum | Xong (mobile chưa có ví) |
| CI: kiểm tra, cổng coverage, build image khi có tag release | Xong |
| Quy trình giao hàng (spec → PR → AI review → merge → tag release) | Released 2026-11-13 |
| Trau chuốt UX/UI website | Released 2026-11-15 (website v0.1.0) |
| Hướng dẫn cho người mới có máy in 3D | Released 2026-11-21 |
| Xuất mô hình đã tùy chỉnh ra 3MF để mở trong slicer riêng | Released 2026-11-21 (website v0.2.0) |
| Hồ sơ in đã thử theo máy và loại nhựa; tham số studio phong phú hơn | Released 2026-11-22 (website v0.3.0, API v0.1.0) |
| Lịch sử in và chi phí mỗi bản in | Released 2026-11-22 (bỏ hàng đợi in ngày 2026-11-28) |
| Hướng dẫn ngay trong sản phẩm và trình thêm máy in | Released 2026-11-22 |
| Remix và bài "Tôi đã in"; theo dõi cuộn nhựa | Released 2026-11-22 |
| Danh mục nạp từ dữ liệu Model Crawler, kèm giấy phép | Released 2026-11-25 (website v0.3.1, API v0.2.0) |
| Public trên hạ tầng đang có, kèm kiểm duyệt bài bị báo cáo | Chạy từ 2026-11-26, có báo khi sập và backup hằng ngày |
| Trang mô hình trên tìm kiếm và ảnh xem trước khi chia sẻ; báo về điện thoại khi bản in xong hoặc lỗi; hỗ trợ khi bản in lỗi | Released 2026-11-27 và 2026-11-28 |
| Kho hướng dẫn từng bước (ngắn, nhiều hình), mỗi loại nhựa một bài, địa chỉ tiếng Việt và tiếng Anh, bộ sưu tập chọn tay đầu tiên (Giáng sinh), thư viện cho máy tìm kiếm đọc được và ảnh xem trước link đẹp hơn, ảnh mô hình nhanh hơn, favicon | Released 2026-11-28 đến 2026-11-29 (website tới v0.14.0) |
| Ô "Trước khi in" trên trang mô hình; một logo và ảnh chia sẻ; dữ liệu trang danh sách cho tìm kiếm; xác nhận email trước khi đăng bài | Released 2026-11-30 (website tới v0.18.0) |
| Bộ sưu tập chủ sở hữu tự sửa không cần đổi code; nhật ký in của cộng đồng; trang quyền riêng tư và số liệu nội dung nào mang khách tới; email tóm tắt hằng tháng; email tài khoản gửi ổn định | Released 2026-12-01 đến 2026-12-02 (website tới v0.23.0) |
| Trang Giới thiệu và câu trả lời cho trợ lý AI để người ta tìm thấy PrintLab theo tên; ảnh bìa động thành ảnh tĩnh; danh mục tăng lên 710 mẫu thịnh hành | Released 2026-12-05 (website v0.24.0) |
| Công cụ cắt figure thành các phần in được rồi dán lại, có cắt ở cổ tay, cổ chân và máy Anycubic; mục "Tất cả mẫu" trên menu | Released 2026-12-06 đến 2026-12-07 (website tới v0.28.0) |
| Quên mật khẩu trên website và trong app điện thoại; giới hạn đăng nhập tính theo từng người truy cập; video một phút hướng dẫn dùng công cụ cắt figure (tiếng Việt có lồng tiếng, tiếng Anh có phụ đề) | Released 2026-12-07 đến 2026-12-08 (website tới v0.31.0, app điện thoại v0.1.1) |
| Phần máy chủ (API và dịch vụ ảnh) chuyển sang bản Go mới nhất | Released 2026-12-09 (API v0.13.0) |
| **Môi trường public** (một node cloud nhỏ, Kubernetes, HTTPS tự động, deploy từ image đã release) | Sau này, khi đã có người dùng |

## Việc còn mở

Từ 2026-11-28 PrintLab tập trung vào nội dung (mẫu, hướng dẫn, kiến thức, bài viết cộng đồng, tìm kiếm) thay vì điều khiển máy in, vì app của các hãng máy in đã làm việc in rất tốt. Tính năng máy in đã ra vẫn giữ và được sửa lỗi, nhưng không làm thêm.

- Bây giờ: chủ sở hữu in thử trọn vẹn với công cụ cắt figure (US-90); dịch vụ liên tục tự thiết kế và cải tiến mẫu in trên hạ tầng đang có (US-89, đã chạy thử 48 giờ; đã merge bộ khối dựng sẵn và giám khảo nhìn ảnh ngày 2026-12-09); số liệu lượt khách từ tìm kiếm hằng tháng, đọc được từ đầu tháng 1 (US-76).
- Tiếp theo: mẫu từ MyMiniFactory (US-4).
- Đã xong từ 2026-11-30: ô "Trước khi in" (US-81), một thương hiệu thống nhất (TASK-77), xác nhận email (US-41), bộ sưu tập sửa không cần đổi code (US-78), nhật ký in (US-80), nội dung nào mang khách tới (US-83), email tóm tắt hằng tháng (US-82), cắt ở cổ tay và cổ chân (US-92), máy Anycubic trong công cụ cắt (US-93), video hướng dẫn dùng công cụ cắt (US-96); các việc môi trường public (US-66, TASK-42, TASK-3).
- Sau này: môi trường cloud. Hoãn: người dùng đăng mẫu tham số (US-33), app mobile trên kho ứng dụng (US-43).
- Đã đóng: hàng đợi in (US-35) và in thẳng tới máy firmware đóng (US-30).

Kế hoạch và backlog có ưu tiên: [plan.vi.md](plan.vi.md).
