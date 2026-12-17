# Lingmo OS 5.0 26b09（Lithium）

**發布日期：** 2026 年 12 月 17 日

本批次是 26b08 之後的一次大範圍更新：新增四個原生應用程式、SDK 的液態玻璃與彈簧動效體系、合成器的 Stage Manager 首個實作，以及讓 ISO 得以正常產出的構建鏈路修正。

### 新功能

- 新增原生照片應用程式 `lingmo-photos`：SQLite 圖片索引與背景目錄掃描、依拍攝日期分組的時間軸、相簿與成員關係、匯入、收藏與最近刪除；檢視器支援縮放、翻轉、全螢幕、幻燈片與前後切換，編輯模式提供亮度、對比、飽和度與色溫滑桿及旋轉、重設和另存副本，原圖不會被覆蓋。
- 新增字型檢視器 `lingmo-font-viewer`：以字型本身渲染預覽，支援安裝與移除、安裝狀態顯示、單一執行個體、桌面 MIME 關聯與雙擊開啟；安裝前驗證字型並原子寫入，同名不同字型會自動改名。
- 新增原生 Debian 套件安裝器 `lingmo-package-installer`：支援本機 `.deb` 拖放與確認安裝，透過 PackageKit D-Bus 互動交易讀取真實進度、錯誤與完成狀態，並允許 PolicyKit 彈出圖形授權對話框。
- `lingmo-music-player` 介面全面重新設計：六頁側欄導覽（正在播放、音樂庫、播放清單、本機檔案、設定、全螢幕歌詞）、本機音樂庫管理與檔案匯入、專輯封面與 `.lrc`/內嵌歌詞、播放佇列與隨機/單曲/清單循環、迷你播放列，主題跟隨系統並支援應用程式內淺色/深色覆寫。
- `lingmo-appstore` 依參考商店重做介面：側欄七個一級入口（探索、創作、工作、遊戲、開發、類別、已安裝），新增探索頁、類別頁、分區頁、搜尋結果頁、應用程式詳細頁與已安裝頁；引入來源標記體系與官方 > Flatpak > Debian 的來源優先順序。
- `lingmo-clock` 改為無側欄的四頁時鐘（世界時鐘／鬧鐘／碼表／計時器）：世界時鐘以 Natural Earth 陸地輪廓繪製明暗地圖並繪製晨昏線，城市依經緯度落點、可搜尋新增與拖曳排序；鬧鐘改為卡片網格，碼表支援數位/類比錶盤與分段標色。
- `lingmo-compositor` 交付 Stage Manager 首個實作切片：獨立於虛擬桌面的 StageGroup、依 Desk 隔離的群組選擇、視窗可見性與焦點協調、每輸出群組歸屬、可捲動 Aurora 側欄與受控視窗快照；群組切換保留視窗幾何。
- `lingmo-compositor` 與 `lingmo-sdk` 新增 `ext-background-effect-v1` 協定與 LookPack 基礎，用戶端可請求模糊其表面某一區域背後的內容，控制中心的玻璃與圓角跟隨目前 LookPack。
- `lingmo-sdk` 新增共享側欄控制項 `SidebarList` / `SidebarItem`，統一導覽項目的圖示、選取、懸停、按下、焦點與鍵盤操作，並提供通用右鍵選單回呼。
- `lingmo-sdk` 新增 `ui/motion.h`：控制項動效統一為可中斷彈簧（阻尼 + 剛度），依影格間隔積分；控制項不再各自寫死時長與曲線。
- `lingmo-sdk` 實作控制項級液態玻璃：視窗每影格先繪製不含玻璃控制項的 Backdrop，玻璃控制項取自身區域模糊或折射後鋪進形狀；按鈕與下拉觸發器共用同一材質實作。
- `lingmo-compositor` 完善啟動台資料夾：依成員共有的桌面分類自動生成本地化名稱並遷移舊的預設名稱，支援資料夾內拖曳排序、拖出應用程式與僅剩單一應用程式時自動解散。
- 帳戶建立從安裝期移到初始設定：`lingmo-initial-setup` 在首次設定中建立帳戶，`lingmo-installer` 移除安裝期使用者建立。
- `lingmo-installer-config` 重做安裝類型與品牌介面：只保留並預設選取「一般安裝」，右側顯示新的 Lingmo 桌面預覽圖，樣式對齊 SDK 的顏色、圓角、按鈕、輸入框、清單與進度條。
- 新增獨立的 `scripts/immutable/` 構建流水線（Phase 1），產出帶 `/install/` 承載的不可變映像與 VM PoC；預設 Live 流水線、設定與產物命名維持不變。
- `lingmo-filemanager` 的「此電腦」支援資料夾與磁碟雙擊開啟、統一右鍵選單、屬性檢視及可移除裝置退出，退出成功後透過系統通知提示安全移除。
- `lingmo-sdk` 的上一頁/下一頁改為共享 `NavigationButtons` 控制項（一塊板 + 1px 髮絲線），檔案管理員、檔案選擇器與設定視窗統一複用。
- `lingmo-sdk` 全域狀態列選單彈出項目顯示應用程式提供的主題圖示與快速鍵，沒有快速鍵的項目不再顯示占位。

