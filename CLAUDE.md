# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 專案概況

單一檔案網站 `gta6-settings-guide.html`（「GTA 6 開局攻略集」）：把 Threads 貼文與 YouTube 影片整理成可勾選進度的攻略。沒有 build、lint、測試、套件管理；專案根目錄不是 git repo（git 倉庫在 `deploy/gta6-guide/`，見「發布到 GitHub Pages」）。使用者偏好繁體中文（台灣用語）、先給結論，改程式後要附回歸測試項目。

## 執行與驗證

- 本機預覽：`.claude/launch.json` 的 `gta6-guide`（`python -m http.server 8765 --bind 127.0.0.1`），開 `http://localhost:8765/gta6-settings-guide.html`。不要用 `file://`：相對路徑圖片會載不進預覽。
- 驗證清單：導覽各項計數（設定 0/80、金色武器 0/17、第一章 0/17、主線 0/94，總進度 0 / 208）；全部圖片載入（先把 `img.loading` 設 `eager` 再檢查 `naturalWidth`）；console 無錯誤；用 `resize_window` 模擬 800px 與 390px，確認 `scrollWidth <= innerWidth`（預覽窗格隱藏時 `innerWidth` 會是 0，會誤報溢出）。
- 預覽時 CSS 有 `scroll-behavior:smooth`，用 `window.scrollTo` 檢查位置前先設 `documentElement.style.scrollBehavior='auto'`。

## 架構（單檔內的資料驅動渲染）

HTML 只有各章節的空容器與說明文字，內容由檔尾 `<script>` 內的陣列渲染：

