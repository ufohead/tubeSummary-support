# TubeSummary 隱私權政策（Privacy Policy）

**最後更新日期**：2026-12  
**適用範圍**：TubeSummary — YouTube 影片懸停摘要（Chrome Extension, Manifest V3，v2.7.0+）

---

## 1. 資料蒐集與傳輸原則（Zero Telemetry / Zero Backend）

TubeSummary 採用「**零後端、零遙測、本機優先**」設計：

- **無自有伺服器**：本擴充功能沒有任何開發者自架雲端伺服器、帳號系統、OAuth 代理伺服器或遠端資料庫。
- **無追蹤與廣告**：不包含任何分析追蹤 SDK（analytics）、遙測回報、廣告腳本或第三方追蹤器。
- **不載入遠端程式碼與語系檔**：完全遵循 Chrome Manifest V3 安全政策，所有程式碼與 4 語系介面字典（`_locales/{zh_TW,zh_CN,en,ja}/messages.json`）皆隨擴充功能封裝於本機執行，不動態載入遠端 JavaScript，介面多語系切換亦**零外部網路請求**。
- **資料完全由使用者掌控**：所有設定、各供應商金鑰、快取、統計、逐字稿與播放清單皆僅儲存於使用者自己的瀏覽器空間（`chrome.storage.sync` 與 `chrome.storage.local`）。

---

## 2. 儲存於本機的資料

| 儲存區域 | 鍵名／資料內容 | 用途與保留期限 |
| --- | --- | --- |
| `chrome.storage.sync` | 使用者設定（AI 供應商選擇、各供應商 API Key `apiKey`／`apiKeysByProvider`、自訂端點網址、MiniMax 區域、模型名稱、音軌轉錄供應商 `asrProvider`、介面語言 `uiLanguage`、摘要語言、摘要角度預設、頻道黑名單、Webhook 網址與各項功能開關） | 跨裝置同步個人偏好（隨使用者 Chrome 帳號同步；使用者可隨時修改、清除、一鍵中斷 OpenRouter 連線，或手動匯出／匯入設定檔）。 |
| `chrome.storage.local` | 影片摘要快取（`cache:*` 精簡版、`cache:d:*` 完整版、`cache:cm:*` 留言摘要） | 避免重複呼叫 API；預設保留 **7 天**，到期自動清理（使用者手動「釘選收藏」之摘要豁免過期清理）。 |
| `chrome.storage.local` | 音軌轉錄逐字稿（`asr:*`） | 僅在使用者手動觸發「音軌轉錄」後儲存，供摘要與逐字稿檢視使用；最多保留 **30 筆**，超過時依最近最少使用（LRU）原則自動淘汰。 |
| `chrome.storage.local` | 用量與估算成本統計（`stats`） | 記錄本機 API 呼叫次數、token 數量、分模型用量與各供應商音軌轉錄時數（`asrByProvider`），僅用於設定頁儀表板與每日呼叫上限護欄。 |
| `chrome.storage.local` | Grid View 播放狀態（`gridWall`）、追蹤頻道（`followedChannels`）與同步／匯出設定（`githubSyncToken`、`webdavSyncConfig`、`notionConfig` 等） | 儲存多格播放影片清單、使用者自建預設群組、版面設定與第二螢幕視窗位置記憶；追蹤頻道清單僅儲存公開頻道 ID 與名稱；若使用者啟用 GitHub Secret Gist、WebDAV 同步或 Notion 匯出，其個人存取權杖／密碼僅存於本機 `chrome.storage.local`，絕不寫入日誌或傳送至任何非對應授權網域。 |
| `chrome.storage.local` | 個人時間戳筆記（`videoHighlights`）、時間戳筆記截圖（`highlightShots`）與語音朗讀偏好（`ttsPrefs`） | `videoHighlights` 儲存使用者手動標記之影片重點筆記；`highlightShots` 僅在使用者手動點擊截圖筆記時，從同源 YouTube `<video>` 擷取畫面並壓縮為 480px WebP 縮圖，**僅存於本機**（獨立上限 **60 張／2 MB LRU** 自動淘汰，**不隨雲端同步上傳**，可於設定頁一鍵清理）；`ttsPrefs` 儲存本機 Web Speech API 朗讀語速與語音偏好。 |
| `chrome.storage.local` | 專注學習模式（`zenPrefs`）、間隔複習牌組（`reviewDeck`）、背景排程設定與狀態（`schedulePrefs`／`scheduleStatus`）、生字／金句本（`vocabBook`）與影片延伸資源快取（`res:<videoId>`） | 全數**僅存於本機** `chrome.storage.local`：`zenPrefs` 跨分頁同步專注學習模式開關；`reviewDeck` 儲存 SM-2 間隔重複複習排程；`schedulePrefs`／`scheduleStatus` 儲存使用者選用的背景定期同步／RSS 檢查頻率與上次執行狀態（未開啟時完全不執行）；`vocabBook` 儲存外語精聽模式手動收集的單字／金句（供匯出 Anki `.csv`）；`res:<videoId>` 快取本機萃取的影片延伸資源與專有名詞清單。 |

