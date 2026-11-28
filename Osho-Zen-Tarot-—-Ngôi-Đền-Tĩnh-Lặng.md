# Osho Zen Tarot — Ngôi Đền Tĩnh Lặng

Không gian thiền định để quan sát tâm thức hiện tại qua bộ bài Osho Zen Tarot. Ứng dụng hướng đến chiêm nghiệm và tự phản tỉnh, không nhằm tiên đoán tương lai hay thay thế tư vấn chuyên môn.

- **Ứng dụng:** [Mở Osho Zen Tarot](https://cahebien39.github.io/osho-zen-web/)
- **Mã nguồn:** [cahebien39/osho-zen-web](https://github.com/cahebien39/osho-zen-web)
- **Ngôn ngữ giao diện:** Tiếng Việt
- **Nền tảng:** Web tĩnh, thiết kế ưu tiên thiết bị di động

## Trạng thái dự án

Dự án hiện có một ứng dụng web tĩnh, với các chức năng được mô tả trong README:

- Trang chủ với thông điệp chiêm nghiệm.
- 8 kiểu trải bài.
- Thư viện 79 lá bài, có tìm kiếm và lọc.
- Hướng dẫn về triết lý, thực hành thiền và biểu tượng.
- Giao diện sáng/tối.
- Nhật ký trải bài và ghi chú được lưu trong trình duyệt.

GitHub Pages đã được bật cho kho lưu trữ. Nội dung trang này dựa trên tài liệu và cấu hình trong kho; chưa phải kết quả kiểm thử độc lập các chức năng trên bản đang triển khai.

## Phần mềm và cách chạy

Ứng dụng được triển khai dưới dạng trang web tĩnh. Giao diện chính nằm trong `index.html`; `manifest.json` cung cấp thông tin ứng dụng web. README mô tả đây là ứng dụng một tệp HTML, không yêu cầu quy trình build riêng.

Để chạy cục bộ, mở `index.html` trong trình duyệt hoặc phục vụ thư mục bằng một máy chủ web tĩnh. Trang tải Tailwind CSS và phông chữ Google Fonts từ CDN, nên cần kết nối Internet để sử dụng các tài nguyên đó.

## Dữ liệu và quyền riêng tư

Theo README, chế độ giao diện, ghi chú lá bài và nhật ký trải bài được lưu bằng `localStorage` trong trình duyệt. Tài liệu hiện có không mô tả máy chủ lưu trữ dữ liệu người dùng. Xóa dữ liệu trang web hoặc dùng trình duyệt khác có thể khiến dữ liệu cục bộ không còn truy cập được.

## Lộ trình đề xuất

Các mục dưới đây là gợi ý để nhóm dự án cân nhắc, không phải cam kết phát hành:

1. **Ổn định:** kiểm tra các luồng chính trên điện thoại và máy tính; rà soát điều hướng, trải bài, tìm kiếm và lưu nhật ký.
2. **Khả năng tiếp cận:** kiểm tra điều hướng bằng bàn phím, nhãn cho thành phần tương tác, độ tương phản và hỗ trợ giảm chuyển động.
3. **Tài liệu:** bổ sung hướng dẫn đóng góp, hướng dẫn sử dụng và quy trình triển khai.
4. **Bền vững:** cân nhắc cách sao lưu/xuất dữ liệu nhật ký và cách xử lý khi `localStorage` không khả dụng.
5. **Phát triển tiếp:** thu thập phản hồi người dùng và ưu tiên cải tiến dựa trên nhu cầu thực tế.

## Nguyên tắc nội dung

- Khuyến khích quan sát hiện tại và đặt câu hỏi mở.
- Trình bày thông điệp như gợi ý chiêm nghiệm, không khẳng định định mệnh.
- Không xem ứng dụng là công cụ chẩn đoán hoặc thay thế hỗ trợ tâm lý, y tế chuyên môn.