# Awesome openpilot [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

![Awesome openpilot](assets/banner.png)

[![Entries](https://img.shields.io/badge/entries-187-blue)](#目錄) [![Last updated](https://img.shields.io/badge/last_updated-2026--12--29-brightgreen)](https://github.com/hypery11/awesome-openpilot/commits/main/) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](LICENSE) [![Link check](https://github.com/hypery11/awesome-openpilot/actions/workflows/links.yml/badge.svg)](https://github.com/hypery11/awesome-openpilot/actions/workflows/links.yml)

[English](README.md) | 繁體中文

> 精選 openpilot 生態地圖：分支、車款移植、CAN／DBC 工具、硬體、資料工具、模型與文件。

**狀態：** 2026-10 整理，歡迎貢獻。

**免責聲明：** openpilot 及其分支是**駕駛輔助（L2）**，不是自動駕駛，必須全程專注、隨時接手。安裝或修改風險自負，請遵守當地法規。本清單不代表 comma.ai 或本清單背書。

---

## 📌 置頂

本清單維護者的專案。

- **[openpilot-gta6](https://github.com/hypery11/openpilot-gta6)** — 讓 openpilot 只靠畫面開《GTA VI》：在 Apple silicon Mac 上接收 PS5 Remote Play 串流，重新投影成虛擬擋風玻璃鏡頭，再把 openpilot 的轉向與速度指令轉成手把輸入。不改遊戲、不讀遊戲檔或記憶體，僅限劇情模式（Python，AGPL-3.0）。本清單維護者的專案。

---

## 從這裡開始

別人會轉發的是這幾個。下面是圍繞它們的地圖，不是產品目錄。

- **[sunnypilot](https://github.com/sunnypilot/sunnypilot)** — openpilot 的開源分支，功能與車款支援更多。
- **[FrogPilot](https://github.com/FrogAi/FrogPilot)** — 高度可自訂、社群主導的 openpilot 分支。
- **[dragonpilot](https://github.com/dragonpilot/dragonpilot)** — 老牌的 openpilot 衍生駕駛輔助系統。
- **[openpilot-cabana](https://github.com/deanlee/openpilot-cabana)** — 獨立的 CAN／CAN FD 分析工具，延續 Cabana。
- **[Openpilot-Deepdive](https://github.com/OpenDriveLab/Openpilot-Deepdive)** — 深入研究 openpilot 駕駛模型的專案。

---

## 本週新增

2026-12-23 至 2026-12-29 新增的條目（依 git 紀錄整理）。

- **[BogPilot](https://github.com/BogPilot/openpilot)** — 以 openpilot 0.11.2 為基礎的獨立分支（alpha 階段），支援舊款 Tesla Model S 與 Model X：Autopilot 1、Pre-Autopilot 的 Model S，以及 Autopilot 2／2.5（beta），可在 comma 3X 與 comma 4 上執行，並納入 FrogPilot、Tinkla、NotAutopilot 與 Jetlink 的部分功能。 _(分支與發行版)_
- **[openpilot for Rivian (evpilotgo)](https://github.com/evpilotgo/openpilot)** — 以 sunnypilot 為基礎的 openpilot 分支（Python，MIT），針對 Rivian R1T 與 R1S，提供角度轉向控制、Enhanced MADS 與速限跟隨；README 仍是 sunnypilot 原版，Rivian 相關內容請看儲存庫描述與提交紀錄。 _(分支與發行版)_
- **[openpilot steering on the 2022+ Tundra (SecOC)](https://github.com/davispitts/openpilot-tundra-secoc)** — 修補 2022 年式起 Toyota Tundra 受 SecOC 保護的轉向機、使其接受 openpilot 轉向的紀錄與工具（Python，MIT）；作者表示 2026-12-19 完成首次上路，僅限橫向控制。不含 Toyota 韌體與金鑰，README 警告操作失誤可能讓轉向機失去動力輔助。 _(硬體與移植)_
- **[openpilot on the ARCFOX Kaola S (2024)](https://github.com/meichuanxiang/kaola-s-openpilot)** — 在 2024 年式極狐考拉 S 上執行 CarrotPilot V9 的實驗性移植（MIT，簡體中文文件），使用筆電、USB 相機與 CAN 小板：包含程式碼、韌體修補、接線、標定與逐步教學。openpilot 負責轉向，跟車仍由原廠 ACC 處理；只在一輛車上測試過，且沒有駕駛監控。 _(硬體與移植)_
- **[RAV4 follow-distance button fix](https://github.com/S3hlat/Rav4-ICE-2025-follow-distance-button)** — 針對執行 sunnypilot 的 2025 年 Toyota RAV4（燃油版）所做的根因分析與裝置端修補（附 Python 掃描腳本），讓方向盤上的跟車距離按鈕可切換 openpilot 的縱向個性（relaxed / standard / aggressive）；分析基於 658 段 rlog 掃描。 _(硬體與移植)_
- **[Ram 1500 longitudinal alpha](https://github.com/ramdt-openpilot/openpilot)** — 以 sunnypilot 為基礎、尚未經過測試的公開 alpha 分支（MIT），為 Ram 1500（DT，2019–24）加入 openpilot 油門與煞車（縱向）控制，並支援加裝 CAN 過濾器的 2018–20 Camry；安裝前請先閱讀其 ALPHA.md。 _(硬體與移植)_
- **[rlogscan](https://github.com/mlouielu/rlogscan)** — 大量讀取 openpilot rlog 的命令列工具與 Python 函式庫（BSD-3-Clause-Clear）：可用車輛自己的 DBC 或自訂位元解碼 CAN，也能依名稱讀取任何 openpilot 訊息，資料來源可以是自己的路線或 commaCarSegments。 _(CAN、DBC 與資料工具)_
- **[openpilot-308-peugeot](https://github.com/pickle-dev-fr/openpilot-308-peugeot)** — 以唯讀方式逆向 2019 年 Peugeot 308 II（T9，手排）擋風玻璃攝影機的 CAN 連線，為日後移植打底：包含接頭腳位、量測數據，以及被動監聽分接器的 KiCad 電路圖。目前還不是可用的移植。 _(CAN、DBC 與資料工具)_
- **[RAV4 ARS510 radar findings](https://github.com/S3hlat/rav4-ars510-radar-findings)** — 以一台執行 sunnypilot 的 2025 年 Toyota RAV4，比對社群 ARS510 雷達研究的工作筆記、掃描腳本（Python）與佐證資料，也包含相關 opendbc PR 的重播驗證。 _(CAN、DBC 與資料工具)_

<details>
<summary>本週另外新增 13 條</summary>

- **[2018 Honda Odyssey CAN map](https://github.com/Swieter/honda-odyssey-2018-can)** — 美規 2018 年 Honda Odyssey 的 CAN 對照表（Python，MIT），提供 DBC、JSON 與 CSV，每個訊號附定義、值列表與狀態；以 comma four 約 20 小時的錄製資料整理：動力系統匯流排 78 則訊息、259 個訊號，另含雷達匯流排。 _(CAN、DBC 與資料工具)_
- **[comma-telemetry](https://github.com/JBassett/comma-telemetry)** — 把 comma 裝置上的車輛與 openpilot 資料送到 Home Assistant（Python，MIT），只讀取車輛本來就在 CAN 上廣播的內容，不需 OBD 接頭或 openpilot 分支：位置、openpilot 狀態、駕駛統計與裝置健康狀況，有車輛設定檔的車型（Ford F-150 Lightning）另有電池與充電資料；可選擇轉送至 A Better Routeplanner。 _(行車紀錄、UI 與周邊)_
- **[StarPilot for Home Assistant](https://github.com/natehuby76/starpilot-home-assistant)** — 給執行 StarPilot（含 Galaxy）的 comma 裝置使用的 Home Assistant 整合（MIT，可用 HACS 安裝）：到家前自動開暖氣與燈光、點按後才會動作的車庫門提示、停車位置、行程摘要、裝置與電瓶警示，並可選擇備份行車紀錄檔。 _(行車紀錄、UI 與周邊)_
- **[C3 Mirror](https://github.com/yuzucheng/C3Mirror)** — 把 comma three 的 openpilot 畫面透過區網投到 Android 車機、手機或 iPhone 的 App 與裝置端服務（MIT，簡體中文文件），在相容的分支上可反向觸控。連線不需配對或密碼，請只在自己控制的網路使用。 _(行車紀錄、UI 與周邊)_
- **[HUD Lab](https://github.com/greinermachine/hud-lab)** — 瀏覽器示範（JavaScript），用錄製的行車資料把 openpilot 的預測路徑畫成擋風玻璃 HUD，有路徑帶、時間點與 3 秒預覽三種樣式；不會存取你的攝影機。 _(行車紀錄、UI 與周邊)_
- **[openpilot in-car dashboard](https://github.com/Swieter/openpilot-in-car-dashboard)** — 在車內本機運作的儀表板（HTML，MIT）：在 comma 裝置上執行，透過 comma 自身的 Wi-Fi 在 iPad 或 iPhone 上顯示即時 openpilot 行車資料，也能在電腦上重播已錄製的行程；不需雲端或帳號。為 2018 年 Honda Odyssey 打造，Honda 專屬部分僅適用該車及相近車型。 _(行車紀錄、UI 與周邊)_
- **[unchained](https://github.com/pfeiferj/unchained)** — 把 comma 裝置的錄影單向備份到自己電腦的工具（Go，MIT）：兩端執行同一個用戶端，檔案透過加密的 WebRTC 直接傳輸，刪除動作不會同步。 _(自架後端與安裝工具)_
- **[DP Installer](https://github.com/herizon1054/Dpinstaller)** — Android App（Kotlin，MIT），用手機透過 USB ADB 把 openpilot 或各家分支安裝到 comma 3、3X 或 4，不需要電腦；經你同意後可刷入分支所需的 AGNOS 版本，也能還原先前的安裝。 _(自架後端與安裝工具)_
- **[BogPilot self-hosted installer](https://github.com/BogPilot/self-hosted-installer)** — 自行架設 comma 自訂軟體安裝器網站的工具（僅用 Python 標準函式庫，MIT），可指向任意 GitHub 擁有者、儲存庫名稱與分支，解決 installer.comma.ai 只能複製名為 `openpilot` 之儲存庫的限制；出自 BogPilot 專案。 _(自架後端與安裝工具)_
- **[Driving model scoreboard](https://github.com/M-Gilly/driving-model-scoreboard)** — 依 BluePilot Discord 上 Ford 車主評論（2026-11-01 至 12-22）為 openpilot／sunnypilot 駕駛模型排名的網頁，較新的評論權重較高，可依車型與模型大小篩選；未附授權檔。 _(模型、訓練與研究)_
- **[AutoVision](https://github.com/mehdiacho/AutoVision)** — 影子模式視覺管線（Python，MIT），在電腦 GPU 上同時執行 openpilot 的 `driving_supercombo.onnx` 與 YOLO26s 物件追蹤，影像來自 Android 手機鏡頭或 MetaDrive 模擬器；僅供提示，不會控制實車。 _(模型、訓練與研究)_
- **[openpilot_autoware](https://github.com/Max-Bin/openpilot_autoware)** — 將 openpilot 的端到端駕駛模型（openpilot 1.0 的 Scarab 或 Springbok）作為 ROS 2 節點在 Autoware 車輛上執行：輸入一支前鏡頭影像，輸出規劃軌跡，不需 comma 裝置（Python，Apache-2.0）。僅限影子模式，未經驗證可用於控制車輛。 _(模型、訓練與研究)_
- **[Peugeot Expert K0 steering logs](https://github.com/48mc2npv9m-dot/expert-k0-logs)** — Peugeot Expert K0 小改款（自排、原廠 ACC）openpilot 移植的轉向紀錄片段（CC-BY-4.0，已去除隱私資訊），涵蓋該移植的五個版本，可比較不同轉向限制的效果。 _(模型、訓練與研究)_

</details>

---

## 目錄

- [一覽比較](#一覽比較)
- [官方核心（comma.ai）](#官方核心commaai)
- [分支與發行版](#分支與發行版)
- [硬體與移植](#硬體與移植)
- [CAN、DBC 與資料工具](#candbc-與資料工具)
- [行車紀錄、UI 與周邊](#行車紀錄ui-與周邊)
- [自架後端與安裝工具](#自架後端與安裝工具)
- [模型、訓練與研究](#模型訓練與研究)
- [文件與學習](#文件與學習)
- [閉源／商業（對照用）](#閉源商業對照用)
- [相關列表](#相關列表)
- [貢獻](#貢獻)
- [授權](#授權)

---

## 一覽比較

### 主要分支

資料取自各專案的 README 與 GitHub（2026-10-21）。分支變動很快，安裝前請以專案本身為準。

| 專案 | 與 openpilot 的關係 | 授權（GitHub） | README 提到的裝置 | 安裝／文件 |
|---|---|---|---|---|
| [openpilot](https://github.com/commaai/openpilot) | 上游（comma.ai） | MIT | comma four；另列 comma 3X 分支 | 安裝網址 `openpilot.comma.ai` · [docs.comma.ai](https://docs.comma.ai) |
| [sunnypilot](https://github.com/sunnypilot/sunnypilot) | openpilot 的分支 | MIT | 未載明 | [docs.sunnypilot.ai](https://docs.sunnypilot.ai/) · [社群論壇](https://community.sunnypilot.ai/) |
| [FrogPilot](https://github.com/FrogAi/FrogPilot) | 社群主導的分支 | MIT | comma 3／3X | 安裝網址 `frogpilot.download` · [FrogPilot wiki](https://frogpilot.com/wiki/) |
| [dragonpilot](https://github.com/dragonpilot/dragonpilot) | 以 openpilot 為基礎 | MIT | comma 3／3X 與 O3／O3L／O3XL；EON／C2 在 `d2` 分支 | [英文版 README](https://github.com/dragonpilot/dragonpilot/blob/pre-build/README_EN.md) |
| [StarPilot](https://github.com/StarPilotHQ/StarPilot) | 自訂分支 | MIT；README 註明部分改編自 sunnypilot 的程式碼另有自訂授權聲明 | comma 3、3X、4 | [wiki.firestar.link](https://wiki.firestar.link) |

## 官方核心（comma.ai）

- **[openpilot](https://github.com/commaai/openpilot)** — 上游本體。
- **[opendbc](https://github.com/commaai/opendbc)** — 車用 CAN 的 Python API 與 DBC。
- **[panda](https://github.com/commaai/panda)** — panda CAN 介面的韌體。
- **[connect](https://github.com/commaai/connect)** — 管理裝置與行程的網頁 App。
- **[comma-steering-control](https://github.com/commaai/comma-steering-control)** — 約 12,500 小時的轉向資料集。
- **[vamOS](https://github.com/commaai/vamOS)** — comma.ai 為 comma 3X 與 comma four 打造的新作業系統，附建置與燒錄核心、系統映像的腳本。

## 分支與發行版

- **[sunnypilot](https://github.com/sunnypilot/sunnypilot)** — 功能豐富、車款廣的分支。
- **[FrogPilot](https://github.com/FrogAi/FrogPilot)** — 可自訂的社群分支。
- **[FrogPilot-Resources](https://github.com/FrogAi/FrogPilot-Resources)** — FrogPilot 下載的模型、主題等資源。
- **[dragonpilot](https://github.com/dragonpilot/dragonpilot)** — openpilot 衍生分支。
- **[StarPilot](https://github.com/StarPilotHQ/StarPilot)** — 開源駕駛輔助分支，支援 comma 3、3X 與 4（測試分支為 StarPilot 7.0）：只看得到一條車道線時也能置中的車道維持、停止標誌與紅綠燈停車、自訂橫向與縱向控制器、可選的社群模型、裝置上 UI 回放，以及 StarPort（Android Auto 車機）與 Galaxy（手機）配套 App。
- **[openpilot](https://github.com/j-vanetten/openpilot)** — jvePilot：FCA 車款混合 ACC。
- **[openpilot](https://github.com/BogGyver/openpilot)** — 給 pre-AP／AP1／AP2 Tesla 的分支。
- **[zoompilot](https://github.com/zoompilot/zoompilot)** — 以 Mazda 為主的分支。
- **[openpilot](https://github.com/crwusiz/openpilot)** — 韓國社群常用分支。
- **[openpilot](https://github.com/kisapilot/openpilot)** — 韓國社群分支。
- **[openpilot](https://github.com/jixiexiaoge/openpilot)** — 整合多個分支功能。
- **[flowpilot](https://github.com/flowdriveai/flowpilot)** — 可在 Android 手機執行的衍生系統。
- **[xpilot](https://github.com/onemiless/xpilot)** — 只支援 Tesla 的 sunnypilot 衍生版，透過插件宿主與裝置上的插件商店擴充功能；支援 comma 3、3X、3XL 與 four。
- **[carrotpilot](https://github.com/ajouatom/openpilot)** — 以 openpilot 為基礎、聚焦 Hyundai／Kia／Genesis 相容性與縱向操控體感的獨立駕駛輔助分支，從 i.carrotpilot.app/carrot-wip 安裝；支援 comma three、3X 與 four，README 為韓文、英文與簡體中文。
- **[BluePilot](https://github.com/BluePilotDev/bluepilot)** — 以 sunnypilot 為基礎、先在本地驗證再上游回報的 Ford 專用橫向與縱向強化分支，支援 comma 3X 與 comma 4，從 installer.comma.ai/BluePilotDev/bp-7.0 安裝。
- **[SunnyPilot-TeslaHW1](https://github.com/P6g9YHK6/SunnyPilot-TeslaHW1)** — 以 sunnypilot 為基礎、移植 Tesla Hardware 1／AP1 支援的分支（已在 2015 Model S 與 2016 Model X 測試），搭配 xnor 線束，支援 comma 3X 與 comma 4。
- **[sealion7ka2](https://github.com/diamondlim/sealion7ka2)** — KA2（openpilot 系 ADAS 盒，用於 BYD Sealion 7）分支的獨立備份：裝置追蹤的 longitudinal_off 分支，含 rate／alive gating 修正、無雷達規劃器與 ka2_hermes 盒端工具。
- **[ChadolPilot](https://github.com/taylor224/openpilot)** — 以 sunnypilot 為基礎、針對 Hyundai／Kia／Genesis 的分支，加入 2025 年款角度轉向、Kia EV3 與 CCNC 支援，從 installer.comma.ai/taylor224/main 安裝；首次開機在裝置上建置，README 為韓文與英文。
- **[ONIQPILOT](https://github.com/oniqpilot/openpilot)** — 衍生自 openpilot 與 CarrotPilot 的分支，僅供研究與模擬（離線紀錄分析、重播、通訊協定實驗與 UI 開發），不提供裝車或上路使用的說明；附網頁控制台，發行原始碼在 `release` 分支，README 為英文與韓文。
- **[RivPilot](https://github.com/mcflycodes/RivPilot)** — 給搭配 comma four 與 xnor 線組的第一代 Rivian R1T／R1S 用的實驗性個人分支，建立在 AdventurePilot 與 sunnypilot 之上（只在一台 R1T 上驗證）：加入 Rivian 速限輔助與速限新鮮度保護、本機紀錄與影片的行車封存工具、離線 OSM 停車標誌與號誌查詢，以及不參與駕駛的偵測器基準測試；README 表示在有經審核的正式版前不要安裝。
- **[c4op](https://github.com/83066/c4op)** — 個人維護的 comma four 分支（以 zoompilot／sunnypilot／openpilot 為基礎，預設分支 `op`），對象是 2023 年中國版、HW3 並開通 EAP 的 Tesla Model Y：openpilot 與原廠自動停車已有車主實測回饋，與 EAP 共存仍待修復，新編譯的韌體尚未上車驗證；README 為簡體中文，附建置與驗證狀態文件。
- **[narupilot](https://github.com/narupilot/narupilot)** — 新的獨立分支（MIT，韓文文件），直接以 sunnypilot 為上游，著重韓國道路與現代／起亞車款支援，同時保留原廠 openpilot 的使用體驗：分為 `upstream`、`dev`、`main` 三個通道，自家修改以帶版本與 SHA-256 的修補目錄套用；README 說明裝置適格性驗證、AGNOS 通道建置與實車部署都還沒有驗證或啟用。
- **[cloudypilot](https://github.com/CHaucke89/cloudypilot)** — sunnypilot 的個人分支（MIT），README 警告這是可能不安全的分支：修改了包含轉向角限制在內的安全關鍵程式碼；自帶主畫面，顯示目前使用的模型、即時更新、裝置電源控制與快速開關。
- **[StarPilot-Mazda](https://github.com/duncanmcqueen/StarPilot-Mazda)** — 針對第二代 Mazda（2023 Mazda3）的 StarPilot（MIT）建置，加入 MoreTorque TI2 支援，並修正 always-on lateral（AOL）停車與熄火問題。
- **[NotAutopilot](https://github.com/NotAutopilot/openpilot)** — 給 2012–2014 年出廠、沒有相機、雷達或任何駕駛輔助的 pre-Autopilot Tesla Model S 使用的 openpilot 分支（MIT，安裝分支 `nap-release`）：透過 EPAS 做橫向控制、透過 comma Pedal 攔截器做縱向控制，可選配 Bosch 雷達跟車，並保留駕駛監控；建立在 Tinkla 與 xnor-tech 的 AP1 Model S 成果上，對象為 comma 3X／comma 3。
- **[PachyPilot](https://github.com/taos15/pachypilot)** — 只針對一款車（配原廠 ACC 的 2025 Chrysler Pacifica 插電混合動力）的個人 openpilot 分支（MIT，基於 openpilot 0.11.3），以 jvePilot 為範本：實驗性的混合 ACC（自動設定車速）、Auto Follow、ACC Eco、彎道減速與獨立橫向控制，都放在預設關閉的設定後面，另有給 comma 3X 與 comma four 介面的唯讀 UI 指示；README 表示目前還沒有任何版本在裝置或車上跑過。
- **[ssikssik-pilot](https://github.com/ssikssik/ssikssik-pilot)** — 以 CarrotPilot 為基礎、給 comma 4 使用的分支（韓文文件），Kia EV4 轉向、縱向規劃器與 vNAVI 沿用 `carrot-ssikssik` 分支：提供自己的 AGNOS 20.8 系統測試版，可在網頁設定中選擇內部駕駛模型（Springbock、CD210、Cheddar、DTR6），並能透過 USB 用 zoompilot 的 Jetlink 交給 Jetson 上的大型模型駕駛；含有衍生自 sunnypilot、採需取得許可才能使用之自訂授權的程式碼。
- **[npilot-ev4](https://github.com/surfiex/npilot-ev4)** — 給 comma four 上 Kia EV4（HKG CAN-FD 角度轉向）用的自訂 openpilot（MIT，基於 openpilot 0.11.3／AGNOS 20.8，分支 `hkg_mici`），依作者的 EV4 實車行駛資料與 CAN-FD 分析開發：轉向與加減速調校、整合原廠與外部導航、C-ITS 即時號誌自動停車、依目的地自動變換車道與駛出交流道、TURZX 9.2 吋 USB HUD，以及手機調校網頁；附 EV4 CAN-FD 資料地圖。README 為韓文。
- **[vqn pilot](https://github.com/vqndev/vqn-pilot)** — 個人用 openpilot 1.0 建置（MIT），針對改裝 raayyy 6x 轉向齒條與 StarPilot 元件的十代 Honda Accord（2018–2022）搭配 comma 3X；未提供支援，僅供參考。
- **[openpilot for Škoda Superb Mk4](https://github.com/empatidf/openpilot)** — 實驗性 openpilot 0.11.3 分支（MIT），為 Škoda Superb Mk4（2024+，MQB Evo GEN2，底盤代號 `NZ`）加入轉向支援；油門、煞車與緊急煞車維持原車 ACC。
- **[openpilot longitudinal for Subaru](https://github.com/mpurnell1/subaru-long)** — 社群分支與各車款進度整理，為 Subaru 車系提供 openpilot 縱向控制（油門與煞車），同時維護原版 openpilot 與 sunnypilot 兩種版本。
- **[LionDriver](https://github.com/jherrodthomas/LionDriver)** — 衍生自 openpilot 的開源駕駛平台（MIT），整合功能安全、預期功能安全（SOTIF）、資安、AI 安全與持續更新的安全論證（living safety case），並保留廣泛車款相容性。
- **[BogPilot](https://github.com/BogPilot/openpilot)** — 以 openpilot 0.11.2 為基礎的獨立分支（alpha 階段），支援舊款 Tesla Model S 與 Model X：Autopilot 1、Pre-Autopilot 的 Model S，以及 Autopilot 2／2.5（beta），可在 comma 3X 與 comma 4 上執行，並納入 FrogPilot、Tinkla、NotAutopilot 與 Jetlink 的部分功能。
- **[openpilot for Rivian (evpilotgo)](https://github.com/evpilotgo/openpilot)** — 以 sunnypilot 為基礎的 openpilot 分支（Python，MIT），針對 Rivian R1T 與 R1S，提供角度轉向控制、Enhanced MADS 與速限跟隨；README 仍是 sunnypilot 原版，Rivian 相關內容請看儲存庫描述與提交紀錄。

## 硬體與移植

- **[RKPilot](https://github.com/MM-X/RKPilot)** — 在 RK3588／香橙派上跑 openpilot。
- **[jetlink](https://github.com/zoompilot/jetlink)** — 在 Jetson Orin Nano、macOS、iOS 跑駕駛模型。
- **[openpilot-ext-radar-addon](https://github.com/eFiniLan/openpilot-ext-radar-addon)** — 外接雷達強化縱向控制。
- **[BrakeModule](https://github.com/killinen/BrakeModule)** — BMW E39 煞車控制模組。
- **[c3-faux-touch-keyboard](https://github.com/nelsonjchen/c3-faux-touch-keyboard)** — 便宜巨集鍵盤韌體，代按 comma 3 螢幕。
- **[mount-install-templates](https://github.com/ophwug/mount-install-templates)** — comma three／3X／four 安裝模板。
- **[ars510-radar](https://github.com/ds-sebastian/ars510-radar)** — 解碼 RAV4 2022+ 等 Toyota 的 ARS510 前雷達並接入 openpilot。
- **[edgepilot](https://github.com/cwal1220/edgepilot)** — 在 Sipeed MaixCAM2（AX630C NPU）上跑 openpilot 駕駛模型與橫向控制，搭配 Panda CAN。
- **[End-To-End-Self-Driving](https://github.com/Sontran0118/End-To-End-Self-Driving)** — 在 Jetson Orin Nano 上跑 openpilot，透過自製 STM32F407 panda 控制 2023 Mazda CX-5。
- **[jetson-cuda-overlay](https://github.com/feiyang2025/jetson-cuda-overlay)** — 可套用到 sunnypilot、openpilot 等分支的 NVIDIA Jetson AGX Orin CUDA／TensorRT 與 V4L2 鏡頭覆蓋層，讓各分支共用同一套 CUDA 推論與 GMSL 鏡頭路徑。
- **[subaru-preglobal-icbm](https://github.com/khaled-khurram/subaru-preglobal-icbm)** — 給搭載 EyeSight 的 preglobal Subaru 用的 Intelligent Cruise Button Management：在 sunnypilot 上透過已在改寫的 ES_Distance 訊息模擬 ACC 按鍵，已在 2015 Outback 實車驗證；完整縱向控制仍是未完成的研究。
- **[openpilot-honda-city-brasil](https://github.com/kriptomad/openpilot-honda-city-brasil)** — 以 STM32H725 重新設計、支援 CAN FD 的「Hybrid Panda」KiCad 電路板，加上讓黑色 panda（STM32F4）在目前 panda 程式碼上繼續運作的移植，以及 Honda City G7（巴西）在 openpilot v0.9.9 與 flowpilot 上的車型移植；尚未在硬體或實車上驗證。
- **[tesla-hw1-port](https://github.com/rampage1999/tesla-hw1-port)** — sunnypilot 分支，加入 2012–2016 年 Tesla Model S/X 舊平台（HW1／AP1，另含 HW2 與 HW3 設定），搭配對應的 [opendbc 分支](https://github.com/rampage1999/tesla-hw1-opendbc)提供 teslaLegacy panda 安全模型、Bosch 雷達與 DBC 更新；移植自 xnor-tech 的 tesla-unity。
- **[openpilot-byd](https://github.com/shuangchencc/openpilot-byd)** — 以 opendbc 為基礎的 BYD 社群車款移植，新增 `byd` 車輛介面（CAN 解析、車輛控制器、指紋）、BYD 安全模式與 Atto 3 DBC；作者說明這是給 BYD 宋 PLUS DM-i 的 openpilot + opendbc 移植。
- **[leaf-gw](https://github.com/siigna/leaf-gw)** — 研究性質的串接式 Chassis CAN 閘道決策核心（以 Ocelot 為基礎的攔截器，附故障時直通的繼電器），為 2018–2023 年 Nissan Leaf（ZE1）加上 openpilot 縱向（油門／煞車）控制，同時保留原廠緊急煞車，並附對應的 openpilot 車輛控制器程式；僅限實驗台與專用測試車。
- **[zhpilot](https://github.com/proyy/zhpilot)** — 以 sunnypilot 為基礎的社群移植，支援長城（GWM）坦克 500（2022–26）與哈弗猛龍（2023–24），以 sunnypilot `release-tizi-staging` 的單一提交快照發布，使用獨立的參數與資料目錄，不影響裝置上其他安裝；僅供台架測試與學習，請勿上路；README 為中文。
- **[vpphb](https://github.com/siigna/vpphb)** — 以 KiCad 設計的串接線束盒，給 Volvo／Polestar CMA 平台車款（XC40、C40、Polestar 2），裝在 VCU1 接頭上讓 comma 裝置攔截 Mid 1 CAN，熄火時由繼電器以銅線直通作為故障保護，並有突波／ESD 防護；`board-as-code` 分支把電路圖寫成程式碼，檢查經過變異測試。
- **[VamOS (Asius)](https://github.com/asiusai/vamos)** — comma.ai vamOS 的分支，作為 Asius v0 的裝置作業系統：以 Radxa Dragon Q6A 為基礎，在沒有螢幕與 Android 使用者空間的情況下，為 openpilot 提供與 AGNOS 相容的執行環境。
- **[carrot-ioniq5n-patch](https://github.com/Golgory/carrot-ioniq5n-patch)** — 給 CarrotPilot `carrot-wip` 用於 2024 年式 Hyundai Ioniq 5 N（ccNC、CAN-FD）的模組化修補（韓文說明），利用原廠導航的 ADASIS v2 CAN 資料流驅動 ATC（自動轉彎／變換車道控制）與 NOO（高速公路交流道與匝道彎道減速），不需外部導航 App；會在 Hyundai CAN-FD DBC 中加入匝道訊息，並從 Carrot 網頁介面套用，具事前檢查與自動回復。
- **[Stop Assist for sunnypilot](https://github.com/TheGoldenV/sunnypilot-stop-assist)** — sunnypilot 縱向規劃器的實驗性掛鉤，處理前方無車時的停車（紅燈、停車標誌），僅在一台搭配 comma four 的 2021 年式 Hyundai Elantra（CN7，歐規）上測試：當模型的速度規劃收斂到停止點時，以等減速度曲線煞停到該點；只會增加煞車（有上限），且需啟用並搭配 Experimental 模式與 openpilot 縱向控制才會作用；測試以 117 次實錄停車重播驗證。
- **[xiaomi-mix2s-agnos-openpilot](https://github.com/luofeifei1994-netizen/xiaomi-mix2s-agnos-openpilot)** — 把 comma.ai AGNOS 20.8 與原生 openpilot 移植到小米 MIX 2S 手機（`polaris`，Snapdragon 845），MIT，README 為中文：以 LineageOS 為基礎的核心與映像建置腳本、全螢幕 `tizi` UI 與簡體中文在地化、透過 tinygrad 在 Adreno 630 GPU 上跑駕駛模型（自述每幀約 25.5 ms）、後鏡頭 Sony IMX363 的原生 `camerad` 驅動、可接 panda 的 USB-C OTG，以及 MetaDrive 硬體在迴路模擬；作者提醒僅供研究與模擬，不要用於公共道路駕駛。
- **[sunnypilot Mando ECS](https://github.com/suburbazine/sunnypilot-mando-ecs)** — 給配備 Mando SDC 電子控制懸吊的 Hyundai／Kia／Genesis 車款使用的 sunnypilot 與 opendbc 獨立修補（MIT）：透過 C-CAN 的閉迴路避震器自動調校（RAM 對應表已在 Kia Stinger 3.3T AWD 上驗證），openpilot 縱向控制啟用時自動切到舒適模式；完全離線的 Vosk 語音控制，並在 comma 4 畫面上顯示確認；panda 安全修改只在啟用此功能時才允許它的 CAN 訊息。
- **[jetlink-status](https://github.com/siigna/jetlink-status)** — 給 Jetson Orin Nano 開發套件上 zoompilot jetlink 用的狀態 LED：接在 40-pin 排針上的單色或紅綠雙色 LED 顯示 comma 是否已連線、模型是否正在下載／建置／載入、大型模型是否正在駕駛，或引擎是否失敗；以 Nix flake 加 systemd unit 封裝。
- **[Nissan Z (RZ34) openpilot port](https://github.com/dkiiv/nissan-z-openpilot)** — 開發中的研究 repo，目標是讓 openpilot 直接在轉向機的 CAN 匯流排上送出轉向訊框，控制 2023 年後的 Nissan Z（RZ34）轉向（做法與 VW 轉向機改裝相同）；截至 2026-12-15 收錄了原廠維修手冊、TSB 與線路圖的研究結果，並判斷因 EPS 沒有 LKA 設定項目，直接注入轉向機訊框才是可行路線。
- **[openpilot steering on the 2022+ Tundra (SecOC)](https://github.com/davispitts/openpilot-tundra-secoc)** — 修補 2022 年式起 Toyota Tundra 受 SecOC 保護的轉向機、使其接受 openpilot 轉向的紀錄與工具（Python，MIT）；作者表示 2026-12-19 完成首次上路，僅限橫向控制。不含 Toyota 韌體與金鑰，README 警告操作失誤可能讓轉向機失去動力輔助。
- **[openpilot on the ARCFOX Kaola S (2024)](https://github.com/meichuanxiang/kaola-s-openpilot)** — 在 2024 年式極狐考拉 S 上執行 CarrotPilot V9 的實驗性移植（MIT，簡體中文文件），使用筆電、USB 相機與 CAN 小板：包含程式碼、韌體修補、接線、標定與逐步教學。openpilot 負責轉向，跟車仍由原廠 ACC 處理；只在一輛車上測試過，且沒有駕駛監控。
- **[RAV4 follow-distance button fix](https://github.com/S3hlat/Rav4-ICE-2025-follow-distance-button)** — 針對執行 sunnypilot 的 2025 年 Toyota RAV4（燃油版）所做的根因分析與裝置端修補（附 Python 掃描腳本），讓方向盤上的跟車距離按鈕可切換 openpilot 的縱向個性（relaxed / standard / aggressive）；分析基於 658 段 rlog 掃描。
- **[Ram 1500 longitudinal alpha](https://github.com/ramdt-openpilot/openpilot)** — 以 sunnypilot 為基礎、尚未經過測試的公開 alpha 分支（MIT），為 Ram 1500（DT，2019–24）加入 openpilot 油門與煞車（縱向）控制，並支援加裝 CAN 過濾器的 2018–20 Camry；安裝前請先閱讀其 ALPHA.md。

## CAN、DBC 與資料工具

- **[openpilot-cabana](https://github.com/deanlee/openpilot-cabana)** — CAN／CAN FD 分析器。
- **[PlotJuggler](https://github.com/PlotJuggler/PlotJuggler)** — 常用於 openpilot log 的時序視覺化工具。
- **[CanLab](https://github.com/Sherin-SEF-AI/CanLab)** — 逆向 CAN 擷取資料的桌面 App。
- **[strym](https://github.com/jmscslgroup/strym)** — 即時 CAN 記錄、分析與視覺化。
- **[make_cabana_route](https://github.com/projectgus/make_cabana_route)** — 把本地 CAN log 轉成 Cabana route。
- **[OpenpilotToolkit](https://github.com/spektor56/OpenpilotToolkit)** — 與 openpilot 裝置互動的工具組。
- **[pandacapture](https://github.com/suburbazine/pandacapture)** — 用 comma Red／Black Panda 擷取 CAN、即時儀表與刷韌體。
- **[AutoDistill](https://github.com/bbbenji/AutoDistill)** — 從 CAN 擷取自動逆向、產生 openpilot 車款移植。
- **[panda-socketcan](https://github.com/I-CAN-hack/panda-socketcan)** — 給 comma.ai White／Black／Red panda 的 CANnectivity 韌體，透過 Linux 內建 gs_usb 驅動以 SocketCAN 使用其 CAN 通道。
- **[openpilot_ros2_bridge](https://github.com/jkk-research/openpilot_ros2_bridge)** — 給跑 openpilot 的 comma 3/3X 與 comma four 裝置用的 ROS 2（Jazzy）橋接，在車上電腦以預建 Docker 映像或本機安裝執行。
- **[fw_autopatch](https://github.com/SiliconTrailer/openpilot-tesla-fw-autopatch)** — 給 Tesla 更新後變成「Car Unrecognized: Dashcam Mode」的車主使用的腳本：讀取車輛回報的韌體版本，只把已知韌體系列的版本升級加入本機 opendbc 指紋；在 2021 Model 3、comma four、openpilot 0.11.2 上測試過。
- **[Leapmotor B05 / Lafa5 CAN](https://github.com/a724271419/Leapmotor-B05-Lafa5-can)** — 零跑 B05／Lafa5（LPA120）的 openpilot 可行性研究：唯讀的 CAN 逆向文件與離線 Node.js 工具，包含已解碼的 CCAN ID、CarState 欄位與還原的 E2E 校驗，不含注入實作；README 為中文。
- **[comma-four-spherical](https://github.com/hewers/comma-four-spherical)** — 把 comma four 的三顆鏡頭當成一組來校正，再從 rlog 與鏡頭檔把錄下的 openpilot 行程拼接成等距長方投影（360°）影片；車內鏡頭只取車門窗外的景物，不會畫出車內乘客，不完整的片段會直接略過，不會補造畫面。
- **[opdash](https://github.com/Felixowns/opdash-repo)** — 本機儀表板，透過 SSH 從裝置拉下 openpilot 行程，把每條路線的片段拼成每顆鏡頭一支影片，並提供 PlotJuggler 風格的繪圖器，可畫出每個日誌欄位，與影片、地圖以及介入、脫離、警示與變換車道的時間軸同步；行程清單顯示介入比例與 GPS 軌跡，可選擇自動同步。
- **[carrotdev (Turnlight matrix)](https://github.com/joongyu01/carrotdev)** — 整理 CarrotPilot 方向燈（Turnlight）功能在現代、起亞與 Genesis 各車型上哪些 CAN 路徑可用、哪些不可用的對照表，每一格都附依據與逐步測試方法；以網頁發布，README 為韓文。
- **[op-calibration-reading-tool](https://github.com/ophwug/op-calibration-reading-tool)** — 完全在用戶端執行的網頁工具（GitHub Pages），掃描公開 openpilot 路線中無效的 `liveCalibration` 訊息：抓取路線的 qlog（沒有就改用 rlog），在瀏覽器內解壓與解碼，回報無效校正前最後一筆有效校正，若都正常則以最早的有效校正作為確認。
- **[Panda white J2534](https://github.com/Meich3000/Panda-white-J2534-ODIS-DiagRA-more)** — Windows 上的 J2534（04.04）pass-thru 驅動程式，把 comma.ai white panda 變成 `PANDA_white` 診斷介面，供已授權的 ODIS、DiagRA-D、VC-Tool 與其他 J2534 軟體使用，可選擇 CAN 匯流排並讀取電瓶電壓；需要 debug 版的 panda 韌體。
- **[Kia XCeed CD LKA and LFA on Hyundai Legacy CAN](https://github.com/Laser8eam/xceed-review)** — 2021 年 Kia XCeed CD 的移植筆記（comma four，以 openpilot 0.11.3 為基礎的本地移植），記錄其各自獨立的車道維持輔助（LKA）與車道跟隨輔助（LFA）狀態在 Hyundai Legacy CAN 上如何呈現，附只接收的 Python 觀察程式與離線測試，並以設計問題的形式提給 openpilot 與 opendbc 維護者。
- **[BluePilot lateral](https://github.com/BluePilotDev/bluepilot-lateral)** — 把 BluePilot 的 Ford 橫向控制做成函式庫（MIT），由 opendbc 分支掛載在 `opendbc/bluepilot_lateral/`：BluePilot 自己的橫向控制器與依轉向模組選用的韌體控制路徑、Ford 轉向模組對照表與辨識模組的讀取程序、CAN 訊息，以及對應的 panda 安全檢查。
- **[hk-road-data](https://github.com/rayduui/hk-road-data)** — 每月將香港運輸署道路資料轉換為小型離線檔案，供 sunnypilot 警示與顯示使用。
- **[rlogscan](https://github.com/mlouielu/rlogscan)** — 大量讀取 openpilot rlog 的命令列工具與 Python 函式庫（BSD-3-Clause-Clear）：可用車輛自己的 DBC 或自訂位元解碼 CAN，也能依名稱讀取任何 openpilot 訊息，資料來源可以是自己的路線或 commaCarSegments。
- **[openpilot-308-peugeot](https://github.com/pickle-dev-fr/openpilot-308-peugeot)** — 以唯讀方式逆向 2019 年 Peugeot 308 II（T9，手排）擋風玻璃攝影機的 CAN 連線，為日後移植打底：包含接頭腳位、量測數據，以及被動監聽分接器的 KiCad 電路圖。目前還不是可用的移植。
- **[RAV4 ARS510 radar findings](https://github.com/S3hlat/rav4-ars510-radar-findings)** — 以一台執行 sunnypilot 的 2025 年 Toyota RAV4，比對社群 ARS510 雷達研究的工作筆記、掃描腳本（Python）與佐證資料，也包含相關 opendbc PR 的重播驗證。
- **[2018 Honda Odyssey CAN map](https://github.com/Swieter/honda-odyssey-2018-can)** — 美規 2018 年 Honda Odyssey 的 CAN 對照表（Python，MIT），提供 DBC、JSON 與 CSV，每個訊號附定義、值列表與狀態；以 comma four 約 20 小時的錄製資料整理：動力系統匯流排 78 則訊息、259 個訊號，另含雷達匯流排。

## 行車紀錄、UI 與周邊

- **[comma-sync](https://github.com/sourylime/comma-sync)** — 同步並拼接 comma 行車影像。
- **[opview](https://github.com/eFiniLan/opview)** — 用手機透過 WebRTC 看行車 UI。
- **[Comma4-UI-Streamer](https://github.com/peterclampton/Comma4-UI-Streamer)** — 把 comma 4 UI 串流到瀏覽器。
- **[OpenPilotSiriShortcuts](https://github.com/twilsonco/OpenPilotSiriShortcuts)** — 設定導航目的地的 iOS 捷徑。
- **[eon-custom-themes](https://github.com/Coltonton/eon-custom-themes)** — EON／LEON／Two 開機畫面與主題。
- **[sunnyconf](https://github.com/Falseclock/sunnyconf)** — 透過區網用 Android App 調整 sunnypilot 參數的裝置端服務。
- **[sunnyconf-app](https://github.com/Falseclock/sunnyconf-app)** — sunnyconf 的原生 Android 客戶端：區網設定 sunnypilot 並瀏覽行程。
- **[roadviewer-ha](https://github.com/Qualified4/roadviewer-ha)** — 上傳並重播 openpilot 日誌的 Home Assistant App，同步顯示影像、車道與雷達。
- **[delamain](https://github.com/vonhex/delamain)** — 給 comma 上 sunnypilot 的自架 AI 行車助手（語音與遙測）。已失效（404，檢查日期 2026-11-24）。
- **[oceanfront-view](https://github.com/moistpope/oceanfront-view)** — 給 Fisker Ocean 中控螢幕的 Tesla 風格 HUD，由跑 sunnypilot 的 comma 裝置即時供資料。
- **[navdy-hud](https://github.com/geniuth/navdy-hud)** — 直接在已 root 的 Navdy HUD 上執行的 Android App，接收 comma 裝置經藍牙送出的行車資料，在 HUD 上畫出車道、前車、測速照相與盲點，不經過手機；README 為韓文。
- **[comma4-true-black](https://github.com/alanbixby/comma4-true-black)** — 實驗性工具，調整兩項顯示設定，嘗試修正 comma four 螢幕黑色區域微微泛紅或泛灰的問題，不需換分支或重刷；結束後還原原廠電壓並輸出報告。
- **[ka2-settings](https://github.com/diamondlim/ka2-settings)** — 給 KA2（openpilot 系 ADAS 盒，用於 BYD Sealion 7）的 Android 前面板：透過藍牙 SPP 顯示即時狀態、ACC 按鍵、盒端依 schema 提供的設定清單、調校列與溫度。
- **[SimSteer](https://github.com/140er/simsteer)** — 以畫面擷取搭配虛擬手把或方向盤，用 comma.ai openpilot 的視覺與規劃模型來開 Euro Truck Simulator 2、Assetto Corsa 與 Forza。
- **[op助手](https://github.com/mouxangithub/ai)** — 給各 openpilot 分支（sunnypilot、FrogPilot、dragonpilot 等）的裝置端 AI 助手：聊天調參、路線診斷、車輛適配、SecOC、Cabana CAN 分析與社群 Wiki RAG，並提供裝置上的網頁介面；README 為中文。已失效（404，檢查日期 2026-11-24）。
- **[CommaPlay](https://github.com/navipilot/commaplay)** — 在 comma 3 上執行的實驗性無線 CarPlay 接收模組：由裝置把 iPhone 的 CarPlay 畫面、聲音與觸控轉送到區網內的瀏覽器，不占用 openpilot 的螢幕；README 為中文。
- **[cviewdetector](https://github.com/Memberoffoxhound/cviewdetector)** — 給 openpilot 分支用的純 Python 子模組：偵測 CommaView 是否已安裝、是否有觀看者連線，讓 comma 4 螢幕改顯示小工具（第一個是附行車統計的指南針）取代鏡頭畫面，openpilot 警示仍疊在最上層；只負責顯示，不碰控制。參考整合為 TeslaPilot。
- **[CommaView overlay packs SDK](https://github.com/CommaView/overlay-packs-sdk)** — 撰寫 CommaView overlay pack 用的格式、檢查工具、文件與範例包，可把 openpilot 分支自己的畫面 HUD（路徑、停止標記、徽章、儀表、行車紀錄浮水印）加到 CommaView 對 comma 行車畫面的 Live View 上。
- **[Comma 4 Drive Visualizer](https://github.com/spanconstant5/comma4-visualizer)** — Windows 桌面程式（用一個腳本打包成單一 EXE），以類似 ui-alt／replay-clipper 的畫面重播從 comma 4 下載的 openpilot 路線：道路鏡頭影片、取自紀錄檔的遙測、雷達俯視圖與警示橫幅，並可匯出影片。
- **[T-UI](https://github.com/mlocoteta/t-ui)** — Android App（5 以上），在車機、平板或手機上顯示 openpilot／StarPilot 看到的內容（車道線、路徑、前車與其他車輛、啟用狀態、設定速度、速限、警示），透過 comma 的 Wi-Fi 熱點讀取唯讀的 HUD API；comma 端是另一個給 StarPilot 用的 [t-ui-comma-patch](https://github.com/mlocoteta/t-ui-comma-patch)。仍在開發中，尚未在實機上測試。
- **[Comma Clips](https://github.com/Jahnkeanater/Comma-Clips)** — 在本機架設的網頁介面，像本機版的 comma connect，透過 SSH 直接讀取 comma 裝置上的行程，從前路、廣角或駕駛鏡頭匯出全解析度 MP4 片段，可選擇疊加遙測資訊（車速、介入狀態、方向燈、前車、轉向）；在 Linux 桌機上執行，可用手機操作，另有不需電腦的 Android App。對裝置只讀不寫；在執行 sunnypilot 的 comma 4 上測試。
- **[comma.ai Home Assistant Integration](https://github.com/bscholer/home-assistant-comma-ai)** — Home Assistant 自訂整合，用你的 comma JWT 設定：在地圖上追蹤 comma 裝置的 GPS 位置、以感測器實體顯示裝置統計與使用資料，並可看即時的道路與駕駛鏡頭，與 comma connect 相機按鈕是同一串流。
- **[Asius app](https://github.com/asiusai/app)** — 給 Asius 與相容 openpilot 裝置的網頁、Android 與 iOS 周邊 App：藍牙配對與設定、終端機、傳送導航路線、透過 WebRTC 觀看即時鏡頭、以 Cabana 播放已錄路線、Android Auto 與 CarPlay，並以端對端加密中繼，可改用自架伺服器。
- **[CN7 Replay Tools](https://github.com/TheGoldenV/cn7-replay-tools)** — 兩個處理 2021 年式 Hyundai Elantra（CN7）上 sunnypilot 的 comma four 紀錄檔的工具：一個 Processing 4 草稿程式，把遙測疊加層（誰在駕駛、由原始 CAN 解出的踏板與煞車壓力、轉向扭力、G 值、前車距離）燒進影片並匯出 MP4；以及一個單頁瀏覽器檢視器，把車輛自身前雷達的追蹤目標畫在影片與俯視圖上。
- **[sunnypilot C4 Simplified Chinese UI](https://github.com/wise0759-commits/sunnypilot-c4-zh-cn)** — 非官方、鎖定版本的修補，為 comma four（C4／MICI）上的 sunnypilot 2026.002.004 提供簡體中文介面、高解析度中文字形圖集與適合小螢幕的文字排版；只改顯示層（不改控制），透過 SSH 安裝，具版本與校驗值檢查、備份與還原；README 為中文。
- **[naru studio (formerly Comma Dash Cam)](https://github.com/narupilot/studio)** — 早期階段的原生 macOS（Swift／SwiftUI）comma 裝置行車資料工作站，資料都在本機處理、對裝置唯讀：目前版本可把本機路線資料夾與 ZIP 編入持久的路線庫、整理 rlog／qlog 事件摘要並播放支援格式的影片；多鏡頭同步播放、遙測檢視、CAN／DBC 解碼、自訂版面與影片匯出仍在規劃中。
- **[CarrotHUD 3D](https://github.com/aabc88/carrot-hud-3d)** — Android App（Kotlin、Jetpack Compose、OpenGL ES 3.0；韓文文件），用 CarrotPilot（`k8` 分支）資料繪製橫向的 3D 鳥瞰行車 HUD，直接連到 comma 4 既有的 7000 埠 `/ws/compact_state` WebSocket，裝置上不需另外安裝，並結合 Naver Navi 的逐向導航與測速照相提醒；附可在電腦上測試的模擬與行車紀錄回放伺服器。
- **[Carrot HA (Volkswagen MEB)](https://github.com/helico717/carrot-ha)** — Home Assistant 整合與儀表板（MIT 類授權），從執行 carrotpilot 的 comma 收集 Volkswagen MEB 車款的車輛資料：行駛路線、電量、充電估算紀錄與 14 天電池歷史，另有可檢視與調整 carrotpilot 參數並附 wiki 說明的卡片；不提供遠端控制車輛。由 ID.4 的設定一般化而來；README 為韓文，另有英文版。
- **[Carrot Web Live Demo](https://github.com/joongyu01/Pilot_Demo)** — carrotpilot 的 Carrot Web 設定介面的非官方瀏覽器展示（MIT），不需裝置：以上游 `selfdrive/carrot/web` 建置網頁介面，並用 Pyodide 在瀏覽器內執行上游 aiohttp 伺服器，涵蓋 `carrot-wip` 與一個開發分支，分支更新時由 GitHub Actions 重新建置。
- **[naru mirror](https://github.com/narupilot/mirror)** — 唯讀的畫面鏡像專案（韓文文件），透過 WebRTC 把 comma four 的駕駛畫面與相機影像顯示在 Hyundai Gen5W 原廠車機上，並附車機用的 Android App；驗證以停車狀態為對象，README 註明僅靠軟體測試並不等於完成實車驗收。
- **[vf-trip-logger](https://github.com/tamcv90/vf-trip-logger)** — 給在 VinFast VF8 上執行 qmpilot 的 comma 3X／comma 4 使用的腳本（MIT，README 為越南文）：讀取 openpilot 已記錄的日誌，每趟行程後透過 Telegram 傳送報告，內容包括里程、電量與能耗、openpilot 駕駛比例、胎壓、12 V 電瓶、充電紀錄、停車位置，以及每週／每月彙總；只讀不寫，不會在車上 CAN 發送任何訊息，電池與胎壓資料需要在 MHU 埠接一個 red panda。作者已封存（唯讀，檢查日期 2026-12-17）。
- **[StarPilot Galaxy MCP](https://github.com/nonokirby/starpilot-galaxy-mcp)** — MCP 伺服器（Streamable HTTP 或 stdio），讓手機上的 Gemini 助理或其他 MCP 用戶端透過 StarPilot Galaxy 查看並修改 StarPilot openpilot 設定，可使用 Galaxy 的反向代理登入、Firestar Link 閘道或區網直連，自身端點以 OAuth 2.1 + PKCE 保護；設定項目即時從 Galaxy 探索，而非寫死在程式裡；README 註明整個專案由 AI 模型撰寫，使用風險自負。
- **[CommaAuto](https://github.com/fizzyfrys/comma-auto)** — 原生 Android App（Kotlin），把 openpilot HUD 投到車上的 Android Auto 主機（USB 或無線），支援 comma 3 / 3X / 4：在同一區網自動找到裝置，透過 openpilot 的 `webrtcd` WebRTC 服務串流道路、廣角或駕駛鏡頭畫面，提供 Full / Detailed / Minimal 三種 HUD 版面，可在 Coolwalk 分割畫面中與 Google Maps 或 Waze 並列；另附手機端檢視 App；靈感來自 CommaView、RiView 與 opview。
- **[AmapNavi SR](https://github.com/yuzucheng/amapnavi-sr)** — 面向 openpilot／CarrotPilot（comma 3/3X）的 Android 車機與手機應用（Kotlin），將即時 3D 智駕 SR 視覺感知、規劃軌跡、周圍車輛與盲區雷達與高德地圖即時車道級導航融合呈現。
- **[comma-telemetry](https://github.com/JBassett/comma-telemetry)** — 把 comma 裝置上的車輛與 openpilot 資料送到 Home Assistant（Python，MIT），只讀取車輛本來就在 CAN 上廣播的內容，不需 OBD 接頭或 openpilot 分支：位置、openpilot 狀態、駕駛統計與裝置健康狀況，有車輛設定檔的車型（Ford F-150 Lightning）另有電池與充電資料；可選擇轉送至 A Better Routeplanner。
- **[StarPilot for Home Assistant](https://github.com/natehuby76/starpilot-home-assistant)** — 給執行 StarPilot（含 Galaxy）的 comma 裝置使用的 Home Assistant 整合（MIT，可用 HACS 安裝）：到家前自動開暖氣與燈光、點按後才會動作的車庫門提示、停車位置、行程摘要、裝置與電瓶警示，並可選擇備份行車紀錄檔。
- **[C3 Mirror](https://github.com/yuzucheng/C3Mirror)** — 把 comma three 的 openpilot 畫面透過區網投到 Android 車機、手機或 iPhone 的 App 與裝置端服務（MIT，簡體中文文件），在相容的分支上可反向觸控。連線不需配對或密碼，請只在自己控制的網路使用。
- **[HUD Lab](https://github.com/greinermachine/hud-lab)** — 瀏覽器示範（JavaScript），用錄製的行車資料把 openpilot 的預測路徑畫成擋風玻璃 HUD，有路徑帶、時間點與 3 秒預覽三種樣式；不會存取你的攝影機。
- **[openpilot in-car dashboard](https://github.com/Swieter/openpilot-in-car-dashboard)** — 在車內本機運作的儀表板（HTML，MIT）：在 comma 裝置上執行，透過 comma 自身的 Wi-Fi 在 iPad 或 iPhone 上顯示即時 openpilot 行車資料，也能在電腦上重播已錄製的行程；不需雲端或帳號。為 2018 年 Honda Odyssey 打造，Honda 專屬部分僅適用該車及相近車型。

## 自架後端與安裝工具

- **[connect-killer](https://github.com/MoreTore/connect-killer)** — openpilot 連線功能的自架後端。
- **[retropilot-server](https://github.com/florianbrede-ayet/retropilot-server)** — 替代 comma 後端與儀表板。
- **[openpilot-installer-generator](https://github.com/sshane/openpilot-installer-generator)** — 產生自訂分支安裝程式。
- **[comma-analytics](https://github.com/clickityclickclickclick/comma-analytics)** — 自架 Grafana 儀表板，分析 comma／openpilot 行程。
- **[openpilot-tailscale](https://github.com/TurboCE/openpilot-tailscale)** — 安裝腳本，把官方 Tailscale ARM64 執行檔裝到跑 openpilot、CarrotPilot 或 FrogPilot 的 AGNOS 裝置上，執行檔與登入狀態保存在 /data，開機 90 秒後由 systemd timer 啟動；README 為韓文。
- **[StarPilot USB Recovery](https://github.com/StarPilotHQ/flash)** — 瀏覽器 USB 救援頁面（桌面版 Chrome，也架在 flash.firestar.link），以 comma 的 USB 燒錄工具為基礎，適用 comma 3、3X 與目前的 AGNOS 裝置：依選定的 StarPilot 分支或任何公開 GitHub openpilot 分支所指定的 AGNOS 版本燒錄，可清除 cache 與 userdata 成乾淨檔案系統，並可預先寫入 SSH 公鑰與 Wi-Fi 設定供首次開機使用。
- **[homeconnect](https://github.com/bamonroe/homeconnect)** — 以家用為優先、用 Rust 寫的自架 comma connect 伺服器（單一執行檔、SQLite 與磁碟檔案），實作 comma 的裝置協定，裝置只要改指向即可；透過受限的 SSH 金鑰拉取行車資料，並加上瀏覽器內的駕駛鏡頭／全解析度影像播放與日誌保留。
- **[openpilot-nix (nixpilot)](https://github.com/Princemachiavelli/nixpilot)** — 從可選的分支與補丁組建置 openpilot 整套軟體的 Nix flake；目前涵蓋 opendbc 測試、panda 韌體，以及每組補丁各一個可安裝的 openpilot 分支，下一步是主機端建置、AGNOS 使用者空間與以 Nix 為基礎的作業系統；未附授權檔。
- **[unchained](https://github.com/pfeiferj/unchained)** — 把 comma 裝置的錄影單向備份到自己電腦的工具（Go，MIT）：兩端執行同一個用戶端，檔案透過加密的 WebRTC 直接傳輸，刪除動作不會同步。
- **[DP Installer](https://github.com/herizon1054/Dpinstaller)** — Android App（Kotlin，MIT），用手機透過 USB ADB 把 openpilot 或各家分支安裝到 comma 3、3X 或 4，不需要電腦；經你同意後可刷入分支所需的 AGNOS 版本，也能還原先前的安裝。
- **[BogPilot self-hosted installer](https://github.com/BogPilot/self-hosted-installer)** — 自行架設 comma 自訂軟體安裝器網站的工具（僅用 Python 標準函式庫，MIT），可指向任意 GitHub 擁有者、儲存庫名稱與分支，解決 installer.comma.ai 只能複製名為 `openpilot` 之儲存庫的限制；出自 BogPilot 專案。

## 模型、訓練與研究

- **[Openpilot-Deepdive](https://github.com/OpenDriveLab/Openpilot-Deepdive)** — 駕駛模型深入研究。
- **[openpilot.distill](https://github.com/YassineYousfi/openpilot.distill)** — 用自己的行程蒸餾模型。
- **[openpilot.perception](https://github.com/cristianku/openpilot.perception)** — 從 comma 裝置的道路影像做 3D 物件感知與定位，獨立於 openpilot 駕駛模型訓練。
- **[openpilot-local-finetune](https://github.com/klebeer/openpilot-local-finetune)** — 在筆電上用自己的行程微調 openpilot 駕駛模型。
- **[openpilot_carla_model_finetuner](https://github.com/jagoff2/openpilot_carla_model_finetuner)** — 在 CARLA 收集置中行駛樣本、微調 openpilot 駕駛模型並匯出到 comma 3X。
- **[openpilot-desktop](https://github.com/luzijun360/openpilot-desktop)** — 在 Mac 或 Windows 上對行車影片跑 openpilot 駕駛模型，疊出 comma 同款車道線與路徑。
- **[mqb-eps-research](https://github.com/brendanballon/mqb-eps-research)** — 研究 VW MQB 電動輔助轉向韌體，想提升 openpilot 的轉向力道與反應；目前仍是離線研究，尚無實車驗證的修改。
- **[comma10k-baseline](https://github.com/YassineYousfi/comma10k-baseline)** — comma10k 分割基準。
- **[openpilot-pipeline](https://github.com/mbalesni/openpilot-pipeline)** — 端到端訓練流程。
- **[openpilot-supercombo-model](https://github.com/MTammvee/openpilot-supercombo-model)** — 使用 supercombo ONNX 模型。
- **[traffic-lights](https://github.com/sshane/traffic-lights)** — 紅綠燈辨識模型與資料。
- **[openpilot-models](https://github.com/happymaj11r/openpilot-models)** — 給 openpilot（carrot 分支）的自訂駕駛模型合集，可在裝置上的模型介面選擇下載。
- **[Comma.ai-Simulation-instruction](https://github.com/Aravindseenu/Comma.ai-Simulation-instruction)** — openpilot 搭配 CARLA 模擬說明。
- **[openpilot-iphone](https://github.com/sharsharshar/openpilot-iphone)** — 把 openpilot 駕駛模型轉成 Core ML、在 iPhone 上執行的原型 iOS App，前處理與輸出解析改用 C 實作，並畫出俯視的路徑與車道線；目前只在 GitHub 的 Mac 與 iPhone 模擬器 CI 上驗證過。
- **[alpamayo-op](https://github.com/ntcong/alpamayo-op)** — 在 comma/openpilot 行車紀錄上離線評估 NVIDIA Alpamayo 2 Edge 視覺-語言-動作駕駛模型：輸入錄下的鏡頭畫面與自車歷史，預測接下來 6.4 秒的路徑，並與實際行駛路徑及 openpilot 自身規劃比較；附上鏡頭槽位與視角對應的實測結果（VinFast VF7 資料）。
- **[openpilot-nnlc-tools](https://github.com/amzoo/openpilot-nnlc-tools)** — 整合好的工具組，用來為 openpilot／sunnypilot 訓練各車款專屬的 NNLC（神經網路橫向控制）模型，從處理收集到的行車紀錄到執行 Julia 訓練流程，並附現有 NNLC 模型列表；支援討論在 sunnypilot 論壇。
- **[openpilot-nnlc-tools (tto1979)](https://github.com/tto1979/openpilot-nnlc-tools)** — NNLC 訓練工具的分支，修正訓練出的模型與 openpilot／sunnypilot 執行時實際輸入不一致的問題（輸入順序、扭力正負號），加入 Adam 與較寬網路的訓練選項，並讓紀錄擷取器能平行處理大量 rlog。
- **[openpilot-attention](https://github.com/luzijun360/openpilot-attention)** — macOS 與 Windows 桌面 App，用一般網路攝影機離線執行 openpilot 原版駕駛監測模型（`dmonitoring_model.onnx`），估計頭部朝向與閉眼跡象，並以 openpilot 原版提示音給出分級分心提醒；README 為簡體中文，另附英文版。
- **[roadsense](https://github.com/PiotrTopa/chris-roadsense)** — 不限車種的鏡頭道路感知服務，在手機上執行 openpilot 的 MIT 授權駕駛模型（v0.11.1 `driving_vision` + `driving_policy`，或 supercombo v0.9.7），參考部署為執行 postmarketOS 的 Poco F1（ncnn／Vulkan），並透過 HTTP／WebSocket API 提供路徑、車道線、路緣與前車資訊；只提供資訊給駕駛，從不控制車輛。
- **[toyota-rav4-openpilot-research (formerly toyota-openpilot-research)](https://github.com/ds-sebastian/toyota-rav4-openpilot-research)** — Toyota RAV4（TSS 2／2.5）上 openpilot 的研究筆記、資料摘要、圖表與修補：LTA（角度）橫向控制受什麼限制、LTA 與 LKA 扭力控制的比較，以及 openpilot 如何驅動儀表上的 LTA 圖示與車道線顯示；修補會改動 panda 安全程式碼，僅供有人監督的測試。與作者的 ars510-radar 互為搭配。
- **[openpilot-bench](https://github.com/kofshower/openpilot-bench)** — 在 Apple Silicon Mac 上測試 openpilot 駕駛模型（`driving_supercombo.onnx`）的效能（tinygrad Metal、onnxruntime CoreML 與 CPU），並附獨立的閉環橋接程式，讓模型在 MetaDrive 模擬器中自己轉向與控速，涵蓋車道維持、車流、緊急煞車與變換車道，不需編譯完整 openpilot；README 以中文為主。
- **[supercombo-blindspot](https://github.com/yusufdxb/supercombo-blindspot)** — 可重現的分布偏移研究，對象是 openpilot v0.9.7 量產用的 `supercombo` 模型：在 CARLA 算繪的場景中，其不確定性輸出仍低於真實資料的 p95，等於「看不見」時不會發出訊號；而真實的夜間與眩光並不會讓它失準。
- **[OpenPilot on the 2022+ Toyota Tundra](https://github.com/davispitts/OpenPilot-22-Tundra)** — 為 2022 年後 Toyota Tundra 的 openpilot 橫向控制所做的逆向工程與移植工作，其 EPS 強制使用 Toyota SecOC：不提取金鑰，而是透過 UDS 安裝只存在 RAM 中的簽章程式，借用 EPS 自身的 SecOC 編碼器簽署轉向訊框；目前只在備用 EPS 上做台架測試，尚未在行駛中的車輛驗證。已失效（404，檢查日期 2026-12-10）。
- **[openpilot-coreml-iphone](https://github.com/workcaominh-gif/openpilot-coreml-iphone)** — 把 openpilot v0.11.0 駕駛視覺模型從 ONNX 轉成 Core ML 並在 iPhone 鏡頭畫面上執行的紀錄與程式碼：含自訂運算子轉換器、把 YUV 打包放進 Core ML 圖的轉換腳本、鏡頭到模型的透視轉換、車道線、路緣、前車與路徑帶的輸出解碼、Swift 參考檔、comma2k19 示範影片、iPhone 15 Pro 上模型階段 p50 4.1 ms，以及在隱藏狀態上加碰撞判斷頭的負面結果。
- **[comma model reports](https://github.com/commaai/model_reports)** — comma.ai 公開的評估報告，涵蓋隨 openpilot 發布的駕駛模型與駕駛監控模型，以每個模型一個報告資料夾的索引形式放在 commaai.github.io/model_reports。
- **[sunnypilot.speedlimits (Smartspeed)](https://github.com/cristianku/sunnypilot.smartspeed)** — 在 comma 4 上為 sunnypilot 做鏡頭辨識速限的研究專案（MIT）：小型神經網路從道路鏡頭讀取瑞士速限標誌，再由決策層決定要維持的車速；包含標註標誌用的行程審查網站，以及訓練網路並部署到車上的工具。
- **[dx-openpilot（原 dxm1-openpilot）](https://github.com/XylolabsInc/dx-openpilot)** — 編譯成 INT8、給 DEEPX DX-M1 NPU 執行的 commaai/openpilot 駕駛與駕駛監控模型（MIT），每個模型都以單一 NPU 圖執行、不退回 CPU；權重放在 Hugging Face，並附基準測試、清單檔，以及在測試路線上與 FP16 的逐模型一致度分數；僅供離線評估。
- **[openpilot-carla](https://github.com/M-Colley/openpilot-carla)** — Python 轉接器（MIT），把 openpilot 的模擬器接上 CARLA 1.0 做閉迴路駕駛實驗：把道路影像、運動、GPS 與模擬的 Honda Civic CAN 訊息送給 openpilot，再把 openpilot 的轉向與加減速指令套用到 CARLA 車輛上，兩個上游儲存庫都不需修改；需要 openpilot 1.0 以上，僅供模擬使用。
- **[openpilot 1.0 from Scratch in PyTorch](https://github.com/avikds/openpilot-1-0-from-scratch-in-pytorch-a-small-driving-policy-end-to-end)** — 教學專案（Python，附說明網頁），依 comma.ai openpilot 1.0 的 model card，用 PyTorch 從頭重建一個小型的端到端駕駛策略：視覺編碼器把每張畫面轉成少量 token、因果時序 transformer 預測未來 10 秒的移動軌跡，再以公式把軌跡轉成轉向曲率與加速度。
- **[NMPC lateral control on Nissan Leaf](https://github.com/Sanaznor71/openpilot-nmpc-lateral-control-nissan-leaf)** — 非線性模型預測控制（NMPC）橫向路徑追蹤專案（Python、CasADi/Ipopt），於 comma 3X 搭配 openpilot/FrogPilot 在 2025 Nissan Leaf 實車道路測試。
- **[npu-convert](https://github.com/asiusai/npu-convert)** — Python 工具，用來為 Asius Hexagon DSP NPU 轉換、校準、量化與評分 openpilot 模型（`big.safetensors` 與 `monitoring.safetensors`）。
- **[fs-openpilot](https://github.com/okaynils/fs-openpilot)** — 針對 Formula Student Driverless（方程式學生無人車）微調 openpilot 端對端駕駛模型：輸入相機畫面即輸出可行駛路徑與錐桶偵測，無需地圖或 SLAM，並附模擬工具。
- **[Driving model scoreboard](https://github.com/M-Gilly/driving-model-scoreboard)** — 依 BluePilot Discord 上 Ford 車主評論（2026-11-01 至 12-22）為 openpilot／sunnypilot 駕駛模型排名的網頁，較新的評論權重較高，可依車型與模型大小篩選；未附授權檔。
- **[AutoVision](https://github.com/mehdiacho/AutoVision)** — 影子模式視覺管線（Python，MIT），在電腦 GPU 上同時執行 openpilot 的 `driving_supercombo.onnx` 與 YOLO26s 物件追蹤，影像來自 Android 手機鏡頭或 MetaDrive 模擬器；僅供提示，不會控制實車。
- **[openpilot_autoware](https://github.com/Max-Bin/openpilot_autoware)** — 將 openpilot 的端到端駕駛模型（openpilot 1.0 的 Scarab 或 Springbok）作為 ROS 2 節點在 Autoware 車輛上執行：輸入一支前鏡頭影像，輸出規劃軌跡，不需 comma 裝置（Python，Apache-2.0）。僅限影子模式，未經驗證可用於控制車輛。
- **[Peugeot Expert K0 steering logs](https://github.com/48mc2npv9m-dot/expert-k0-logs)** — Peugeot Expert K0 小改款（自排、原廠 ACC）openpilot 移植的轉向紀錄片段（CC-BY-4.0，已去除隱私資訊），涵蓋該移植的五個版本，可比較不同轉向限制的效果。
- **[openpilot-gta6](https://github.com/hypery11/openpilot-gta6)** — 讓 openpilot 只靠畫面開《GTA VI》：在 Apple silicon Mac 上接收 PS5 Remote Play 串流，重新投影成虛擬擋風玻璃鏡頭，再把 openpilot 的轉向與速度指令轉成手把輸入。不改遊戲、不讀遊戲檔或記憶體，僅限劇情模式（Python，AGPL-3.0）。本清單維護者的專案。

## 文件與學習

- **[docs](https://github.com/optskug/docs)** — Toyota／Lexus／Subaru 等車款指南與歷史。
- **[docs](https://github.com/ophwug/docs)** — comma 裝置非官方修正與調整文件。
- **[comma-wiki-cn](https://github.com/12kv/comma-wiki-cn)** — 中文 comma／openpilot wiki。
- **[dragonpilot_wiki](https://github.com/dragonpilot/dragonpilot_wiki)** — dragonpilot wiki。
- **[Sunnylink Wiki](https://github.com/vinnie291/sunnylink-wiki)** — sunnylink.wiki 上由社群維護的 sunnypilot 百科：整理設定、開關、支援車款與駕駛模型，另有互動式 3D 駕駛模擬器、遙測重播分析器與設定顧問。
- **[Stop Sign Guide](https://github.com/alanbixby/stopsign)** — 互動式社群指南（網站 alphalong.bxb.gg），查詢你的車在 openpilot、sunnypilot 或 StarPilot 上能否自動為停車標誌與紅燈停車，並用 1:1 的實機錄影一步步示範如何在 comma four 上開啟 Alpha Longitudinal；與 comma.ai、sunnypilot、StarPilot 無關，並提醒偵測可能漏掉停車點。

## 閉源／商業（對照用）

- **[comma.ai shop](https://comma.ai/shop)** — 官方裝置與線組。
- **[comma Discord](https://discord.comma.ai)** — 主要社群。

## 相關列表

- [alteredorange/awesome-openpilot](https://github.com/alteredorange/awesome-openpilot) — 較早的清單，2023 後未更新。
- [Awesome](https://github.com/sindresorhus/awesome)

## 貢獻

歡迎開 PR 或 issue。每條一行、需開源且切題、直接連到倉庫、不放星數。閉源／商業只放對照區。

完整規則見 [CONTRIBUTING.md](CONTRIBUTING.md)，也可以用 issue 表單[推薦專案](https://github.com/hypery11/awesome-openpilot/issues/new?template=suggest-project.yml)。

## 授權

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

在法律允許範圍內，貢獻者放棄本作品的所有著作權。
