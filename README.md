# Stygiomedusa

## [0.19.2] - 2026-12-30

### 變更

- 大幅降低背景的 CPU 用量. 有 session 正在寫入時只讀變動的檔案, 不再每 3 秒檢查全部紀錄檔; popup 隱藏與分析視窗最小化時不再查詢, 顯示時才更新.
- 分析視窗開啟時, 有新紀錄後最多每 30 秒自動更新一次. 改變篩選與「重新匯入」仍立即更新.
- 大量紀錄的首次匯入改為分批讀取與寫入, 記憶體用量不再隨紀錄檔的大小增加. popup 隱藏時釋放 WebView 的記憶體.

### 修正

- 更新配額時, 計算每 1% 對應用量的時間不再隨累積的紀錄增加.

## [0.19.1] - 2026-12-30

### 變更

- 配額卡的更新鈕永遠可以點擊, 不再受最小間隔與 429 限制, 未設定時也會顯示. 自動更新的間隔不變.

### 修正

- 新版 Antigravity CLI 變更登入憑證的名稱後, Antigravity 配額不再誤判為未設定.
- Antigravity CLI 逾時後改為暫停 30 分鐘再重試, 不需要重新啟動 app.

## [0.19.0] - 2026-12-17

### 新增

- 新的分析視窗: 顯示 request, session, input, output, cache write, cache read 六個指標與每日 timeline, 在 timeline 上拖曳可選取日期範圍. 可依 source, agent, model, reasoning effort, CLI version, skill 與 tool 交叉篩選, 篩選條件以 chip 顯示. 下方列出 session; 點選後顯示該 session 的用量 (含與不含 subagent, 依 agent 與 model 分開) 與 tool, skill 的次數.
- 分析視窗可以把本機資料匯出成檔案, 也可以匯入匯出檔併入目前的資料. 「重新匯入」立即讀取新的紀錄.

### 變更

- 分析視窗取代原本的用量頁, 活動頁, 時間軸與熱力圖. popup 的「開啟分析」只開啟視窗, 不再帶入 popup 的篩選.
- 用量與活動改由新的 ingest 讀取: 每個紀錄檔只讀一次, 同時產生用量, 活動與分析資料. popup 的用量與活動數字不變.
- 本機資料庫保存 Claude Code 的 session 標題, 以及 Claude Code, Codex 與 Antigravity 的 project 完整路徑, 用來在分析視窗辨識 session. 仍不保存 prompt, tool 的輸入與輸出.
- 第一次啟動新版時會重讀所有紀錄檔, 為既有紀錄補上新的欄位.

### 修正

- 價格表載入前讀到的紀錄, 在價格表可用後自動補上金額.
- `claude -p --output-format stream-json` 的串流分在兩次讀取時, 不再遺失後半的用量.

### 內部調整

- tokscale 只用於估價, 不再解析紀錄檔. 移除 ECharts 依賴.
- 移除多機同步的資料基礎 (device 身分, origin, seq, 簽章) 與 ed25519-dalek, postcard 依賴. 資料庫升級時重建用量, 活動與 quota 樣本表.

## [0.18.2] - 2026-12-15

### 內部調整

- 升級 tokscale 到 v4.26.0.
- 更新 cross-spawn, minimatch 與 cookie, 修正 Dependabot alert.

## [0.18.1] - 2026-11-22

### 修正

- Codex 的圖示改用 OpenAI logo.

## [0.18.0] - 2026-11-22

### 新增

- 支援 Antigravity 用量統計: Antigravity CLI, IDE Extension 與 IDE 的 token 用量合併為 "Antigravity", 出現在用量頁, 分析視窗與熱力圖. IDE 的用量透過本機 language server 同步, 用量頁顯示上次同步的時間或失敗原因.
- 支援 Antigravity quota: 以 `agy` CLI 讀取各 model group 的配額, 顯示在 popup, widget 與史萊姆, 並提供 pace 與每 10% quota 的用量估計. 找不到 `agy` 時顯示安裝提示.
- popup 配額卡可以拖曳調整順序, 順序保存在設定中.

### 變更

