# WResume

> **Quota ran out mid-task? Let WResume wait for the reset and continue the exact conversation for you.**

WResume is a free, lightweight Windows companion for **Codex Desktop**. When a long Codex task stops because you hit your 5-hour or weekly quota limit, WResume watches your quota read-only in the background and automatically continues the exact conversation you chose once your quota recovers.

> **Independent utility:** WResume is created by ezWhy. It is **not** affiliated with, endorsed by, or an official product of OpenAI.

---

## What WResume helps you do

- **Stop waiting for quota resets** — step away and let WResume continue your interrupted work once quota recovers.
- **No constant checking** — view remaining 5-hour and weekly quota percentages, reset times, and live countdowns at a glance.
- **Continue the right conversation** — stays locked to the exact conversation you authorized, with strict anti-duplicate protection.
- **Stay in control** — start in **Manual** mode (default) to pick specific conversations, or switch to **Automatic** mode with per-conversation exclusions.
- **Prioritize what matters** — mark important conversations with a star (`★`) so they resume first, one at a time.
- **Customize your Resume Prompt** — edit the default prompt in Settings or set a custom prompt for individual conversations.
- **Run quietly on Windows** — sits in the System Tray, remembers your settings, and supports Light / Dark / System themes plus English / Vietnamese.
- **Free to use** — no account, no subscription, no license key.

## Download & Quick Start (Portable)

Download **`WResume_v1.0.0_Portable.zip`** from the official Releases page or website:

- Releases: https://github.com/ezWhy/WResume/releases/latest
- Product page (EN): https://app.ezwhy.com/wresume/
- Product page (VI): https://app.ezwhy.com/vi/wresume-tu-dong-tiep-tuc-codex/

> **Note:** Download `WResume_v1.0.0_Portable.zip` from the **Assets** section. GitHub's automatic `Source code (zip)` and `Source code (tar.gz)` archives contain only public documentation, not the Windows application.

