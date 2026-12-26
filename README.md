# GameClock Overlay v0.3.3

Windows 11 x64 透明置頂時鐘，可選擇透過 RTSS 在遊戲畫面中顯示時間。
C# 15 + **Avalonia 12.2.2** + .NET 11，MIT 授權。沒有網路請求、遙測、遊戲注入、自製 DirectX Hook、背景服務或管理員權限需求。

v0.3.x 是以 Avalonia 重新開發的新版，與原 WPF v0.2.0 分開保存、分開設定；v0.2.0 的程式碼、Tag 與 Release 不受影響。

## English overview

GameClock Overlay is a transparent, always-on-top desktop clock for Windows 11 x64, rebuilt on Avalonia 12.2.2 and .NET 11. It shows local time in 24- or 12-hour format with optional seconds, a chosen font, color, size and opacity, at a screen corner or a free position.

Version 0.3.x adds an optional **in-game clock through RTSS (RivaTuner Statistics Server)**. RTSS is a separate program that you install yourself; it is not bundled or downloaded. GameClock Overlay can optionally start an installed RTSS when it starts (on by default, only while the in-game clock is on; RTSS itself asks for administrator rights). MSI Afterburner is not required. GameClock Overlay only writes its own text into RTSS shared memory: it does not change RTSS settings or other apps' on-screen displays, and it never injects into games.