- popup 高度固定為工作區高度的 75%, 不再隨內容變動; 內容在 popup 內捲動, 更新提示與分頁列固定在頂部.
- popup 配額卡在寬度足夠時以瀑布流分兩欄排列, 每張卡保有自己的高度.
- Antigravity 的所有 model group 在 popup 合成一張卡, 每個 group 一段.
- 更新 Claude, Codex 與 Antigravity 的圖示.

## [0.17.0] - 2026-11-21

### 變更

- 用量與活動的 profile 篩選改為依帳號: 不同 Claude 資料夾登入同一個帳號時合併成一項. Claude 紀錄的帳號優先取 transcript 記錄的帳號, 沒有時用該資料夾目前登入的帳號; 帳號 ID 只保存 hash.
- profile 篩選也套用到 Codex 紀錄 (依 Codex 登入的帳號); 先前 Codex 紀錄不受 profile 篩選影響.
- 分析視窗保存的篩選條件重設一次.

### 內部調整

- 升級 tokscale 到 v4.23.0. Claude 與 Codex 的 message key 不變, 既有紀錄不會重複計算.
- 更新 Tauri 到 2.12.7 (plugin: autostart 2.7, single-instance 2.5, dialog 2.8.4), Vue 3.5.45, Vite 8.3.8 與其他相容版本的依賴.
- 資料庫為日後的多機同步加上 device 身分, 每筆紀錄的來源, 序號, 簽章與帳號 hash. 目前沒有網路同步, 資料仍只存在本機. 第一次啟動新版時會重讀所有 transcript 並整理資料庫.

## [0.16.0] - 2026-11-11

### 新增

- popup 配額卡的每個視窗下方顯示 "每 10% ≈ N tokens · $X (±誤差)": 依最近已完成的週期, 估計每 10% quota 對應的本機 token 與 API 等價金額. 至少需要 3 個完整週期. 沒有本機紀錄的週期 (例如在其他裝置或網頁版使用) 不採用. 滑鼠移到這一行上, 顯示採用的週期數與說明.
- "價格" 分頁的 "快取寫入" 欄下方顯示 1 小時 TTL 的單價.

### 變更

- "更新價格" 改為以新的價格表重算所有紀錄的金額; 查不到價格的紀錄保留原本的金額. 之後的掃描也使用同一份價格表.
- Claude Code 的 model 別名 (例如 `opus`, `haiku`) 一律視為價格未知, 不再以模糊比對猜價格; 先前猜出的金額會清除.

### 修正

- Claude 的 1 小時快取寫入原本以 5 分鐘的單價計價, API 等價金額少算約 8%; 改依 1 小時的單價計價.
- Codex 超過 272K context 的 request 改依 long-context 單價計價.

### 內部調整

- 升級 tokscale 到 v4.21.0.
- 用量資料庫的 session 與 project 改存在獨立的表, 資料庫約縮小四成. 第一次啟動新版時會花約 1 秒整理資料庫.
- quota 歷史樣本只保留 pace 評估需要的範圍 (至少 56 天).

## [0.15.0] - 2026-11-10

### 變更

- 史萊姆沒有開啟置頂時, 改為停在所有視窗的最後面, 不再壓住其他視窗: hover 離開後, 在設定中關閉置頂時, 以及啟動時. hover 期間仍暫時置頂, callout 顯示在最前面.

## [0.14.0] - 2026-11-10

### 新增

- 顯示 Claude 的 Fable 週限額 "7d Fable": popup 的 Claude 配額卡多一列 (已用與剩餘百分比, 重置時間, pace 與曲線), 工作列 widget 的 tooltip 與史萊姆的 callout 也多一列. 帳號沒有 Fable 限額時不顯示. widget 的 bar 與史萊姆珠子的弧維持只顯示 5h 與 7d.
- 史萊姆的 Claude 珠子在有 Fable 週限額時改成 Fable 版面: 圖示縮到左上角, 右邊是 5h, 7d, 7d Fable 三條直 bar, 各自從下往上注入果凍液. 液面高度依顯示模式為已用或剩餘, 顏色依門檻; hover 時液面晃動. 史萊姆分頁新增 "珠子顯示 7d Fable" 開關 (預設開啟); 關閉時回到左右兩條弧. 開關只影響珠子, callout 仍列出 Fable.

### 修正

- 史萊姆沒有開啟置頂時, hover 出現的 callout 被其他視窗蓋住; hover 期間史萊姆改為暫時置頂, 離開後回到設定的層級.