### How to run
1. Extract the entire ZIP archive into a permanent folder (for example `D:\Apps\WResume` or `C:\Tools\WResume`). Keep `WResume.exe` together with all DLLs, subfolders, and `third_party\`.
2. *(Optional safe preview)* Open **`WResume_SafeMode.cmd`** first to check your Codex connection and quota with all automatic sending turned off.
3. Open **`WResume.exe`** for normal use. First launch always starts **Paused** in **Manual** mode — nothing is sent until you select conversations and click **Start**.
4. *(Optional)* Enable **Start with Windows** in Settings after placing the folder in a permanent location.

> **About Windows security warnings:** WResume v1.0.0 is currently unsigned, so Windows SmartScreen may show a publisher warning on first launch. Download WResume only from official ezWhy links. You do not need to disable Windows Defender or your antivirus software.

## Portable & Local Data

In WResume v1.0.0, **Portable** means no installer or Administrator permission is needed. Your settings, watched conversations, anti-duplicate ledger, and activity log are stored locally in Windows AppData:

`%APPDATA%\ezWhy\WResume`

- Zero telemetry, zero analytics, zero ezWhy server calls in v1.0.0.
- Quota checks and authorized continuations run only through your locally installed, officially signed `codex.exe` using your existing Codex Desktop session.
- Prompt texts and conversation contents are never written to WResume's Activity Log or diagnostic logs.

## System Requirements

- Windows 10 / 11 (64-bit) — *verified on Windows 10 x64; not yet tested on Windows 11*
- Codex Desktop installed and signed in
- Verified Codex baseline: `OpenAI.Codex 26.1120.6357.0` (`codex-cli 0.171.0-alpha.13.2`)

## Known Limitations

- **Windows 11:** This version has not been tested on Windows 11 yet.
- **Codex updates:** If Codex updates to a version outside the verified baseline, WResume pauses automatic resume for safety while read-only quota viewing keeps working.
- **Unloaded conversations:** After restarting Codex Desktop, conversations not yet reopened in Codex Desktop cannot be resumed automatically until opened again.
- **Early v1.0.0 observation:** Post-fix natural quota-cycle verification for long-running tasks is still being observed in live usage; anti-duplicate safeguards remain active.

## Licenses & Support

- WResume is closed-source freeware. Bundled LGPLv3 Qt 6 / PySide6 / shiboken6 libraries remain separate replaceable DLL/PYD files in the extracted portable folder; full license notices are included in `third_party\`.
- Legal & Privacy: https://app.ezwhy.com/legal/
- Email: admin@ezwhy.com

---

# WResume — Tiếng Việt

> **Đang làm dở trên Codex thì hết quota? Để WResume canh giờ reset và tự tiếp tục đúng hội thoại giúp bạn.**

WResume là ứng dụng Windows gọn nhẹ, miễn phí đồng hành cùng **Codex Desktop**. Khi một tác vụ dài bị dừng do hết quota 5 giờ hoặc quota tuần, WResume chạy ngầm theo dõi quota ở chế độ chỉ đọc và tự động gửi câu lệnh tiếp tục đúng hội thoại bạn chọn sau khi quota phục hồi hợp lệ.

> **Công cụ độc lập:** WResume do ezWhy phát triển, **không** thuộc OpenAI và **không** phải sản phẩm chính thức của OpenAI.

## WResume giúp bạn điều gì?

- **Không phải ngồi canh giờ quota reset** — rảnh tay làm việc khác, khi quota hồi lại WResume tự tiếp tục công việc đang dang dở.
- **Không cần mở Codex kiểm tra liên tục** — xem nhanh % quota 5 giờ, quota tuần, giờ reset và đồng hồ đếm ngược.
- **Tiếp tục đúng hội thoại** — gắn chặt với đúng hội thoại bạn cho phép và có cơ chế chống gửi trùng.
- **Chủ động kiểm soát** — chọn **Thủ công** (mặc định, chỉ theo dõi hội thoại bạn bật) hoặc **Tự động** (loại trừ những hội thoại không muốn theo dõi).
- **Ưu tiên việc quan trọng** — đánh dấu sao (`★`) để hội thoại ưu tiên được tiếp tục trước, gửi lần lượt từng cái.
- **Tùy chỉnh câu lệnh tiếp tục** — sửa câu lệnh mặc định trong Cài đặt hoặc đặt câu lệnh riêng cho từng hội thoại.
- **Chạy ngầm nhẹ nhàng trên Windows** — thu nhỏ xuống khay hệ thống (System Tray), hỗ trợ Tiếng Việt / Tiếng Anh và giao diện Sáng / Tối / Theo hệ thống.
- **Miễn phí sử dụng** — không cần tạo tài khoản, không cần license.

## Tải về & Sử dụng nhanh (Bản Portable)

Tải file **`WResume_v1.0.0_Portable.zip`** trong mục **Assets** của GitHub Releases hoặc trang sản phẩm chính thức:

- GitHub Releases: https://github.com/ezWhy/WResume/releases/latest
- Trang sản phẩm (VI): https://app.ezwhy.com/vi/wresume-tu-dong-tiep-tuc-codex/

> **Lưu ý:** Tải đúng file `WResume_v1.0.0_Portable.zip` trong mục **Assets**. Các file `Source code (zip/tar.gz)` do GitHub tự tạo chỉ chứa tài liệu công khai, không phải bản chạy Windows.

### Cách chạy
1. Giải nén toàn bộ file ZIP vào một thư mục cố định (ví dụ `D:\Apps\WResume` hoặc `C:\Tools\WResume`). Giữ nguyên `WResume.exe` cùng toàn bộ file DLL và thư mục `third_party\`.
2. *(Tùy chọn xem thử an toàn)* Mở **`WResume_SafeMode.cmd`** trước để kiểm tra kết nối Codex và quota ở chế độ chỉ đọc (khóa toàn bộ gửi lệnh).
3. Mở **`WResume.exe`** để dùng chính thức. Lần mở đầu luôn ở trạng thái **Tạm dừng** và chế độ **Thủ công** — không tự gửi gì cho tới khi bạn chọn hội thoại và bấm **Bắt đầu**.
4. *(Tùy chọn)* Đặt thư mục vào vị trí cố định trước khi bật **Khởi động cùng Windows** trong Cài đặt.

> **Về cảnh báo bảo mật của Windows:** WResume v1.0.0 hiện chưa ký chữ ký số nên lần đầu mở Windows SmartScreen có thể hiển thị cảnh báo nhà phát hành. Chỉ tải từ nguồn chính thức của ezWhy; bạn không cần tắt Windows Defender hay phần mềm diệt virus.

## Bản Portable & Dữ liệu trên máy

Trong WResume v1.0.0, **Portable** nghĩa là không cần bộ cài đặt và không cần quyền Administrator. Cấu hình, danh sách theo dõi, sổ chống gửi trùng và nhật ký vẫn được lưu cục bộ trong AppData của Windows:

`%APPDATA%\ezWhy\WResume`

- Không telemetry, không thu thập dữ liệu, không kết nối máy chủ ezWhy ở v1.0.0.
- Mọi thao tác đọc quota và tiếp tục hội thoại chỉ gọi tệp `codex.exe` chính thức đã ký trên máy bạn.
- Nội dung hội thoại và câu lệnh tiếp tục không được ghi vào Nhật ký hoạt động.

## Yêu cầu hệ thống & Giới hạn cần biết

- Windows 10 / 11 (64-bit) — *đã kiểm thử trên Windows 10 x64; bản này chưa được kiểm thử trên Windows 11*.
- Máy đã cài và đăng nhập Codex Desktop (đã xác minh với `OpenAI.Codex 26.1120.6357.0` / `codex-cli 0.171.0-alpha.13.2`).
- Nếu Codex cập nhật phiên bản chưa xác minh, WResume tự tạm dừng gửi lệnh để đảm bảo an toàn và vẫn cho xem quota bình thường.
- Hội thoại chưa mở lại trong Codex Desktop sau khi khởi động lại Codex cần được mở lại trước khi có thể tự tiếp tục.
- Chu kỳ tự động tiếp tục tự nhiên sau đợt chỉnh sửa xác minh tác vụ chạy dài vẫn đang tiếp tục được theo dõi trong quá trình sử dụng thực tế.

## Bản quyền & Hỗ trợ

- WResume là phần mềm miễn phí mã nguồn đóng. Các thư viện Qt 6 / PySide6 / shiboken6 theo giấy phép LGPLv3 nằm tách rời trong thư mục giải nén và có thể thay thế kèm đầy đủ thông báo trong `third_party\`.
- Chính sách pháp lý: https://app.ezwhy.com/vi/chinh-sach/
- Email hỗ trợ: admin@ezwhy.com
