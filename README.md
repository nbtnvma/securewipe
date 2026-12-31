<p align="center">
  <img src="logo.png" width="96" alt="SecureWipe">
</p>

<h1 align="center">SecureWipe</h1>

<p align="center">
  Dọn máy, gỡ ứng dụng và xóa dữ liệu an toàn cho <b>Windows, macOS và Linux</b><br>
  Clean up, uninstall and erase data securely on <b>Windows, macOS and Linux</b>
</p>

<p align="center">
  <a href="https://github.com/nbtnvma/securewipe/releases/latest"><b>⬇ Tải bản mới nhất / Download the latest release</b></a>
  &nbsp;·&nbsp;
  <a href="https://securewipe.nvma.site/">securewipe.nvma.site</a>
</p>

---

Repo này chỉ chứa **bản cài đặt và bản portable** của SecureWipe. Mã nguồn không công khai.
This repository only hosts SecureWipe's **installer and portable builds**. The source code is not public.

## Tải về / Download

Vào [Releases](https://github.com/nbtnvma/securewipe/releases/latest) và chọn file cho máy của bạn:
Open [Releases](https://github.com/nbtnvma/securewipe/releases/latest) and pick the file for your computer:

| Hệ điều hành / OS | File | Ghi chú / Notes |
|---|---|---|
| Windows 10/11 | `SecureWipe-<version>-Setup-x64.exe` | Bản cài đặt, hầu hết máy Windows / installer, most Windows PCs. `-Setup-arm64.exe` cho máy ARM |
| Windows 10/11 | `SecureWipe-<version>-Portable-x64.exe` | Không cần cài, chạy được từ USB / no installation, runs from a USB stick. `-Portable-arm64.exe` cho máy ARM |
| macOS 11+ | `SecureWipe-<version>-mac-arm64.zip` | Mac chip M (Apple Silicon). `-mac-x64.zip` cho Mac Intel |
| Linux | `SecureWipe-<version>-linux-x86_64.AppImage` | `-linux-arm64.AppImage` cho máy ARM64; có thêm `.tar.gz` |

**Bản cài đặt Windows (Setup):** cài cho riêng tài khoản của bạn, không cần quyền quản trị. Dữ liệu của ứng dụng nằm trong `%APPDATA%\SecureWipe`.
The Windows installer (Setup) installs for your account only, with no administrator rights. The app's data lives in `%APPDATA%\SecureWipe`.

**Bản portable:** tải về và chạy. Cài đặt, lịch sử và khu cách ly nằm trong thư mục `SecureWipe-Data` cạnh file chạy.
Portable builds: download and run. Settings, history and quarantine live in a `SecureWipe-Data` folder next to the executable.

**macOS:** bản chưa được Apple notarize. Lần đầu mở: chuột phải vào `SecureWipe.app` → **Open** → **Open**, hoặc chạy:
The macOS build is not notarized yet. The first time: right-click `SecureWipe.app` → **Open** → **Open**, or run:

```bash
xattr -dr com.apple.quarantine /path/to/SecureWipe.app
```

**Linux:** `chmod +x SecureWipe-*.AppImage` rồi chạy / then run it.

## Tính năng / Features

| | Tiếng Việt | English |
|---|---|---|
| ⚡ | Quét thông minh, điểm sức khỏe máy | Smart Scan with a health score |
| 🧹 | Dọn rác hệ thống, quyền riêng tư (7 trình duyệt), thùng rác | System junk, privacy (7 browsers), trash |
| 📦 | Gỡ cài đặt kèm tàn dư, khởi động cùng máy, tiện ích trình duyệt, ngủ đông (Windows) | Uninstaller with leftovers, autorun, browser extensions, hibernation (Windows) |
| 🗂️ | Space Lens, tệp lớn, tệp trùng lặp, thư mục rỗng & shortcut hỏng | Space Lens, large files, duplicates, empty folders & broken shortcuts |
| 🔥 | Hủy tệp 1/3/7/35 lượt, xóa dung lượng trống, sức khỏe ổ đĩa, điểm khôi phục | Shredder (1/3/7/35 passes), free space wiper, disk health, restore points |
| 🕘 | Lịch sử & khu cách ly, báo cáo PDF/JSON, song ngữ, sáng/tối | History & quarantine, PDF/JSON reports, Vietnamese/English, light/dark |

## Miễn phí, kích hoạt một lần / Free, activated once

SecureWipe miễn phí hoàn toàn, không có gói trả tiền. Mọi tính năng ở bảng trên dùng được ngay sau khi tải. Đăng nhập NVMA ID (miễn phí) một lần để kích hoạt trọn đời, mở thêm:
SecureWipe is completely free, with no paid plan. Everything in the table above works right after the download. Sign in once with a free NVMA ID to activate for life, which adds:

| | Tiếng Việt | English |
|---|---|---|
| 🗓️ | Tự động dọn theo lịch (ngày / tuần / tháng) | Scheduled cleaning (daily / weekly / monthly) |
| 🖱️ | Chuột phải "Hủy bằng SecureWipe" (Windows) | Right-click "Shred with SecureWipe" (Windows) |

Máy chưa kích hoạt được nhắc 90 ngày một lần; lời nhắc đóng được và không khóa gì. Kích hoạt trong ứng dụng: **Trợ giúp → Kích hoạt**. Chi tiết: https://securewipe.nvma.site/#activation
A computer that is not activated is reminded once every 90 days; the reminder can be closed and locks nothing. Activate inside the app: **Help → Activation**. Details: https://securewipe.nvma.site/#activation

## An toàn / Safety

- Quét → xem trước → xác nhận → thực hiện. Không xóa gì khi bạn chưa đồng ý. / Scan → preview → confirm → run. Nothing is deleted until you agree.
- Thao tác không thể hoàn tác phải gõ xác nhận. / Irreversible actions need a typed confirmation.
- Tàn dư và mục khởi động vào khu cách ly (mặc định 7 ngày). / Leftovers and startup items go to quarantine (7 days by default).
- Chạy với quyền người dùng; chỉ tác vụ cần thiết mới xin quyền quản trị. / Runs as a normal user; only tasks that need it ask for admin rights.
- Không cài dịch vụ chạy ngầm, không quảng cáo, không gửi thông tin nào về tệp của bạn. / No background service, no ads, nothing about your files is ever sent.

## Hỗ trợ / Support

- Trang giới thiệu / Website: https://securewipe.nvma.site/
- Telegram: https://t.me/NVMAsite
- Báo lỗi / Bug reports: [Issues](https://github.com/nbtnvma/securewipe/issues)

© 2026 NVMA Labs. Bảo lưu mọi quyền / All rights reserved.
