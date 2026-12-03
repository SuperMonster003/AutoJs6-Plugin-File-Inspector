<div align="center">
  <p>
    <source srcset="https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/app/src/main/res/mipmap-night/ic_launcher.png?raw=true" media="(prefers-color-scheme: dark)" />
    <img src="https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/app/src/main/res/mipmap/ic_launcher.png?raw=true" alt="File Inspector" width="128" />
  </p>

  <h1>File Inspector</h1>

  <p>檢查檔案資訊並驗證校驗和</p>

  <p>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/actions/workflows/ci.yml/badge.svg"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/releases"><img alt="GitHub release (latest by date)" src="https://img.shields.io/github/v/release/SuperMonster003/AutoJs6-Plugin-File-Inspector?label=Release"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/issues"><img alt="GitHub closed issues" src="https://img.shields.io/github/issues/SuperMonster003/AutoJs6-Plugin-File-Inspector?color=A24232&label=Issues"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/LICENSE"><img alt="GitHub License" src="https://img.shields.io/github/license/SuperMonster003/AutoJs6-Plugin-File-Inspector?color=534BAE&label=License"/></a>
  </p>
</div>

### 語言 (Languages)

README 提供以下語言版本:

- [简体中文 [zh-Hans]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-zh-Hans.md)
- 繁體中文 (香港) [zh-Hant-HK] # 目前
- [繁體中文 (台灣) [zh-Hant-TW]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-zh-Hant-TW.md)
- [English [en]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-en.md)
- [Français [fr]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-fr.md)
- [Español [es]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-es.md)
- [日本語 [ja]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-ja.md)
- [한국어 [ko]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-ko.md)
- [Русский [ru]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-ru.md)
- [العربية [ar]](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/.readme/README-ar.md)

### 項目簡介

檔案檢查器 (File Inspector) 是 AutoJs6 檔案管理器的配套插件. 在檔案管理器中對任意檔案選擇「檢查檔案」, 插件只把檔案讀取一遍, 就同時算出 CRC32, MD5, SHA-1, SHA-224, SHA-256, SHA-384, SHA-512 七種校驗碼, 並展示檔案的真實格式特徵、大小與頭部位元組, 一屏看全. 全程唯讀, 不申請儲存與網絡權限, 絕不修改原始檔案.

報告頁還內置「完整性驗證」: 把發佈方公佈的校驗碼貼進輸入框, 插件自動識別演算法並直接給出「相符 / 不相符」結論, 免去肉眼逐位比對長串十六進制的麻煩. 每條校驗碼與檔案標頭快照均可獨立複製; 複製整份報告或經系統面板分享前, 可選擇結構化 Markdown 或 JSON.

### 功能亮點

- 讀一遍, 全都有: 檔案只被順序讀取一次, 同時算出全部七種校驗碼, 大檔案不必按演算法分別等待多輪計算.
- 貼上即核對: 支援十六進制與指紋分隔、Base64、SRI, 以及完整的 `md5sum` / `sha256sum` 輸出行; 自動識別演算法, 貼上的檔案名稱不同時給出警告.
- 識破真實格式: 透過有界頭部與固定偏移位元組識別 26 種常見特徵, 為基於 ZIP 的 APK/JAR/Office 文件補充用途提示, 並按可列印字符比例與熵值估算文字或二進制內容.
- 頭部一覽: 以「十六進制 + ASCII」對照樣式展示檔案前 64 位元組, 並檢測 UTF-8 / UTF-16 / UTF-32 的 BOM 位元組序標記.
- 大小雙重核對: 同時顯示檔案管理器聲明的大小與實際讀取的大小, 檔案在讀取期間被改動會立即報錯, 幫助發現下載不完整或正在寫入的檔案.
- 進度可控: 大檔案讀取時顯示實時位元組數、讀取速度與預計剩餘時間, 隨時可以取消; 失敗後可一鍵重試.
- 結果即取即用: 校驗碼與檔案標頭快照均可獨立複製, 畫面上的完整結果可選 Markdown 或 JSON 後複製到剪貼簿或經系統分享面板發送, 全程不建立檔案.
- 舊演算法明示: MD5 與 SHA-1 標注 Legacy 徽章, 提醒它們已不適合作為安全證明.

### 使用方法

