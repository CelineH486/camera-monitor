# Camera Monitor

本專案是一個本地端多路監控串流系統。

目前功能：

- USB 攝影機即時串流
- FFmpeg 即時拼接
- MediaMTX RTSP Server
- WebRTC 網頁播放
- 9 格監控牆
- CAM 標籤顯示
- 全螢幕監控頁面

---

# 系統架構

```text
USB Camera
↓
FFmpeg 即時拼接
↓
RTSP 推流
↓
MediaMTX
↓
WebRTC / Browser 播放
```

---

# 專案結構

```bash
camera-monitor
├─ mediamtx
├─ output
├─ videos
├─ views
│  └─ monitor.html
└─ README.md
```

---

# 重新啟動流程

## 1. 啟動 MediaMTX

```powershell
cd mediamtx
.\mediamtx.exe
```

成功會看到：

```text
[RTSP] listener opened on :18554
[WebRTC] listener opened on :8889
```

這個終端機不要關閉。

---

## 2. 啟動 FFmpeg 推流

另開一個終端機：

```powershell
cd Desktop/camera-monitor
```

執行：

```powershell
ffmpeg `
-f dshow `
-i video="USB2.0 HD UVC WebCam" `
-filter_complex "
[0:v]split=9[v1][v2][v3][v4][v5][v6][v7][v8][v9];

[v1]scale=640:360:force_original_aspect_ratio=decrease,pad=640:360:(ow-iw)/2:(oh-ih)/2,drawtext=fontfile='C\:/Windows/Fonts/arial.ttf':text='CAM 01':x=20:y=20:fontsize=28:fontcolor=white:box=1:boxcolor=black@0.5[a1];

[v2]scale=640:360:force_original_aspect_ratio=decrease,pad=640:360:(ow-iw)/2:(oh-ih)/2,drawtext=fontfile='C\:/Windows/Fonts/arial.ttf':text='CAM 02':x=20:y=20:fontsize=28:fontcolor=white:box=1:boxcolor=black@0.5[a2];

[v3]scale=640:360:force_original_aspect_ratio=decrease,pad=640:360:(ow-iw)/2:(oh-ih)/2,drawtext=fontfile='C\:/Windows/Fonts/arial.ttf':text='CAM 03':x=20:y=20:fontsize=28:fontcolor=white:box=1:boxcolor=black@0.5[a3];

[v4]scale=640:360:force_original_aspect_ratio=decrease,pad=640:360:(ow-iw)/2:(oh-ih)/2,drawtext=fontfile='C\:/Windows/Fonts/arial.ttf':text='CAM 04':x=20:y=20:fontsize=28:fontcolor=white:box=1:boxcolor=black@0.5[a4];

[v5]scale=640:360:force_original_aspect_ratio=decrease,pad=640:360:(ow-iw)/2:(oh-ih)/2,drawtext=fontfile='C\:/Windows/Fonts/arial.ttf':text='CAM 05':x=20:y=20:fontsize=28:fontcolor=white:box=1:boxcolor=black@0.5[a5];

[v6]scale=640:360:force_original_aspect_ratio=decrease,pad=640:360:(ow-iw)/2:(oh-ih)/2,drawtext=fontfile='C\:/Windows/Fonts/arial.ttf':text='CAM 06':x=20:y=20:fontsize=28:fontcolor=white:box=1:boxcolor=black@0.5[a6];

[v7]scale=640:360:force_original_aspect_ratio=decrease,pad=640:360:(ow-iw)/2:(oh-ih)/2,drawtext=fontfile='C\:/Windows/Fonts/arial.ttf':text='CAM 07':x=20:y=20:fontsize=28:fontcolor=white:box=1:boxcolor=black@0.5[a7];

[v8]scale=640:360:force_original_aspect_ratio=decrease,pad=640:360:(ow-iw)/2:(oh-ih)/2,drawtext=fontfile='C\:/Windows/Fonts/arial.ttf':text='CAM 08':x=20:y=20:fontsize=28:fontcolor=white:box=1:boxcolor=black@0.5[a8];

[v9]scale=640:360:force_original_aspect_ratio=decrease,pad=640:360:(ow-iw)/2:(oh-ih)/2,drawtext=fontfile='C\:/Windows/Fonts/arial.ttf':text='CAM 09':x=20:y=20:fontsize=28:fontcolor=white:box=1:boxcolor=black@0.5[a9];

[a1][a2][a3]hstack=inputs=3[row1];
[a4][a5][a6]hstack=inputs=3[row2];
[a7][a8][a9]hstack=inputs=3[row3];

[row1][row2][row3]vstack=inputs=3[out]
" `
-map "[out]" `
-c:v libx264 `
-preset ultrafast `
-f rtsp `
-rtsp_transport tcp `
rtsp://127.0.0.1:18554/live
```

成功後會持續顯示：

```text
frame=
fps=
```

這個終端機也不要關閉。

---

## 3. 開啟監控頁面

瀏覽器打開：

```text
http://127.0.0.1:5500/views/monitor.html
```

或在 VS Code：

```text
views/monitor.html
→ Open with Live Server
```

---

# 功能說明

## 本地端 9 格監控牆

- 即時 WebRTC 播放
- CAM 標籤顯示
- 保持原始影片比例
- 全螢幕模式

---

# 未來規劃

- 真正 9 路獨立攝影機
- RTSP Camera 接入
- 單路高清切換
- 錄影功能
- Docker Compose
- 雲端 Server
- 手機 App
- AI 分析
- 車隊管理系統