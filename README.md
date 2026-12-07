# NANO Server Management

A desktop app for running your own Linux servers over SSH. Add a VPS, open a terminal, browse files, watch CPU and memory, deploy Docker apps and manage cron jobs, backups and domains, all from one window.

This repo holds only the installers and the files the app uses to update itself. The source code is private.

[Tiếng Việt](#tiếng-việt)

## Download

Open the [latest release](https://github.com/congluuit/NNServerManagement-releases/releases/latest) and pick the file for your system.

| System | File | Notes |
| --- | --- | --- |
| Windows 10 and 11 (64-bit) | `NANO.Server.Management_<version>_x64-setup.exe` | Recommended. Installs for the current user and updates itself. |
| Windows 10 and 11 (64-bit) | `NANO.Server.Management_<version>_x64_en-US.msi` | For admins who deploy with MSI. |

Files ending in `.sig` and the file `latest.json` are for the built-in updater. You do not need to download them.

Release v1.1.0 has Windows builds only. macOS and Linux builds will come in a later release.

## Installing on Windows

1. Download the `-setup.exe` file and run it.
2. The installer is not signed with a Windows code-signing certificate yet, so SmartScreen may show "Windows protected your PC". Click **More info**, then **Run anyway**.
3. Follow the installer. NANO opens when it finishes.

On first launch NANO creates an encryption key and stores it in Windows Credential Manager. Your servers, keys and passwords are saved on this computer only.

## Updating

NANO checks this repo for a newer version at launch. You can also check by hand:

- **About** page: the Updates panel at the top, then **Check now**.
- **Settings > Updates**: the same check, plus a switch to turn off the check at launch.

When a new version is found, NANO shows its release notes. Click **Download and install**. On Windows the installer closes NANO, installs the update and opens it again. Your data is kept.

Every update is signed. NANO checks the signature against a public key built into the app and refuses any file that does not match, so a tampered download will not install.

Copies of NANO older than v1.1.0 looked for updates in a different place. If you have one of those, download v1.1.0 from this page once. Updates are automatic from then on.

## What NANO does

- **Servers**: add servers by hand, import from your SSH config, or paste login details and let an AI model fill in the form (Codex, Claude or Gemini, through their CLI or an API key). Passwords are replaced with placeholders before anything is sent to the AI provider.
- **Per server**: terminal, file browser and transfers, live monitoring, Docker apps, cron, backups and snapshots, domains, tunnels, Git deploys, and server migration.
- **Latency**: NANO measures the time to reach each server's SSH port and shows it on the dashboard and sidebar.
- **SSH keys**: create or import keys and see which servers each one is installed on.
- **.env Vault**: environment variables encrypted on your machine.
- **Snippets**: reusable shell commands with variables, sent to a terminal or copied.
- **AI access**: a local MCP endpoint and the `nanoctl` command line tool, so AI coding agents can work with your servers. Each agent gets its own token and role, and every action is logged.
- **Remote control**: pair a phone or tablet on the same network to control NANO from it.
- **Language**: English and Vietnamese. Switch with the button above the theme button in the sidebar.

## Where your data lives

| Item | Location on Windows |
| --- | --- |
| Servers, settings, audit log | `%APPDATA%\com.nano.servermanagement` |
| Encryption key | Windows Credential Manager |

The About page shows the exact folder and has a button to open it. Uninstalling NANO does not delete this folder. Delete it yourself if you want a clean removal.

## Reporting a problem

Open an issue in this repo. Include your NANO version (shown on the About page), your Windows version and the steps that cause the problem. Never paste passwords, private keys or tokens into an issue.

---

## Tiếng Việt

Ứng dụng desktop để quản lý server Linux của bạn qua SSH. Thêm VPS, mở terminal, duyệt file, theo dõi CPU và RAM, triển khai app Docker, quản lý cron, backup và tên miền trong cùng một cửa sổ.

Repo này chỉ chứa bộ cài và các file app dùng để tự cập nhật. Mã nguồn để private.

### Tải về

Vào [bản phát hành mới nhất](https://github.com/congluuit/NNServerManagement-releases/releases/latest) và chọn file theo hệ điều hành.

| Hệ điều hành | File | Ghi chú |
| --- | --- | --- |
| Windows 10 và 11 (64-bit) | `NANO.Server.Management_<version>_x64-setup.exe` | Nên dùng. Cài cho người dùng hiện tại và tự cập nhật. |
| Windows 10 và 11 (64-bit) | `NANO.Server.Management_<version>_x64_en-US.msi` | Dành cho quản trị viên triển khai bằng MSI. |

Các file đuôi `.sig` và file `latest.json` là của bộ cập nhật trong app, bạn không cần tải.

Bản v1.1.0 chỉ có bản Windows. Bản macOS và Linux sẽ có ở bản phát hành sau.

### Cài trên Windows

1. Tải file `-setup.exe` và chạy.
2. Bộ cài chưa được ký bằng chứng chỉ code-signing của Windows nên SmartScreen có thể hiện "Windows protected your PC". Bấm **More info**, rồi **Run anyway**.
3. Làm theo bộ cài. NANO sẽ mở khi cài xong.

Lần chạy đầu, NANO tạo khóa mã hóa và lưu trong Windows Credential Manager. Server, khóa SSH và mật khẩu chỉ lưu trên máy này.

### Cập nhật

NANO kiểm tra phiên bản mới trên repo này mỗi lần mở. Bạn cũng có thể kiểm tra thủ công:

- Trang **Giới thiệu**: khung Cập nhật ở đầu trang, bấm **Kiểm tra ngay**.
- **Cài đặt > Cập nhật**: kiểm tra tương tự, kèm công tắc tắt việc kiểm tra khi mở app.

Khi có bản mới, NANO hiện ghi chú phát hành. Bấm **Tải và cài đặt**. Trên Windows, bộ cài sẽ đóng NANO, cài bản mới rồi mở lại. Dữ liệu được giữ nguyên.

Mỗi bản cập nhật đều được ký. NANO đối chiếu chữ ký với khóa công khai có sẵn trong app và từ chối file không khớp, nên file bị sửa đổi sẽ không cài được.

Các bản NANO cũ hơn v1.1.0 tìm cập nhật ở chỗ khác. Nếu đang dùng bản đó, hãy tải v1.1.0 ở trang này một lần, từ đó về sau app tự cập nhật.

### NANO làm được gì

- **Server**: thêm thủ công, nhập từ SSH config, hoặc dán thông tin đăng nhập để AI điền giúp (Codex, Claude hoặc Gemini, qua CLI hoặc API key). Mật khẩu được thay bằng chỗ giữ chỗ trước khi gửi cho nhà cung cấp AI.
- **Từng server**: terminal, duyệt và truyền file, giám sát trực tiếp, app Docker, cron, backup và snapshot, tên miền, tunnel, deploy bằng Git, chuyển server.
- **Độ trễ**: NANO đo thời gian kết nối tới cổng SSH của từng server và hiện trên dashboard, sidebar.
- **Khóa SSH**: tạo hoặc nhập khóa, xem khóa đang cài trên server nào.
- **.env Vault**: biến môi trường được mã hóa trên máy bạn.
- **Snippet**: lệnh shell dùng lại được, có biến, gửi vào terminal hoặc sao chép.
- **Truy cập cho AI**: endpoint MCP chạy trên máy và công cụ dòng lệnh `nanoctl` để agent AI làm việc với server. Mỗi agent có token và quyền riêng, mọi thao tác đều được ghi log.
- **Điều khiển từ xa**: ghép điện thoại hoặc máy tính bảng cùng mạng để điều khiển NANO.
- **Ngôn ngữ**: tiếng Anh và tiếng Việt. Đổi bằng nút phía trên nút giao diện ở sidebar.

### Dữ liệu nằm ở đâu

| Mục | Vị trí trên Windows |
| --- | --- |
| Server, cài đặt, nhật ký | `%APPDATA%\com.nano.servermanagement` |
| Khóa mã hóa | Windows Credential Manager |

Trang Giới thiệu hiện đúng thư mục và có nút mở nhanh. Gỡ NANO không xóa thư mục này, hãy tự xóa nếu muốn gỡ sạch.

### Báo lỗi

Mở issue trong repo này, ghi rõ phiên bản NANO (xem ở trang Giới thiệu), phiên bản Windows và các bước gây lỗi. Không dán mật khẩu, khóa riêng hay token vào issue.
