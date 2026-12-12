# 更新記錄 CHANGELOG

> 瑞士義大利旅遊行程 2026（12晚14天）離線可安裝 PWA。
> 版本以 `sw.js` 的快取編號為準（`travel-itinerary-vNN`），每次改版 +1；使用者重開會跳「🔄 有新版本行程」橫幅。
> 發版提醒：每次改 `index.html`／地圖 HTML 後，記得把 `sw.js` 的 `CACHE_NAME` 編號 +1。

- 2026-12-13 · v42（安裝圖示換新：署名 RIDGELINE 放大到 8%、主圖大小統一；push 上線，GitHub Pages）：
  - **換了**：icon-192／512／maskable-512、apple-touch-icon（`sync_app_icons.py` 依畫面比對換成新正式檔）、favicon.svg／icon.svg（內嵌 128px 去字圖換新）。正式檔＝`02_安裝icon_其他家族/swissitaly/`，舊版備份在同層 `_backup_署名8統一大小前_20261213/`。本支沒有分享卡。
  - **sw**：travel-itinerary-v41 → v42。行程內容沒動。

- 2026-12-12 · v41（開場畫面 D 專屬插畫版，每次開啟都出現；push 上線，GitHub Pages）：
  - **為什麼**：老闆 2026-12-12「日常、健康、旅遊、商務都可以」放開場，且每次開啟都要。用開場母版 `04_管理工具\08_開場畫面母版` D 版（`configs/301.json`、`d/301.css`；`python inject.py 301` 注入 index.html 兩區塊）。
  - **畫面**：主圖 `splash-art.webp`（GPT 義大利湖區＋瑞士雪山、九重葛；828×1242、116KB）；題字＝藍底義式明信片「SVIZZERA · ITALIA／瑞士義大利／旅遊行程／2026 · 12 晚 14 天」＋紅色 2026 郵戳，中文系統宋體、英文 Satoshi（本支 vendor）；底部 RIDGELINE。深色照 App 手動深淺（localStorage theme）或系統，深色開場底＝`#1C1A18`。
  - **改了**：index.html（只多開場兩區塊）、sw.js（v41、預先快取加 splash-art.webp）、新增 splash-art.webp。行程內容沒動。
  - **驗證**：開場測試 14/14；`_tools/ui_tests.mjs` 84/0；品牌檢核 0 FAIL（5 WARN 皆原有：無 brand.config.json、未上架母網站、slug）。

- 2026-12-11 · v40（安裝圖示換 GPT 插畫光影版；push 上線，GitHub Pages）：
  - **為什麼**：老闆 2026-12-11 核准旅遊系列改用 GPT 插畫 icon（品牌規範 v6 第六節通則）。本支原本是「沿用自帶 icon」的例外，這次一併換成系列一致的新圖：紅色登山小火車，海藍底（旅遊系列 `#3F6C85`）＋上亮下暗光線＋柔和陰影，底部 RIDGELINE＋分隔線。
  - **換了**：icon-192／512／maskable-512、apple-touch-icon、favicon.svg、icon.svg（內嵌圖片的 SVG）。正式檔新建於 `05_品牌資源/03_App圖示_正式檔/02_安裝icon_其他家族/swissitaly/`，產生器 `99_生成腳本與字型/other/GPT插畫_旅遊_20261211/produce_v2.py`。⚠ 本資料夾的 `generate_icons.py` 是舊產生器，不要再跑（會蓋回舊圖）。
  - **sw**：travel-itinerary-v39 → v40。行程內容沒動。品牌檢核 0 FAIL。

