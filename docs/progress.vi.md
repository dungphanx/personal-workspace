[English](progress.md) · **Tiếng Việt**

# Tổng quan tiến độ

Ghi nhận ngày **2026-12-10**. Chi tiết ở trang từng sản phẩm.

## Bảng nhanh

| Sản phẩm | Giai đoạn | Mới xong | Còn mở |
| --- | --- | --- | --- |
| [PrintLab](../products/printlab/README.vi.md) | Đã có sản phẩm; public từ 2026-11-26; ưu tiên nội dung từ 2026-11-28 | Phần máy chủ chuyển sang bản Go mới nhất; đã merge bộ khối dựng sẵn và giám khảo nhìn ảnh cho dịch vụ thiết kế, giám khảo tạm tắt đến khi lần chạy thử chọn được mô hình (2026-12-09); quên mật khẩu trên website và trong app điện thoại, giới hạn đăng nhập tính đúng từng người truy cập, video một phút hướng dẫn dùng công cụ cắt figure (2026-12-07 đến 2026-12-08); công cụ cắt figure, có cắt ở cổ tay và cổ chân, thêm máy Anycubic vào danh sách, mục "Tất cả mẫu" trên menu (2026-12-06 đến 2026-12-07); tìm thấy khi gõ tên PrintLab và câu trả lời cho trợ lý AI, danh mục tăng lên 710 mẫu thịnh hành (2026-12-05); trước đó ô tóm tắt khi in, một thương hiệu, xác nhận email, bộ sưu tập sửa được, nhật ký in, số liệu nội dung và email tóm tắt hằng tháng (2026-11-30 đến 2026-12-02) | Chủ sở hữu in thử trọn vẹn với công cụ cắt figure (US-90); dịch vụ tự thiết kế mẫu (US-89, đã chạy thử, đã merge bộ khối dựng sẵn); số liệu tìm kiếm hằng tháng từ đầu tháng 1 (US-76); mẫu từ MyMiniFactory (US-4) |
| [Evergrove](../products/evergrove/README.vi.md) | Bản thử nghiệm chạy được + khung nền tảng | Nền tảng: 7 ADR đầu tiên. Bản thử nghiệm: đi viếng 3D, đặt lại mật khẩu, đường đi tới mộ, realtime có dự phòng | Chọn codebase nào đi tiếp; đưa bản thử nghiệm lên remote quản lý mã nguồn |
| [Kim Quốc](../products/kim-quoc/README.vi.md) | Đang chạy thật | Khách đến từ đâu và liên hệ bằng cách nào (US-105) đã lên bản chạy thật, đã khóa nhánh main, thử khôi phục bản sao lưu lần đầu đạt (2026-12-10); monitor bên ngoài gửi email cho chủ shop khi site sập; trước đó kiểm tra sức khoẻ và hướng dẫn khôi phục, header bảo mật, sao lưu DB, trang dịch vụ kèm hỏi đáp | Chủ shop thử báo đơn mới trên điện thoại thật (US-57, đã lên bản chạy thật cùng khách quen US-58 ngày 2026-12-08); chủ shop xem trang Nguồn khách trên số liệu thật (US-105); Search Console |
| [Hoàng Bảo Kim](../products/hoang-bao-kim/README.vi.md) | Đang chạy thật | Sửa thanh tab, clip quảng bá mới, test tự động cho worker, header bảo mật, giới hạn gửi form báo giá; đã merge tiền cọc và số còn nợ của tiệc đã chốt, lãi từng tiệc, xem liên hệ theo tháng, tách worker thành module (2026-12-08), chưa lên bản chạy thật; sao lưu cơ sở dữ liệu hằng tuần kèm thử khôi phục, lần chạy tự động đầu tiên 2026-12-13 | Đưa US-60, US-61, US-47 và TASK-62 lên bản chạy thật khi deploy tự động chạy lại ngày 2026-12-12, rồi kiểm tra trên dữ liệu thật; review mã QR trên danh thiếp (TASK-18); cài Search Console (chủ làm) |
| [Model Crawler](../products/model-crawler/README.vi.md) | Công cụ nội bộ | Remote chung private, CI kiểm tra, xuất dữ liệu cho danh mục PrintLab, làm mới hằng tuần theo lịch và theo mẫu thịnh hành (2026-12-05), báo hằng ngày khi đợt làm mới đó lỗi hoặc ít hẳn đi (2026-12-08) | Quyền tải file MakerWorld và MyMiniFactory (sau môi trường public của PrintLab) |
| [Hollies](../products/hollies/README.vi.md) | Đã có MVP; web app đã phát hành | Font theo thiết kế, màn Cài đặt đầy đủ có mục Giới thiệu, sửa test trên trình duyệt (2026-12-10); tự tạo nhóm thời gian và thói quen, chọn nhóm hiện trên Hôm nay (2026-11-27 đến 2026-11-28); trước đó thói quen sức khoẻ, chế độ phục hồi, thông báo trên điện thoại, sao lưu và khôi phục | Chạy thử app native trên điện thoại thật, rồi bản lên kho; đưa hướng dẫn sử dụng ra công khai; mục tiêu thói quen (chủ sở hữu) |

