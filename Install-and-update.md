# Install and update

**English** · [Tiếng Việt](#cài-đặt-và-cập-nhật)

## Requirements
- Windows 10 or 11, 64-bit.
- A Claude account (a Claude Pro or Max plan, or Claude Code access) for Claude agents. Copilot or API agents can be added later.
- No administrator rights are needed.

## Step 1: download
1. Open the [latest release](https://github.com/gnutirt/bam-release/releases/latest).
2. Under **Assets**, download `BearAgentManager-Setup-<version>.exe`.

## Step 2: run the Setup
1. Double-click the downloaded file.
2. Windows may show **"Windows protected your PC"** (SmartScreen). This is normal for a new release. Click **More info**, then **Run anyway**.
3. Follow the installer. It installs for your user account only. Click **Finish** when it is done; BAM opens by itself.

If the Setup is refused, check that the download finished. Delete the file and download it again.

## Step 3: first-run wizard
When BAM opens for the first time, a welcome screen asks you to choose the language.

![First-run welcome screen](images/setup-welcome.png)

1. Choose **Tiếng Việt** or **English**, then click **Tiếp** (Next).
2. **Claude**: click **Install Claude CLI** if the tool is missing. Then click **Add account and sign in**. Your browser opens; sign in with your Claude account and approve access. Come back to BAM. You can add more accounts later.
3. **Editors**: pick the editor you use (VS Code, Cursor, and others). This is optional.
4. **Add-ons**: tick the optional extras you want, such as the BAM for Chrome browser helper.
5. **Telegram**: optional. Skip it now and set it up later from **Settings › Zalo & Telegram**.
6. Click **Xong** (Done).

You can skip any step with **Bỏ qua** (Skip) and reopen the wizard from **Settings**.

## Step 4: check the result
- The left menu shows **Phòng** (Rooms). A room called `bear-agent-manager` is created the first time.
- The top bar shows your Claude usage: the 5-hour limit and the weekly limit for each account.
- Open **Cài đặt › Tài khoản & nhà cung cấp** (Settings › Accounts & providers) to see your accounts.

![Settings: accounts and providers](images/settings-accounts.png)

## Update
BAM checks for a new version by itself and shows it in **Cài đặt › Hệ thống** (Settings › System), in the *Cập nhật ứng dụng* (App update) box.

![Settings: system](images/settings-system.png)

1. Click **Tải về** (Download). The new version downloads in the background.
2. Click **Chuyển sang** (Switch to). BAM waits until no agent is working, then restarts. Background agents start again afterwards.
3. If something goes wrong, click **Quay lại** (Go back) to return to the previous version.

Running the Setup over an existing install keeps your rooms, chats and settings.

## Windows, the tray and the windows
- The main window is the app.
- Rooms, private chats, Quick chat and Zalo can open as their own windows.
- Closing the main window hides BAM to the system tray. Right-click the tray icon, then choose **Open** or **Exit**.
- Only one BAM runs per user.

## Optional: start with Windows
Open **Cài đặt › Hệ thống**, then turn on **Tự khởi động** (Autostart). BAM then starts when you sign in. It is off by default.

## Optional: VS Code panel
The release page also has `bear-agent-manager-vscode-<version>.vsix`. In VS Code: open the Extensions view, click the `...` menu, choose **Install from VSIX**, pick the file, then run **Developer: Reload Window**. The panel shows BAM inside the editor. BAM does not need it to run.

## Move to another PC
1. Install BAM on the new PC.
2. Sign in to your Claude accounts again in the wizard.
3. If you want your old rooms and chats, copy your data folder. **Cài đặt › Hệ thống** shows where it is.

---

# Cài đặt và cập nhật

[English](#install-and-update) · **Tiếng Việt**

## Yêu cầu
- Windows 10 hoặc 11, 64-bit.
- Tài khoản Claude (gói Claude Pro hoặc Max, hoặc có quyền Claude Code) để chạy agent Claude. Agent Copilot hoặc API có thể thêm sau.
- Không cần quyền quản trị.

## Bước 1: tải về
1. Mở [bản phát hành mới nhất](https://github.com/gnutirt/bam-release/releases/latest).
2. Trong mục **Assets**, tải `BearAgentManager-Setup-<version>.exe`.

## Bước 2: chạy Setup
1. Nhấp đúp file vừa tải.
2. Windows có thể hiện **"Windows protected your PC"** (SmartScreen). Đây là chuyện bình thường với bản mới. Bấm **More info** (Thông tin thêm), rồi **Run anyway** (Vẫn chạy).
3. Làm theo trình cài đặt. Cài cho riêng tài khoản của bạn. Bấm **Finish** (Kết thúc); BAM tự mở.

Nếu Setup bị từ chối, kiểm tra tải về đã xong chưa. Xoá file rồi tải lại.

## Bước 3: trình hướng dẫn lần đầu
Khi BAM mở lần đầu, màn hình chào mừng hỏi bạn chọn ngôn ngữ.

![Màn hình chào mừng](images/setup-welcome.png)

1. Chọn **Tiếng Việt** hoặc **English**, rồi bấm **Tiếp**.
2. **Claude**: bấm **Cài Claude CLI** nếu chưa có công cụ. Sau đó bấm **Thêm tài khoản và đăng nhập**. Trình duyệt mở ra; đăng nhập tài khoản Claude và cho phép. Quay lại BAM. Bạn có thể thêm tài khoản khác sau.
3. **Editor**: chọn editor bạn dùng (VS Code, Cursor, và các loại khác). Không bắt buộc.
4. **Add-on**: tick các tiện ích tuỳ chọn bạn muốn, ví dụ trình hỗ trợ BAM for Chrome.
5. **Telegram**: không bắt buộc. Bỏ qua và thiết lập sau trong **Cài đặt › Zalo & Telegram**.
6. Bấm **Xong**.

Bạn có thể bỏ qua mỗi bước bằng **Bỏ qua** và mở lại trình hướng dẫn trong **Cài đặt**.

## Bước 4: kiểm tra
- Menu bên trái có mục **Phòng**. Lần đầu, phòng `bear-agent-manager` được tạo sẵn.
- Thanh trên cùng hiện mức dùng Claude: hạn mức 5 giờ và theo tuần của từng tài khoản.
- Mở **Cài đặt › Tài khoản & nhà cung cấp** để xem tài khoản của bạn.

![Cài đặt: tài khoản và nhà cung cấp](images/settings-accounts.png)

## Cập nhật
BAM tự kiểm tra bản mới và hiện trong **Cài đặt › Hệ thống**, hộp *Cập nhật ứng dụng*.

![Cài đặt: hệ thống](images/settings-system.png)

1. Bấm **Tải về**. Bản mới tải ở nền.
2. Bấm **Chuyển sang**. BAM đợi đến khi không agent nào đang làm việc rồi khởi động lại. Các agent nền chạy lại sau đó.
3. Nếu có lỗi, bấm **Quay lại** để về bản trước.

Chạy Setup đè lên bản đã cài sẽ giữ nguyên phòng, chat và cài đặt.

## Cửa sổ Windows, khay hệ thống
- Cửa sổ chính là app.
- Phòng, chat riêng, Quick chat và Zalo có thể mở thành cửa sổ riêng.
- Đóng cửa sổ chính sẽ thu BAM xuống khay hệ thống. Nhấp phải biểu tượng khay, rồi chọn **Mở** hoặc **Thoát**.
- Mỗi người dùng Windows chỉ chạy một BAM.

## Tuỳ chọn: tự khởi động cùng Windows
Mở **Cài đặt › Hệ thống**, bật **Tự khởi động**. BAM sẽ chạy khi bạn đăng nhập Windows. Mặc định tắt.

## Tuỳ chọn: panel VS Code
Trang phát hành cũng có `bear-agent-manager-vscode-<version>.vsix`. Trong VS Code: mở mục Extensions, bấm dấu `...`, chọn **Install from VSIX**, chọn file, rồi chạy **Developer: Reload Window**. Panel hiện BAM ngay trong editor. BAM không cần panel này để chạy.

## Chuyển sang máy khác
1. Cài BAM trên máy mới.
2. Đăng nhập lại các tài khoản Claude trong trình hướng dẫn.
3. Muốn giữ phòng và chat cũ, sao chép thư mục dữ liệu. **Cài đặt › Hệ thống** cho biết vị trí.
