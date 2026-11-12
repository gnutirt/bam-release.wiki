# Extra: Office, Zalo, Telegram

**English** · [Tiếng Việt](#extra-office-zalo-telegram-1)

**Extra** has four tabs: **Office**, **Bear Zalo**, **Code Bot** and **Tử vi** (see [Tử vi](Extra-Tu-Vi)).

## Office

![Office: sources](images/extra-office.png)

Office reads your Outlook calendar, Teams meetings and, only if you choose, your mail. It reads on this computer and keeps the data here.

1. Open **Extra › Office**.
2. Tick the sources you want: **Lịch Outlook** (Outlook calendar), **Họp Teams** (Teams meetings), **Mail (Inbox / Sent)**.
3. Tick **Tôi đồng ý cho BAM đọc các nguồn đã chọn** (I agree to let BAM read the chosen sources).
4. Click **Đồng ý & bật** (Agree and turn on). If BAM does not find the apps, click **Phát hiện nguồn** (Detect sources) first.

Once it is on, the Office tab shows:
- **Overview**: number cards, a 7-day chart and today's calendar.
- **Mail and calendar**: search everything you allowed.
- **Meetings**: meeting notes and summaries from a local model, the BAM AI gateway, or a cloud profile you set up.
- **Recording**: pick your microphone and speaker, check the level, and record a meeting with local Whisper transcription. Screen recording needs the ffmpeg tool.
- **Reminders**: follow-up, overdue and end-of-day reminders, with quiet hours.
- **Assistant**: a morning briefing at 07:30, a meeting prep 15 minutes before a meeting, and follow-up reminders.

**Cài đặt › Công cụ** (Settings › Tools) also has Notion (read the pages you share with it and export results) and how often office data syncs.

## Bear Zalo

![Bear Zalo](images/extra-zalo.png)

Bear Zalo connects a Zalo account.
1. Click **Cài openzca** (Install openzca) if the Zalo helper is missing. The page reloads when it is done.
2. Click **Đăng nhập QR** (Sign in with QR) and scan the code with your phone.
3. Tick **Tôi đồng ý** (I agree) and click **Đồng ý & bật** (Agree and turn on) to let the Zalo assistant read the messages you choose. It keeps them on this computer and you can delete them any time.

Settings for Zalo are in **Cài đặt › Zalo & Telegram**. There you choose the default room for Zalo messages, what goes out to Zalo, and how far to trust a Zalo contact.

![Settings: Zalo and Telegram](images/settings-zalo.png)

## Code Bot (Telegram and Zalo)

![Code Bot](images/extra-codebot.png)

**Code Bot** lets you run rooms from your phone.
- **Telegram Code**: paste the token of your bot (BotFather gives you one), add your Telegram ID under **Người được phép** (Allowed people), then turn on **Bật bot** (Bot on). **Thiết lập từng bước** (Step-by-step setup) walks you through it. Each topic in the group is one room.
- **Zalo Code**: lets a Zalo contact talk to a room. Messages go back to Zalo when you are mentioned or a task is done. Messages are grouped to avoid spam.

The Telegram panel lists these commands: `/agent` (choose an agent for a private chat), `/room` (choose a room), `/approve` (cards waiting for approval), `/status` (who is working and the limits), `/back` (leave the private chat).

Your private chat with the BAM bot also takes these commands: `/start` (check the bot is connected), `/list` (usage per account), `/switch` (move every agent to another account), `/status`, `/tasks`, `/freeze` and `/unfreeze` (pause and resume a room), `/wake` (wake an agent), `/worker`, `/console`, `/help`.

Question cards let you answer an agent with one tap. Files and images are sent safely.

---

# Extra: Office, Zalo, Telegram

[English](#extra-office-zalo-telegram) · **Tiếng Việt**

**Extra** có bốn tab: **Office**, **Bear Zalo**, **Code Bot** và **Tử vi** (xem [Tử vi](Extra-Tu-Vi)).

## Office

![Office: nguồn dữ liệu](images/extra-office.png)

Office đọc lịch Outlook, cuộc họp Teams và, chỉ khi bạn chọn, mail. Office đọc trên máy này và giữ dữ liệu ở đây.

1. Mở **Extra › Office**.
2. Tick các nguồn bạn muốn: **Lịch Outlook**, **Họp Teams**, **Mail (Inbox / Sent)**.
3. Tick **Tôi đồng ý cho BAM đọc các nguồn đã chọn**.
4. Bấm **Đồng ý & bật**. Nếu BAM chưa thấy ứng dụng, bấm **Phát hiện nguồn** trước.

Khi đã bật, tab Office có:
- **Tổng quan**: thẻ số liệu, biểu đồ 7 ngày và lịch hôm nay.
- **Mail và lịch**: tìm trong mọi nội dung bạn đã cho phép.
- **Họp**: biên bản và tóm tắt, từ model cài trên máy, gateway AI của BAM, hoặc profile đám mây bạn đã thiết lập.
- **Ghi âm**: chọn micro và loa, kiểm mức âm, ghi cuộc họp kèm chép lời bằng Whisper trên máy. Quay màn hình cần ffmpeg.
- **Nhắc việc**: nhắc theo dõi, việc quá hạn và cuối ngày, có giờ yên lặng.
- **Trợ lý**: bản tin buổi sáng lúc 07:30, chuẩn bị họp trước 15 phút, và nhắc theo dõi.

**Cài đặt › Công cụ** cũng có Notion (đọc các trang bạn chia sẻ và xuất kết quả) và tần suất đồng bộ dữ liệu Office.

## Bear Zalo

![Bear Zalo](images/extra-zalo.png)

Bear Zalo nối một tài khoản Zalo.
1. Bấm **Cài openzca** nếu thiếu công cụ Zalo. Trang tự tải lại khi xong.
2. Bấm **Đăng nhập QR** và quét mã bằng điện thoại.
3. Tick **Tôi đồng ý**, rồi bấm **Đồng ý & bật** để trợ lý Zalo đọc các tin bạn chọn. Tin được lưu trên máy này và bạn xoá được bất cứ lúc nào.

Cài đặt Zalo nằm ở **Cài đặt › Zalo & Telegram**: phòng mặc định cho tin Zalo, tin nào được gửi sang Zalo, và mức tin cậy với liên hệ Zalo.

![Cài đặt: Zalo và Telegram](images/settings-zalo.png)

## Code Bot (Telegram và Zalo)

![Code Bot](images/extra-codebot.png)

**Code Bot** cho phép chạy phòng từ điện thoại.
- **Telegram Code**: dán token bot của bạn (BotFather cấp), thêm ID Telegram vào **Người được phép**, rồi bật **Bật bot**. **Thiết lập từng bước** sẽ dẫn bạn qua. Mỗi topic trong nhóm là một phòng.
- **Zalo Code**: cho một liên hệ Zalo nói chuyện với phòng. Tin gửi lại Zalo khi bạn được gọi tên hoặc khi có việc xong. Tin được gom lại để tránh spam.

Panel Telegram liệt kê các lệnh: `/agent` (chọn agent để chat riêng), `/room` (chọn phòng), `/approve` (thẻ chờ duyệt), `/status` (ai đang làm gì và hạn mức), `/back` (thoát chat riêng).

Chat riêng với bot BAM còn nhận các lệnh: `/start`, `/list` (mức dùng theo tài khoản), `/switch` (chuyển mọi agent sang tài khoản khác), `/status`, `/tasks`, `/freeze` và `/unfreeze` (tạm dừng và tiếp tục một phòng), `/wake` (đánh thức agent), `/worker`, `/console`, `/help`.