- `DATA`：設定篇四個分類（`#tabs`，每項可勾選）。
- `WEAPONS`（17 張卡，`#weaponList`）：`{id,name,sub,meta,steps:[[標題,說明,影片id,秒]],note,shots,extra}`。截圖用 `STEP_IMG[武器id]={步驟序號(0起算):[檔名或"map:地圖key",說明]}` 內嵌在對應步驟；沒配到步驟的 `shots` 由 `leftover()` 放在「其他畫面」。檔名含 `/` 視為完整路徑，否則走 `F(name)` → `assets/frames/<name>.jpg`。`MAPS` + `mapHtml()` 以 CSS 裁切整頁地圖截圖。
- `CH1`（`#ch1List`，17 項，可勾「已完成」）、`WR`（`#wrList`，摔角手）、`CARS`（`#carList`，車輛與賺錢，YG tech）：`{t,sec,d,q:[[秒,字幕原句]],warn,imgs}`；`WR`/`CARS` 由 `renderGroups(hostId,groups,videoId)` 渲染（無勾選），`CH1` 另有自己的渲染以支援勾選。`▶ 影片` 的秒數要用「實際看到畫面的秒數」，YouTube 描述欄章節時間有時對不上。
- 章節順序（建議觀看順序，DOM 順序須與導覽陣列一致）：設定、`#faq`（不在導覽）、`#tips` 開局十件事、`#moves`、`#community`、`#bychapter` 依章節查、`#wrestle`、`#chapter1`、`#missions`、`#heist` 搶劫教學、`#gtabase`、`#events`、`#quests`、`#weapons`、`#gunloc`、`#hidden`、`#cards`、`#cars`、`#freecars`、`#money`（導覽有「收集」「載具與賺錢」分組標題）。
- 章節標註：只寫來源明確寫出的章節（YouTube 標題、說明欄、字幕、貼文）。Somi 醬標題「第一章必拿 15 把」、見塵標題「第一章必拿 10 把」→ 武器卡 `meta` 的「章節」欄；梅卡梅、阿翊標題沒寫章節。`#bychapter` 是索引，來源沒寫的歸「來源沒寫章節」，不猜。新增含章節資訊的內容時，要同步更新 `#bychapter` 與武器卡章節欄。
- Facebook Reel／社團貼文：登入牆會把畫面蓋成淡灰，字幕很淡；播放到後半可能出現播放錯誤。讀不清楚就只寫標題與讀得到的片段，並明說。導覽有分組標題（陣列中 id 為 `"#"` 的項目，`.ngrp`，≤520px 隱藏）。
- 去重原則：同一件事只在一處寫完整，其他章用連結指過去（`<a href="#cars">`）。登記、追蹤器、出售價值等名詞放在 `#cars` 開頭的「名詞說明」；通用的取樣、簡轉繁、未驗證標籤說明放在頁首「怎麼讀這份攻略」，各章只留取樣間隔。新增內容前先搜尋是否已有同主題。
- 社群內容依主題分章（2026-12 已整合，同主題合併、依主題拆開），皆純靜態 HTML、每則是 `<details class="chap">`（`<span class="no cnum">` 編號要連號）：`#community` 社群小技巧與規則（4 則，第 4 則是兩張標示 AI 內容的作弊碼清單圖，未證實，不抄按鍵）、`#events` 隨機事件與彩蛋（5 則：開局必看、飛機失事、隕石、甘迺迪暗殺、穿越回初代罪惡城市的 PS2 輸入彩蛋）、`#quests` 隱藏任務與永久獎勵（11 則＋獎勵一覽；第 11 則是 9 個永久升級圖卡，只載到 10 張，8 個升級；第 9 則 The Final Flush；第 10 則 11 隻傳奇動物是 AI 標示圖文：外星人事件已合併速通／影片／綁架三來源；第 8 則紅色巨人是 AI 標示的圖文；地獄試煉；第 3 則含 Wanuxi 短片當第二來源；Fadmart 永久生命藥劑＋金色散彈槍與地獄試煉的紅色武器不同，刻意不合併）、`#gunloc` 隱藏與傳奇武器位置（12 則，含 H-AT 火箭筒的露營車入口、K-17 手槍）、`#freecars` 免費與隱藏載具（19 則，第 16 則空中車庫超跑為 AI 標示、第 17 則 5 台稀有車、第 18 則拋光艾維諾重機、第 19 則 NONO 調校漂移圖卡，含免費坦克，含追蹤器、位置圖卡、R32 GT-R、豪宅車庫超跑、電鍍紫摩托與第二章麥拉倫）、`#money` 社群賺錢方法（3 則：倉庫刷錢、ATM 黏彈、無限背包）；Watson Bay 安全屋與「14 組保險箱與門鎖密碼」（葡萄牙文輪播，14 張圖存為 `ig4-safe-01..14`；另有 @ragequit.tv 的 5 組密碼圖當第二來源，新增 Marbelle Hotel 955214）併入 `#hidden`（皆未編號；另有擱淺遊艇的 $2,000,000 手錶保險箱，密碼 731997，兩則 Threads 並列）；`#moves` 開頭有「按鍵速查表」依功能整合各來源（PS5）、`#heist` 搶劫教學（9 則，第 7 則是 @lady_yang_yung 的無風險搶銀行，第 8 則是 @game_tom777 的第三章完美劫案，第 9 則是 @plus16888 的第三章完美結局）。Threads 圖片輪播的原圖要點進圖才有高解析，預覽窗格內只取得 320px 縮圖時要在文中註明無法辨識位置，不要編造。受限的 Threads 貼文（顯示「此內容並未開放所有人查看」，如 @poke.fp DgOqowWkoPA）不登入、不整理。用 Python 依標題字串切區塊時，標題可能也出現在別則的內文裡（會切錯區塊），先確認標題唯一。第 1、2 則免費痛車的圖在 `assets/posts/`（Threads 只抓得到縮圖，約 210 到 320px），Reel 畫面在 `assets/frames/ez-*`、`zico-*`。`#gtabase` 是 GTABase 互動地圖用法（截圖 `assets/tips/gtabase-map.jpg`）。重排章節可用 Python 以 regex 切 `<section class="tab" id="…">` 區塊再依序拼回，並同步改導覽陣列。
- 讀不到的來源：IG Reel `DgHz6Wfouva` 標示年齡限制、需登入，沒有整理（不要為了讀而登入）。
- IG／FB Reel 讀法：隱藏登入 `[role=dialog]`，直接對 `video` 做 `__seek`；FB 描述的「查看更多」可用 JS 點開取全文（IG 不登入展開不了）。IG 直式影片被覆蓋層壓暗時，建立 `position:fixed` 的 `<canvas>` 以 `drawImage(video)` 疊在最上層再截圖；seek 後先等 `seeked` 事件，再 play 0.5 秒後 pause（直接 play 後馬上 pause 會丟 AbortError）。窗格隱藏時 IG／Threads 影片載不進來。
- Threads 貼文讀法：`get_page_text` 取文字與留言；圖片 URL 要連同原本的查詢字串一起下載（改參數會 403），用 `curl.exe` 存檔；登入視窗不要登入，可用 CSS 隱藏 `[role=dialog]`。
- `MISSIONS`：5 章 94 項任務。
- 進度存在 `localStorage` 的 `gta6-guide-applied-v1`（id → 1）；`allIds` 收集所有可勾選項供計數。**更改 id 會讓舊勾選失效**（武器 id 已換過一次）。
- 導覽列由 JS 依固定順序建立（`[["weapons",…],…]` 陣列，在 `MISSIONS` 渲染之後），新增章節要同步改：HTML `<section id>`、該導覽陣列、頁尾來源清單、首頁 hero 說明文字。
- 圖片放大用單一 `<dialog id="lb">`，任何 `.zoom[data-full]` 按鈕都會觸發。
- 「回到頂端」浮動按鈕 `#toTop`（`.totop`，固定在右下角，捲動超過 600px 才顯示，用 `scroll` 事件切換 `.show`）。預覽窗格隱藏時不會觸發 scroll 事件，驗證時要手動 `dispatchEvent(new Event('scroll'))`。
- 版面：寬度 > 520px 時導覽固定在左側（`.shell` 用 `clamp()` 欄寬），≤ 520px 才改成頂部單列橫向捲動。不要把斷點調回 860px（使用者曾回報導覽被移到上方）。

## 發布到 GitHub Pages

