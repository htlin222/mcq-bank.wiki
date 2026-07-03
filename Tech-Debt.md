# 技術債

已知債務、風險評估與償還建議。原則：**考前只還會咬人的債**，其餘記帳。

## 高優先（可能咬人）

### 1. 沒有自動化測試
`pnpm test` script 存在但幾乎沒有實質測試；所有驗證靠 `pnpm typecheck` + 手動 smoke。最該先補的三塊：
- `import-questions.ts` 的 pre-flight 驗證與「不覆蓋社群答案」保護（曾出過 bug：re-import 無條件 upsert 把 challenge 升級的答案蓋回 CSV 且不留痕）
- answer challenge 的升級 / 多重並行邏輯
- explanation lock 的取得 / 續期 / 過期搶鎖

### 2. K-type（組合題）資料品質
早期 importer 把 K 型題選項壓平，`years/*/batches` 內的原始資料受影響。113 已修復，但**只有 110/111/113 有 docx ground truth**；其餘年份無從機器核對，只能靠成員讀到怪題時回報（challenge 機制承接）。

### 3. Roster 欄位寫死
Google Sheet CSV 的 email 欄位 hardcode 在 column index 3（`scripts/sync-access.ts:194`）。Sheet 改版會讓每日 cron 同步靜默失效或同步錯欄位。應改成讀 header row 或搬進 `config.toml`。

## 中優先

### 4. 詳解覆蓋不均 + 種子詳解品質
早年份詳解多為 AI 產生的種子（`seed-explanations.py`），品質參差；polish pipeline（`polish_batch.py`）在批次償還中，但缺一個「哪些題還沒 polish / 沒人審過」的 dashboard。

### 5. Scripts 目錄野蠻生長
`scripts/` 已有 25+ 支一次性 / 批次工具（enrich、polish、restore、backfill…），彼此約定散落。`aggregate-batches.ts`、`apply-oe-verdicts.py` 等含重要 domain 邏輯卻無文件。至少要在每支檔頭寫用途與 danger level（哪些會寫 prod DB）。

### 6. `worker-configuration.d.ts` 肥大
自動生成檔已達 ~500KB 並進了 git。考慮 gitignore + 在 setup 流程重生成，或固定 wrangler types 版本減少 churn。

## 低優先（記帳即可）

### 7. Pessimistic lock 的極端情況
鎖續期靠前端每 60 秒打一次；筆電闔蓋、網路斷線會留下最長 5 分鐘的殭屍鎖。對 20 人規模可接受；若升 Yjs/DO（見 [Roadmap](Roadmap)）此債自然消失。

### 8. 未追蹤的產出物
`docs/manual.html`、`frontend/public/manual.html`、`manual.pdf`（4.6MB）等產出物在 repo 根部且部分未追蹤——決定：進 git（小的）或 gitignore + 產生腳本（大的），不要懸著。

### 9. 通知無即時推播
@mention 通知靠下次載頁時拉 badge。設計上「夠用就好」，但若成員反映錯過討論，再評估 polling 或 SSE（注意 Workers 免費額度）。

## 償還紀錄

| 日期 | 債 | 修法 |
|---|---|---|
| 2026-06 | importer 覆蓋社群升級答案 | `fix(import): never clobber community-revised answers`；加 `db:pull` 鏡像工具 |
| 2026-06 | error detail 外洩 + CORS 過鬆 | `fix(security): stop error-detail leakage and tighten CORS/headers` |
| 2026-05/06 | 113 K-type 壓平 | 修 importer + 依 docx ground truth 修資料 |
| 2026-05 | `/mcq` 共享金鑰 | per-user HMAC key + 自助 `.skill`（05-26 design） |
