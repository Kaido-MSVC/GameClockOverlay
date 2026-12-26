# GameClock Overlay v0.3.3

這是 Windows 11 x64 安全性維護版。現有設定檔與操作方式維持相容，沒有新增功能。

## 安裝與更新

1. 安裝 [.NET 11 Runtime x64](https://dotnet.microsoft.com/zh-tw/download/dotnet/11.0) **11.0.1 以上**。本版不含 Runtime，已安裝同版 Desktop Runtime 也可執行。
2. 下載 `GameClockOverlay-v0.3.3-win-x64.zip`，以 `SHA256SUMS-v0.3.3.txt` 核對 SHA-256。
3. 結束舊版，將 ZIP 完整解壓縮至新資料夾，執行 `win-x64/GameClockOverlay.exe`。本套件未簽章。

## 安全性與相依套件

- 強制要求 Microsoft.NETCore.App 11.0.1 以上，避免只安裝 11.0.0 的系統使用缺少安全性更新的執行環境。
- Avalonia 從 12.2.1 更新至 12.2.2，包含繪圖與命中測試的競態修正。
- 限制程式直接呼叫的 Windows 系統 DLL 從 System32 載入。讀取視窗樣式失敗時停止寫入，避免誤改滑鼠穿透狀態。
- 偵測 RTSS 安裝位置前排除 UNC 和裝置路徑。請選用本機安裝的 RTSS.exe。
- 設定檔讀取、儲存與損毀備份均限制為 64 KiB。若原檔過大，程式會保留原檔、嘗試載入備份並暫停儲存。請先結束程式並另存原檔，再還原有效備份。

## 已知限制

- 缺少多螢幕及混合 DPI 設備，尚未實機驗證這些情境及螢幕插拔。
- 本次使用隔離共享記憶體及模擬啟動流程，未實測遊戲、反作弊系統或 RTSS 的 UAC 提示。RTSS 需另行安裝，獨佔全螢幕下不保證桌面時鐘可見。
