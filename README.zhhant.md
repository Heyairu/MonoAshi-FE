# MonoAshi（物語 Assistant）

**繁體中文** · [English](README.md) · [日本語](README.ja.md)

![Monogatari Assistant](Title.png "Monogatari Assistant")

> 專為小說與故事創作者打造的開源跨平台寫作工具。將正文、章節、大綱、角色、世界觀、時間軸、寫作進度與校稿集中在同一個本機專案裡，從靈感到定稿不必來回切換軟體。

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE.md)
[![Version](https://img.shields.io/badge/Version-0.9.31-006a60)](dart_edition/pubspec.yaml)
[![Languages](https://img.shields.io/badge/UI-繁中%20%7C%20EN%20%7C%20JA-006a60)](dart_edition/assets/help/manifest.json)
[![Flutter](https://img.shields.io/badge/Flutter-Material%203-02569B?logo=flutter)](dart_edition/pubspec.yaml)

[官方介紹網站](https://heyairu.github.io/MonoAshi-FE/) · [下載最新版本（Releases）](https://github.com/Heyairu/MonoAshi-FE/releases) · [使用指南](docs/GUIDE.md) · [問題回報](https://github.com/Heyairu/MonoAshi-FE/issues)

---

## 畫面預覽

![MonoAshi 章節與正文編輯工作區](docs/assets/screenshots/writing.webp)
<sub>章節與正文編輯工作區（展示專案《星海之間》）</sub>

| 角色設定 | 世界設定 |
| --- | --- |
| ![MonoAshi 角色設定工作區](docs/assets/screenshots/characters.webp) | ![MonoAshi 世界設定工作區](docs/assets/screenshots/world.webp) |
| **時間軸與狀態快照** | **文本校正** |
| ![MonoAshi 時間軸工作區](docs/assets/screenshots/timeline.webp) | ![MonoAshi 文本校正工作區](docs/assets/screenshots/proofreading.webp) |

---

## 一般作者最常用的核心功能

### 日常撰寫與稿件管理
- **章節樹與純文字正文編輯器**：以資料夾與章節階層自由整理長篇稿件（含字數統計與搜尋），保留乾淨專注的寫作版面。
- **中文與多語排版友善**：支援行首自動留空、可自訂的全形／半形縮排、標點符號面板（快速插入全形／半形與常用符號），以及雙擊選詞／三擊選顯示行與覆寫模式切換。
- **寫作目標與進度儀表板**：可側邊常駐或依視窗自動收合，即時追蹤：
  - **每日目標**（預設 1,000 字，跨本機所有作品計算淨增字數）
  - **本章字數／全書字數**（預設 2,000／100,000 字，支援全域預設與單一專案覆寫）
  - **更新計畫、伏筆回收與追蹤校訂進度**
- **進階搜尋與取代**：支援一般文字與正則表示式、大小寫、全字拼寫、全半形比對，以及略過標點符號／略過空白字元；所有選項集中於 Ribbon「搜尋」頁，切換後即時更新結果。
- **正文標記、註記與專案短語庫**：用 UUID 標記連結角色、地點、事件、伏筆或計畫（目標更名時自動維持連結），並可加入作者註記與高亮；透過 `;;` 或 PoppinSense 快速插入常用句式與固定段落。
- **本機儲存、自動備份與匯出**：作品保存為本機 `.mnproj` 專案檔；**自動儲存**與獨立資料夾／容量上限的**自動備份**分開設定，降低遺失風險。支援將選定範圍匯出為正文閱讀稿（`.txt`／`.md`）、設定資料閱讀稿（`.md`）或局部專案交換（`.xml`），可輸出單檔或分檔 ZIP。（DOCX／PDF 選項目前停用。）

### 故事企劃與設定整理
- **大綱與計畫規劃**：集中管理故事大綱、**伏筆追蹤**（未揭露／已揭露狀態）、**更新計畫**與**靈感資料夾**。
- **角色、關係圖與姓名產生器**：整理角色檔案、屬性與互動式關係圖；歡迎頁內建**姓名產生器**，支援東亞（中／日／韓）與英語系（英／美／加／澳）及中／英／日顯示語系。
- **世界觀與物品管理**：以階層式樹狀結構管理地點，並以專用／半專用／非專用三種模式管理物品定義、實例與歸屬數量。
- **時間軸與 Scene 狀態快照**：在主時間軸上編排多條故事線與事件順序，透過 Tick 投影查看某個時點的角色、地點與物品狀態；個別設定頁亦提供微型時間軸。
- **寫作輔助資料**：
  - **詞語參考**：以分類與子分類整理近義詞、詞性、情感傾向、釋義與例句，支援匯入匯出。
  - **文字色票**：將描寫詞彙綁定精確色值，依 OKLab 色差查找相近顏色詞（純參考用途，不改變正文顏色）。

### 校稿與修訂
- **文本校正**：檢查引號／括號閉合、標點異常、標點格式統一、贅字頻率與行尾規則（可設定逗號、刪節號、破折號等例外）。
- **修訂追蹤**：建立本機比較基準（checkpoint），在校稿窗格中檢視正文與結構化設定的差異，並透過雙環儀表掌握新增與校訂比例。

---

## 介面與離線支援

- **三種工具列模式**：提供 **Full**（完整 Ribbon，桌面預設）、**Moderate**（單行圖示＋文字，行動裝置預設）與 **Concise**（精簡純圖示），可依裝置自動或手動切換。
- **三語介面免重啟切換**：完整支援**繁體中文、English、日本語**，可跟隨系統或手動指定，切換時保留目前編輯狀態。
- **內建離線說明中心（F1）**：無須網路即可搜尋 **64 篇**完整說明（繁中／英／日三語皆備）；按 `F1` 開啟目前功能說明，`Shift+F1` 可點選畫面控制項查看說明。

### 常用鍵盤快捷鍵

| 操作 | Windows／Linux | macOS |
| --- | --- | --- |
| 新建／開啟／儲存／另存 | `Ctrl+N`／`O`／`S`／`Shift+S` | `⌘N`／`O`／`S`／`⇧S` |
| 復原／重做 | `Ctrl+Z`／`Shift+Z`（或 `Y`） | `⌘Z`／`⇧Z` |
| 搜尋／取代 | `Ctrl+F`／`Ctrl+H` | `⌘F`／`⌘⌥F` |
| 開啟模組切換器 | `Ctrl+Shift+M` | `⌘⇧M` |
| 快速跳轉模組 | `Ctrl+0`～`9`（`0` 首頁、`1` 正文、`2` 章節、`3` 大綱、`4` 角色、`5` 世界、`6` 時間軸、`7` 物品、`8` 設定、`9` 說明） | `⌘0`～`9` |
| 離線說明／點選求助 | `F1`／`Shift+F1` | `F1`／`Shift+F1` |

---

## 進階與選用整合

一般作者完全不需要設定這些功能即可離線寫作；若有進階工作流需求，可視需要啟用：

- **Copilot（自備 API Key）**：直接連線至你設定的 AI 服務商。Chat 可直接使用；Ask／Plan 預設依建置旗標關閉，且 Plan 僅提供唯讀提案與驗證，Agent 尚未開放。
- **MCP 唯讀整合**：授權本機支援 stdio MCP 的 Host 唯讀查詢目前作品（7 個工具，授權預設 8 小時到期）。
- **內網 P2P 同步與即時協作**：於相同區網內透過配對與加密通道交換快照或進行即時協作（協作 schema `8`，專案格式 `1.24`）。

詳細限制與安全性說明請見[統一說明文件](docs/GUIDE.md)與[統一 API 文件](docs/API.md)。

---

## 開始使用

### 給作者（直接下載使用）

1. 前往 [GitHub Releases](https://github.com/Heyairu/MonoAshi-FE/releases) 下載對應平台的版本（各平台發布與驗收狀態以 Releases 頁面與[使用指南](docs/GUIDE.md)為準）。
2. 首次啟動時會引導設定顯示語言、主題、工具列模式、自動儲存／備份與預設筆名。
3. 建立新專案後即可開始寫作；遇到任何操作問題，隨時按 `F1` 開啟離線說明。

### 給開發者（從原始碼建置）

主要 Flutter 專案位於 `dart_edition/`，需求為 Dart `^3.12.1`；`pubspec.yaml` 中 Flutter Quill 相依註記要求 Flutter 3.44 以上。原生 Rhodanthe 文字分析引擎另需 Rust／Cargo（工具鏈見 `dart_edition/rust/rust-toolchain.toml`）。

```powershell
cd dart_edition
flutter pub get
flutter run
```

常用檢查指令：

```powershell
flutter analyze
flutter test
```

修改 Freezed 或 Riverpod annotation 後，重新產生程式碼：

```powershell
dart run build_runner build --delete-conflicting-outputs
```

更多格式、政策、Rust 與發布檢查請見[開發與驗證說明](docs/GUIDE.md#10-驗證建置與發布)。

---

## 文件導覽

目前 App 版本：`0.9.31` ｜ 專案 `.mnproj` XML 格式：`1.24`

| 文件 | 內容 |
| --- | --- |
| [統一說明文件](docs/GUIDE.md) | 完整功能操作、保存與備份、快捷鍵、開發環境、架構及發布 |
| [統一 API 文件](docs/API.md) | MCP、專案檔案、Rhodanthe、Copilot adapter、P2P 與協作介面 |
| [文件中心](docs/README.md) | 文件分工、版本依據與維護規範 |
| [參考文件索引](docs/SOURCES.md) | 保留的專題規格、設計文件與發布驗收紀錄 |
| [宣傳網站原始檔](docs/index.html) | GitHub Pages 介紹頁原始碼與[發佈維護說明](docs/WEBSITE.md) |

---

## 授權與致謝

原始碼採 [Apache License 2.0](LICENSE.md) 授權，另見 [NOTICE](NOTICE.md) 與[商標說明](TRADEMARKS.md)。Monogatari Assistant™ 與其標誌為 Heyairu（部屋伊琉）的商標。

Logo 靈感來源於 ProgrammingVTuberLogos / GitHub@Aikoyori。
