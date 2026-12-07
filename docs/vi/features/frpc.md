---
layout: doc
titleTemplate: false
title: "Plugin máy khách frp (frpc) cho dịch vụ cục bộ | FlyEnv"
description: "Kết nối dịch vụ cục bộ với máy chủ frp trong FlyEnv. Quản lý quy tắc proxy, chuyển đổi giữa các cấu hình TOML và kiểm tra kết nối qua nhật ký frpc."
---

# Máy khách frp (frpc) trong FlyEnv

Chạy **frp Client** trên máy có thể truy cập dịch vụ cục bộ. Ví dụ, nếu trang web xem thử chạy trên máy tính xách tay, frpc sẽ kết nối với máy chủ frp rồi chuyển các yêu cầu gửi đến tên miền của trang về cổng web trên máy tính của bạn. Nếu đã có máy chủ frp, bạn chỉ cần cài plugin máy khách trên máy tính xách tay.

## Kết nối với máy chủ

Trên macOS, Windows hoặc Linux, mở [Cài đặt → Chợ plugin](/vi/features/plugin-market) và cài **frp Client**. Mở mô-đun từ **Xuyên mạng nội bộ** trên thanh bên.

[![Plugin Market trong FlyEnv hiển thị hai thẻ cài đặt riêng cho frp Client và frp Server](https://oss.macphpstudy.com/image/features/plugin/frp-market.webp)](https://oss.macphpstudy.com/image/features/plugin/frp-market.webp)

Trong thẻ **Phiên bản**, cài phiên bản frpc bạn muốn chạy. Dấu kiểm cho biết phiên bản đã được cài đặt.

[![Thẻ phiên bản của frpc trong FlyEnv hiển thị bản 0.72.0 đã cài cùng các bản khác có thể cài đặt](https://oss.macphpstudy.com/image/features/plugin/frpc-en-versions.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-versions.webp)

Trong **Cấu hình**, nhập địa chỉ và cổng của [máy chủ frp](/vi/features/frps) vào `serverAddr` và `serverPort`. Nếu xác thực bằng token, nhập giá trị `auth.token` của máy chủ rồi lưu. Trong ví dụ dưới đây, máy khách kết nối với máy chủ trên cùng máy tính qua cổng `17000`.

[![Cấu hình frpc trong FlyEnv hiển thị địa chỉ máy chủ, chỗ điền token và các quy tắc proxy trong local-preview.toml](https://oss.macphpstudy.com/image/features/plugin/frpc-en-config.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-config.webp)

Khởi chạy phiên bản đã cài từ thẻ **Dịch vụ**.

[![Thẻ dịch vụ của frpc trong FlyEnv hiển thị bản 0.72.0 đang chạy](https://oss.macphpstudy.com/image/features/plugin/frpc-en-service.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-service.webp)

## Chọn cách truy cập dịch vụ cục bộ

Mở **Proxies**, chọn **Add proxy**, đặt tên cho quy tắc rồi nhập địa chỉ và cổng mà dịch vụ cục bộ đang lắng nghe. Loại proxy quyết định địa chỉ hoặc cổng mà người dùng sẽ truy cập trên máy chủ.

[![Danh sách proxy của frpc trong FlyEnv có một tên miền HTTP và một cổng TCP cùng trỏ tới một trang web cục bộ](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxies.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxies.webp)

| Loại proxy | Cách cấu hình |
| --- | --- |
| TCP hoặc UDP | Chọn một cổng trên máy chủ để chuyển lưu lượng từ cổng đó về cổng cục bộ. |
| HTTP hoặc HTTPS | Nhập một hoặc nhiều tên miền. Máy chủ nhận yêu cầu trên cổng HTTP hoặc HTTPS dùng chung và chuyển tiếp theo tên miền. Để truy cập dịch vụ HTTP cục bộ qua HTTPS, điền chứng chỉ và khóa cho plugin máy khách `https2http` trong biểu mẫu. |
| TCPMUX | Nhập tên miền mà máy khách HTTP CONNECT sử dụng. Máy chủ nhận kết nối qua cổng dùng chung `tcpmuxHTTPConnectPort` rồi chuyển tiếp theo tên miền. |

Trong quy tắc HTTP dưới đây, yêu cầu gửi đến `preview.example.test` được chuyển đến trang web cục bộ tại `127.0.0.1:18401`.

[![Trình sửa proxy của frpc trong FlyEnv với loại HTTP, địa chỉ cục bộ, cổng và tên miền dùng để xem thử](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxy-editor.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-proxy-editor.webp)

## Chuyển đổi giữa các cấu hình

Dùng **Profiles** để lưu một tệp TOML riêng cho từng máy chủ hoặc dự án. Danh sách proxy hiển thị các quy tắc trong tệp đang được chọn để khởi động. Bạn có thể chỉnh sửa tệp khác bất cứ lúc nào. Khi muốn chuyển cấu hình, chọn **Use at startup** cho tệp đó.

[![Danh sách cấu hình frpc trong FlyEnv với local-preview.toml được chọn để khởi động và một tệp riêng mang tên team-preview.toml](https://oss.macphpstudy.com/image/features/plugin/frpc-en-profiles.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-profiles.webp)

Dùng trình sửa TOML cho các loại proxy và plugin máy khách mà biểu mẫu chưa hỗ trợ. Nếu một trình sửa khác đã thay đổi tệp trên đĩa, FlyEnv sẽ báo xung đột khi bạn lưu. Khi bạn thay đổi cấu hình đang dùng hoặc một trong các quy tắc của nó trong lúc frpc đang chạy, FlyEnv sẽ thử khởi động lại máy khách và báo lỗi nếu thao tác thất bại.

## Kiểm tra kết nối của máy khách

Mở **Nhật ký (Log)** và tìm `login to server success`. Mỗi quy tắc đăng ký thành công sẽ có thông báo `start proxy success` kèm tên quy tắc. Trong ví dụ này, cả `preview-site` và `preview-port` đều đã khởi chạy.

[![Nhật ký frpc trong FlyEnv cho thấy máy khách đăng nhập thành công vào máy chủ và cả hai proxy xem thử đã khởi chạy](https://oss.macphpstudy.com/image/features/plugin/frpc-en-log.webp)](https://oss.macphpstudy.com/image/features/plugin/frpc-en-log.webp)
