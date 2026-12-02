# Kosh SMS Organiser

An Android replacement for Microsoft SMS Organizer, built for personal and team use and installed directly from the APK file (not through the Play Store).

## What it does

| Feature | How it works |
|---|---|
| **OTP display** | When an OTP arrives, a pop-up shows the code in large text with a **Copy** button. The latest OTPs (last 15 min) are also pinned at the top of the Messages screen. |
| **Auto-sort** | Every SMS is placed in **Personal**, **Transactions** or **Promotions**. The app uses the sender (phone number vs. bank/company ID), the TRAI suffix (`-S`, `-T`, `-G`, `-P`) and the message text. Long-press a sender to move it to another tab; the app remembers the choice. |
| **Auto sync** | The first run imports every SMS already on the phone. After that, new SMS are picked up the moment they arrive, and the app re-checks every 6 hours. |
| **Finance** | Reads bank, card and UPI debit/credit SMS. Shows month-wise Spent / Received / Net, spending by category (Food, Fuel, Shopping, Bills…), top merchants, the latest balance of each account, and a filter by account or card. Tap a transaction to change its category or leave it out of the totals (for example, transfers between your own accounts). |
| **Bill reminders** | Picks up card dues, EMIs, recharges, insurance premiums and utility bills that have a due date. Sends a notification N days before the due date (you choose 1/3/5/7). Bills are marked paid automatically when a "payment received" SMS arrives, or you can mark them yourself. |
| **Auto-delete OTPs** | Removes OTPs older than 24 hours from the app (this is on by default). |
| **Default SMS app** | *Settings → Make Kosh my SMS app* (or the banner on the Messages screen). Kosh then sends, receives, replies (also from the notification), deletes and marks messages read. It supports dual SIM, a new-message button, "send SMS" links from other apps, and the quick "reply with message" when you decline a call. |
| **Backup to Google Drive** | *Settings → Backup now* → choose **Drive** in the file picker. Weekly auto-backup then overwrites the same file. *Restore* loads it back, including on a new phone. |

Everything stays on the phone. Nothing is uploaded except the backup file you choose to save.

## Get the APK

**Option A: GitHub (no Android Studio needed)**
1. Create a **private** repository on github.com and upload this whole folder, including the hidden `.github` folder.
2. Open the repo's **Actions** tab. The "Build APK" job runs on its own (about 5–8 minutes).
3. Open the finished run → **Artifacts** → download `KoshSMSOrganiser-debug-apk` → unzip → `app-release.apk`.

**Option B: Android Studio**
1. *File → Open* → this folder → wait for Gradle sync.
2. *Build → Build App Bundle(s) / APK(s) → Build APK(s)*.
3. The APK is created at `app/build/outputs/apk/debug/app-debug.apk`.

The GitHub Actions workflow creates a debug-signed APK. It is suitable for testing and sideloading, but a fresh GitHub runner may generate a different debug key on each build, so a later build may not install as an update over the previous one. For stable update signing, configure a private release keystore using GitHub Actions secrets; never commit the keystore or its passwords.

## First run on the phone

1. Open the app and tap **Allow SMS access**. Also allow Contacts (so names show) and Notifications (needed for OTP pop-ups).
2. **On Android 13–15, an app installed from a file may have its SMS permission blocked.** If that happens: *Settings → Apps → Kosh SMS Organiser → ⋮ (top right) → Allow restricted settings*. Then open the app again and tap Allow.
3. Battery: for instant OTP pop-ups on Xiaomi, Vivo, Oppo, Realme and Samsung phones, go to *App info → Battery* and set it to **Unrestricted / No restrictions**.

## Limits to know

- **MMS (group chats and photos) is not supported yet.** When Kosh is the default SMS app and an MMS arrives, you get a notification saying who sent it, but it can't be opened. Step 2 adds full MMS.
- **RCS chats** (Google Messages / Samsung "chat" features) work only in Google's and Samsung's apps. With Kosh as the default, those chats fall back to plain SMS.
- **Auto-delete OTP** deletes only OTPs from banks and companies, and only after 24 hours. Codes inside personal chats are never deleted. The OTPs are removed from the phone only while Kosh is the default SMS app.
- You can switch back at any time in *Settings → Apps → Default apps → SMS app*. Messages stay on the phone.
- Bank SMS formats vary. If a transaction is missed, add a sample SMS to `tools/ParserCheck.java`, fix the parser in `core/`, and re-run the checks.

## Project layout

```
core/   SMS logic in plain Java (classifier, OTP, transactions, bills, bank names, spend categories)
data/   Room database, sync from the phone's SMS store, backup/restore
sms/    Live SMS receiver, OTP Copy button, notifications
work/   Background sync, daily reminders, OTP clean-up, weekly backup
ui/     Jetpack Compose screens: Messages, Conversation, Finance, Bills, Settings
tools/  ParserCheck.java: 79 checks on sample Indian SMS
```

### Run the parser checks (no Android needed)

```
javac -d /tmp/pc app/src/main/java/com/nysa/koshsms/core/*.java tools/ParserCheck.java
java -cp /tmp/pc ParserCheck
```

Package name: `com.nysa.koshsms`. It is separate from the Kosh inventory app, so both can be installed on the same phone.
