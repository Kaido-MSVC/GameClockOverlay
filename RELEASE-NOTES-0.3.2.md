# GameClock Overlay v0.3.2 Release Notes

Windows x64 使用者請下載 `GameClockOverlay-v0.3.2-win-x64.zip`，完整解壓縮後執行 `win-x64/GameClockOverlay.exe`。執行檔未簽章。原始碼另附於 `GameClockOverlay-v0.3.2-source.zip`，兩份 ZIP 的 SHA-256 收錄在 `SHA256SUMS-v0.3.2.txt`。

## 重點

- **Avalonia 12.2.1**：UI 框架由 12.1.6 更新為 12.2.1，包含上游多項錯誤修正。
- **.NET 11.0.1 安全性更新**：改用 SDK 11.0.101 建置；執行環境請使用 .NET Runtime 11.0.1 以上。
- **功能與設定不變**：沒有新增或移除功能，設定檔格式與位置相同。

## 變更內容

### 相依套件

- Avalonia、Avalonia.Desktop、Avalonia.Themes.Fluent：12.1.6 → 12.2.1。
- 隨 Avalonia 一起更新的元件：MicroCom.Runtime 0.11.6 → 0.11.7；建置工具 Avalonia.BuildServices 11.3.2 → 12.0.0（不會複製到輸出）。
- SkiaSharp 3.119.4、HarfBuzzSharp 8.3.1.3、ANGLE、Tmds.DBus.Protocol 0.94.1 不變。
- 升級前以 nuget.org 檢查，沒有已知漏洞或已淘汰的套件；隨附的第三方授權仍為 MIT 等原有授權，`licenses/` 已改附新版本的授權檔。

### 建置環境

- .NET SDK 11.0.100 → 11.0.101（.NET 11.0.1，2026-12-08 安全性更新）。`global.json` 改為只自動採用 11.0.1xx 的 patch 版。

## 需求

- Windows 11 x64。
- [.NET Runtime 11.0.1 以上 x64](https://dotnet.microsoft.com/en-us/download/dotnet/11.0)（Microsoft.NETCore.App，含 2026-12-08 安全性更新；本套件為 framework-dependent，不含 Runtime）。**不需要 Desktop Runtime**；已安裝 Desktop Runtime 11.0.1 以上也可以，因為它內含 .NET Runtime。
- 遊戲內時鐘需要另外安裝 **RTSS（RivaTuner Statistics Server）**，請從 Guru3D 官方網站下載，並在 RTSS 中開啟「Show On-Screen Display」。不需要 MSI Afterburner。本套件不包含 RTSS 或其 SDK 的任何檔案，也不會下載 RTSS。

## 從 v0.3.1 升級

- 直接以新的檔案取代即可；設定檔位置與格式不變：`%LOCALAPPDATA%\GameClockOverlay-Avalonia\settings.json`。
- 請先把 .NET Runtime 更新到 11.0.1 以上。舊的 11.0.0 仍能啟動，但缺少 2026-12-08 的安全性修正。
- 與 WPF v0.2.0 的關係不變：兩者分開保存、分開設定，同時執行時快捷鍵只有一方可用。

## 已知限制

與 v0.3.1 相同：RTSS OSD 槽是合作式協定，無法對不遵守同一把鎖的程式保證絕對隔離；只支援 RTSS 共享記憶體 v2.14–v2.21；強制終止本程式會讓 OSD 項目殘留到下次啟動；真正獨佔全螢幕不保證桌面時鐘可見；多螢幕、混合 DPI、Windows 10／ARM64 未驗證。

## 驗收狀態

- 自動化：Debug 與 Release 建置 0 警告、0 錯誤；`scripts/test.ps1` 全部測試模式通過（GUI、快捷鍵衝突、保存失敗、登出、審查修正、RTSS 連動啟動）。RTSS 相關測試使用隔離的共享記憶體與模擬程序，不會實際啟動或寫入正式 RTSS。
- 封裝：以 `scripts/package-rc.ps1 -Official` 產生，並以 `scripts/verify-package.ps1` 獨立解壓縮核對。
- 使用者實機驗收：已在本機開發版（相同的 Avalonia 12.2.1／SDK 11.0.101 變更）確認啟動與主要功能正常。

## 授權

本程式為 MIT 授權。隨附的第三方元件與授權見 `THIRD-PARTY-NOTICES.md` 與 `licenses/`。