> **本機容量控管**：`chrome.storage.local` 全部快取與資料均受本機空間治理機制控制，確保維持在 Chrome 擴充功能預設的 **10 MB** 限額內（超過門檻時自動依 LRU 淘汰非釘選快取；`highlightShots` 另採獨立 60 張／2 MB LRU 治理）。

---

## 3. 資料何時對外傳送（僅限使用者主動觸發或已開啟的功能）

TubeSummary **不會**在背景蒐集瀏覽紀錄，亦**不會**向任何開發者伺服器回傳資料。全新安裝時僅會於本機開啟一次內建歡迎頁（`welcome.html`，`reason === 'install'`，零網路請求）。對外網路請求僅限以下八種明確情境：

0. **預設：裝置端 Chrome 內建 AI、離線翻譯與本機跨庫檢索**：擴充功能開箱即用，預設使用 Chrome 內建的裝置端模型，摘要在你的裝置上產生，不送出任何網路請求、不需 API Key；Chrome 內建離線雙語翻譯（`Translator` API）、原生 Web Speech API 語音朗讀，以及純本機 BM25＋CJK n-gram 跨摘要庫檢索（Ask My Library）皆完全於裝置端執行（零後端、零遙測）；以下其他供應商與雲端功能皆為選用。

1. **使用者自選的 AI 供應商 API（支援 8 家，直接連線零中繼）**
   - **支援供應商**：
     - **MiniMax（選用）**：`https://api.minimax.io/*`（國際版）、`https://api.minimaxi.com/*`（中國大陸版）或 `https://api.minimax.chat/*`（舊版端點）。
     - **OpenAI**：`https://api.openai.com/v1/chat/completions`
     - **Google Gemini**：`https://generativelanguage.googleapis.com/v1beta/openai/chat/completions`
     - **OpenRouter**：`https://openrouter.ai/api/v1/chat/completions`
     - **Anthropic Claude**：`https://api.anthropic.com/v1/messages`
     - **DeepSeek**：`https://api.deepseek.com/chat/completions`
     - **Groq**：`https://api.groq.com/openai/v1/chat/completions`
     - **自訂 OpenAI 相容端點（含本機 Ollama）**：使用者指定的 `https://...` 或本機 `http://localhost:*`／`http://127.0.0.1:*` 端點（本機端點可免金鑰且完全留在使用者裝置內）。
   - **傳送內容**：僅傳送當前目標影片的標題、描述、字幕／章節／觀眾熱度峰值資訊；若使用者在播放頁進行多輪追問（Q&A）或開啟留言摘要，則一併傳送使用者的提問或該影片的高讚公開留言。
   - **用途**：產生影片摘要、重點結構、留言摘要或追問回答；所有請求均由瀏覽器 Service Worker **直接送往使用者選定的供應商**，完全不經任何開發者後端。
   - **絕不傳送**：不傳送非 YouTube 網站之瀏覽紀錄、Cookie、YouTube 帳號身分或其他個人識別資訊（PII）。
   - **零 API 降級**：開啟「無字幕零 API 降級」時，遇到無字幕且無官方章節的影片將完全不呼叫任何 AI API。

2. **OpenRouter 官方 OAuth 2.0 PKCE 登入（選用，由使用者主動點擊）**
   - 僅當使用者主動點擊「一鍵登入 OpenRouter」時，才透過 Chrome 官方 `chrome.identity.launchWebAuthFlow` 開啟 OpenRouter 授權視窗（採用 S256 PKCE，零 Client Secret、零開發者後端），並將取得的授權碼直接送往 `https://openrouter.ai/api/v1/auth/keys` 換取專屬、可隨時撤銷的 OpenRouter API Key，直接存於本機 `chrome.storage.sync`。

