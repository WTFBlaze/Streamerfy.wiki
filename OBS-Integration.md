# 🎥 OBS Integration

You can add a **dynamic Now Playing panel** in OBS:

### 📁 Step 1: Find the file
Streamerfy generates two NowPlaying files.

`NowPlaying.html` and `NowPlaying.txt`

- HTML: A live updating HTML File with transition animations and support for paused detection.
- TXT: A text file with just the track name & artist name in it. Example: `TRACKNAME - ARTISTNAME`

File Locations:
`%APPDATA%\Streamerfy\NowPlaying`

### 📺 Step 2: Add as Browser Source
1. Open OBS
2. Click `+` → `Browser`
3. Set the file path as the local file
   - Enable “Local File”
   - Paste in the path to `NowPlaying.html`
4. Set Width to `800` and Height to `150`
5. Click OK

💡 This widget is transparent and includes smooth animations, scrolling text, and a blurred album art background!
