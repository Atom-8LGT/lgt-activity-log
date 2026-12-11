# LGT Activity Log: setup (about 20 minutes, one time)

## 1. Share the folder (already created: OneDrive - Lloyd Gage\LGT Activity Log)
1. In File Explorer, right-click **LGT Activity Log**, then choose **OneDrive → Share** (or open it at onedrive.com and click **Share**).
2. Under link settings, choose **People in Lloyd Gage & Tool** with **Can edit**.
3. Click **Copy link**. This is your `folderLink`.
No subfolders are needed: files arrive named by date and person.

Each person's day saves as `timelog_2026-12-09_first-last.csv`. If someone resends after a correction, the file for that day is replaced.

## 2. Register the app in Entra ID (needs your admin role)
1. Go to entra.microsoft.com, then **App registrations**, then **New registration**.
   - Name: `LGT Activity Log`
   - Supported account types: **This organizational directory only**
   - Redirect URI: platform **Single-page application (SPA)**, value = the exact web address where you host the app (step 3), e.g. `https://yourname.github.io/lgt-activity/`
2. Copy the **Application (client) ID** (`clientId`) and the **Directory (tenant) ID** (`tenantId`).
3. Open **API permissions**, then **Add a permission**, then **Microsoft Graph**, then **Delegated**, and add **Files.ReadWrite.All**. Click **Grant admin consent for Lloyd Gage & Tool**.
   The app only ever writes the one CSV into the shared folder, and each person can only write where their own account already has access.

## 3. Host the files (any HTTPS address)
Upload every file in this folder together, for example to GitHub Pages, Azure Static Web Apps (free tier), or a page on lloydgage.com.
The address must match the Redirect URI from step 2 exactly, including the trailing slash.

## 4. Fill in the settings
Open `config.js` and fill in the four values (keep the single quotes and commas):
```
  clientId:   '…',
  tenantId:   '…',
  folderLink: 'https://lloydgage-my.sharepoint.com/:f:/…',
  emailTo:    'timestudy@lloydgage.com'
```
App updates only replace index.html, so your settings in config.js stay put.
To check everything works: Settings → **Test connection**. It runs each step and says exactly which one fails.
Logo and icons are already included (logo.png, icon-192.png, icon-512.png).
Fun messages: everyone can turn them off under Settings. They pop up whenever the app is open. On Android they can also show as notifications while the app is open in the background.
If you change index.html after people install the app, raise the VERSION in sw.js (atl-v2 → atl-v3) so phones pick up the update.

## 5. Each team member (2 minutes)
1. Open the link on their phone: **Safari** on iPhone, **Chrome** on Android.
2. Tap **Share → Add to Home Screen** (iPhone) or **⋮ → Add to Home screen / Install** (Android).
3. Open it, go to **Settings**, sign in with their LGT Microsoft account, and allow the microphone the first time.

## How the day flows
- Tap the mic, say what you're starting. Say "lunch", "break", and "heading home" too.
- Missed one? Tap **+ Add a missed one**, then the mic, and say "At 9:15, processing coolant orders" or "From 10:30 to 11, quoting". Or type the times.
- "Heading home" ends the day and uploads it to the shared folder automatically. If there's no signal, it retries the next time the app opens.
- Microsoft limits how long phone-app sign-ins last, so some people may get a quick sign-in screen when they end the day (usually one tap).
