# Week 19：APCS 綜合題練習

## 今天的內容

較長題目先拆成輸入、規則與輸出，再挑一個最小例子追蹤。階乘是可選延伸；想看遞迴時，先確認何時停止，不必強迫改用遞迴。

若上週選擇使用 OpenCode，本週可先自己想一組邊界測資，再請它提出另一組，親自驗證預期輸出；不要請 AI 直接寫出新題完整答案。不使用 AI 的同學可和夥伴交換測資，一樣能完成本週練習。

## 課堂 40／40 分鐘

前 40 分鐘挑戰 [2025/01 APCS 歷屆題「等紅綠燈」](problems/apcs/README.md)，練習週期、取餘數與邊界；後 40 分鐘整理自己的個人介紹、作品與連結，請同學試用後修改內容及樣式，再推送到 Pages。

課後練習請做下方「本週回家練習」的三題，依序完成；其他題目可自行選做。

## 題目

### 本週回家練習

| 題目 | 難度 |
|---|---|
| [01 地圖移動紀錄](problems/basic/01-mapMovementLog/README.md) | 基礎 |
| [02 班車等待時間](problems/basic/02-busWaitingTime/README.md) | 基礎 |
| [04 方向指令](problems/advanced/04-directionCommands/README.md) | 進階 |

每題的 `main.cpp` 留空，請自行撰寫完整程式。

### 其他題目（選做）

| 題目 | 難度 |
|---|---|
| [03 排列數與遞迴追蹤](problems/advanced/03-factorial/README.md) | 進階 |

### 複習與延伸

| 題目 | 難度 |
|---|---|
| [Week 09 / 02 量測序列的高點](../week09/problems/basic/02-localPeaks/README.md) | 基礎 |
| [Week 15 / 06 格點感測覆蓋](../week15/problems/advanced/06-sensorCoverage/README.md) | 進階 |
| [Week 17 / 01 單字清單查詢](../week17/problems/basic/01-wordQueries/README.md) | 基礎 |

## 操作與測試

在 VS Code 開啟題目資料夾，閱讀 README 後完成程式。空白 main.cpp 尚不能編譯，要先寫出程式入口。修改後重新編譯，用範例核對結果，再試零、最小值或邊界情況；不要額外輸出「請輸入」等提示文字。

範例中的空格與空行都是輸入輸出的一部分。題目寫「直到輸入結束」時，Windows 終端機可在新行按 Ctrl+Z 再按 Enter；WSL／Linux 可在空行按 Ctrl+D。這些按鍵不屬於輸入資料。

下課前確認程式已儲存；要保留的進度請 commit 並 push 到自己的 GitHub repo。