- 2026-10-22 · v39（Komoot 風換皮；已 commit 6935308 並 **push 上線**，GitHub Pages）：
  - **為什麼**：老闆 10-21 裁示三系列家族一致——「整體配色、文章質感、UI/UX 都要像 Komoot」，302 旅程記錄 v43 先改完，300／301 跟進。這一版**取代** 10-19 v34 的「護照手帳」方向（護照層 CSS 留在檔案裡，被最後新增的 Komoot 層蓋掉；變數名沿用，所以舊規則自動換色）。
  - **色票**（直接用 Komoot 色值，只用色票不用它的 logo 與名字）：淺色 底 #FAF9F4／卡 #FFFFFF／線 #E0DBCE／墨 #1C1A18／次要字 #5C5852／橄欖綠 #4F6814（按下 #404823）／橘 文字 #A3470A、圖形 #E35F0C（Komoot 原橘 #EE6B17 在紙上只有 2.95:1 對比，照 302 降一階）；深色 底 #1C1A18／卡 #2A2724／線 #3C3833／字 #F5F3EC／次要 #B5AFA5／綠 #9DBF4A／橘 #F0A05A。網址列 theme-color 淺 #FAF9F4／深 #1C1A18。
  - **改了什麼**（只改外觀，行程內容、其他分頁內文、地圖頁、米蘭頁、家族注入區塊都沒動）：①`index.html` 第一個 `</style>` 前新增「2026-10-22 Komoot 風」CSS 層：`:root` 全部換色、**完全平面**（body 無點紋、所有卡片／分頁列／頁首磚／票卡 box-shadow 全拿掉、封面改純色橄欖綠 16px 圓角無內框無漸層、主鈕米白底綠字 700 無立體底邊、住宿郵戳改平面方卡不旋轉、天數改實心綠色 8px 圓角標籤、分組前綴改實心圓點、「必去」改淡橘底 #FCE1D1 橘字不旋轉、國碼不旋轉、每日卡內頁無點紋）；標題類（頁首名、封面標題、日期、分組、區塊標題、h2/h3）字重 700、letter-spacing 0。②字體：**Satoshi** 可變字重（Fontshare ITF FFL，允許自架、**不可裁子集**；43KB）→ `vendor/satoshi/`（自 302 複製，md5 相同，含 LICENSE.txt）；`--round` 指到 Satoshi，中文沿用系統字；PPRound @font-face 與 preload 移除（`vendor/round-ui/` 檔先留著不刪，CSS 已不引用）。③3D 圖→Tabler 線條圖示（Komoot 沒有 3D 貼紙）：12 個分頁膠囊 `<img fluent-3d>` 改 `<svg class="ti"><use href="#ti-…">`（luggage／calendar／aerial-lift／id／shopping-cart／alarm／tool／shoe／car／cloud-rain／sos／kitchen）20px；封面主鈕 book.png→#ti-book；封面 mountain.png 整個 img 刪掉；出發準備票卡 luggage.png→#ti-luggage。`_tools/build_icon_sprite.py` ICONS 加 9 個（luggage、calendar、aerial-lift、id、shopping-cart、alarm、tool、cloud-rain、book）重產 sprite（Tabler 3.49.0，29 個 symbol）。index.html 不再有 `fluent-3d` 字樣（只剩 10-19 的註解）；`vendor/fluent-3d/` 檔先留著不刪。④深色網址列 JS 改 #1C1A18／#FAF9F4。
  - **sw**：travel-itinerary-v38 → v39；預先快取拿掉 14 張 3D 圖與 pp-round.woff2，加入 `./vendor/satoshi/Satoshi-Variable.woff2`。首次載入比 v38 少約 225KB。
  - **驗證**：`node _tools/ui_tests.mjs` 第 14 節改成新設計期望（14.2 主鈕驗 svg.ti #ti-book 不是 img；新增 14.2c 封面底 rgb(79,104,20) 無漸層、主鈕底 rgb(245,243,236) 無陰影；14.3 改驗 Satoshi 以 `document.fonts.load('700 16px Satoshi')` 載入且 6 處 font-family 以 Satoshi 開頭；14.4 改「沒有任何 img[src*=fluent-3d]、封面 3D 山圖已拿掉」；14.5 改 12 個分頁各 1 個 svg.ti 20×20、單列、sticky；14.10 改驗 Satoshi＋頁首山形在快取、舊粉圓／3D 不在；14.13 深色底改 rgb(28,26,24)；11.1 theme-color 改 #1C1A18）→ **PASS 通過 84 項，失敗 0 項**（v38 為 83 項，多 14.2c 一項）。index.html 仍為 CRLF（4854 行、bare LF 0、控制字元 0）。截圖 `_docs/v39_komoot_截圖/`（390／1440 淺色與深色）。
  - 待辦：300 旅遊工具箱同一套換皮；`vendor/round-ui/`、`vendor/fluent-3d/` 與 `_tools/build_round_font.py`／`build_fluent3d.py` 下次清理可移除；CHANGELOG v34 那條「改到頁首／分頁要重跑字型腳本」已不適用（Satoshi 是完整字型）。
