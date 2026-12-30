# Phiếu kết quả đo trang cũ

Họ tên: Trần Đình Phú
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Microsoft Edge

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | 980px |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | 512 px; khung lọc 240 px và thẻ sản phẩm 200 px bị tràn ra mép phải |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Liên kết menu có chữ 14 px, bị xuống 2 dòng; nút "Thêm vào giỏ" cao 25 px |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | innerWidth = 390 px; scrollWidth = 390 px |
