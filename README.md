# Camera Monitor

本專案是一個本地端多路監控串流系統。

目前功能：

- 9 路影片模擬攝影機
- FFmpeg 即時拼接
- MediaMTX RTSP Server
- WebRTC 網頁播放
- 9 格監控牆

---

# 系統架構

9 路影片來源
↓
FFmpeg 即時拼接
↓
RTSP 推流
↓
MediaMTX
↓
WebRTC / Browser 播放

---

# 專案結構

```bash
camera-monitor
├─ mediamtx
├─ output
├─ videos
└─ views
```

---

# 啟動 MediaMTX

```powershell
cd mediamtx
.\mediamtx.exe
```

---

# FFmpeg RTSP 推流

```powershell
ffmpeg `
-re `
-stream_loop -1 `
-i output/grid9.mp4 `
-c:v libx264 `
-preset ultrafast `
-f rtsp `
-rtsp_transport tcp `
rtsp://127.0.0.1:18554/live
```

---

# WebRTC 播放

Browser:

```text
http://127.0.0.1:8889/live
```

---

# 未來規劃

- 單路獨立串流
- 真實 RTSP 攝影機接入
- Docker 化
- Web 監控平台
- 手機觀看
- AI 分析
- 點擊放大
- 多路切換
