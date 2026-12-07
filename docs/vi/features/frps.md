---
layout: doc
titleTemplate: false
title: "Plugin máy chủ frp (frps) và bảng điều khiển | FlyEnv"
description: "Dùng máy chủ frp trong FlyEnv để chia sẻ trang web cục bộ hoặc nhận webhook thử nghiệm khi máy phát triển nằm sau bộ định tuyến."
---

# Máy chủ frp (frps) trong FlyEnv

**frp Server** cung cấp một địa chỉ để người dùng và dịch vụ bên ngoài truy cập ứng dụng trong mạng riêng của bạn. Hãy chạy máy chủ trên một máy mà họ có thể truy cập, chẳng hạn như VPS có địa chỉ IP công cộng. Trên máy phát triển, [máy khách frp](/vi/features/frpc) chủ động kết nối đến máy chủ. Máy chủ chuyển các yêu cầu đến ứng dụng qua kết nối này, nên máy phát triển vẫn có thể nằm sau bộ định tuyến.

## Khi nào cần dùng máy chủ frp?

- **Chia sẻ trang web cục bộ cho đồng nghiệp xem thử.** Giả sử trang web chạy tại `localhost:3000` trên máy tính xách tay. Trỏ tên miền xem thử về VPS rồi ánh xạ tên miền đó đến trang cục bộ trong frpc. Khi trang web và đường hầm đang chạy, đồng nghiệp có thể mở tên miền trong trình duyệt để xem các thay đổi mới nhất.
- **Nhận webhook thử nghiệm khi gỡ lỗi trên máy cục bộ.** Nhà cung cấp webhook cần một URL gọi lại mà họ có thể truy cập. Hãy cung cấp URL HTTPS thuộc tên miền được định tuyến qua frps. Yêu cầu sẽ đến hàm xử lý trên máy của bạn, nơi bạn có thể kiểm tra nội dung yêu cầu hoặc tạm dừng tại điểm ngắt.

Cài plugin máy chủ nếu bạn quản lý máy tiếp nhận các yêu cầu này. Nếu nhóm đã có máy chủ frp, hãy lấy thông tin kết nối và chỉ cài **frp Client** trên máy phát triển. Để thử cả hai vai trò, bạn có thể chạy cả hai plugin trên cùng một máy tính.

## Cài đặt và khởi chạy máy chủ

1. Trên macOS, Windows hoặc Linux, cài **frp Server** từ [Cài đặt → Chợ plugin](/vi/features/plugin-market). Mở **frp Server** trong **Xuyên mạng nội bộ**.
2. Mở **Phiên bản** để cài một bản frps cho nền tảng đang dùng. Mở **Cấu hình** để xem tệp `frps.toml` đã được tạo.
3. Khởi chạy phiên bản đã cài từ **Dịch vụ**. Thẻ **Nhật ký (Log)** hiển thị các thông báo của máy chủ.

[![Thẻ phiên bản của frps trong FlyEnv hiển thị bản đã cài và các bản khác có thể cài đặt](https://oss.macphpstudy.com/image/features/plugin/frps-versions.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-versions.webp)

## Cấu hình địa chỉ và cổng nhận kết nối từ máy khách

Cấu hình mới lắng nghe tại `127.0.0.1:7000` và có sẵn một `auth.token` được tạo ngẫu nhiên. Để thử trên cùng máy tính, nhập địa chỉ, cổng và token đó vào frpc. Nếu máy khách chạy trên máy khác, đặt `bindAddr` thành địa chỉ của giao diện mạng mà máy khách truy cập được, rồi dùng địa chỉ đó làm `serverAddr` trên máy khách.

Cổng kết nối của máy khách và các cổng nhận lưu lượng ứng dụng có chức năng khác nhau. Chẳng hạn, để chuyển yêu cầu đến trang cục bộ theo tên miền, hãy bật `vhostHTTPPort` hoặc `vhostHTTPSPort` trong cấu hình máy chủ rồi thêm tên miền vào quy tắc HTTP hoặc HTTPS tương ứng trên máy khách. TCPMUX dùng `tcpmuxHTTPConnectPort` cho lưu lượng HTTP CONNECT.

Trong ví dụ dưới đây, cổng `17000` nhận kết nối từ máy khách, cổng `18080` nhận yêu cầu HTTP và cổng `17500` dành cho bảng điều khiển.

[![Cấu hình frps trong FlyEnv dùng các cổng riêng cho kết nối từ máy khách, proxy HTTP và bảng điều khiển cục bộ](https://oss.macphpstudy.com/image/features/plugin/frps-config.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-config.webp)

## Mở bảng điều khiển

Khi frps đang chạy, nhấp vào nút bảng điều khiển màu xanh lá cạnh biểu tượng thư mục trong thẻ **Dịch vụ**. FlyEnv mở địa chỉ lấy từ phần `webServer` trong cấu hình. Cấu hình mới dùng địa chỉ `http://127.0.0.1:7500`, tên đăng nhập `admin` và mật khẩu được tạo sẵn trong `webServer.password` để đăng nhập bảng điều khiển. Kết nối từ frpc dùng giá trị `auth.token` riêng để xác thực.

[![Thẻ dịch vụ của frps trong FlyEnv với phiên bản đang chạy và nút bảng điều khiển màu xanh lá trên thanh công cụ](https://oss.macphpstudy.com/image/features/plugin/frps-service.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-service.webp)

Nếu bạn cấu hình chứng chỉ và khóa TLS cho bảng điều khiển, nút này sẽ mở địa chỉ HTTPS. Xem thêm cách máy khách và máy chủ chuyển tiếp lưu lượng trong [tài liệu về các khái niệm của frp](https://gofrp.org/en/docs/concepts/).

## Kiểm tra các kết nối đến

Mở **Nhật ký (Log)** để xem frps đang lắng nghe trên những địa chỉ nào và khi nào máy khách đăng ký proxy. Trong ví dụ này, máy chủ chấp nhận kết nối từ máy khách cục bộ, đăng ký `preview-site` cho lưu lượng HTTP và mở cổng `18300` cho quy tắc TCP mang tên `preview-port`.

[![Nhật ký frps trong FlyEnv hiển thị các địa chỉ lắng nghe, lượt đăng nhập của máy khách và hai quy tắc xem thử HTTP và TCP](https://oss.macphpstudy.com/image/features/plugin/frps-log.webp)](https://oss.macphpstudy.com/image/features/plugin/frps-log.webp)