3. **多後端音軌語音辨識（ASR，僅限手動點擊）**
   - 僅當使用者在無字幕播放頁**主動點擊「音軌轉錄」**時，才將播放器即時擷取之 16 kHz WAV 音訊分段直接送往使用者選定的 ASR 供應商：
     - **MiniMax**（`asr-1.0`）
     - **OpenAI Whisper**（`https://api.openai.com/v1/audio/transcriptions`，`whisper-1`）
     - **Groq Whisper**（`https://api.groq.com/openai/v1/audio/transcriptions`，`whisper-large-v3-turbo`）
   - 若未點擊轉錄按鈕，絕不擷取或傳送任何音訊。

4. **免 API Key 網頁 AI 橋接（ChatGPT / Claude / Gemini，完全合規零注入）**
   - 當使用者點擊「用 ChatGPT / Claude / Gemini 摘要」或「複製提示詞」時，本擴充功能**僅在本機**整理影片字幕與摘要提示詞並寫入系統剪貼簿，隨後以一般新分頁開啟目標網頁（短提示詞於 ChatGPT／Claude 透過標準 `?q=` 網址參數帶入；超長提示詞則不帶網址參數以避免 HTTP 414，改由使用者手動貼上）。
   - **嚴格零越權**：完全**不呼叫**任何 LLM API、**不讀取**第三方網站 Cookie 或登入憑證、亦**不對** ChatGPT／Claude／Gemini 頁面注入任何內容腳本或 DOM 操作。

5. **YouTube（`https://www.youtube.com/*`）**
   - 僅在使用者瀏覽 YouTube 或主動整理／刷新追蹤頻道與播放清單時，透過同源請求讀取影片字幕（`youtubei/v1/get_panel` 與備援路徑）、章節資訊、公開留言、公開頻道 RSS 動態（`https://www.youtube.com/feeds/videos.xml`，免 YouTube API Key）以及公開播放清單頁面（`/playlist?list=`，供匯入 Grid View）。
   - **僅限讀取**：不修改使用者的 YouTube 帳號設定、訂閱、按讚、播放紀錄或留言內容。

6. **使用者自訂 Webhook、本機筆記匯入（`obsidian://`）與 Grid View**
   - **使用者自訂 Webhook（選用）**：僅在使用者明確填入 `webhookUrl`、經由 Chrome 動態權限視窗授權該目標網域（`chrome.permissions.request`），並主動點擊傳送時，才以 HTTP POST 傳送該份 Markdown 摘要／訂閱 Digest。
   - **Obsidian 本機一鍵匯入（選用）**：透過作業系統本機 `obsidian://` URI 協定將 Markdown 與 YAML frontmatter 傳遞至使用者本機已安裝的 Obsidian 應用程式，**零網路請求、零額外權限**。
   - **Grid View 多格播放（與 AI 摘要完全解耦）**：僅使用 YouTube 官方內嵌播放器（`https://www.youtube.com/embed/*`），**完全不呼叫任何 AI API**，不傳送觀看清單或群組資料至外部伺服器。

7. **GitHub Secret Gist 與 WebDAV 加密雲端雙向同步（選用，僅在使用者主動點擊上傳／拉取時）**
   - 預設不授權任何 GitHub 或 WebDAV 權限。僅當使用者於設定頁主動設定 GitHub Personal Access Token（`gist` 範圍）或自訂 WebDAV 伺服器網址／帳密並點擊「上傳」或「拉取」時，才透過使用者手勢請求該**單一目標網域權限**（`https://api.github.com/*` 或使用者指定的 WebDAV 伺服器網域），直接與使用者自己的私有 Gist 或 WebDAV 伺服器進行備份上傳或合併拉取。
   - 支援選用 **AES-256-GCM 端對端加密**（`.tsbackup`／加密同步包），在資料離開瀏覽器前於本機以使用者自訂密碼加密；**API Key 絕不以明文傳送**；時間戳筆記截圖（`highlightShots`）僅存本機、**不隨雲端同步上傳**；同步權杖與密碼僅存於本機 `chrome.storage.local` 且絕不輸出至主控台或錯誤日誌。

8. **Notion Database 直接匯出（選用，僅在使用者主動點擊測試／匯出時）**
   - 預設不授權任何 Notion 權限。僅當使用者主動填入自己的 Notion Integration Token 與 Database ID，並點擊測試連線或匯出摘要時，才透過使用者手勢請求單一網域權限 `https://api.notion.com/*`，將該筆影片摘要內容直接寫入使用者指定的 Notion Database，不經任何中繼伺服器。

