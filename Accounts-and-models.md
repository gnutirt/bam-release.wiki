# Accounts and models

**English** · [Tiếng Việt](#tài-khoản-và-model)

BAM treats every Claude account as equal. There is no "main" account, and no step needs administrator rights.

![Accounts and providers](images/settings-accounts.png)

## Add a Claude account
1. Open **Cài đặt › Tài khoản & nhà cung cấp** (Settings › Accounts & providers).
2. If the Claude tool is missing, click **Cài Claude CLI** (Install Claude CLI). BAM posts a confirmation card in the room first; click to approve.
3. Click **Thêm tài khoản và đăng nhập** (Add account and sign in). Your browser opens. Sign in and approve.
4. Back in BAM, the account appears in the list.

BAM reads your login only to show your usage.

## Read your usage
- The top bar shows the 5-hour and weekly limits of the current account, with the reset time.
- **Usage Account › Mức dùng** (Usage) shows the limits of each account.
- **Usage Account › Log** shows the tokens each worker used and its run history.
- In Telegram, `/list` shows the same numbers.

## When an account runs out
- In **Cài đặt**, turn on sharing if you want a background agent to move to an account that still has room.
- **Đổi tất cả** (Switch all) moves every agent to the account you choose. Use it in the app, or send `/switch` in Telegram.
- To move one agent, open its card and choose another account.

## Chats follow the agent
When you move an agent to another account, it keeps its conversation. Nothing else to do.

## Plugin
When BAM finds an account without its plugin, it installs the plugin before starting an agent there (at most once an hour). If that fails, BAM posts one line in the room. The plugin updates itself.

## API models and prices
Agents can also run on API models, from an API that works like Anthropic's or from another provider.
1. In **Cài đặt › Tài khoản & nhà cung cấp**, add a provider and its key.
2. Choose the model for each agent, and its permissions.
3. Prices are shown per million tokens, so you can estimate the cost before you run an agent. Check the prices with your provider; BAM does not guarantee them.

---

# Tài khoản và model

[English](#accounts-and-models) · **Tiếng Việt**

BAM coi mọi tài khoản Claude là ngang hàng. Không có tài khoản "chính", và không bước nào cần quyền quản trị.

![Tài khoản và nhà cung cấp](images/settings-accounts.png)

## Thêm tài khoản Claude
1. Mở **Cài đặt › Tài khoản & nhà cung cấp**.
2. Nếu chưa có công cụ Claude, bấm **Cài Claude CLI**. BAM gửi thẻ xác nhận vào phòng trước; bấm để duyệt.
3. Bấm **Thêm tài khoản và đăng nhập**. Trình duyệt mở ra. Đăng nhập và cho phép.
4. Quay lại BAM, tài khoản xuất hiện trong danh sách.

BAM chỉ đọc thông tin đăng nhập để hiện mức dùng.

## Xem mức dùng
- Thanh trên cùng hiện hạn mức 5 giờ và theo tuần của tài khoản hiện tại, cùng giờ reset.
- **Usage Account › Mức dùng** hiện hạn mức của từng tài khoản.
- **Usage Account › Log** hiện token mỗi worker đã dùng và lịch sử chạy.
- Trong Telegram, `/list` cho cùng số liệu.

## Khi tài khoản hết hạn mức
- Trong **Cài đặt**, bật dùng chung nếu bạn muốn agent nền chuyển sang tài khoản còn hạn mức.
- **Đổi tất cả** chuyển mọi agent sang tài khoản bạn chọn. Dùng trong app, hoặc gửi `/switch` trong Telegram.
- Để chuyển một agent, mở thẻ của nó và chọn tài khoản khác.

## Chat đi theo agent
Khi chuyển agent sang tài khoản khác, nó giữ nguyên hội thoại. Bạn không cần làm gì thêm.

## Plugin
Khi BAM thấy tài khoản chưa có plugin, nó cài plugin trước khi chạy agent ở đó (tối đa một lần mỗi giờ). Nếu lỗi, BAM báo một dòng trong phòng. Plugin tự cập nhật.

## Model API và giá
Agent cũng có thể chạy bằng model API, từ API kiểu Anthropic hoặc nhà cung cấp khác.
1. Trong **Cài đặt › Tài khoản & nhà cung cấp**, thêm nhà cung cấp và khoá của bạn.
2. Chọn model cho từng agent, và quyền của nó.
3. Giá hiện theo mỗi 1 triệu token, để bạn ước tính chi phí trước khi chạy. Hãy đối chiếu với nhà cung cấp; BAM không đảm bảo các con số đó.
