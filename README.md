# Capacity Planner: setup guide

Capacity Planner runs in your browser and installs like an app on Windows and Android. It has no server and no account of its own:

- **Your data** lives on each device. It syncs between devices through a hidden app-only folder in **your own Google Drive**. Only this app can see that folder, and it doesn't show up in your Drive file list.
- **Your blocks** go to a separate **"Capacity Planner"** calendar in your Google Calendar. The app can only change calendars it created itself. It can *read* your other events, so it can show them as busy time, but it can never change them.
- **Optional backup:** on Windows, the app can keep writing a backup file into any folder, such as a Syncthing folder.

Setup takes about 20 minutes, once.

---

## Step 1: Put the app online (GitHub Pages, free)

Android and Google sign-in both need the app to load from a real `https://` address. GitHub Pages hosts it for free. Only the app's code goes there, never your data.

1. Create a free account at <https://github.com> if you don't have one.
2. Click **+ → New repository**. Name it `planner` and set it to **Public**, which free Pages requires. Click **Create repository**.
3. On the new repository page, click **uploading an existing file**. Drag in **all the files from this folder**: `index.html`, `sw.js`, `manifest.webmanifest`, `config.js` and the three `icon` files. Then click **Commit changes**.
4. Go to **Settings → Pages**. Under *Branch*, choose **main** and **/ (root)**, then click **Save**.
5. After a minute, the page shows your address, for example
   `https://YOURNAME.github.io/planner/`. Open it to check the planner loads.

Write down the **origin**, which is the address without the path: `https://YOURNAME.github.io`. You need it in step 2.

## Step 2: Give the app permission to use Google (Google Cloud, free)

The app needs its own client ID from Google. You set it up once for your own use. It stays in "Testing" mode, so Google doesn't need to review it.

1. Open <https://console.cloud.google.com> and sign in with the Google account whose calendar you use.
2. Use the project picker at the top: click **New project**, name it `Capacity Planner` and click **Create**. Make sure it's selected.
3. Go to **APIs & Services → Library**. Search for and **Enable** both:
   - **Google Calendar API**
   - **Google Drive API**
4. Go to **APIs & Services → OAuth consent screen**. This is called *Google Auth Platform* in newer consoles. Click **Get started**:
   - App name: `Capacity Planner`. Support email: your address.
   - Audience: **External**.
   - Contact email: your address. Agree to the policy and click **Create**.
5. Still in that area, open **Audience → Test users → Add users**. Add your own Gmail address and save.
6. Open **Clients → Create client**:
   - Application type: **Web application**
   - Name: `Planner web`
   - **Authorized JavaScript origins → Add URI:** `https://YOURNAME.github.io` (the origin from step 1, with no trailing slash or path)
   - Click **Create** and copy the **Client ID**. It ends in `.apps.googleusercontent.com`.
7. Back on GitHub, open `config.js` in your repository and click the pencil icon. Paste the client ID between the quotes:
   ```js
   window.PLANNER_CONFIG = { googleClientId: "1234-abc.apps.googleusercontent.com" };
   ```
   Click **Commit changes**. Every device now picks it up automatically. Alternatively, you can paste the ID into the app under **Settings** on each device.

## Step 3: Install it

**Windows (Edge):** open your planner address, then go to **⋯ → Apps → Install this site as an app**. It gets its own window, Start menu entry and taskbar icon.
**Windows (Chrome):** click the install icon at the right end of the address bar.
**Android (Chrome):** open the address, then go to **⋮ → Add to Home screen → Install**.

## Step 4: Connect Google on each device

Open the app, go to **Settings → Connect Google** and sign in.

- Google warns that it **hasn't verified this app**. That's expected for your own Testing app: click **Continue**.
- Tick **all three** permissions: Drive app data, calendars this app creates, and viewing your events.

The first device creates the "Capacity Planner" calendar. Later devices find it through the synced data.

## Step 5 (optional): Syncthing backup on Windows

Go to **Settings → Choose backup folder** and pick a folder Syncthing syncs. The app keeps `capacity-planner-backup.json` up to date there, a few seconds after each change. After a browser restart, Windows may ask once more: click **Allow backups to this folder**.
To restore, use **Merge from backup**, or **Import file** on any device.

---

## Day to day

- **The planner works offline.** Changes are saved on the device immediately. They sync to Drive and Google Calendar a few seconds later, whenever you're online.
- **Google sign-in lasts one hour.** That's a limit for apps without a server. When it runs out, the status pill at the top says **Reconnect Google**. Tap it and sign-in completes in a second. Nothing is lost in the meantime: changes wait and sync after you reconnect.
- **Edit blocks in the planner, not in Google Calendar.** The planner overwrites the Capacity Planner calendar on the next sync. Your other calendars are never touched.
- **Two devices at once is fine.** Each block, task and project merges separately, and the most recent edit wins. Deleting something on one device removes it everywhere.

## Updating the app

Upload the new `index.html` to the repository. In `sw.js`, change `VERSION = "cp-v1"` to `"cp-v2"`, and so on for each update. Each device then picks up the new version the next time it opens the app twice.

## Troubleshooting

| What you see | Fix |
| --- | --- |
| "Error 400: origin_mismatch" or "redirect_uri_mismatch" | In step 2.6, the JavaScript origin must exactly match your address's origin, e.g. `https://yourname.github.io`, without `/planner`. |
| "Access blocked: app has not completed verification" | Add your Gmail address as a test user (step 2.5). |
| "Sync problem: … API has not been used / is disabled" | Enable the Google Calendar API and Google Drive API (step 2.3). Wait a minute and try again. |
| "Some permissions were unticked" | Press Connect again and allow all three permissions. |
| Phone shows an old version | Close the app fully and open it again, twice. |

## What's stored where

| Place | What | Who can see it |
| --- | --- | --- |
| Each device (browser storage) | Everything | Only you, on that device |
| Google Drive, hidden app folder | `capacity-planner.json` with everything | Only this app, signed in as you |
| Google Calendar, "Capacity Planner" calendar | One event per block, with its task list | You, plus anyone you share that calendar with |
| GitHub Pages | The app's code only, no data | Public |
| Backup folder (optional) | `capacity-planner-backup.json` | Wherever that folder syncs |