---

## 4. Chrome 權限用途說明（Chrome Web Store Permission Justifications）

| 權限（`manifest.json`） | 用途與最小權限範圍說明 |
| --- | --- |
| `storage` | 於瀏覽器本機儲存使用者設定與各供應商金鑰（`chrome.storage.sync`），以及摘要快取、音軌逐字稿、用量統計與 Grid View 群組／清單（`chrome.storage.local`）。 |
| `identity` | **僅用於 OpenRouter 官方 OAuth 2.0 PKCE 登入**（`chrome.identity.launchWebAuthFlow` 與 `getRedirectURL`）。僅在使用者主動點擊「登入 OpenRouter」時觸發，全程零 Client Secret、零開發者後端，讓使用者不必手動複製貼上 API Key 即可取得自己可隨時撤銷的金鑰。絕不讀取使用者 Google 帳號資訊。 |
| `contextMenus` | **零安裝警告權限**。僅在 YouTube 連結、YouTube 觀看頁與擴充功能圖示上提供右鍵選單（「加入 Grid View」、「加入並開啟 Grid View」、「把目前影片加入 Grid View」、「開啟 TubeSummary Grid View」），點擊後僅將影片 ID 寫入本機 `chrome.storage.local` 的 `gridWall` 鍵或開啟／聚焦本機 Grid View 分頁；**零外部網路請求、零瀏覽紀錄追蹤**。另透過 `manifest.json` 的 `commands` 宣告本機全域快捷鍵 <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd> 供快速開啟／聚焦 Grid View。 |
| `sidePanel` | **零安裝警告權限**。僅用於在瀏覽器常駐側邊欄（`sidepanel.html`）顯示當前 YouTube 影片摘要、完整逐字稿、個人筆記與純本機摘要庫檢索問答（Ask My Library）；**未申請 `tabs` 權限**，不讀取非 YouTube 分頁資訊，亦不向任何開發者伺服器傳送資料。 |
| `alarms` | **零安裝警告權限**。僅在使用者主動開啟時，於背景定期執行已授權的雲端同步（GitHub Secret Gist／WebDAV）或追蹤頻道 RSS 新片檢查並更新未讀徽章；背景排程中**絕不請求任何新網域權限**，未開啟時完全不執行。 |
| `declarativeNetRequestWithHostAccess` | **僅套用於本擴充功能自身發起**（`initiatorDomains: [chrome.runtime.id]`）前往 `youtube.com` 的 `sub_frame` 內嵌請求，透過 `modifyHeaders`（`set`）將 `Referer` 設為 `https://<extension-id>.tubesummary.local/`，以解決 Chrome 擴充功能頁面內嵌 YouTube 播放器時會觸發的錯誤 152／153。此規則嚴格限定於本擴充功能網域，**不影響使用者瀏覽的任何其他網站**。 |
| `host_permissions`：<br>• `https://www.youtube.com/*`<br>• `https://api.minimax.io/*`<br>• `https://api.minimaxi.com/*`<br>• `https://api.minimax.chat/*` | • `www.youtube.com`：在 YouTube 頁面注入摘要面板、同源讀取影片字幕／章節／留言、偵測 Grid View `/embed/` 播放狀態與提供觀看頁加入按鈕。<br>• 三個 MiniMax 官方 API 網域：僅在使用者自行選用 MiniMax 時，依使用者自選區域直接從 Service Worker 呼叫 MiniMax 語言模型與語音辨識 API，不經任何中繼伺服器。 |
| `optional_host_permissions`：<br>• `https://*/*`<br>• `http://localhost/*`<br>• `http://127.0.0.1/*` | **預設不授權任何網站**。僅當使用者於設定頁選擇非 MiniMax 的 AI／ASR 供應商（如 OpenAI、Google Gemini、OpenRouter、Anthropic Claude、DeepSeek、Groq、本機 Ollama）、填寫自訂 Webhook 網址、啟用 GitHub Secret Gist（`https://api.github.com/*`）或 WebDAV 伺服器加密同步，或啟用 Notion Database 匯出（`https://api.notion.com/*`）並執行儲存／測試／登入／傳送／上傳／拉取／匯出時，才透過使用者手勢針對**該單一目標網域（`parsed.origin + '/*'`）**呼叫 `chrome.permissions.request` 請求最小範圍授權。 |

---

## 5. 使用者資料控制與刪除方式