- 線上版：倉庫 `https://github.com/eric112310123/gta6-guide`（分支 `main`），網址 `https://eric112310123.github.io/gta6-guide/`。Pages 從 `main` 分支部署，每次 push 後約 1 到 2 分鐘自動更新（Actions 分頁的 `pages build and deployment` 綠勾）。網址是公開的；使用者所屬團隊曾禁止分享給他人，發布與否由使用者決定，推送前要先問。
- git 倉庫就是 `deploy/gta6-guide/`（含 `.git`），內容是 `index.html`（= 根目錄 `gta6-settings-guide.html` 的複本）加 `assets/`。`deploy/gta6-guide.zip` 是同內容的離線包（用 .NET `ZipArchive` 建，路徑用正斜線）。
- **重新產生 deploy 時絕對不能刪整個資料夾**：`.git` 是隱藏資料夾，`Remove-Item` 會先刪掉它（曾因此弄丟，靠重新 clone 遠端補回）。只做覆蓋：`Copy-Item` 把 `gta6-settings-guide.html` 複製成 `index.html`、`assets\` 同步過去（新增檔案要補上），再重建 zip。
- 發布流程：(1) 同步檔案到 `deploy/gta6-guide/`；(2) `git status` 確認只有預期的變更；(3) `git add -A`、`git commit -m "…"`、`git push`（需使用者同意）；(4) 用 `curl.exe -s -L https://eric112310123.github.io/gta6-guide/?v=<隨機數>` 檢查新章節的 id 是否出現，並對新圖 URL 取得 200。內建瀏覽器可能擋掉 github.io，用 curl 驗證即可。
- 若 `.git` 又不見：`git clone https://github.com/eric112310123/gta6-guide.git <暫存資料夾>`，把裡面的 `.git` 複製回 `deploy/gta6-guide/`，`git status` 就會顯示本機相對遠端的差異。
- 瀏覽器快取：看不到新版時 Ctrl+F5，或網址加 `?v=N`。新增圖片一定要一起 commit，否則線上缺圖。

## 內容與資料流程

- 圖片在 `assets/`：`frames/`（影片截圖 JPG，命名前綴 somi-、meka-、jc-、yg-、ch1-、c1-、wr-、ig-（IG game_tom777 開局必看）、fp-／combat-／lat-（第二批 IG）、fb3g-／fbcar-／sg36-／wanuxi-／fad-／evade-（第二批 FB Reel）、sol-／tom-／nox-／nox4-／tip11-／bike2-／bull-／tracker-／hell-／donny-／jinx-／ghost-／mario-／furry-／rv-（第三批 Threads／FB／IG）、alien-、heist-、ez-、zico-、ig8-（第九批：ua 永久升級、gg 空中車庫、nono 調校、rl 重機、wl 稀有車）、ig7-／th7-（第八批：fm／la／ff／mg／tk、mm／wt）、ig6-（第七批 sy 海牛汽車旅館）、ig5-／th5-（第六批 IG Reel／Threads 影片：jw／dj／xt、pl）、ig4-（第四批 IG Reel／貼文：wx／yg／rpg／r32／k17／redhulk／cheat／tom／ez／safe；IG 輪播貼文要逐張讀：用 canvas 把目前那張 `img` 畫到最上層再截圖，按「下一步」換張））。截圖前必須確認瀏覽器窗格是「顯示」狀態（`tabs_context` 不再說 hidden、`innerWidth` 不為 0），窗格隱藏時截圖會停在舊畫面，取到的圖會與字幕對不上、`maps/`、`sniper/`、`cards/`、`tips/`。影片截圖版權屬原作者，頁尾已註明。
- 讀 YouTube 影片的做法：在內建瀏覽器開影片，等廣告播完（不跳過），暫停 `video`，注入 `window.__seek(t)`（跳到 t、播 0.7 到 0.9 秒、暫停），再用 `computer zoom` 截圖播放器區塊。戲院模式播放器約 640×360；把 `#movie_player` 與 `video` 用 CSS 固定成 1024×576 並隱藏其他元素，可取得 800×450 的清楚畫面。描述欄章節可由 `window.ytInitialPlayerResponse.videoDetails.shortDescription` 取得；字幕 API 取不到，只能讀畫面燒錄字幕。
- 截圖以 PowerShell + `System.Drawing` 把 PNG 轉 JPG（品質 82 到 84）存入 `assets/frames/`。檔名對應只依取樣秒數時，存檔後用 Read 看一眼確認內容，不要憑猜測命名。
- 內容原則：只寫讀得到的字幕與畫面；沒取樣到的寫「影片沒取樣到」；留言說法標「留言說法・未驗證」；不編造座標（來源沒有座標，改用地圖截圖）。各影片衝突（如 KZ-59 位置）並列並請使用者以實際為準。字幕 `q` 要附秒數，`▶ 影片` 連結用 `https://youtu.be/<id>?t=<秒>`。
- 來源影片 id：Somi 醬 `lvZveGgR0tQ`、玫玫物語 `-xLXo_dnax4`（第一章防漏）、梅卡梅 `tXsAMlrkDTo`、見塵 `ACiUCjoH91o`、阿翊 `HbwzIGnaU7c` / `bk07Th-bXSk`、YG tech `472k7Y0ttoA`（車輛與賺錢，仍只有章節標題）、摔角手 `3ko7ycLUULk`。