- 2026-10-20 · v38（離線要有，但不能擋更新：全家族快取修正補齊；已 commit、**未 push**）：
  - 為什麼：10-19 全家族快取修正（老闆已核准）當時漏了這支。舊 sw 對網頁本身「導覽」已 network-first（3 秒），但地圖頁以外的程式／樣式是先回快取（stale-while-revalidate）；更新提示只在 updatefound 當下跳，錯過一次就一直卡舊版。
  - 修法：sw.js 最前面加 RL_FRESH 區塊（網頁／程式／樣式／資料先拿線上最新，4 秒沒回應或離線才用快取；圖片字型照舊快取）；網頁 `</body>` 前加 RL_UPDATE_OPEN 區塊（打開 10 秒內發現已下載好的新版就直接換，回前景時檢查新版）。母版 `04_管理工具\PWA新鮮度\`（rl_fresh_sw.js、rl_update_open.html），本次用 `04_管理工具\_docs\PWA新鮮度補齊_2026-10-20\_harness\apply_missing.py`（同 apply.py 的二進位讀寫，BOM／CRLF 保留）。
  - 和既有機制：原本「打開時有等待中的新版就直接 SKIP_WAITING」＋「🔄 有新版本行程」橫幅＋controllerchange 重載（有守門）保留。兩邊都會在打開時套用等待中的新版，skipWaiting 重複送無害、reload 各有守門，實測打開後導覽 ≤2。米蘭頁／地圖頁沒有加區塊（沒有註冊 SW），但都在同一個 sw 底下，內容一樣先拿線上最新。
  - 驗證（真 Chrome headless、本機伺服器 8910–8919、模擬手機 390 寬）：`_harness\fresh_test.mjs` 每個網址 14 項全過——①重整第一個畫面就是新內容 ②發新版後第 1 次打開第一個畫面即新版、同一次打開內 SW 換新、打開後導覽 ≤2（不重整兩次） ③使用中才下載好的新版不強制重整、下次打開即新版 ④斷網可開 ⑤舊分頁沒關時另開也在 10 秒內換上新 SW；index.html 與資料夾網址各一輪（28/28）。`_tools/ui_tests.mjs` 83/83（8910–8919 埠暫時副本，跑完已刪）；品牌檢核 `--slug travel0614` 2 FAIL＝B1／B2 icon 未登記（改前就有，屬 05_品牌資源 共用區，本次不碰），D1–D4 PASS。記錄 `04_管理工具\_docs\PWA新鮮度補齊_2026-10-20\301\_work\`。
  - 已 commit，**未 push**（GitHub Pages：push 就上線）。
- 2026-10-20 · v37（文字量調整第二波：頁尾免責收合；已 commit、**未 push**，這支 push 即上線）：依 App文字分層規則 B，頁尾「⚠️ 本行程為個人規劃整理…請依個人狀況調整。」收進一行「⚠ 使用前須知 ›」（原生 `<details class="disc-fold">`，字級 13px 不變、可鍵盤開合、全文仍在 DOM）；© 版權列照常顯示。纜車票券／餐廳購物／旅遊工具三個長頁（10–16 屏）屬個人行程參考用，**本次不動**。驗證：`node _tools/ui_tests.mjs` 83/83；收合預設關閉／Enter 開合／全文在 DOM／360·390 寬不左右滑；截圖 `04_管理工具/_docs/文字量調整_2026-10-20/wave2/301/`。部署前基準：線上 sw.js／index.html 與 HEAD(601c5ba) 逐字相同。sw：travel-itinerary-v36 → v37。
- 2026-10-20 · 返回鍵複查（**App 檔案沒改、sw 不升版**）：10-13 的 `showTab()` 返回鍵仍正確（每日行程＝底層、其他分頁 push、分頁間 replace、重新整理停在原分頁）。10-20 巡檢說「點出發準備後沒有上一頁紀錄」是巡檢腳本的假象（同網址 goto 被 Chrome 當重新整理、保留上一輪 `history.state`，App 停在子分頁，巡檢接著點的是「每日行程」＝回底層）。本 App 沒有自己的彈出層（只有家族注入的 iOS 安裝說明，不動）。`_tools/ui_tests.mjs` 新增第 15 節 4 項（出發準備上一頁回每日行程、多分頁後一次回底層、在分頁重新整理後上一頁仍回每日行程、在每日行程才離開）：改前改後都 83/83（App 本來就對，所以新測試對舊版也過）。乾淨分頁的巡檢：點「出發準備」再按上一頁 → 回到前一個畫面 ✓。
- 2026-10-19 · v36（窄手機版面，**未部署、未 commit**；這支 push 即上線）：依 `04_管理工具\版面檢查\BRIEF_fix.md` ②。`width_check`（360／375／390／412，首頁＋11 個分頁）修前 1 個問題 → 修後 0：旅遊工具匯率換算的兩個幣別下拉在 360 寬伸出螢幕（整頁可左右滑到 367px）→ 兩個 `<select>` 加 `min-width:0`。另修：出發準備清單 51 個勾選項的 `<label>` 是 `display:flex`，含連結／粗體的項目被拆成 3～4 個窄欄（「三峰（Tre Cime）停車預訂 —｜auronzo.info｜早去早回…」各一欄）→ 加一段 CSS 讓這些 label 回到一般段落排版、勾選框掛左邊，內容與勾選功能不動。⑤ 各分頁開頭的說明都只有 1～2 行，未收合。`_tools/ui_tests.mjs` 第 12 節改測 360／375／390／412 四種寬度＋「元件伸出螢幕」檢查，新增 12.cl（勾選項不被拆欄）：改前 74/74 → 改後 79/79；拿 HEAD 版跑新測試會 FAIL 12.360（#tool-to 伸出到 367px）與 12.cl（拆欄 8），確認測試抓得到。
- 2026-10-19 · v34（版面美化「護照手帳」，**未部署、未 commit**；這支 push 即上線）：
  - **為什麼**：UI/UX 評比（`04_管理工具\_docs\App_UIUX評比_2026-10-13\ui_feedback\301.json`）扣分在「首屏先被 12 個分頁格佔據、主鈕被擠下去」「12 格混用彩色 emoji／國旗字母／3D 小圖、時間軸卡又混 emoji」「桌機 hero 下大片空白、分頁字極小」。老闆為三系列（300／301／302）選定方向 B「護照郵戳」，三支共用一套視覺語言。
  - **套件**（全部自帶 vendor、不走 CDN）：jf open 粉圓 v2.1（SIL OFL-1.1；子集 `vendor/round-ui/pp-round.woff2` 95KB、423 字，內部名稱改「PP Round」避開保留名稱 huninn／Varela，`_tools/build_round_font.py`）；Microsoft Fluent Emoji 3D（MIT；14 張 128px PNG 共 173KB，`_tools/build_fluent3d.py`，⚠ SOS 的資料夾名是 `Sos button`）；Tabler Icons 3.49.0（MIT；20 個圖示內嵌 sprite，`_tools/build_icon_sprite.py`）。三者 LICENSE 都在 vendor 各資料夾。**改到頁首／分頁／封面／標題／日期文字要重跑字型腳本。**
  - **改了什麼**：①頁首夕陽大圖→品牌列（深藍山形小磚＋「瑞義行程」＋深色切換／回報鈕，皆線條圖示）；②12 個分頁→單列橫向捲動的小膠囊、同一套 Fluent 3D 圖示、黏在頂端（手機高 61px，原本 4 排約 340px），切換時自動把目前分頁捲進可見範圍；③每日行程頂端「第一次打開？」卡→**護照封面主視覺**（行程名、6/14–6/27、2人、自駕，全是原有資料）＋唯一主鈕（蛋黃立體鈕，文字邏輯不變，改只寫 `.lbl` 不蓋掉圖示）；④新增「住宿郵戳」五枚（策馬特／少女峰區／伊姆斯特／Cortina／米蘭，日期＝原分組標題），點了捲到該分組；出發準備進度改成票卡；⑤每日卡做成手帳頁：天數改虛線郵戳（必去日＝紅色雙線戳、移動日＝灰）、日期粉圓、內頁點格紙＋虛線分隔、「⭐ 必去」改紅色印章字；⑥國旗 emoji→「CH／AT／IT」小戳，🏨／✈️→線條床／飛機，138 個地圖鈕 📍→線條圖釘，42 個提示框 emoji→依原語意對應的線條圖示（燈泡、汽車、時鐘…），更新橫幅 🔄→線條；⑦米紙底＋細點紋、深藍＋郵戳紅 #C2452D＋青綠 #2B7A78；深色＝深藍夜色版（底 #0E1726），網址列顏色 淺 #F6F1E6／深 #0E1726；⑧桌機（≥1000px）：封面＋郵戳兩欄、內容寬 1240、12 分頁一列（1100px 兩列）、每日卡兩欄。行程內容、其他分頁內文、地圖頁、米蘭頁都沒動。頁尾簽名、回報鈕、安裝鈕等家族注入區塊沒改（只用 CSS 改頁首內的回報鈕外觀）。
  - **sw**：travel-itinerary-v33 → v34，預先快取加入字型＋14 張 3D 圖（＋原本漏列的 rl-mark-fitzroy-navy.png）。首次載入多約 300KB（字型 95KB＋3D 173KB＋index +29KB），之後走快取。
  - **驗證**：`node _tools/ui_tests.mjs` 改前 59/59 → 改後 74/74（11.1 深色網址列顏色期望值隨設計改為 #0E1726；新增第 14 節 15 項：封面在首屏且只有一顆主鈕、主鈕改字後圖示還在（含「必去」日）、PPRound 載入且被用到、3D 圖逐張 new Image 載入、12 分頁同一套 3D 且單列 sticky、操作元件／每日卡標頭／地圖鈕／提示框圖示 245 個無 emoji 或國旗字母、線條圖示 195 個都對得到 sprite、郵戳對得到分組且日期相同、點郵戳捲到標題不被分頁列蓋住、新檔都在 SW 快取、只連本機、1440／1100 桌機兩欄無水平捲動、深色對比 ≥4.5）。`品牌檢核.py --slug travel0614`：2 FAIL（B1／B2 icon 未登記，改版前就有，屬 05_品牌資源 共用區，本次不碰）、V1 vendor 授權 PASS。截圖：`04_管理工具\_docs\App版面美化_2026-10-19\301截圖\`（before／after）。
- 2026-10-13 · v33（F09 UI/UX 評比修正，未部署）：①「Schilthornbahn 20XX」被走查當成沒填的年份——查 repo（400 走稜步道 eu_west.js 也寫「新 Schilthornbahn 20XX 系統」）確認 20XX 是工程名稱本身，不填年份，改成「新纜車（官方工程名稱就叫「Schilthornbahn 20XX」，20XX 不是漏填年份）」（Day 5 提醒＋備案決策頁兩處）；② 旅遊工具匯率：負數／空白／非數字不再算出「CHF -13.05」「CHF 0.00」，改顯示「—」＋提示，輸入框加 min="0"；③ 新增浮動「↑ 回分頁」鈕（捲過 1.5 屏才出現，點了捲回分頁列）；④ 返回鍵：`showTab()` 寫入 history（每日行程＝底層，其他分頁 push、分頁間 replace，popstate 還原；不再依賴全域 `event`），手機返回鍵回每日行程、在每日行程再按才離開；⑤ 出發準備勾選框 13px→24px。驗證截圖 `04_管理工具\_docs\App_UIUX評比_2026-10-13\fix_reports\shots\F09\301_*_after.png`；ui_tests 改前 59/59、改後 59/59。
- 2026-10-12 · v32：apple-touch-icon 四角透明（22:50 放大圖示批次帶回，iOS 主畫面會黑角）→ 壓平到 icon 自身底色 #141E2B，180×180 不透明；manifest 圖示未動。
- 2026-10-12 · v31（已部署 2026-10-12 GitHub Pages）：桌機（≥768px）引導卡主按鈕限寬 360–420px、手機仍全寬；頁首深色切換由 emoji 🌙／☀️ 改為線條 SVG 月亮／太陽，與回報鈕同為灰底圓鈕＋白色線條圖示（aria-label 不變）；ui_tests 11.1 改驗 SVG 圖示。行程內容未動。

## 2026-10-19 · 手機桌面圖示的字被切：maskable 縮進 Android 安全區（sw travel-itinerary-v34→travel-itinerary-v35；未 commit／未部署）

- 問題：老闆 Android 手機上 408 的安裝圖示 DOLOMITES 被遮罩切成「OLOMITE」。舊規則只保證墨跡在 W3C 安全圈（中心 80% 直徑、半徑 0.40）；但不少安裝路徑會把 maskable 直接當 Android 108dp 前景層，只露中間 72dp，啟動器再套圓形／圓角／水滴，實際放心可見只到半徑約 0.31（Android 安全區 66/108）。
- 修法：只重產 manifest 指到的 maskable 圖（檔名不變、manifest 路徑不變），整張構圖以中心等比縮小到墨跡最大半徑 ≤ 0.28，背景色延伸滿版；其他尺寸與 any 圖不動。品牌正式檔、v5 母版與產生器（`mask_text.SAFE_R`）同步修正。
- 本支：`icon-maskable-512.png` 半徑 0.455→0.280（以圖寬為 1；> 0.333 會被切）。
- 本支原本 manifest 的 maskable 指向透明圓角的 `icon-512.png`（Android 會把透明角與貼邊圖案一起切）：新增 `icon-maskable-512.png`（壓平在圖示本身底色、縮進安全區），manifest 只改 maskable 那一筆的 src；any 圖不動。

## 2026-10-12 · 體驗改善（v2 評分；sw travel-itinerary-v30，只改 index.html／sw.js）｜已部署 2026-10-12 GitHub Pages

- **效能**：移除 Google Fonts 中文字型（首載 2182KB→359KB），改系統字型堆疊；其餘兩頁（地圖、米蘭）仍用 Google 字型。
- **手機字級與觸控**：主文字 15px、觸控目標全 ≥40px（導覽鈕 44px），手機版導覽改非 sticky（4 排釘在頂端會吃掉 340px）。
- **品牌**：頁首補官方 fitzroy 山形（rl-appbar／rl-glyph）；回報鈕、深色切換鈕移到頁首角落，不再浮在卡片上。
- **導引**：每日行程頂端新增「第一次打開？」卡（主按鈕：依日期顯示「開始看行程／打開今天的行程」＋出發準備清單完成數 x/51 與進度條）；每日卡依住宿地分組標題（6/14–16 策馬特、6/17–19 Lauterbrunnen、6/20 伊姆斯特、6/21–24 Cortina、6/25–27 米蘭）。行程內容未動。
- **對比**：深色 day-num 與頁尾灰字調深（Lighthouse 無障礙 96→100）。
- 測試：`node _tools/ui_tests.mjs` 59/59。

## 2026-10-09 · 體驗盤點：桌機版（sw travel-itinerary-v29）

- **問題**：視窗 ≥1000px 時主欄只有 680px 窄欄；12 個分頁被拉成兩排（6 欄格線），間距過大；首圖在 1440 寬時高達 465px 把內容推到畫面下半。
- **改法**：只新增一段 `@media (min-width:1000px)`（約 13 行 CSS，放在 index.html 第一個 `<style>` 尾端）：12 個分頁排成一列（導覽列最寬 1200px）；主欄放寬到 980px；「每日行程」每日卡片改兩欄（展開不拉高鄰卡）；首圖限高 340px（裁切不變形）；總覽格 4 欄、超市格 3 欄。手機版面零變動（390×844 改前改後 5 個畫面截圖逐像素相同）。
- **sw.js**：`CACHE_NAME` travel-itinerary-v28 → v29。
- 未動：italy-trip-map.html、milano-itinerary.html（獨立頁面，本次未納入桌機版）；其餘分頁（纜車、證件等）在桌機維持單欄 980px。

## 2026-10-09 · 體驗盤點：字級下限 13px（sw travel-itinerary-v28；index／italy-trip-map／milano-itinerary 三頁）

- 字級下限 13px（`01_原始碼庫_apps-monorepo/packages/tooling/_font_floor.py`）：寫死的 10～12.9px→13px、`.625～.81rem`→`.8125rem`；<10px、em、font: 簡寫、品牌層 ridgeline-ui.css 不動。手機 390 寬 13px 以下字比例 43%→0%，橫向溢出 0。

## 2026-10-09 · 浮動安裝鈕不再蓋住行程卡

- **浮動按鈕不擋內容**：「📲 安裝到桌面」原本找不到品牌頁尾時固定在畫面底部置中（`.rdg-fixed`），壓住卡片與主按鈕。加上與英語家族同一套 `<!--FABSAFE_START-->` 區塊（工具：`01_原始碼庫_apps-monorepo/packages/tooling/_fabsafe_inject.py`，冪等），安裝鈕改成頁面最底的一般區塊；按鈕功能不變。

## 2026-10-03 新增自動化走查測試（App 未改）

- `node _tools/ui_tests.mjs`：headless Chrome 瀏覽器走查，不連外網、不動 App 檔；`--dir=<路徑>` 可對副本跑。
- 59 項：14 天行程逐日、12 分頁、緊急電話號碼與畫面一致、醫院座標、清單／證件儲存、假時鐘倒數、版面；外部請求全部攔截。反向測試 7 條。
- ⚠ Leaflet 借用 `400_走稜步道_trails/vendor/leaflet`（環境變數 LEAFLET_DIR 可改）。
- 走查順帶看到（未改，待確認）：餐飲區標題寫「維羅納（6/25 過夜）」但同區說 6/25 不住維羅納；台灣急難電話只列國內 0800-085-095，沒列海外免付費 800-0885-0885。

## v26 — 2026-10-03 修第一次造訪頁面自己重整

- sw activate 會 clients.claim()，首訪「沒有控制者→有控制者」也觸發 controllerchange，原本直接 reload＝新使用者打開 1～2 秒後頁面自己重整。加 hadController，只有真的換版才重新載入（比照 605／607～609）。全新瀏覽器實測導覽次數 2→1。
- sw CACHE_NAME travel-itinerary-v25→v26。部署前確認 GitHub Pages 線上 index.html／sw.js＝git HEAD。

## v22（最新 · 2026-06-11）

目前發布版本，內容涵蓋：

- **每日行程**：12晚14天逐日時間軸，含自駕路線、車程、邊境 Vignette（瑞 CHF40／奧）、Brenner 與義大利高速通行費提醒。
- **重點預訂提醒**：Seceda 纜車 2026 起強制線上時段預訂（€74）等關鍵卡關事項。
- 附 `italy-trip-map.html`（行程地圖）、`milano-itinerary.html`（米蘭行程）。
- 離線可用 + 加到主畫面（PWA，含 icon 與 manifest）。

---

> 說明：v22 之前的逐版改動未個別條列（版本號即 `sw.js` 累計發版次數）。
> 自本檔起，新改動請在上方新增 `## v23 — 標題（日期）` 區塊記錄。