Click-through can be unlocked with **Ctrl + Alt + Shift + F10** or the tray menu. The interface supports Traditional Chinese, English and Japanese. Requires the [.NET 11 Runtime x64](https://dotnet.microsoft.com/en-us/download/dotnet/11.0) **11.0.1 or later** (Microsoft.NETCore.App, includes the 2026-12-08 security update; framework-dependent package). The Desktop Runtime is not required, but Desktop Runtime 11.0.1 or later also works because it includes the .NET Runtime.

Download the [v0.3.3 Windows x64 ZIP](https://github.com/Kaido-MSVC/GameClockOverlay/releases/download/v0.3.3/GameClockOverlay-v0.3.3-win-x64.zip) and check it against [SHA256SUMS-v0.3.3.txt](https://github.com/Kaido-MSVC/GameClockOverlay/releases/download/v0.3.3/SHA256SUMS-v0.3.3.txt).

## 啟動與使用

正式版本為 [v0.3.3](https://github.com/Kaido-MSVC/GameClockOverlay/releases/tag/v0.3.3)。下載後，請使用 [SHA256SUMS-v0.3.3.txt](https://github.com/Kaido-MSVC/GameClockOverlay/releases/download/v0.3.3/SHA256SUMS-v0.3.3.txt) 核對 Windows x64 ZIP。若要使用遊戲內時鐘，請另行安裝 RTSS，並依照下方的 [RTSS 設定](#遊戲內時鐘rtss) 啟用。

1. 安裝 [.NET 11 Runtime x64](https://dotnet.microsoft.com/en-us/download/dotnet/11.0)：需要 **.NET Runtime 11.0.1 以上**（Microsoft.NETCore.App，含 2026-12-08 安全性更新）。不需要 Desktop Runtime；已安裝 Desktop Runtime 11.0.1 以上也可以，因為它內含 .NET Runtime。
2. 完整解壓縮 [GameClockOverlay-v0.3.3-win-x64.zip](https://github.com/Kaido-MSVC/GameClockOverlay/releases/download/v0.3.3/GameClockOverlay-v0.3.3-win-x64.zip)，執行 `win-x64/GameClockOverlay.exe`。請保留所有 DLL、JSON、文件與 `licenses/`。

本套件是未簽章的 framework-dependent 版本，不包含 .NET Runtime。

### 桌面時鐘

- 24 小時或 12 小時制，可選秒數；字體、顏色、大小（16–96 DIP）、不透明度（25–100%）。
- 四角或自由拖曳，可指定螢幕與邊緣內縮；可選擇使用整個螢幕邊界。
- 可設定永遠置頂、滑鼠穿透。**Ctrl + Alt + Shift + F10** 會解除穿透、顯示時鐘並開啟設定；也可從系統匣或再次執行 EXE 恢復。
- 關閉設定視窗後時鐘仍常駐系統匣；從系統匣或設定的「結束程式」退出。
- 介面主題（系統／淺色／深色），語言（依系統／繁體中文／English／日本語）。

### 遊戲內時鐘（RTSS）

- **需要使用者自行安裝 RTSS**（從 Guru3D 官方網站取得）。本程式不附帶、不下載 RTSS；不需要 MSI Afterburner。
- 「啟動 GameClockOverlay 時自動啟動 RTSS」（預設開啟）：只在已勾選遊戲內時鐘時生效；RTSS 已在執行時不會重複啟動。RTSS 本身要求系統管理員權限，因此 Windows 會顯示使用者帳戶控制提示；本程式維持一般權限。
- RTSS.exe 依序從手動指定的路徑、Windows 登錄、常見安裝位置偵測；也可在「遊戲顯示」分頁手動選擇。結束本程式時不會關閉 RTSS。
- 為了安全，只會啟動由 RTSS 發行者（MICRO-STAR INTERNATIONAL）有效簽署的 RTSS.exe；簽章驗證不連網。
- 在 RTSS 中開啟「Show On-Screen Display」，再到「遊戲顯示」分頁勾選「在遊戲中顯示時鐘（透過 RTSS）」。啟動順序不拘，RTSS 晚啟動、中途關閉或重新啟動時會自動重新連線。
- 時間格式沿用桌面時鐘的秒數與 12／24 小時制；字型、大小、顏色由 RTSS 的 OSD 設定決定。
- 位置：右上（全新設定的預設值）、右下、左下，或「依 RTSS 設定」（RTSS 預設為左上）。為了不移動其他 OSD 程式的文字，本程式會使用排在最後的 OSD 槽；後面已有其他程式時，會暫時改回 RTSS 設定的位置，並在「實際位置」說明原因。
- 停用或結束程式時會清除自己的 OSD 項目，不動其他程式的項目。
- 能否在遊戲中顯示，取決於 RTSS 對該遊戲的支援；使用者已在 Final Fantasy IX 與 Rune Factory 3 Special 的全螢幕畫面確認可以顯示。

## 設定

`%LOCALAPPDATA%\GameClockOverlay-Avalonia\settings.json`，變更後約 450 ms 合併儲存，退出時再次同步儲存。原子替換並保留 `.bak`；格式損壞時先保留 `.invalid-*` 副本，再嘗試備份或預設值。

與 WPF v0.2.0 的 `%LOCALAPPDATA%\GameClockOverlay\settings.json` 完全分開。「一般」分頁的「複製匯入舊版設定」只讀取舊檔，不會寫回。

## 已知限制

- 真正獨佔全螢幕不保證桌面時鐘可見；需要在遊戲中顯示時請使用 RTSS 遊戲內時鐘。
- RTSS 共享記憶體只支援 v2.14–v2.21（本機實測 v2.21）。
- RTSS 的 OSD 槽是合作式協定：不遵守同一把鎖、在鎖外寫入的其他程式，與本程式同時認領同一槽時，本程式只能偵測並退讓，無法保證絕對隔離。
- 強制終止本程式時，自己的 OSD 項目會殘留到下次啟動才清除；如果剛好在持有 RTSS 鎖時被終止，需要重新啟動 RTSS 才能恢復。
- 與 WPF v0.2.0 使用相同的快捷鍵；兩者同時執行時，後啟動的一方無法註冊快捷鍵，會停用滑鼠穿透。
- 多螢幕、混合 DPI、螢幕插拔未實機驗證。Windows 10／ARM64 未驗證。
- 拖曳時鐘後，已開啟的位置／螢幕下拉選單可能仍顯示舊值；實際位置與保存值正確。

詳細說明見 [Release Notes](RELEASE-NOTES-0.3.3.md)、[CHANGELOG](CHANGELOG.md) 與 [第三方元件](THIRD-PARTY-NOTICES.md)。

## 建置與測試

SDK **11.0.101**（`global.json` 指定，`rollForward: latestPatch` 只自動採用 11.0.1xx 的 patch 版）、`net11.0-windows`、C# 15、x64。

```powershell
dotnet restore GameClockOverlay.slnx --locked-mode
dotnet build GameClockOverlay.slnx -c Release --no-restore
./scripts/test.ps1
# 提交來源、確認工作樹乾淨後封裝；既有封裝不覆寫。
./scripts/package-rc.ps1 -Official
```

測試是自有 console runner，需要互動式 Windows 桌面。測試使用獨立設定檔與隨機名稱的隔離共享記憶體，不會改動使用者設定或正式 RTSS；只有明確指定 `--rtss-live-ui` 時才會寫入正式 RTSS。

`NuGet.Config` 只使用官方 nuget.org HTTPS 來源，不含本機路徑或憑證。兩個專案各自提交 `packages.lock.json`；`--locked-mode` 驗證版本及內容雜湊。需要更新依賴時，明確重新產生並審查 lock file。

主要來源為 `src/`，必要測試為 `tests/`。WPF 原始碼保留在 Git 歷史與 `v0.2.0` Tag。原始碼不包含本機 evidence、建置輸出或 Hook／RTSS 原型。本版提供 Windows x64 執行套件及 SHA-256 校驗檔，原始碼可從 GitHub 的版本標籤下載。