## Dòng thời gian

| Ngày | Sự kiện |
| --- | --- |
| 2026-11-13 | PrintLab tách thành các thành phần với quy trình giao hàng; thiết kế và làm bản thử nghiệm Evergrove; viết spec môi trường public cho PrintLab |
| 2026-11-14 | Hoàng Bảo Kim: deploy SEO, tính tiền công, danh thiếp; domain riêng chạy; ảnh chia sẻ và hỏi đáp. Kim Quốc: domain, đăng nhập mã một lần, đổi tên, SEO. Tạo trung tâm này |
| 2026-11-15 | Hoàng Bảo Kim: trang điện thoại nhanh hơn, IndexNow, đo khách liên hệ, phông tự host. Kim Quốc: SEO nâng cao và sửa địa chỉ site ở bản chạy thật. PrintLab: website v0.1.0 (trau chuốt UX/UI). Hoàn thiện bản thử nghiệm Evergrove. Bắt đầu Hollies: từ khung app đến tự đánh giá buổi tối |
| 2026-11-16 | Hollies: buổi sáng, tổng kết tuần, nhắc nhở, hướng dẫn, web app, đổi tên thành Hollies, sửa trải nghiệm, bộ đếm và khoá PIN. Thêm Hollies vào trung tâm này |
| 2026-11-17 | Hollies: sửa bộ đếm trên web; chạy test trên trình duyệt thật trong CI. Kim Quốc: merge coverage và clip quảng bá. Hoàng Bảo Kim: clip quảng bá mới |
| 2026-11-18 | Nền tảng Evergrove: 7 ADR đầu tiên. Hoàng Bảo Kim: sửa thanh tab, test worker, header bảo mật. Model Crawler quản lý phiên bản ở máy |
| 2026-11-19 | Hoàng Bảo Kim: giới hạn gửi form báo giá |
| 2026-11-20 | Kim Quốc: header bảo mật, sao lưu, giới hạn form đặt lịch, trang dịch vụ kèm hỏi đáp, chọn sẵn dịch vụ trong form. Nghiên cứu các story mới cho PrintLab (US-29 đến US-36) |
| 2026-11-21 | PrintLab: hướng dẫn người mới, xuất 3MF (website v0.2.0). Bản thử nghiệm Evergrove: đi viếng 3D, vái lạy, thấy người viếng khác |
| 2026-11-22 | PrintLab: hồ sơ in, tham số phong phú, lịch sử in và chi phí, hướng dẫn trong sản phẩm, remix, cuộn nhựa (website v0.3.0, API v0.1.0) |
| 2026-11-24 | Hollies: sửa lỗi cho ổn định, mã định danh app thật, bộ đếm vào điểm, chế độ phục hồi, ghi cân nặng, so tiến bộ, thông báo trên điện thoại. Model Crawler lên remote chung private. Việc mới cho mọi sản phẩm (US-41 đến US-52) |
| 2026-11-25 | PrintLab: danh mục nạp từ dữ liệu Model Crawler (website v0.3.1, API v0.2.0). Model Crawler: CI kiểm tra và làm mới hằng tuần theo lịch. Kim Quốc: kiểm tra sức khoẻ và hướng dẫn khôi phục cho cảnh báo site sập |
| 2026-11-26 | Hollies: sao lưu ra file và khôi phục trên thiết bị bất kỳ. Kim Quốc: monitor bên ngoài chạy, báo qua email. Evergrove: so sánh hai codebase và đề xuất ở TASK-5. Việc mới cho Kim Quốc, Hoàng Bảo Kim và Model Crawler (US-57 đến MONITOR-63) |
| 2026-11-27 | PrintLab: kiểm duyệt bài bị báo cáo, trang mô hình trên tìm kiếm và khi chia sẻ, báo về điện thoại khi in xong hoặc lỗi. Việc nội dung mới cho PrintLab (US-75 đến US-83). Hollies: nhóm thành dữ liệu |
| 2026-11-28 | PrintLab chuyển sang ưu tiên nội dung: hỗ trợ khi bản in lỗi, favicon, kho hướng dẫn rồi bản ngắn nhiều hình, mỗi ngôn ngữ một địa chỉ, bộ sưu tập Giáng sinh. Hollies: tự tạo nhóm, chọn nhóm trên Hôm nay, kiểm tra tự động xanh trở lại |
| 2026-11-29 | PrintLab: thư viện cho máy tìm kiếm đọc được và ảnh xem trước link đẹp hơn, ảnh mô hình nhanh hơn, mỗi loại nhựa một bài (PLA, PETG, TPU, ABS/ASA); xác minh site trên search console và gửi sitemap |
| 2026-11-30 | PrintLab: ô "Trước khi in" trên trang mô hình, một logo và ảnh chia sẻ, dữ liệu trang danh sách cho tìm kiếm, xác nhận email trước khi đăng bài hoặc bình luận. Dịch vụ thiết kế bắt đầu chạy thử 48 giờ |
| 2026-12-01 | PrintLab: bộ sưu tập chủ sở hữu tự sửa không cần đổi code, nhật ký in của cộng đồng, trang quyền riêng tư và số liệu nội dung nào mang khách tới, email tóm tắt hằng tháng; đóng các việc môi trường public (US-66, TASK-42, TASK-3) |
| 2026-12-02 | PrintLab: mở đăng ký nhận email tóm tắt; email tài khoản gửi ổn định, báo rõ và cảnh báo khi gửi lỗi |
| 2026-12-05 | PrintLab: danh mục tăng từ 108 lên 710 mẫu thịnh hành; ảnh bìa động hiển thị thành ảnh tĩnh; trang Giới thiệu và câu trả lời cho trợ lý AI để người ta tìm thấy PrintLab theo tên. Model Crawler: đợt cập nhật hằng tuần theo mẫu thịnh hành (US-91) |
| 2026-12-06 | PrintLab: công cụ cắt figure thành các phần in được rồi dán lại |
| 2026-12-07 | PrintLab: cắt ở cổ tay và cổ chân (US-92), máy Anycubic trong công cụ cắt (US-93), mục "Tất cả mẫu" trên menu; quên mật khẩu trên website và trong app điện thoại; giới hạn đăng nhập tính riêng từng người truy cập (website v0.30.0, bản app điện thoại đầu tiên) |
| 2026-12-08 | PrintLab: video một phút hướng dẫn dùng công cụ cắt figure, tiếng Việt có lồng tiếng và tiếng Anh có phụ đề, nằm trong hướng dẫn cắt figure (US-96, website v0.31.0). Model Crawler: kiểm tra hằng ngày, báo cho chủ sở hữu khi lần cập nhật hằng tuần lỗi hoặc ít hẳn đi (MONITOR-63). Hoàng Bảo Kim: tiền cọc và số còn nợ của tiệc đã chốt trên một lịch (US-60) và tách worker thành module (TASK-62), cả hai đã merge, lên bản chạy thật ngày 2026-12-12 khi deploy tự động chạy lại; kế hoạch lãi từng tiệc (US-61). Kim Quốc: báo về điện thoại khi có đơn mới (US-57) và khách quen kèm bảo hành sắp hết hạn (US-58), cả hai lên bản chạy thật ngay tối đó; khách đến từ đâu (US-105) đang review. Hoàng Bảo Kim, buổi tối: lãi từng tiệc (US-61) và xem liên hệ theo tháng (US-47) đã merge, cũng lên bản chạy thật ngày 2026-12-12; đã làm mã QR trên danh thiếp (TASK-18). Ba lần đồng bộ này |
| 2026-12-09 | PrintLab: phần máy chủ lên bản Go mới nhất; đã merge bộ khối dựng sẵn và giám khảo nhìn ảnh cho dịch vụ thiết kế, giám khảo tạm tắt đến khi lần chạy thử chọn được mô hình (US-89). Hoàng Bảo Kim: đã merge sao lưu cơ sở dữ liệu hằng tuần kèm thử khôi phục (TASK-59) |
| 2026-12-10 | Kim Quốc: khách đến từ đâu (US-105) lên bản chạy thật; khóa nhánh main (TASK-12); thử khôi phục bản sao lưu lần đầu đạt (MONITOR-45). Hoàng Bảo Kim: đã đặt lịch sao lưu hằng tuần, lần chạy tự động đầu tiên 2026-12-13. Hollies: font theo thiết kế (US-108), màn Cài đặt đầy đủ chia nhóm và có mục Giới thiệu (US-109), sửa test trên trình duyệt (BUG-110). Lần đồng bộ này |

## Quyết định chờ chủ sở hữu

1. Evergrove: codebase nào đi tiếp (so sánh và đề xuất ở TASK-5: bản thử nghiệm Node).
2. PrintLab: in thử trọn vẹn với công cụ cắt figure (US-90); thử "quên mật khẩu" một lần với tài khoản của mình; đăng ký site với thêm công cụ tìm kiếm và mở các trang hồ sơ PrintLab có link về (tìm theo tên); sau này, thời điểm làm môi trường cloud khi đã có người dùng (US-2).
3. Hoàng Bảo Kim: có thêm mã QR vào danh thiếp không.
4. Hollies: mục tiêu thói quen và thông tin việc học.