### 更新

- 執行工作區統一版本輪轉（PATCH 18 觸發）：除 `lingmo-sdk` 外所有套件 MINOR +1、PATCH 歸零，各儲存庫同步 `debian/changelog` 與版本事實來源；`lingmo-sdk` 維持 `5.5.1+lingmo5u1`。
- 桌面中繼套件 `lingmo-meta` 新增依賴 `lingmo-reminders` 與 `lingmo-graphics`，安裝完整桌面時一併安裝提醒事項應用程式與 CSS 主題引擎執行庫。
- `lingmo-package-installer` 桌面入口與關於對話框改用圖示主題中的 `lingmo-debinstaller`，不再安裝自繪圖示；新增 OBS 上傳工作流程。
- 工作區規範明確：所有桌面應用程式必須接入全域應用程式選單且包含「說明 → 關於<應用程式名>」；第一類應用程式必須使用 `SidebarList` / `SidebarItem` 繪製側欄導覽；每次提交必須寫入根 `CHANGELOGS`，並規定 PATCH 上限與多語系發布流程。
- 補齊多儲存庫翻譯完整性與 `lingmo-compositor` 多語系目錄；修正指標加速曲線的授權宣告。
- `lingmo-sdk` 調整 Classic 模式按鈕背景與邊框顏色，修正 `HeaderButton` 懸停動畫的啟動方式。

### 優化

- `lingmo-sdk` 將控制項級玻璃收成一處 `paintGlassSurface()`：Backdrop 取樣與模糊、薄幕、形狀之外的陰影、有方向的光邊及無離屏表面時的實色回退只此一份；按鈕與下拉觸發器只透過 `GlassSurfaceState` 表達差異。
- 玻璃材質細節統一：邊光改為整圈閉合路徑上的縱向漸層，底邊不再是一道白線；下拉觸發器去掉內側暗輪廓；標籤列改為真正的凹槽與帶真實陰影的選取片；文字框與搜尋框改為單層平填充、不描邊不做漸層。
- 抬升板統一到法線驅動的 rim，`strokeLitRim()` 移除；玻璃按鈕的漣漪改為平鋪狀態層 + 觸點脈衝，不再出現橫貫按鈕的灰帶。
- `lingmo-aurora` 外殼動效收上控制項那套彈簧數值，取代先前散落在狀態列、Dock、工作區、控制中心與登入畫面裡的五套節奏。
- `lingmo-compositor` 高效工作列尺寸與狀態區細節：應用程式圖示隨工作列高度縮放、啟動器使用獨立圓形按鈕、托盤間距收緊、電池圖示恢復 22:16、控制中心電源圖示縮為緊湊圓形按鈕，並新增相應回歸測試。
- `lingmo-settings` 外觀頁與桌面與 Dock 頁的預覽依圖片比例鋪滿並裁切，強調色外環與內部填充統一為圓形，控制項風格補上經典與液態玻璃兩張預覽圖。
- `lingmo-clock` 統一世界時鐘城市、數位時間與操作按鈕欄，長城市名依欄寬省略，移除標題列本機三點選單並接入全域選單。
- `lingmo-photos` 檢視器標題列工具配置與首頁快捷入口重排，圖示工具帶改用 SDK `RoundImageButton`，操作統一經全域選單提供。

