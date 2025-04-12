# 🎥 OBS / TikTok Integration

You can add a **Now Playing Widget** to your stream in **OBS** and **TikTok Live Studio**. Choose your preferred integration mode below:

---

## 🔌 Integration Modes

### 🔹 **1. Direct Local HTML File (OBS Only)**  
Use this mode if you're only using **OBS** and want to load the widget directly from your computer.

> ⚠️ This method **does not work with TikTok Live Studio** and only supports OBS.

---

#### 📁 Step 1: Locate the File

Streamerfy generates the following files:

- **`NowPlaying.html`** – Live widget with smooth transitions, blurred backgrounds, and pause detection.
- **`NowPlaying.txt`** – Plain text output formatted as:  
  `TRACKNAME - ARTISTNAME`

📂 **Path**:  
`%APPDATA%\Streamerfy\NowPlaying`

---

#### 🖥️ Step 2: Add to OBS as a Browser Source

1. Open **OBS**
2. Click `➕` → `Browser`
3. Enable ✅ **Local File**
4. Browse to:  
   `NowPlaying.html`
5. Set:
   - Width: `800`
   - Height: `150`
6. Click ✅ OK

> 💡 This widget supports transparency for overlaying on gameplay or camera feeds.

---

### 🔹 **2. Normal Mode (OBS & TikTok Live Studio)**  
Use this mode to enable compatibility with both **OBS** and **TikTok Live Studio**.

> ✅ This is the recommended method for TikTok Live Studio.

---

#### ⚙️ Step 1: Run Streamerfy as Administrator

In order for the web widget to be accessible, you **must run Streamerfy as Admin**. This enables the local web server.
> _The reason it requires admin is because due to TikTok's [Top Level Domain](https://en.wikipedia.org/wiki/Top-level_domain) requirement. We can set a redirect in the system's Hosts file by pointing streamerfy.local to 127.0.0.1 so that TLS thinks this is a Valid Domain pointing to a Server. You only have to run as admin once to have the Hosts file update so every launch after that can be in user mode._

---

#### 🌐 Step 2: Add as a Browser Source

1. Open **OBS** or **TikTok Live Studio**
2. Click `➕` → `Browser`
3. Set the URL to:  
   `http://streamerfy.local:8080/nowplaying/`
4-A. Set OBS:
   - Width: `800`
   - Height: `150`
4-B. Set TL:
   - Width: `355`
   - Height: `90`
5. Click ✅ OK

> 💡 You can add this URL to any platform that supports browser sources!

---

## 🖼️ Showcase Images

| Track Playing | Track Paused | Nothing Playing |
|---------------|---------------|------------------|
| ![Track Playing](https://github.com/WTFBlaze/Streamerfy/blob/master/Images/NowPlaying_Active.png?raw=true) | ![Track Paused](https://github.com/WTFBlaze/Streamerfy/blob/master/Images/NowPlaying_Paused.png?raw=true) | ![Nothing Playing](https://github.com/WTFBlaze/Streamerfy/blob/master/Images/NowPlaying_Nothing.png?raw=true) |

> 🔄 Don't see updates? Right-click the source in OBS → “Refresh browser” or toggle visibility once.

---



