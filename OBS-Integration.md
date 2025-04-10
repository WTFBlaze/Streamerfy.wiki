# 🎥 OBS Integration

You can add a **dynamic Now Playing panel** in OBS:

---

### 📁 Step 1: Find the File

Streamerfy generates two `NowPlaying` files:

- **`NowPlaying.html`** – A live updating widget with smooth transitions, blurred album art backgrounds, and pause detection.
- **`NowPlaying.txt`** – A plain text version that contains only the track name & artist in the format: `TRACKNAME - ARTISTNAME`

📂 **Location**:  
`%APPDATA%\Streamerfy\NowPlaying`

---

### 📺 Step 2: Add to OBS as a Browser Source

1. Open OBS
2. Click `➕` → `Browser`
3. Enable ✅ **Local File**
4. Browse and select:  
 `NowPlaying.html`
5. Set:
 - Width: `800`
 - Height: `150`
6. Click ✅ OK

💡 This widget is fully transparent, so it works great over gameplay or cam feeds!

---

### 🖼️ Showcase Images

| Track Playing Showcase | Track Paused Example | Nothing Playing Example |
|--------------------|-------------------------|--------------|
| ![Track Playing Showcase](https://github.com/WTFBlaze/Streamerfy/blob/master/Images/NowPlaying_Active.png?raw=true) | ![Track Paused Example](https://github.com/WTFBlaze/Streamerfy/blob/master/Images/NowPlaying_Paused.png?raw=true) | ![Nothing Playing Example](https://github.com/WTFBlaze/Streamerfy/blob/master/Images/NowPlaying_Nothing.png?raw=true) |

> 🔍 Don't see updates in OBS? Right-click the source → "Refresh browser" or toggle visibility once.

---