1. 從同一個官方 Release 下載 APK 及其同名 `.apk.sha256` 校驗檔案, 安裝 APK, 然後在 AutoJs6 的插件中心啟用它 (需要 AutoJs6 版本代碼 5268 或更高).
2. 升級前, 用已安裝的檔案檢查器檢查新下載的 APK; 首次安裝時請保留 APK, 啟用插件後再檢查它. 把校驗檔案中的 64 位 SHA-256 貼到完整性驗證欄, 只有顯示綠色相符才通過; 兩個檔案都應來自同一個可信的 HTTPS Release 頁面.
3. 開啟 AutoJs6 的檔案管理器, 找到想檢查的檔案; 任意類型的普通檔案均可.
4. 在該檔案的選單中選擇 "檢查檔案" (AutoJs6 6.8.1 起位於一級選單 "File Inspector" 中), 插件立即開始讀取並顯示進度, 完成後即可看到校驗碼, 格式特徵與頭部位元組.
5. 需要核對完整性時, 把發佈方公佈的校驗碼貼到「完整性驗證」輸入框並點按「驗證」: 綠色表示相符, 紅色表示不相符.
6. 點按校驗碼旁或檔案標頭下方的複製按鈕可取得單項結果; 選擇 Markdown 或 JSON 後可複製或分享完整報告, 按返回鍵回到檔案管理器.

> 校驗碼輸入支援純十六進制、`sha256: <值>` 或 `MD5=<值>` 等演算法前綴、`AB:CD:EF` 式指紋分隔、CRC32 的 `0x` 前綴、標準 Base64、`sha256-<base64>` 式 SRI, 以及 coreutils 的完整 `<十六進制>  <檔案名稱>` 或 `<十六進制> *<檔案名稱>` 行. 自動忽略大小寫與首尾空白; 摘要長度唯一時自動識別演算法, 貼上的檔案名稱不同時顯示警告.

### 可識別的格式特徵

校驗碼計算適用於任意可讀的普通檔案; 在此基礎上, 目前版本還能識別以下有界頭部或固定偏移格式特徵:

```text
ZIP, 7z, RAR 4, RAR 5, GZIP, XZ, BZIP2, Zstandard, LZ4, TAR, PDF, PNG, JPEG, GIF87a, GIF89a, WebP, MP4 / ISO-BMFF, EBML / Matroska, ELF, DEX, Java Class, Mach-O, PE, SQLite 3, WOFF, WOFF2
```

格式識別使用有界樣本以及 TAR 偏移 257、ISO-BMFF 偏移 4 的 `ftyp`、PE 頭指針等結構欄位, 只作快速提示, 不構成完整的格式合法性驗證; 可列印比例與熵值同樣是啟發式估算. 未命中特徵的檔案顯示為「未知」, 校驗碼仍然正常計算.

### 常見問題

#### 這個插件適合在甚麼時候用?

最典型的場景是核對下載檔案: 從網上獲取安裝包、韌體或文件後, 把發佈方公佈的 SHA-256 等校驗碼貼進插件, 立即知道檔案是否完整、有沒有被篡改. 它亦適合檢視被改過副檔名的檔案的真實格式, 或為任意檔案快速生成校驗碼以便存檔與比對.

#### 校驗碼「相符」能說明檔案是安全的嗎?

「相符」只說明檔案內容與公佈該校驗碼的那份檔案完全一致; 檔案是否可信取決於校驗碼的來源是否可信. 請優先使用官方渠道透過 HTTPS 公佈的 SHA-256 或 SHA-512. MD5 與 SHA-1 已能被人為構造碰撞, 插件將其標注為 Legacy, 不應作為安全證明.

#### 為甚麼有些檔案無法檢查?

常見原因: 檔案超過 8 TiB 上限; 檔案在讀取過程中被其他應用改動, 導致實際大小與聲明大小不一致; 或宿主授予的唯讀存取已失效. 錯誤提示會說明具體原因, 點按「重試」可再次檢查.

#### 檢查大檔案會不會很慢?

插件把檔案順序讀取一遍就同時算出全部七種校驗碼, 耗時主要取決於儲存讀取速度, 不會因為演算法多而成倍變慢. 讀取期間顯示實時進度, 隨時可以取消.

### 權限與安全

