# 簡介

## 這是什麼

**mcq-bank** 是一套給小型讀書會（5–50 人）用的選擇題題庫 + 共筆詳解系統。本 fork（**hema-2026**）服務 2026 台灣血液腫瘤次專科考試的內部讀書會（約 20 人），收錄民國 104–114 年、每年 100 題（70 題內科 + 30 題共同）共 1100 題的考古題（103 年也在庫裡，預設隱藏），以及 203 題抹片填空。

三種讀書模式：

1. **複習模式** — 一次一題、立即看答案、wiki 式共筆詳解（TipTap rich text + 圖片）、threaded 討論串與 @mention 通知。
2. **全真作答** — 整年 100 題循序作答（或自訂測驗：狀態 × 範圍 × 題數 × 計時／tutor）、標記、暫停續答、交卷確認、成績與配速、錯題回顧。
3. **抹片練習**（2026-09） — 看一張血液抹片把診斷**拼寫**出來。跟 MCQ 題庫完全分開：自己的題庫（考古題 203 題 + 補充圖）、作答記錄、搜尋索引。四層判定（全對 1 ／ 半對 0.5 ／ 俗名 0 但講出正解 ／ 錯 0），拼字錯不扣分但另計拼字正確率；成績按主題拆開、錯題按診斷聚合；診斷詳情頁有共筆詳解、可接受寫法與「這個寫法也該算對」提報投票；成員可投稿圖片由管理員審核。設計：`docs/plans/2026-09-03-smear-practice-design.md`。

另外還有：**複習班講義**（EmbedPDF 線上閱讀器，個人 highlight / 便利貼 / 頁面錨定筆記、全文搜尋）、**教科書引用**（選字直接問 Wintrobe）、**答案挑戰**（社群對官方答案提出異議、投票升級）、**FSRS 間隔複習**、**聊天大廳**（Durable Object + WebSocket）、**Telegram 出題機器人**（每日推題、綁定、測驗）、**教學影片**（依主題策展的 YouTube 清單，見 [踩過的坑](Gotchas) 十五～十七）、**讀書計畫產生器**（對話式問卷 → 逐日計畫 + `.ics`，排不完就明講）、**其他筆記**（不掛題目的私人筆記）、**弱點概念地圖**、**信心校準**與**答題狀態分析** CSV、**備份我的紀錄**（整份 zip 在瀏覽器裡組）、活動 heatmap、**PWA 離線閱讀**（進年份頁自動把那一年拓進快取；作答離線排隊補送）、**電子紙模式**（1-bit 黑白）、**手把操作**、2048 休息小遊戲、`/mcq` Claude Code skill（成員在終端機直接查題）。

畫面見 [畫面導覽](Screenshots)；操作說明見[使用手冊](https://htlin222.github.io/mcq-bank/manual.html)。

## 系統架構

```
Cloudflare Access (Zero Trust)
  ↳ email 白名單 + OTP，注入 Cf-Access-Jwt-Assertion
        │                          │
        ▼                          ▼
  Pages (React 18 + Vite     Worker (Hono)
   + TS + Tailwind + TipTap)   /api/* · /img/* · /pdf/*
                                   │
                                   ▼
                        D1 (SQLite) · R2 (圖片/PDF) · Workers AI
```

| 層 | 技術 |
|---|---|
| 前端 | React 18 + Vite + TypeScript + TailwindCSS + TipTap |
| 後端 | Cloudflare Workers + Hono |
| 資料庫 | Cloudflare D1（SQLite，44 個 migrations） |
| 物件儲存 | Cloudflare R2（圖片、講義 PDF、抹片圖，經 Worker proxy） |
| 即時 / 存檔 | SQLite-backed Durable Objects（聊天大廳、2048 存檔；free plan 可用） |
| 認證 | Cloudflare Access（Zero Trust，無密碼） |
| AI | Cloudflare Workers AI（免費額度內的輔助功能） |
| 託管 | Cloudflare Pages |

## 關鍵設計決策

### 認證：Zero Trust，App 內零 auth code
不實作密碼 / OAuth / session。Cloudflare Access 在前面驗身分，Worker 只驗 JWT 簽章、取出 email 當作唯一身分。**不要**在 app 層加註冊或改密碼功能——那是錯的層。

### 儲存：TipTap JSON，不是 HTML
`explanations.content_json`、`comments.content_json` 存 ProseMirror JSON。零 XSS（read-only TipTap 渲染，絕不 `dangerouslySetInnerHTML`）、未來可平移到 Yjs CRDT、可做結構化查詢（例如 server-side 抽取 mention node）。

### 共編：Pessimistic lock，刻意不用 CRDT
`explanations` 表有 `editing_by` / `editing_until`，編輯時每 60 秒續鎖、儲存時做 optimistic version check。對 20 人 × 1000 題來說即時共編是 over-engineering；升級路徑保留在 [Roadmap](Roadmap)。

### 圖片：R2 走 Worker proxy，bucket 不公開
上傳走 `POST /api/upload`（驗 size/MIME → UUID key），讀取走 `GET /img/:key`。公開 bucket 會讓 URL 外洩內容，破壞 Zero Trust 邊界。

### 設定：config.toml 單一事實來源
所有 per-fork 識別字（slug、host、資源名、admin email）都在 gitignored 的 `config.toml`。Shell / Node / Python scripts 各有讀取 helper；Worker 讀 `wrangler.toml [vars]`；前端讀 build-time 注入的 `__APP_CONFIG__`。**不要**硬編任何 slug 或資源名。

## 成本

20 人重度使用預期 **$0/月**，全部落在 free tier（Workers / Pages / D1 / R2 / Access 50 seats / AI 10K neurons/日）。任何會超出 free tier 的功能（例如 Durable Objects 需 Workers Paid $5/月）都必須明講，不可默默加上。

## UI 設計語言

Scholarly / editorial，不是 generic SaaS：全 sans（Inter + Noto Sans TC；2026-07 起不再用 serif 標題，`font-serif` 已別名成 sans）、ink/cream + 單一 accent（#a8442a 紅墨滴 favicon）、舒適閱讀寬度、行高偏鬆。禁止紫色漸層、glassmorphism、過度陰影。四種主題：亮／暗／電子紙／跟隨系統。

![題目頁](https://htlin222.github.io/mcq-bank/screenshots/question-revealed.webp)
*題目頁（假資料實際渲染）：左作答、右共筆詳解。*
