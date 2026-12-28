# my-smooth-config

Bản sao lưu cấu hình [Smooth](https://github.com/fursonek/smooth) (Windows 11 shell).

## Nội dung
- `config.toml`: Cấu hình giao diện (`dark`, `glass = "wallpaper"`, `tint = 0.42`, `hide = "covered"`, `reserve_space = false`, `floating_panels = true`, `language = "vi"`, thời tiết TP.HCM).

> Đã chủ động loại trừ dữ liệu riêng tư/runtime (`stash/` chứa ảnh chụp màn hình, `stash.json` lịch sử clipboard, `screen.json`, `taskbar.txt`, `update.json`, `*.bak`).

## Cách khôi phục trên máy mới
1. Cài Smooth từ [fursonek/smooth/releases](https://github.com/fursonek/smooth/releases/latest) (`smooth.exe --install`).
2. Thoát Smooth (`smooth.exe --quit`).
3. Chép `config.toml` vào `%LOCALAPPDATA%\Smooth\config.toml`.
4. Khởi chạy lại Smooth.