您隨時擁有所有本機資料的完整控制權與刪除權：

- **清除摘要快取**：開啟擴充功能設定頁（Popup）→ 切換至「統計」分頁 → 點擊 **「清除摘要快取」**。
- **清除音軌逐字稿與筆記截圖**：於設定頁「統計」分頁點擊 **「清除音軌逐字稿」** 或 **「清除筆記截圖」**，即可立即刪除所有 `asr:*` 逐字稿或 `highlightShots` 本機截圖。
- **管理單筆摘要與釘選**：點擊 **「📚 開啟摘要庫」**，可檢視、取消釘選或刪除單筆已快取的摘要、筆記與逐字稿。
- **清除 Grid View 清單**：於 **Grid View** 頁面清空目前播放清單或刪除自訂預設群組。
- **清除 API Key、同步／匯出憑證、中斷 OAuth 與撤銷權限**：於設定頁清空對應欄位並儲存，或點擊「中斷 OpenRouter 連線」（並可至 OpenRouter 帳戶頁面撤銷金鑰）；亦可在瀏覽器擴充功能管理頁隨時撤銷已授權的選用網站存取權限。
- **完整移除所有資料**：在 Chrome `chrome://extensions` 移除 TubeSummary，瀏覽器即會自動徹底刪除所有本機儲存資料。
- **匯出檔提醒**：使用設定頁「匯出設定」所下載的 JSON 檔案（`tubesummary-settings.json`）包含您的各供應商 API Key，請妥善保管，勿上傳至公開儲存庫。

---

## 6. English Summary for Chrome Web Store Review

- **Single Purpose**: TubeSummary helps users summarize YouTube videos (via hover previews, watch-page panels, follow-up Q&A, transcript/hotspot navigation, a local summary library, and an optional zero-API-key Web AI prompt bridge) and organize YouTube viewing via a decoupled local Grid View wall.
- **No Remote Code & Local-Only 4-Locale UI i18n**: Built with pure native JavaScript under Manifest V3. Zero remote scripts, zero `eval` / `new Function`, and all UI DOM nodes are constructed strictly with `textContent` / `createElement` (never `innerHTML`). All 4 UI language catalogs (`zh_TW`, `zh_CN`, `en`, `ja`) are packaged locally inside `_locales/` with zero external i18n network calls.
- **Local-Only Storage & Zero Telemetry**: TubeSummary has **no developer backend, no user accounts, no analytics, and no ads**. Settings (including UI language preference and user-provided provider API keys) are stored in `chrome.storage.sync`; summary caches (7-day default TTL, pinned items exempt), manually triggered ASR transcripts (`asr:*`, max 30 LRU), usage/cost stats (`stats`, incl. per-provider ASR tracking), personal timestamped notes (`videoHighlights`), local same-origin `<video>` screenshot thumbnails (`highlightShots`, 480px WebP, dedicated 60-shot / 2 MB LRU cap, **never synced to cloud**), local TTS preferences (`ttsPrefs`), Zen Mode preferences (`zenPrefs`), SM-2 spaced-repetition review deck (`reviewDeck`), optional background schedule preferences/status (`schedulePrefs` / `scheduleStatus`), language-shadowing vocabulary book (`vocabBook`), extracted video resources cache (`res:<videoId>`), and Grid View playlists/presets (`gridWall`) are stored solely in `chrome.storage.local` within the 10 MB quota.
- **User-Initiated Data Transmission (Direct Browser-to-Provider Only)**:
  - **Default: On-Device Chrome Built-in AI, Offline Translator & Local BM25 Library Search**: The extension works out of the box with on-device Chrome Built-in AI (no network request or API key needed). Chrome's built-in offline `Translator` API, native Web Speech API podcast TTS, and pure local BM25 + CJK n-gram Ask My Library retrieval all execute locally with zero telemetry and zero developer backend. All other providers below are optional BYOK.
  - **Multi-Provider BYOK AI (8 Providers)**: MiniMax (optional BYOK: `api.minimax.io` / `api.minimaxi.com` / `api.minimax.chat`), OpenAI, Google Gemini, OpenRouter, Anthropic Claude, DeepSeek, Groq, and Custom OpenAI-compatible endpoints (including local Ollama on `http://localhost` / `http://127.0.0.1`). Only video metadata, captions/chapters/hotspots, top public comments (when enabled), and user Q&A prompts (or locally retrieved summary snippets for Ask My Library) are sent directly to the user-selected provider. No non-YouTube browsing history or PII is ever collected or transmitted. When zero-API fallback is enabled, videos without captions/chapters trigger zero API requests.
  - **OpenRouter OAuth 2.0 PKCE (`identity` permission)**: Strictly used for `chrome.identity.launchWebAuthFlow` when the user explicitly clicks "Sign in with OpenRouter". Implements S256 PKCE directly between the extension and OpenRouter (`openrouter.ai`) with zero client secrets and zero developer backend; produces a user-controlled, revocable API key saved locally. Does not read Google account identity.
  - **Multi-Provider Audio Transcription (ASR, Manual Click Only)**: Only when the user clicks "Audio Transcription" on a watch page are 16 kHz WAV audio chunks sent directly to the user-selected ASR backend (MiniMax `asr-1.0`, OpenAI Whisper `whisper-1`, or Groq Whisper `whisper-large-v3-turbo`).
  - **Zero-API-Key Web AI Bridge**: Builds the transcript + summary prompt locally with zero LLM API calls, copies it to the clipboard, and opens ChatGPT / Claude / Gemini in a new tab (passing short prompts via standard `?q=` query param where supported, and never injecting scripts or reading cookies from third-party AI websites).
  - **YouTube (`www.youtube.com`)**: Read-only same-origin fetches for captions (`get_panel` and fallbacks), chapters, public comments, public channel RSS feeds (`youtube.com/feeds/videos.xml`, zero YouTube API key), and public `/playlist` HTML parsing (for Grid View playlist import).
  - **Local `obsidian://` Export & First-Install Welcome Page**: One-click Obsidian export uses the local `obsidian://` URI scheme (zero network requests, zero extra permissions). Fresh installs (`reason === 'install'`) open the bundled local `welcome.html` once with zero network calls.
  - **Optional Single-Origin Host Permissions (`optional_host_permissions`: `https://*/*`, `http://localhost/*`, `http://127.0.0.1/*`)**: Zero third-party or localhost origins are granted by default. Only when a user selects a non-MiniMax AI/ASR provider, configures a local Ollama/custom endpoint, sets a custom `webhookUrl`, clicks Push/Pull for optional GitHub Secret Gist (`https://api.github.com/*`) or WebDAV encrypted cloud sync, or exports to a Notion Database (`https://api.notion.com/*`) does the extension request per-origin permission (`parsed.origin + '/*'`) via `chrome.permissions.request` on an explicit user gesture. Cloud sync supports optional AES-256-GCM end-to-end encryption; API keys are never transmitted unencrypted, local `highlightShots` are never uploaded, and sync/export tokens are stored exclusively in `chrome.storage.local` and never logged.
  - **Grid View**: Completely decoupled from AI summarization — makes zero AI API calls.
