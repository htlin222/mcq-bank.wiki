# mcq-bank（hema-2026）Wiki

專科考試的共筆題庫系統 —— 2026 台灣血液腫瘤次專科考試（hema-2026）instance。
1100 題筆試考古題（民國 104–114 年，每年 100 題）加 203 題抹片填空，提供**複習模式**（單題練習 + 共筆詳解 + 討論串 + FSRS 間隔複習）、**全真作答**（整年計時模擬考）與**抹片練習**（看圖把診斷拼出來），全站跑在 Cloudflare 免費額度上。

- 正式站：<https://hema-2026.hsiehting.com>（Cloudflare Access 白名單 + Email OTP 登入）
- 程式碼：<https://github.com/htlin222/mcq-bank>
- 對外介紹頁：<https://htlin222.github.io/mcq-bank/> · 使用手冊：<https://htlin222.github.io/mcq-bank/manual.html>

![首頁](https://htlin222.github.io/mcq-bank/screenshots/home-smear.webp)
*首頁（假資料實際渲染）。更多畫面見 [畫面導覽](Screenshots)。*

## 一眼看懂

```mermaid
flowchart LR
  U["成員<br/>Email OTP"] --> A["Cloudflare Access<br/>白名單 · 簽章 JWT"]
  A --> P["Pages<br/>React SPA · PWA"]
  A --> W["Worker<br/>Hono · /api/* · /img/*"]
  P <--> W
  W --> D1[("D1<br/>SQLite")]
  W --> R2[("R2<br/>圖片 · 講義 PDF · 抹片圖")]
  W --> DO["Durable Objects<br/>聊天大廳 · 2048 存檔"]
  W -.-> AI["Workers AI<br/>選用"]
```

身分驗證整層在應用程式之外；repo 裡沒有註冊、密碼、session 表。代價與對策見 [無伺服器的代價](Serverless-Tradeoffs)。

## 頁面導覽

| 頁面 | 內容 |
|---|---|
| [簡介 Introduction](Introduction) | 專案目標、功能、系統架構、技術棧、關鍵設計決策 |
| [畫面導覽 Screenshots](Screenshots) | 每一頁長什麼樣子（正式建置 + 假資料實拍），以及怎麼重拍 |
| [維運手冊 Maintenance](Maintenance) | 本地開發、部署、資料庫遷移、題庫匯入、名單同步、除錯 |
| [答案審計方法論 Answer-Audit](Answer-Audit) | 官方答案怎麼核對、怎麼留痕更正 |
| [路線圖 Roadmap](Roadmap) | 短中長期方向與已保留的升級路徑 |
| [開發計畫 Plan](Plan) | 進行中 / 已完成的工作項目與設計文件索引 |
| [踩過的坑 Gotchas](Gotchas) | 真實踩過的陷阱：症狀 → 成因 → 修法 |
| [技術債 Tech Debt](Tech-Debt) | 已知的債務清單、風險與償還紀錄 |
| [無伺服器的代價 Serverless-Tradeoffs](Serverless-Tradeoffs) | Access + Worker 相對於「一個 Docker 吃全部」的六種代價與對策 |
| [Head First 架構觀](Head-First-Software-Architecture) | 用《Head First Software Architecture》的框架讀這個系統 |

## 快速指令備忘

```bash
pnpm dev                    # 本地 Worker (:8787)
cd frontend && pnpm dev     # 本地前端 (:5173)
pnpm test                   # 純函式測試（worker + frontend）
pnpm test:webkit            # build 前端 → Playwright WebKit 冒煙 + 功能 e2e
pnpm docs:screenshots       # 重拍文件用截圖 → docs/screenshots/
./scripts/deploy.sh         # 一鍵部署（idempotent；從 main 的主 checkout 跑）
pnpm db:pull                # 鏡像 remote D1 → local
```

> 本 wiki 以繁體中文撰寫；程式碼識別字與指令保留原文。