## [0.13.0] - 2026-11-10

### 新增

- "價格" 分頁的 "Model 單價" 新增價格目錄: 以 "已使用", "Claude", "OpenAI", "Gemini", "Grok" 切換. 目錄列出各廠商自己 API 的 model 與單價, 沒有用過的 model 也能查看; 搜尋欄依 model id 篩選. 滑鼠移到 model 名稱上, 顯示價格來源與對到的價格表項目.

### 內部調整

- 升級 zip 到 9, tauri-plugin-updater 到 2.14.1, rustls 到 0.23.46, minimatch 到 11, 修正 Dependabot 回報的安全性問題.

## [0.12.0] - 2026-10-31

### 新增

- popup 新增 "價格" 分頁 (#3): 以表格列出每個用過的 model 的累計用量, 以及輸入, 輸出, 快取讀取, 快取寫入的單價 (每 100 萬 token 的美元價格) 與金額未知的筆數; 點欄位標題可切換排序. 上方顯示 LiteLLM, OpenRouter, models.dev 三個價格來源的更新時間. "更新價格" 重新取得價格表 (1 小時內下載過的來源不重新下載), 並補上金額未知的紀錄; 已知的金額不變. 之後新增的紀錄也使用更新後的價格表補上未知金額.
- 夥伴包可以包含圖片: 製作工具包打包時, 把 `animation.json` 引用的 `images/` 中的圖片放進夥伴包; 沒有引用的圖片不放入.

### 變更

- 夥伴包大小上限從 10 MB 提高到 30 MB, 解開後的上限從 20 MB 提高到 60 MB.

### 修正

- 切換夥伴時, 退場中的夥伴 hover 探出停在退場開始時的位置, 不再隨滑鼠進出移動.

## [0.11.4] - 2026-10-19

### 新增

- Claude 或 Codex 找不到登入憑證 ("未設定") 時, popup 配額卡與工作列 widget tooltip 顯示安裝與登入的引導: Claude 請安裝 Claude Code CLI 並執行 `claude` 登入; Codex 請安裝 Codex CLI 並執行 `codex` 以 ChatGPT 帳號登入. Codex 只以 API key 登入時也會顯示. 史萊姆的 callout 仍只顯示 "未設定".

### 修正

- 設定頁 "設定 Claude 資料夾" 有很長的路徑時, 每列的 "移除" 按鈕被擠出畫面, 無法移除資料夾. 現在 "移除" 按鈕在每列最前面, 路徑完整換行顯示. 史萊姆分頁的夥伴清單也改為相同的版面.

## [0.11.3] - 2026-10-18

### 新增

- 製作工具包新增 `npm run unpack -- <.companion 檔> <資料夾> [--force]`: 從夥伴包還原 `companion.json`, `animation.json` 與 `state-machine.json`, 還原後再打包得到相同的夥伴包. 資料夾已有這些檔或 `companion.lottie` 時不寫入並列出它們; 加 `--force` 才覆寫.

### 變更

- 匯入大型夥伴包時史萊姆不再卡住. 匯入中 "匯入夥伴包" 按鈕停用, 旁邊依序顯示 "解開中", "驗證中", "安裝中".
  - 夥伴包只在匯入時完整驗證一次. 之後檔案沒有改變就不重新驗證, 換夥伴與輪替更快.
  - 讀取與驗證夥伴包不在主執行緒進行, 換夥伴與右鍵選單的 "下一個夥伴" 時史萊姆照常移動與回應 hover.
- 製作工具包的打包輸出固定: 內容沒有改變時, 重新打包的 `.companion` 完全相同, git 不會顯示變更.
- [stygiomedusa-companions](https://github.com/seanmars/stygiomedusa-companions) 的夥伴資料夾中產生的 `companion/` 不再進版本控制, repo 只保存產生腳本與 `.companion`. clone 後以產生腳本重新產生, 或以 `npm run unpack` 從夥伴包還原; 手動編輯 `companion/` 後要重新打包才會保存.

## [0.11.2] - 2026-10-18

### 新增

- 夥伴輪替群組: 在史萊姆分頁的 "夥伴" 卡片按 "新增群組", 勾選已安裝的夥伴包, 再從 "夥伴" 選單選擇 "輪替: " 開頭的群組. 夥伴會在 "輪替間隔" 的範圍內隨機等待 (預設 5 到 30 分鐘, 所有群組共用, 可設 1 到 1440 分鐘), 再換成另一隻.
  - hover 或拖曳中不換夥伴, 結束後才換. 只在夥伴看得到時計時. 重新啟動後顯示上次的夥伴.
  - 群組中可用的夥伴有 2 隻以上時, 史萊姆的右鍵選單多一個 "下一個夥伴".
  - 群組介面顯示每隻夥伴是否可用與原因. 無法載入的夥伴不會被選到; 可用的夥伴少於 2 隻時不輪替.
- 夥伴包可以有自己的出場與退場: state machine 宣告 Event input `enter` 與 `exit` (宣告 `exit` 時要有 `exited` state) 後, 換夥伴, 從無加入, 改為無與移除時, 由夥伴包在原地播放退場與出場. 既有的夥伴包不需要修改.

### 變更

- 史萊姆分頁新增橫跨兩欄的 "夥伴" 卡片. 夥伴選單, "匯入夥伴包" 與移除從 "外觀" 分組移到這裡. 升級前選擇的夥伴包維持不變.
- 換夥伴時, 原本的夥伴先消失, 下一隻才出現, 兩隻不會同時出現. 沒有出場與退場的夥伴之間以淡出淡入切換; 從無加入與改為無時仍是探出與縮回. 切換中開始拖曳時, 夥伴立即縮回.
- 製作工具包不再包含範本夥伴. 範本 "麻糬" 改為 [stygiomedusa-companions](https://github.com/seanmars/stygiomedusa-companions) 中的一般夥伴 `mochi/`, 新夥伴由 skill 依製作文件產生. 驗證會檢查出場與退場的規則.

## [0.11.1] - 2026-10-16

### 新增

- 夥伴包的製作工具包新增 skill `stygio-companion`: 在 [stygiomedusa-companions](https://github.com/seanmars/stygiomedusa-companions) 中開啟 Claude Code 等 AI 工具, 描述想要的夥伴, AI 會依 app 的規則產生, 驗證, 預覽並打包. 製作的細節從工具包的 README 移到 skill 的文件.

### 變更

- 點擊史萊姆本體, callout 與夥伴不再開啟 popup. 要開啟 popup, 請點擊齒輪 (開啟設定分頁), 使用右鍵選單, 或點擊 tray 與工作列 widget.

## [0.11.0] - 2026-10-16

### 變更

- 夥伴的位置改為依史萊姆停的位置決定, 停在上緣靠近右上角時不再突然跳到鏈的另一端:
  - 停在左邊或右邊時, 夥伴在鏈的上方.
  - 停在上緣或下緣時, 夥伴往螢幕中間: 鏈在螢幕左半邊 (含正中間) 時在鏈的右方, 在右半邊時在鏈的左方.
  - 史萊姆停在角落 (橫跨兩條邊) 時, 左上角在上緣鏈的右方, 右上角在上緣鏈的左方, 右下角在右邊鏈的上方, 左下角在左邊鏈的上方.
- 夥伴包不畫齒輪時, 史萊姆原本的齒輪改從夥伴的另一端長出, 不再與夥伴擠在同一端.
- 夥伴包的 state machine 必須宣告新的 `along` input (String), app 以它告訴夥伴包沿邊從鏈往夥伴的方向 (`up`, `left`, `right`). 沒有宣告 `along` 的夥伴包會無法載入, 史萊姆分頁顯示原因; 請以新版製作工具包重新產生後匯入.
  - 製作工具包的預覽改為上下緣各預覽兩個方向, 範本已宣告 `along`.

## [0.10.0] - 2026-10-15

### 新增

- 史萊姆可以加上夥伴: 在史萊姆分頁的 "外觀" 分組按 "匯入夥伴包", 選擇 `.companion` 檔, 再從 "夥伴" 選單選擇. 夥伴躲在史萊姆鏈端旁的螢幕邊緣外, 游標停留時探出; 點擊夥伴與點擊史萊姆相同.
  - 夥伴包只包含外觀與動作, 不能執行程式碼. 匯入時檢查夥伴包, 不通過時列出原因.
  - 匯入 id 相同的夥伴包時, 詢問是否取代. 已安裝的夥伴包可以移除. 選擇的夥伴包無法載入時, 史萊姆分頁顯示原因.
  - 夥伴包的製作工具包 (範本, 驗證, 打包與預覽) 在 [stygiomedusa-companions](https://github.com/seanmars/stygiomedusa-companions).
- 設定頁新增 "動態效果", 可選 "一律開啟" (預設) 或 "跟隨 Windows". 選 "跟隨 Windows" 時, Windows 關閉 "動畫效果" 會減少史萊姆, 夥伴與視窗的動態. 切換後立即生效.

### 變更

- 史萊姆與視窗預設不再跟隨 Windows 的 "動畫效果", 升級後動態一律開啟. 要減少動態時, 把 "動態效果" 改為 "跟隨 Windows".

### 內部調整

- Release 建置改為還原 main 上預先編譯的 Rust 依賴, 縮短建置時間.

## [0.9.0] - 2026-10-15

### 新增

- 設定頁的 "自動檢查頻率" 新增 "永不". 選擇後不再自動檢查更新, 啟動時也不檢查, 仍可手動檢查. 之後改回其他頻率時, 一分鐘內檢查一次.

### 修正

- 保存的設定中只要有一個欄位無法讀取 (例如降版後讀到新版的值), 整份設定就會回到預設值並被覆蓋. 現在只有該欄位使用預設值, 其他設定保留.

## [0.8.0] - 2026-10-14

### 變更

- 史萊姆不再是實驗功能: 移除 "實驗" 分頁, 史萊姆的開關與設定改放在設定之前的 "史萊姆" 分頁, 開關改名為 "顯示史萊姆". 升級後史萊姆的開關與所有設定維持原狀.
- 史萊姆關閉時, 史萊姆分頁的其他設定保持顯示但無法修改, 值保留, 與 "顯示工作列 widget" 相同.

### 修正

- 在 popup 中開啟史萊姆時, 史萊姆出現的同時 popup 會關閉. 現在史萊姆出現時不會取得焦點, popup 維持開啟.

## [0.7.1] - 2026-10-07

### 新增

- 史萊姆的 callout 顯示期間會不定時出現特效: 上緣冒泡破掉濺出水珠, 小果凍在上緣越彈越高, 水珠沿側邊流下並接成下緣的滴落. 彈出時從外框濺出水珠, 箭頭兩側有連到史萊姆的下垂細絲, 收回時斷成水珠落下. 特效會避開珠子與齒輪, 也不會在視窗邊緣被切掉.

### 變更

- 史萊姆的 callout 彈出時, 文字與 bar 直接等比放大到定位就固定, 不必等果凍晃動結束才能閱讀.
- 史萊姆的 callout 外框更像史萊姆: 圓角加大, 邊緣持續不規則地蠕動; 彈出與收回改為像液體從箭頭流出與流回, 各部分各自回彈.
- 史萊姆 callout 下緣的滴落會先拉出長絲, 絲越拉越細, 斷開後才落下.

### 修正

- 從史萊姆本體移向 callout 時, 經過兩者之間的空隙就會收回 callout. 現在空隙算在史萊姆上, callout 顯示中游標離開約 0.25 秒內回來也會維持顯示.

### 內部調整

- 升級 Tauri 到 2.12, motion 到 14 與前端開發工具.

## [0.7.0] - 2026-10-06

### 新增

- 設定頁的 "工作列 widget" 分組新增 "顯示工作列 widget" 開關, 預設開啟. 關閉時所有螢幕的 widget 移除, 其他 widget 設定保持顯示但無法修改, 值保留; 關閉期間螢幕插拔或 Explorer 重新啟動也不會讓 widget 重新出現.
- 設定頁新增 "Popup" 分組, 可以設定 popup 配額 bar 的顯示模式 (已用或剩餘), 不受 widget 開關影響.
- 實驗分頁的 "史萊姆" 分組新增要顯示的 agent, Claude profile (單一 profile 或 "全部 (並列)") 與顯示模式. 史萊姆的 callout 也依它自己的顯示模式.

### 變更

- Popup, 工作列 widget 與史萊姆的顯示模式各自獨立; 史萊姆要顯示的來源不再跟著 widget. 顏色門檻仍由三者共用.
- 升級時 popup 與史萊姆沿用原本 widget 的顯示模式, 史萊姆沿用 widget 的 agent 與 Claude profile, 升級後畫面與升級前相同.

## [0.6.1] - 2026-10-06

### 新增

- Popup 每張配額卡右上方新增更新鈕, 只更新該卡的來源. 同一來源 30 秒內 (或 429 退避期間) 按鈕停用.

### 變更

- 按下更新鈕時, 若 access token 已過期或被拒, 會以 refresh token 換新並寫回 CLI 的 `.credentials.json` / `auth.json` (只改 token 欄位, 其他欄位保留; CLI 在期間已自行更新時以 CLI 為準), 不必重新開啟 CLI 就能從 "過期" 恢復. 定時更新與開啟 popup 時的更新仍維持只讀, 不會 refresh token.

## [0.6.0] - 2026-10-03

### 新增

- 實驗功能 "史萊姆": 貼在螢幕邊緣的果凍質感浮動元件, 不必開啟 popup 就能看到勾選 agent 的 5h/7d 配額. 在新增的 "實驗" 分頁開啟, 預設關閉.
  - 每個來源一顆珠子 (來源與工作列 widget 相同), 中間是 agent 圖示, 左右兩條弧分別是 5h 與 7d, 下方顯示 5h 百分比 (沒有 5h 時改顯示 7d); 弧的長度依顯示模式, 顏色依門檻.
  - 游標停留時長出齒輪與 callout, callout 列出每顆珠子的 5h/7d bar, 百分比與重置時間. 左鍵點擊開關 popup, 點擊齒輪開啟設定分頁, 右鍵選單與工作列 widget 相同.
  - 按住 Ctrl 以左鍵拖曳, 可沿所在螢幕工作區的四邊滑動並停在角落, 位置在重新啟動後還原. 所在螢幕未連接時暫時顯示在主螢幕.
  - 可設定置頂 (所在螢幕有全螢幕 app 時退到它的下方), 所在螢幕, 色調 (顏色與不透明度, 預設黑色 100%), 文字大小 (80% 到 200%) 與文字描邊.
  - Windows 關閉 "動畫效果" 時不做彈跳, 蠕動與滴落等動態, 只以淡入淡出呈現.

### 變更

- 統一 UI 用詞與格式: 視窗標籤一律為 5h/7d, reset 一律稱為 "重置"; 時間長度寫成 "x 小時 y 分", "x 天 y 小時"; 日期月日補零並寫成 "週五"; 已用/剩餘與重置倒數分欄對齊.
- Popup, callout 與工作列 widget tooltip 的狀態文字統一為 "過期", "暫時失敗", "配額暫不可用".
- 設定頁用詞改為 "配額", "Claude 資料夾", "置頂", "全部 (並列)" 等, 與其他畫面一致.
- Popup 的更新提示只顯示新版本號與 "安裝" 按鈕, 不再顯示 release notes, popup 不會因 release notes 過長而變高.

### 修正

- Popup 配額卡的 bar 改為依顯示模式代表已用或剩餘, 與工作列 widget 一致; 先前一律以已用填滿.
- 百分比一律四捨五入; 先前工作列 widget 在 x.5 時可能與 popup 差 1.

### 效能

- 用量, 活動與 Claude profile 等 SQLite 查詢改在背景執行緒執行, 不再阻塞主執行緒.

### 內部調整

- 移除未使用的 opener, process 與前端 updater plugin, 以及對應的權限.
- 重構設定變更監聽, tray 與史萊姆的選單, popup 分頁與設定表單等共用邏輯.

## [0.5.0] - 2026-10-01

### 新增

- 設定頁的 "更新" 區塊新增 "自動檢查頻率", 可選 15 分鐘, 30 分鐘, 1 小時, 3 小時, 6 小時或 12 小時, 預設 6 小時.

### 變更

- 自動檢查更新由固定每 24 小時一次改為依設定的頻率執行. 調短頻率後一分鐘內生效, 手動檢查也會計入上次檢查時間. 啟動時檢查一次的行為不變.
- 讀到不合法的檢查頻率 (例如降版後) 時改用預設值, 不影響其他設定.

## [0.4.0] - 2026-09-29

### 新增

- 支援多個 Claude 設定目錄 (對應 `CLAUDE_CONFIG_DIR`, 例如不同帳號). 在設定頁的 "設定 Claude 資料夾" 以資料夾選擇器加入, 每個目錄是一個 profile, 以目錄名稱顯示, 名稱重複時加上 `-2`, `-3` 後綴. 首次啟動時自動加入當下的 `CLAUDE_CONFIG_DIR` (未設定時為 `~/.claude`).
- 每個 profile 各自讀取 `.credentials.json` 擷取 quota, 狀態, 請求間隔與重試退避都分開計算. Popup 每個 profile 一張 quota 卡; 工作列 widget 可以只顯示其中一個 profile, 或選 "全部 (並列)" 並列全部.
- 用量, 時間軸, 熱力圖與活動統計新增 Claude profile 篩選, 只篩選 Claude 的資料, Codex 不受影響. 分析視窗會帶入並還原這個篩選.

### 變更

- tokscale 改為逐一掃描各個 Claude 目錄, 用量與活動紀錄會記下所屬的 profile. 升級前的資料在下次重新掃描時補上 profile, 來源檔已被清除的資料歸為 "未分類".
- 移除的 Claude 目錄只停止讀取, 已保存的資料仍可篩選.
- 升級前的 quota 樣本移到預設 profile.

### 修正

- Popup 開啟自己的對話方塊 (例如資料夾選擇器) 時, 不再因失去焦點而關閉.
- 分析視窗的時間軸明確標示合併後的 "其他" 系列; model 數量超過調色盤時改為顯示錯誤訊息, 不再讓不同 model 共用顏色或讓圖表直接消失.
- Popup 與分析視窗初始化時, 每個事件監聽建立後立刻登記, 後續步驟失敗時已建立的監聽仍會正確取消.

### 效能

- 匯入本機用量時略過內容沒有變動的 message, 不再重複寫入 SQLite.

### 內部調整

- 重構用量, 工作列 widget, app core 與前端, 抽出共用的日期, 時間戳記, key, 憑證檢查, 視窗與查詢 helper, 並移除執行不到的分支.

## [0.3.1] - 2026-09-28

### 新增

- Popup 分頁列左側顯示 app 圖示.

## [0.3.0] - 2026-09-28

### 新增

- 設定頁新增 "視窗外觀", 可分別調整 "背景" 與 "卡片" 兩層的顏色與不透明度. 顏色以圓形色輪搭配亮度滑桿選取, 拖曳時即時預覽, 放開後才儲存; 未自訂顏色時跟隨主題, 兩層預設不透明度都是 80%.

### 變更

- Popup 與分析視窗改為真正透明的視窗, 不套用 DWM 材質效果, 也不受系統 "透明效果" 開關影響. 兩個視窗與深淺色主題共用同一組外觀設定.

## [0.2.0] - 2026-09-25

### 新增

- 分析視窗: 從 popup 用量或活動分頁的 "開啟分析" 開啟, 並帶入目前的篩選.
  - 用量頁新增時間軸, 依 model 分系列堆疊 (前 6 名各自一個系列, 其餘合併為 "其他"), 預設以 API 等價金額呈現, 可切換為 token.
  - 本週, 本月與全部區間另外顯示星期 x 小時的使用時段熱力圖.
  - 頁面與篩選在視窗關閉或 app 重新啟動後保留.
- 用量與活動新增 "全部" 區間.
- Quota bar 與用量曲線依警告/危險門檻上色 (與工作列 widget 相同); 滑鼠停留在曲線上時顯示該點的時間與已用百分比.
- 排行預設只顯示前 10 名, 可切換 "顯示全部"; 切換分頁時保留篩選.

### 變更

- Popup 改用跟隨系統深淺色的自訂高對比主題, Claude 與 Codex 各有識別色.
- Popup 寬度由 360 加寬為 720, 設定頁改為兩欄版面.
- Popup 高度依內容調整 (取各分頁中最高者), 開啟期間只增不減, 上限為所在螢幕的工作區; 並依目標螢幕的 DPI 縮放定位.
- 更新 app 圖示.

## [0.1.1] - 2026-09-25

首次公開發布.

### 新增

- 系統匣常駐: 左鍵開關 popup, 右鍵選單有 "立即更新", "設定" 與 "結束"; 同時只允許執行一個 app.
- Claude Code 與 Codex 訂閱的 5h 與 7d quota 監控.
  - 只讀取 `~/.claude/.credentials.json` 與 `~/.codex/auth.json` (或 `CODEX_HOME/auth.json`), 不會寫入或 refresh token; token 過期時顯示 "過期", 重新使用對應的 CLI 後就會恢復.
  - 同一個 agent 的 usage 請求至少間隔 30 秒.
  - 每次成功讀數都保存到 app data 目錄的 SQLite.
- Popup quota 卡: 顯示已用/剩餘百分比, 重置時間, pace 與 ETA, 以及目前週期的用量曲線.
- Pace 預測, 套用在 popup 與工作列 widget 的 tooltip:
  - Historical: 依自己的歷史用量曲線預測, 資料不足時暫用 Linear (預設).
  - Linear: 假設整個週期平均使用.
  - Off: 不顯示.
- 工作列 widget: 以原生 Win32 繪製, 在工作列上以 mini bar 顯示各 agent 的 5h/7d quota, 滑鼠停留時顯示百分比, 重置時間與 pace.
  - 可設定顯示的 agent, 顯示已用或剩餘, 位置 (左, 中, 右) 與手動偏移.
  - 可勾選多個螢幕, 每條工作列各顯示一個並依該螢幕的縮放排版; 勾選的螢幕都未連接時改顯示在主螢幕.
  - 支援直式工作列 (例如 ExplorerPatcher), 改用縱向排列且不顯示百分比文字.
- 用量分頁: 以 tokscale 解析 `~/.claude` 與 `~/.codex` 的本機 JSONL, 逐筆保存到 SQLite (來源檔被清除後仍保留), 可依區間, client, project, model 查看 token 與 API 等價估算金額. 以 file watcher 監看變動, 並每 30 分鐘重新掃描一次.
- 活動分頁: 從同一批 JSONL 統計 skill, slash command, subagent, tool 與 MCP 的呼叫次數, 可依區間, client, project 篩選.
  - Codex 模型自行讀取 `SKILL.md` 的使用標示為 "推測", 同一個 turn 中同名 skill 只算一次.
  - Claude Code 內建的指令 (例如 `/clear`, `/model`) 不列入.
  - 只保存名稱, 時間, session 與 project, 不保存 tool 的輸入, 輸出或指令參數; 所有資料都只存在本機.
- 設定頁: 工作列 widget 選項, 顏色門檻 (剩餘 %, 預設警告 25%, 危險 10%), pace 模式, 配額更新頻率 (popup 收合與展開時分別設定, 最小 60 秒) 與開機時自動啟動.
- App 內更新: 啟動時與每 24 小時檢查一次新版, 有新版時在 popup 上方顯示版本與 release notes, 按 "安裝" 才會下載, 驗證簽章後安裝並重新啟動. 設定頁可以手動檢查.
- 推送 `v*` tag 時由 GitHub Actions 建置 NSIS 安裝檔, 以 updater 金鑰簽章後連同 `latest.json` 發布到 [stygiomedusa-release](https://github.com/seanmars/stygiomedusa-release).

### 修正

- 修正啟動後第一次開啟 popup 時立刻關閉的問題.
- Tray 圖示收在溢位區時, 從右鍵選單開啟設定改以游標位置定位 popup.

[0.19.2]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.19.2
[0.19.1]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.19.1
[0.19.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.19.0
[0.18.2]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.18.2
[0.18.1]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.18.1
[0.18.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.18.0
[0.17.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.17.0
[0.16.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.16.0
[0.15.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.15.0
[0.14.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.14.0
[0.13.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.13.0
[0.12.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.12.0
[0.11.4]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.11.4
[0.11.3]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.11.3
[0.11.2]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.11.2
[0.11.1]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.11.1
[0.11.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.11.0
[0.10.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.10.0
[0.9.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.9.0
[0.8.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.8.0
[0.7.1]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.7.1
[0.7.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.7.0
[0.6.1]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.6.1
[0.6.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.6.0
[0.5.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.5.0
[0.4.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.4.0
[0.3.1]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.3.1
[0.3.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.3.0
[0.2.0]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.2.0
[0.1.1]: https://github.com/seanmars/stygiomedusa-release/releases/tag/v0.1.1
