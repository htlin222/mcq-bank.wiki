# 路線圖

北極星：**2026 血腫次專科考試前**，讓 20 位成員把 11 年考古題讀完、詳解共筆補齊、錯題複習閉環。首頁倒數計時就是 deadline。

## 近期（考前衝刺）

- **詳解講義批次**：用 `slide-deck` skill 把整年題目產成黑白極簡 16:9 詳解講義（PDF + HTML + 逐字稿）；114 年批次進行中（`scripts/slide_batch.py` 可續跑）。
- **答案品質稽核**：以 OpenEvidence（`verdict-by-oe` 流程）逐題複核有爭議的官方答案，經 answer challenge 機制升級社群答案（例：114-073 已由 B 改 D）。
- **詳解覆蓋率**：補齊尚無共筆詳解的題目（`polish-explanations` / `seed-explanations` pipeline）。

## 中期（考季後、下一屆前）

- **年度換版**：exam date、roster、新一年題目匯入的 fork 流程文件化——這個 codebase 已泛用化（config.toml 驅動），目標是任何科別讀書會 15 分鐘內能開新站。
- **K 型題（組合題）資料修復**：importer 曾把 K-type 題壓平，113 已修，但只有 110/111/113 有 docx ground truth——其餘年份需要另找來源核對。
- **測試基礎建設**：目前沒有測試 runner（`pnpm test` 有 script 但無實質測試），至少為 importer 驗證規則、challenge 升級邏輯、lock 流程加 unit tests。詳見 [Tech Debt](Tech-Debt)。

## 長期（保留的升級路徑，未承諾）

- **真・即時共編**：把 pessimistic lock 換成 Yjs CRDT + TipTap binding，每個 question_id 一個 Durable Object 存活 Y.Doc，定期 snapshot 回寫 `explanations.content_json`。D1 schema 不用改。**代價：Workers Paid $5/月起**——上線前必須明確決策。
- **AI 深化**：Workers AI 目前只做輔助（詳解摘要、tag 建議）；若用量成長，走 cache（KV）→ async queue → 付費方案的順序升級。
- **`/mcq` skill 生態**：per-user HMAC key + 自助 `.skill` 下載已上線；後續可考慮開放唯讀 API 給其他工具（Anki sync 已有 `ts-fsrs` + migration 0012 基礎）。

## 明確不做

- App 層帳號系統（Access 已解決）。
- 公開題庫 / 對外開放（法律與授權考量，題目屬考選部）。
- 為了「看起來現代」的 UI 改版——editorial 風格是刻意的。