- **Side Panel (`sidePanel`)**: Zero-warning permission used solely to display the current YouTube video's summary, transcript, timestamped notes, and local Ask My Library Q&A inside Chrome's Side Panel (`sidepanel.html`). Does **not** request the `tabs` permission and never accesses non-YouTube tabs.
- **Alarms (`alarms`)**: Zero-warning permission used solely when explicitly enabled by the user to periodically run already-authorized cloud sync (GitHub Secret Gist / WebDAV) or followed-channel RSS update checks and unread badge refreshes in the background. Never requests new host permissions in the background, and does nothing at all when disabled.
- **Context Menus & Keyboard Shortcut (`contextMenus` / `commands`)**: `contextMenus` (zero install warning) solely adds right-click menu entries on YouTube links/watch pages and the extension action button to append video IDs into local `chrome.storage.local` (`gridWall`) or open/focus the local Grid View tab — with zero external network calls and zero browsing tracking. `commands` declares the local `Alt+Shift+G` shortcut to open or focus Grid View.
- **Scoped DNR Referer Justification (`declarativeNetRequestWithHostAccess`)**: Used exclusively to set the `Referer` header to `https://<extension-id>.tubesummary.local/` on `sub_frame` requests to `youtube.com` strictly scoped to `initiatorDomains: [chrome.runtime.id]`. This resolves YouTube embed error 152/153 inside the extension's Grid View page and does not affect any other websites or tabs.
- **User Control & Deletion**: Users can clear summary caches, delete ASR transcripts or local note screenshots (`highlightShots`), remove individual library items, disconnect OpenRouter, clear Grid View playlists, delete GitHub/WebDAV/Notion credentials, revoke optional host permissions, or uninstall the extension to erase all local data immediately.
