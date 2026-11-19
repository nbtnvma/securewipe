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
  <a href="https://app.nvma.site/securewipe/">app.nvma.site/securewipe</a>
</p>

---

Repo này chỉ chứa **bản cài đặt** (portable) của SecureWipe. Mã nguồn không công khai.
This repository only hosts SecureWipe's **portable builds**. The source code is not public.

## Tải về / Download

Vào [Releases](https://github.com/nbtnvma/securewipe/releases/latest) và chọn file cho máy của bạn:
Open [Releases](https://github.com/nbtnvma/securewipe/releases/latest) and pick the file for your computer:

| Hệ điều hành / OS | File | Ghi chú / Notes |
|---|---|---|
| Windows 10/11 | `SecureWipe-<version>-Portable-x64.exe` | Hầu hết máy Windows / most Windows PCs. `-arm64.exe` cho máy ARM |
| macOS 11+ | `SecureWipe-<version>-mac-arm64.zip` | Mac chip M (Apple Silicon). `-mac-x64.zip` cho Mac Intel |
| Linux | `SecureWipe-<version>-linux-x86_64.AppImage` | `-linux-arm64.AppImage` cho máy ARM64; có thêm `.tar.gz` |

Không cần cài đặt: tải về và chạy. Cài đặt, lịch sử và khu cách ly nằm trong thư mục `SecureWipe-Data` cạnh file chạy.
No installation: download and run. Settings, history and quarantine live in a `SecureWipe-Data` folder next to the executable.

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

## An toàn / Safety

- Quét → xem trước → xác nhận → thực hiện. Không xóa gì khi bạn chưa đồng ý. / Scan → preview → confirm → run. Nothing is deleted until you agree.
- Thao tác không thể hoàn tác phải gõ xác nhận. / Irreversible actions need a typed confirmation.
- Tàn dư và mục khởi động vào khu cách ly (mặc định 7 ngày). / Leftovers and startup items go to quarantine (7 days by default).
- Chạy với quyền người dùng; chỉ tác vụ cần thiết mới xin quyền quản trị. / Runs as a normal user; only tasks that need it ask for admin rights.
- Không chạy ngầm, không quảng cáo, không gửi dữ liệu cá nhân. / No background service, no ads, no personal data sent.

## Hỗ trợ / Support

- Trang giới thiệu / Website: https://app.nvma.site/securewipe/
- Telegram: https://t.me/NVMAsite
- Báo lỗi / Bug reports: [Issues](https://github.com/nbtnvma/securewipe/issues)

© 2026 NVMA Team. Bảo lưu mọi quyền / All rights reserved.