### 問題修復

- 修復 `lingmo-initial-setup` 完成頁帳戶建立停滯：已發布的 1.5.0 套件要求 systemd 執行 `/usr/libexec/lingmo-initial-setup/finalize`，實際卻安裝為 `lingmo-initial-setup-finalize`；現快進發布路徑修正，並明確宣告 `udev` 建置依賴以解開 Debian Testing 的 `unresolvable`。
- 修復首次設定工作階段黑屏：工作階段現透過 `lingmo-wayland-session` 啟動合成器、工作階段服務與桌面，初始設定應用程式由 XDG 自啟動全螢幕顯示，完成後登出該工作階段。
- 修復 ISO 構建鏈路：`tools/ci/download-broadcom.sh` 從失效的 `-32` 更新到 `-33` 並同步 SHA-256；`lingmo-hacks.chroot` 掛鉤改為重新安裝 `lingmo-base-files` 並從 `/usr/lib/os-release` 讀取 `BUILD_ID`，避開套件安裝階段可能被替換的 `/etc/os-release`。
- 修復 `lingmo-sdk` 中 Flatpak 應用程式進不了選單：`paths::dataDirectories()` 先前從不讀 `XDG_DATA_DIRS`，現正確納入工作階段額外資料目錄，Flatpak 匯出的項目、hicolor 圖示與 MIME 類型可被掃描。
- 修復 `lingmo-settings` 搜尋框下方的白色亮帶：側欄頂部漸隱層強度現跟隨清單被裁切的量，靜止在頂部時為 0。
- 修復 Liquid Glass 按鈕的洋紅色背景（補齊缺失的中性半透明背景配方）並增加渲染回歸測試。
- 修復啟動台資料夾黑色背景與退出後的圖示恢復：開啟前擷取並模糊啟動台目前畫面作為卡片底圖，依 desktop ID 啟動成員。
- `lingmo-appstore` 修復安裝按鈕反映已安裝狀態、來源優先順序、首頁卡片可點擊、重新整理圖示字形與 SDK 圓角同心；安裝進度改為按鈕下方同寬進度條，搭配暫停/繼續與取消、跨頁面狀態保留及安裝成功提示。
- `lingmo-photos` 修復橫直向編輯預覽比例、翻轉未寫入匯出副本、玻璃側欄下工作區半透明、標題列侵入視窗控制區域及資料庫跨執行緒存取。
- `lingmo-package-installer` 修復底部操作按鈕重疊、重複應用程式選單名稱、拖入套件與左右卡片樣式不一致。
- `lingmo-installer` 修復首次啟動網路權限：`networkcfg` 移除複製連線中的 `permissions=` 使用者限制，避免首次建立的真實帳戶無權使用已儲存網路。
- `lingmo-compositor` 修復關閉啟動台資料夾後的圖示恢復與應用程式啟動；`lingmo-filemanager` 修復此電腦目錄與磁碟卡片的指標事件及屬性對話框高度。
- 修復 `lingmo-sdk` 玻璃按鈕漣漪灰帶、經典控制項懸停動畫與多儲存庫翻譯缺項。

### 發布範圍與下載

本發行說明涵蓋 26b09 批次中已發布的軟體套件變更。映像為 `lingmoOS-5.0-unstable-26b09-desktop-amd64.iso`，大小 3.06 GiB（3.29 GB），SHA-256 為 `f4185306101cc89da24328050aa3d3a35f6ec03a72157006b67243f8adf87494`。

ISO 透過 [OneDrive](https://1drv.ms/f/c/66ff153d0c4582c9/IgCnxZNhEffjS5VTUh-r8lixAcOKnjtpejcoTTHDryUIVQw?e=xj3wXR) 與 [Google Drive](https://drive.google.com/drive/folders/1DM5m9BISfVXHwtkzs94XK4ff1FujQaUA?usp=drive_link) 兩個網盤資料夾發布，請在資料夾中選取上述 ISO 與 `sha256sum.txt`，下載後以 `sha256sum --check --ignore-missing sha256sum.txt` 校驗。Stage Manager、LookPack 與不可變映像流水線的真機、多顯示器與 GPU 驗收仍在進行；其餘未單獨說明的功能依各元件回歸測試覆蓋。
