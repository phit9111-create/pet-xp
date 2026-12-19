# Bảo mật Pet XP

Pet XP là dự án phi thương mại. Chỉ chủ repo được upload/sửa file;
repo công khai để người dùng tải bản phát hành và app kiểm tra cập nhật.

- Không commit token, mật khẩu, API key, file `.env`, thư mục `data/`.
- App chỉ tải qua HTTPS từ GitHub, kiểm tra dung lượng và SHA-256
  trong `version.json` trước khi cài; gói pet/module chỉ chứa dữ liệu.
- Trình cập nhật chạy ẩn bằng `pythonw` chỉ khi người dùng bấm cập nhật,
  ghi nhật ký tại `data/update.log`, không giữ tiến trình ẩn lâu dài.
- Phát hiện vấn đề bảo mật: liên hệ chủ repo qua GitHub, không đăng
  công khai chi tiết khai thác trước khi có bản sửa.
