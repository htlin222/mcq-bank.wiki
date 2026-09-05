# 畫面導覽

每一張都是**真的把元件渲染出來拍的**：正式建置的前端 + e2e 的 fixture 資料（`frontend/e2e/fixtures/`，成員全是 `example.com` 的假帳號），用 Playwright 在 Chromium 裡截圖。畫面跟正式站一字不差，只有資料是假的 —— 抹片圖是程式畫的示意圖，不是真的血液抹片。

重拍：

```bash
pnpm docs:screenshots                      # build 前端 → 拍全部 → docs/screenshots/*.webp
node frontend/e2e/screenshots.mjs --only smear-,exam-   # 只重拍名字含這些字串的
```

腳本在 `frontend/e2e/screenshots.mjs`。每一鏡是「路徑 + 等哪段文字出現 + 拍之前做什麼互動」；fixture 沒有的端點（`/api/exam` 清單、`/api/review/due/next`、講義 PDF）由腳本以 `ctx.route` 補上。圖片放在 GitHub Pages（`docs/screenshots/`），這一頁直接引用。

## 對外與首頁

![未登入的對外頁](https://htlin222.github.io/mcq-bank/screenshots/landing.webp)
*未登入只看得到這一頁；「登入」走 Cloudflare Access 的 Email OTP。*

![首頁 — 抹片分頁](https://htlin222.github.io/mcq-bank/screenshots/home-smear.webp)
*首頁。倒數與「生成讀書計畫」在最上面；抹片／筆試兩個分頁，預設開哪一個由 `config.toml [home] primary_mode` 決定。*

![首頁 — 筆試分頁](https://htlin222.github.io/mcq-bank/screenshots/home-exam.webp)
*筆試分頁是改版前的整個首頁：活動熱圖、統計、複習／全真入口、依年度、近期答案挑戰。*

![讀書計畫產生器](https://htlin222.github.io/mcq-bank/screenshots/study-plan.webp)
*讀書計畫產生器：七題對話式問卷 → 逐日計畫。排不完就明講差幾題，三個一鍵重算的方向。*

## 筆試：複習模式

![題目頁](https://htlin222.github.io/mcq-bank/screenshots/question.webp)
*題目頁。左作答、右共筆詳解／個人筆記／討論串／相似題目／影片；詳解預設被防劇透遮罩蓋住。*

![作答後](https://htlin222.github.io/mcq-bank/screenshots/question-answered.webp)
*提交後：正解、看過次數、全體正確率與選項分布、用時對照；底下是進行中的答案挑戰。*

![詳解揭曉](https://htlin222.github.io/mcq-bank/screenshots/question-revealed.webp)
*點「點擊顯示詳解」後：自動挖空、防劇透、編輯三顆工具。*

![今日複習](https://htlin222.github.io/mcq-bank/screenshots/due.webp)
*今日複習：FSRS 到期佇列，今天幾張／到期／學習中／新卡，一天從凌晨 4 點算起。*

![錯題回顧](https://htlin222.github.io/mcq-bank/screenshots/wrong.webp)
*錯題回顧。四個清單頁（搜尋、收藏、錯題、弱點地圖）共用同一張卡。*

![搜尋](https://htlin222.github.io/mcq-bank/screenshots/search.webp)
*全文搜尋：空白是 AND、逗號是 OR、引號是片語；「AI 進階搜尋」把一個關鍵字展開成同義詞。*

![弱點概念地圖](https://htlin222.github.io/mcq-bank/screenshots/weakness-map.webp)
*弱點概念地圖：把答錯的題目分群，一鍵交錯練習那一群。*

## 筆試：全真作答

![全真作答中](https://htlin222.github.io/mcq-bank/screenshots/exam-running.webp)
*作答中：剩餘時間、已答數、暫停、交卷；標記待檢查；題號跳轉。*

![交卷確認](https://htlin222.github.io/mcq-bank/screenshots/exam-submit-dialog.webp)
*交卷確認：未答題號與已標記題號都攤開，每一個題號都是一條回去的路。*

![成績頁](https://htlin222.github.io/mcq-bank/screenshots/exam-result.webp)
*成績頁：配速、把這次考對的登記進複習進度、篩選、每一列可展開選項或直接看詳解。*

![自訂測驗](https://htlin222.github.io/mcq-bank/screenshots/custom-test.webp)
*自訂測驗產生器：狀態 × 範圍 × 題數 × 計時／tutor。搜尋結果與錯題也能出成測驗。*

![歷次紀錄](https://htlin222.github.io/mcq-bank/screenshots/exam-history.webp)

## 抹片練習

![抹片練習首頁](https://htlin222.github.io/mcq-bank/screenshots/smear-index.webp)

![開場設定](https://htlin222.github.io/mcq-bank/screenshots/smear-setup.webp)
*全真模式的開場設定：題數、作答寫法（任意／只收全稱／只收縮寫）、主題篩選。複習模式改走主題選擇頁。*

![複習模式主題選擇](https://htlin222.github.io/mcq-bank/screenshots/smear-review-topics.webp)

![作答頁](https://htlin222.github.io/mcq-bank/screenshots/smear-session.webp)
*作答頁：圖片可點擊放大、複製；自由輸入框；提示（會被記錄）。*

![判定](https://htlin222.github.io/mcq-bank/screenshots/smear-graded.webp)
*四層判定：全對 1 ／ 半對 0.5 ／ 俗名 0 但講出正解 ／ 錯 0。拼字錯不扣分，另計拼字正確率。*

![抹片成績頁](https://htlin222.github.io/mcq-bank/screenshots/smear-result.webp)
*成績按主題拆開；「只針對答錯的主題再練一次」。*

![診斷詳情](https://htlin222.github.io/mcq-bank/screenshots/smear-dx.webp)
*診斷詳情：共筆詳解、可接受寫法、同診斷所有圖（標來源）、相關診斷、「這個寫法也該算對」提報投票。*

![抹片搜尋](https://htlin222.github.io/mcq-bank/screenshots/smear-search.webp)

![作答記錄](https://htlin222.github.io/mcq-bank/screenshots/smear-history.webp)
*作答記錄：未完成的全真模式刻意不揭曉分數。*

## 閱讀輔助與其他

![講義列表](https://htlin222.github.io/mcq-bank/screenshots/lectures.webp)

![講義閱讀器](https://htlin222.github.io/mcq-bank/screenshots/lecture-reader.webp)
*講義閱讀器：縮圖／書籤 rail、畫記、書籤、快照、全螢幕；右側筆記／標註／歷屆考題面板。*

![其他筆記](https://htlin222.github.io/mcq-bank/screenshots/notes.webp)
*其他筆記：不掛題目的私人筆記，`@114-010` 一樣能連到題目。*

![影片庫](https://htlin222.github.io/mcq-bank/screenshots/videos.webp)

![個人資料](https://htlin222.github.io/mcq-bank/screenshots/profile.webp)
*個人資料：答題狀態分析 CSV、備份我的紀錄、Telegram 推播、AI 助手、MCQ 金鑰。*

![2048](https://htlin222.github.io/mcq-bank/screenshots/play.webp)
*2048：純休息，跟刷題零耦合。*

## 主題

![深色模式](https://htlin222.github.io/mcq-bank/screenshots/question-dark.webp)

![電子紙模式](https://htlin222.github.io/mcq-bank/screenshots/question-eink.webp)
*電子紙模式：整層 CSS 覆寫成純黑白 1-bit，語意改靠線型與填充。*

## 手機

| | | |
|---|---|---|
| ![](https://htlin222.github.io/mcq-bank/screenshots/m-home.webp) | ![](https://htlin222.github.io/mcq-bank/screenshots/m-question.webp) | ![](https://htlin222.github.io/mcq-bank/screenshots/m-question-explanation.webp) |
| 首頁與底部導覽 | 題目頁改成分頁 | 詳解分頁 |
| ![](https://htlin222.github.io/mcq-bank/screenshots/m-smear-session.webp) | ![](https://htlin222.github.io/mcq-bank/screenshots/m-smear-graded.webp) | ![](https://htlin222.github.io/mcq-bank/screenshots/m-smear-result.webp) |
| 抹片作答 | 俗名不給分，但講出正解 | 抹片成績 |
| ![](https://htlin222.github.io/mcq-bank/screenshots/m-exam-running.webp) | ![](https://htlin222.github.io/mcq-bank/screenshots/m-due.webp) | ![](https://htlin222.github.io/mcq-bank/screenshots/m-landing.webp) |
| 全真作答 | 今日複習 | 對外頁 |

## 相關頁面

- [簡介 Introduction](Introduction) —— 這些畫面背後的設計決策
- [使用手冊](https://htlin222.github.io/mcq-bank/manual.html) —— 逐章對照的操作說明
- [維運手冊 Maintenance](Maintenance) —— 跨瀏覽器驗證用的同一套 fixture 伺服器
