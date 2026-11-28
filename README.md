# TRƯỜNG PHÁT COMPUTER — Hardware Overlay

Repo này dùng để **phát hành bản cập nhật** cho:

- **Hardware Overlay** (HUD) — lớp phủ số liệu phần cứng trên game
- **Hardware Monitor** (dashboard) — cửa sổ cấu hình và xem chi tiết

## Tự động cập nhật

Ứng dụng tự kiểm tra bản mới khi khởi động, tải và cài đặt mà không cần người dùng làm gì.

Tải file `latest.json` từ release mới nhất:

```
https://github.com/namhbcf1/hardware-overlay/releases/latest/download/latest.json
```

Mọi gói cập nhật được **ký bằng minisign**. App từ chối cài gói không có chữ ký hợp lệ, nên một
bản phát hành giả mạo không thể chiếm được máy người dùng ngay cả khi kênh phát hành bị xâm phạm.

## Cài đặt

Tải `*_x64-setup.exe` ở release mới nhất.
