# Dò Key YouTube

Công cụ một file HTML (chạy trực tiếp trên trình duyệt, không cần cài đặt hay backend) hỗ trợ nghiên cứu thị trường YouTube view ngoại:

- **Săn xu hướng & Radar đãi ngách mù:** Quét thịnh hành theo danh mục (rẻ quota, 2–8 đv), tự bóc từ khóa/tag kéo VPH mạnh nhất, lọc video ngựa ô và quét Radar tìm kênh mới lập đang bùng.
- **Ý tưởng key:** Đào gợi ý YouTube Autocomplete đa ngôn ngữ (chạy song song 6 luồng), gắn nhãn ý định tìm kiếm (Intent) và lọc key dài.
- **Video theo key:** Tính độ bùng thật (Outlier so với median 30 video gần nhất của chính kênh, tách riêng Shorts/Long-form), điểm cơ hội, cảnh báo Shorts/Kids/độc quyền, thống kê quốc gia kênh, bộ lọc nhanh 1 chạm, lọc từ khóa loại trừ (`-từ`) và tường thumbnail.
- **Quét ngách:** Quét đồng loạt tới 8 key, chấm điểm từng key và gom các kênh mới ít video nhưng view cao.
- **Phân tích kênh:** Ước tính tình trạng bật kiếm tiền (theo ngưỡng YPP + `licensedContent`), ước tính doanh thu tháng/năm/tích lũy theo hệ số RPM ngách & ngưỡng 8 phút (Mid-roll), biểu đồ view theo thời gian và ngày/giờ đăng.
- **Theo dõi đối thủ & Bộ sưu tập:** Theo dõi tốc độ tăng view thực tế (view/giờ), lịch sử sub, ghi chú nhanh, tự giữ phiên làm việc khi F5 và sao lưu/khôi phục JSON.

## Mở trực tiếp trên trình duyệt

👉 **[https://namjsdev.github.io/DoKeyYoutube/](https://namjsdev.github.io/DoKeyYoutube/)**

> API key YouTube Data API v3 chỉ lưu cục bộ trong `localStorage` của trình duyệt máy bạn, không gửi đi bất kỳ máy chủ trung gian nào.
