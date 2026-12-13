# TubeSummary — YouTube AI Summary & Grid View 2.0

**Hover any YouTube thumbnail to decide in 3 seconds whether a video is worth watching.**  
**滑鼠移到 YouTube 縮圖，3 秒判斷這支影片值不值得點開。**

TubeSummary is a zero-backend, privacy-first Chrome Extension (Manifest V3) for YouTube AI summaries, transcripts, multi-turn Q&A, a local summary library, and a zero-API multi-video **Grid View 2.0** wall.

---

## Key Features / 核心功能

- **8 AI Providers + OpenRouter OAuth + Local Ollama**：支援 MiniMax（預設）、OpenAI、Google Gemini、OpenRouter（內建官方 OAuth 2.0 PKCE 一鍵登入）、Anthropic Claude、DeepSeek、Groq，以及自訂／本機 Ollama（免金鑰離線摘要）。
- **Keyless Web AI Bridge / 免金鑰網頁 AI 橋接**：無須申請 API Key，即可在本機整理影片字幕與提示詞，一鍵帶入 ChatGPT、Claude 或 Gemini 網頁版（零 Cookie 讀取、零第三方腳本注入）。
- **Hover Previews & Watch-Page Panel / 懸停即時摘要與播放頁深度整理**：縮圖懸停串流摘要、0–10 實用／娛樂雙評分、章節時間軸、觀眾熱度峰值、可搜尋逐字稿、可查證聲明與 4 輪追問 Q&A。
- **Multi-Backend Audio Transcription (ASR) / 無字幕音軌倍速轉錄**：支援 MiniMax、OpenAI Whisper 與 Groq Whisper，1x／2x／3x 倍速擷取轉錄。
- **Local Summary Library / 本機摘要庫**：搜尋、排序、📌 釘選收藏、頻道訂閱摘要（Digest）、Markdown／JSON 匯出與自訂 Webhook。
- **Grid View 2.0 (Zero AI API) / 多格同時觀看牆**：Popup 頂部快捷列、右鍵 YouTube 連結加入、`Alt+Shift+G` 全域快捷鍵、摘要庫批次送入、`1×2`／`2×2`／`1+3`／`3×3`／`4×4` 佈局、單格聚焦放大（`Z`／雙擊）、拖曳零重載換位、工具列音量滑桿與防卡死重載。
- **4-Locale Local UI / 4 語系介面**：繁體中文、简体中文、English、日本語（全部字典封裝於本機，零外部請求）。

---

## Privacy / 隱私權政策

All settings, API keys, summary caches, transcripts, and Grid View playlists stay strictly in your own browser (`chrome.storage.sync` / `chrome.storage.local`) — zero developer backend, zero tracking, zero ads.

👉 Full Privacy Policy / 完整隱私權政策：[**PRIVACY.md**](./PRIVACY.md)

---

## Support & Feedback / 問題回報與建議

Encountered a bug or have a feature request? Please open an issue on this repository:

👉 [**Open a Support Issue / 提交問題回報**](https://github.com/ufohead/tubeSummary-support/issues)

When reporting a bug, please include:
1. TubeSummary version (shown at the top of the Settings popup, e.g. `v2.3.0`)
2. Chrome version & OS
3. Steps to reproduce and any error message shown
