# 🎵 Setting Up Spotify Developer App for Streamerfy

To allow Streamerfy to interact with your Spotify account (for playback control, now playing display, queueing, etc), you need to create your own Spotify Developer App. It's quick and only takes a few minutes.

---

## ✅ Prerequisites

- You **must have a Spotify Premium account**
- You’ll need to be signed in at [https://developer.spotify.com](https://developer.spotify.com)

---

## 🛠️ Step-by-Step Guide

### 1. Visit the Spotify Developer Dashboard  
Go to [https://developer.spotify.com](https://developer.spotify.com) and sign in using your Spotify Premium account.

### 2. Access Your Dashboard  
Click your account name in the top right, then click **Dashboard**.

### 3. Accept the Terms  
If prompted, agree to the **Terms of Service** and **Developer Guidelines**.

### 4. Create a New App  
Click **"Create an App"**.

- Give your app a **Name** and **Description**.  
  > These can be anything you like – Streamerfy just needs the keys.

### 5. Set the Redirect URI  
In the app creation screen, find the **Redirect URIs** section and click **"Edit Settings"**.

- Add the following URI exactly:
`http://127.0.0.1:5543/callback`

- Check the box ✅: “I understand and agree with Spotify’s Developer Terms of Service and Design Guidelines”

Click **Save**.

---

## 🎛️ Link Your Spotify App to Streamerfy

### 6. Open Streamerfy Settings  
Launch Streamerfy and go to the **Settings** tab.

### 7. Copy Your Client ID & Secret  
Back on the Spotify Developer Dashboard, click on your app to view the details:

- Copy the **Client ID**
- Click **"Show Client Secret"** and copy it too

Paste both of these values into the corresponding fields in Streamerfy's Spotify section.

### 8. Save Your Settings  
Click **Save Config** in Streamerfy.

---

## 🚀 Final Step: Restart & Authorize

Restart Streamerfy. It will automatically:

1. Open your default browser  
2. Ask you to **authorize** the app with your Spotify account  
3. Click **Accept** on the Spotify page

🎉 That’s it! You're now fully connected and ready to queue songs, display what’s playing, and more — all through Streamerfy.

---

## 📌 Troubleshooting

- If you don’t see the Spotify popup when restarting Streamerfy, double-check your redirect URI and client ID/secret.
- Make sure **http://127.0.0.1:5543/callback** is in your app's settings **exactly**.

Next: [OBS / TLS Integration](./OBS---TikTok-Studio-Integration)
