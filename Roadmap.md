# 路線圖

北極星：**2026 血腫次專科考試前**，讓 20 位成員把 11 年考古題讀完、詳解共筆補齊、錯題複習閉環。首頁倒數計時就是 deadline。

## 近期（考前衝刺）

- **抹片練習素材擴充**：考古題 203 題已上線；ASH Image Bank（~300 題，離線已抓）與 PathologyOutlines（只收抹片、不硬湊切片圖）待接進 `smear_dx`；投稿審核佇列開始運作後，看社群提報的「這個寫法也該算對」能不能把 alias 補到夠。
- **詳解講義批次**：用 `slide-deck` skill 把整年題目產成黑白極簡 16:9 詳解講義（PDF + HTML + 逐字稿）；skill 已於 2026-07-10 自 repo 移除，續跑要先從 git 還原。
- **答案品質稽核**：以 OpenEvidence（`verdict-by-oe` 流程）逐題複核有爭議的官方答案，經 answer challenge 機制升級社群答案（例：114-073 已由 B 改 D）。
- **詳解覆蓋率**：補齊尚無共筆詳解的題目（`polish-explanations` / `seed-explanations` pipeline）。

## 中期（考季後、下一屆前）

- **年度換版**：exam date、roster、新一年題目匯入的 fork 流程文件化——這個 codebase 已泛用化（config.toml 驅動），目標是任何科別讀書會 15 分鐘內能開新站。
- **K 型題（組合題）資料修復**：importer 曾把 K-type 題壓平，113 已修，但只有 110/111/113 有 docx ground truth——其餘年份需要另找來源核對。
- **元件層測試**：純函式測試（07-20）與 Playwright e2e（07-29 起，WebKit 冒煙 + 47 支功能測試，打正式建置 + fixture 伺服器）都在了，但 React 元件的**單元**測試仍無框架。優先補 `AnnotatableContent` 與 `Exam.tsx`。詳見 [Tech Debt](Tech-Debt)。
- **抹片與筆試的操作一致性**：兩邊入口對稱、提示形狀一致（設計：`docs/plans/2026-09-05-smear-exam-parity-design.md`）。

## 已完成（原列於此）

- **抹片練習**（2026-09）：資料層 → API → 前端（手機優先）→ 社群功能（收藏／筆記／討論／投稿審核）→ 首頁改版（主力換成抹片，筆試留原 dashboard 當分頁；`config.toml [home] primary_mode` 一個值切換）。
- **部署流程收斂**（2026-08）：兩支 workflow 併成一支，判準改 denylist（`scripts/lib/classify-deploy.sh`，有測試）；需要人工的檔案（migrations、`*.example.toml`）直接讓 job 紅，不再有「跳過的綠勾」。兩邊都有部署後驗證。
- **2026-08 那批**：電子紙模式、手把操作、讀書計畫產生器、其他筆記、2048、離線預載一年（含圖片）、搜尋強化（逗號 OR／引號片語／AI 展開／結果出成測驗）、四個清單頁共用同一套檢討介面、交卷確認、聊天撤回、備份我的紀錄、答題狀態分析、講義書籤、頂端／底部列捲動自動收起。

- **作答資料細粒度**：`attempts` 事件表成為唯一真相來源，撐起每題計時、配速報告與選項分布統計。
- **自訂測驗產生器**：狀態 × 範圍 × 題數 × 計時/tutor 的組卷畫面，沿用既有 exam session 機制。
- **PWA 離線閱讀**：可安裝、通勤可讀；離線作答佇列刻意不做（重送會污染 `attempts`）。

## 長期（保留的升級路徑，未承諾）

- **真・即時共編**：把 pessimistic lock 換成 Yjs CRDT + TipTap binding，每個 question_id 一個 Durable Object 存活 Y.Doc，定期 snapshot 回寫 `explanations.content_json`。D1 schema 不用改。**代價：Workers Paid $5/月起**——上線前必須明確決策。
- **AI 深化**：Workers AI 目前只做輔助（詳解摘要、tag 建議）；若用量成長，走 cache（KV）→ async queue → 付費方案的順序升級。
- **`/mcq` skill 生態**：per-user HMAC key + 自助 `.skill` 下載已上線；後續可考慮開放唯讀 API 給其他工具（Anki sync 已有 `ts-fsrs` + migration 0012 基礎）。

## 明確不做

- App 層帳號系統（Access 已解決）。
- 公開題庫 / 對外開放（法律與授權考量，題目屬考選部）。
- 為了「看起來現代」的 UI 改版——editorial 風格是刻意的。