插件不申請儲存與網絡權限, 只能透過宿主臨時授予的唯讀 content 位址存取用戶選中的那一個檔案, 檢查結束後授權即失效, 無法觸及其他檔案. 來自檔案管理器的請求會逐項校驗動作標識、協議版本、content 位址結構、檔案名稱、MIME 類型、聲明大小與唯讀授權, 任何攜帶寫入或持久化授權的請求都會被直接拒絕. 檔案始終以流式唯讀方式處理; 記憶體中僅保留有界緩衝區、前 4096 位元組分析樣本、前 64 位元組展示快照與 4 位元組 PE 簽名窗口, 原始檔案絕不會被修改.

為保證檢查過程可控, 插件設有以下邊界:

- 單個檔案最大 8 TiB; 每次動作只處理一個目標檔案.
- 分析最多採樣檔案前 4096 位元組並額外保留 4 位元組 PE 簽名窗口, 展示的頭部仍為 64 位元組; 校驗碼輸入最長 512 個字符, 僅 coreutils 檔案名稱部分可使用非 ASCII 字符.
- 實際讀取大小與聲明大小不一致時, 判定為檔案已變化, 檢查失敗並給出提示.
- 校驗碼比對使用等長恒定時間比較; MD5 與 SHA-1 僅供舊資料核對, 不應視為防碰撞的安全證明.

### 插件介面

宿主 (AutoJs6) 透過以下標識發現並調用插件, 供插件或宿主開發者參考:

```text
service action: org.autojs.plugin.EXPLORER_ACTION
execute action: org.autojs.plugin.EXPLORER_ACTION_EXECUTE
plugin id: file-inspector
engine: explorer-action
variant: default
Explorer action id: inspect-file
MIME type: */*
required host build: 5268
```

目前版本在宿主檔案管理器中提供單檔案唯讀溢出選單動作, 不修改原始檔案, 亦不枚舉目錄. 插件未安裝或被停用時, 宿主自動回退到預設行為, 互不影響.

### Roadmap

已實現能力以上文與 Roadmap 勾選條目為準; 依賴額外 provider 的摘要演算法、批量校驗與宿主協議擴展等後續計劃集中維護在 Roadmap 中, 未勾選條目不代表目前版本已支援.

- [ROADMAP.md](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/ROADMAP.md)

### 版本記錄

#### v1.1.5

###### 2026/11/20

* `優化` 發行歷史由顯示原始文字的對話框改為獨立頁面, 按版本展開或收起: 收起時顯示日期與各類別的項目數, 展開後每個類別只標示一次, 可一次展開或收起全部, 開啟時展開最新版本; 副標題為外掛程式名稱
* `優化` 插件中心中的使用說明重新編寫, 分為開始使用, 主要功能, 運行要求與常見問題四部分
* `依賴` 附加 Jetpack Compose BOM 2026.09.00 (發行歷史頁)
* `依賴` 升級共用構建外掛程式版本 1.9.0 -> 1.9.1

#### v1.1.4

###### 2026/11/18

* `優化` 外掛程式圖示重新設計為透明背景的單色圖案, 在淺色與深色主題下均清晰可辨

#### v1.1.3

###### 2026/11/07

* `優化` AutoJs6 6.8.1 及以上版本的檔案選單中, "檢查檔案" 位於一級選單 "File Inspector" 之下 (舊版本 AutoJs6 中位置不變)

##### 完整記錄

- [CHANGELOG-zh-Hant-HK.md](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/app/src/main/assets/doc/CHANGELOG-zh-Hant-HK.md)

### 構建

```powershell
.\gradlew.bat :app:assembleDebug
```

Release 構建:

```powershell
.\gradlew.bat :app:appendDigestToReleasedFiles
.\gradlew.bat :app:verifyReleaseChecksums
```

構建與簽署參數由 version.properties 與 sign.properties 控制; 目前最低支援 Android 7.0 (SDK 24), 目標 SDK 37.

README、CHANGELOG 與 res/raw*/plugin_instruction.md 插件內說明均由 .python/generate_markdown.py 依據 .readme/ 與 .changelog/ 下的 JSON 語言資源和模板生成 (共 10 種語言). 修改文檔請編輯對應 JSON 後重新運行腳本, 不要直接改動生成的 Markdown.

### 相關連結

- AutoJs6 文檔: https://supermonster003.github.io/AutoJs6-Documentation
- Android 安全檔案分享: https://developer.android.com/training/secure-file-sharing


[16 KB page alignment and build verification](https://github.com/SuperMonster003/AutoJs6-Plugin-File-Inspector/blob/master/docs/16kb.md)
