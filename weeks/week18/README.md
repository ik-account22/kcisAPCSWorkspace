# Week 18：程式除錯與測試

## 今天的內容

先確認公式和輸出規則，再檢查程式。用精確整除、零、最大邊界及捨入分界測試；能編譯並不代表結果正確。

課後可選擇請 OpenCode 解釋一段舊程式或錯誤訊息，但先不讓它改檔。沒有登入或不想使用 AI，也能用追蹤表、編譯器訊息與測資除錯；這項選修不占用課堂 40／40 分鐘。

## 課堂 40／40 分鐘

前 40 分鐘挑戰 [2024/06 APCS 歷屆題「特技表演」](problems/apcs/README.md)，用相等、上升和遞減序列測試連續長度；後 40 分鐘在自己的 `portfolio` repo 認識頁面區塊、加入圖片與 `alt`，用 `max-width` 和 `height` 控制圖片縮放，檢查手機寬度。

課後練習請做下方「本週回家練習」的三題，依序完成；其他題目可自行選做。

## 題目

### 本週回家練習

| 題目 | 難度 |
|---|---|
| [01 停車費結算](problems/basic/01-parkingFee/README.md) | 基礎 |
| [02 連續達標天數](problems/basic/02-consecutiveTargetDays/README.md) | 基礎 |
| [05 分段收費](problems/advanced/05-tieredPricing/README.md) | 進階 |

每題的 `main.cpp` 留空，請自行撰寫完整程式。

### 其他題目（選做）

| 題目 | 難度 |
|---|---|
| [03 球體容量校正](problems/advanced/03-sphereVolume/README.md) | 進階 |
| [04 比值報表無條件進位](problems/advanced/04-ceilingRatio/README.md) | 進階 |

### 複習與延伸

| 題目 | 難度 |
|---|---|
| [Week 06 / 05 共用教室座位](../week06/problems/advanced/05-classroomCapacity/README.md) | 進階 |
| [Week 13 / 01 梯形測試圖](../week13/problems/basic/01-trapezoidPattern/README.md) | 基礎 |
| [Week 14 / 01 成績報表統計](../week14/problems/basic/01-scoreReport/README.md) | 基礎 |

## 操作與測試

在 VS Code 開啟題目資料夾，閱讀 README 後完成程式。空白 main.cpp 尚不能編譯，要先寫出程式入口。修改後重新編譯，用範例核對結果，再試零、最小值或邊界情況；不要額外輸出「請輸入」等提示文字。

範例中的空格與空行都是輸入輸出的一部分。題目寫「直到輸入結束」時，Windows 終端機可在新行按 Ctrl+Z 再按 Enter；WSL／Linux 可在空行按 Ctrl+D。這些按鍵不屬於輸入資料。

下課前確認程式已儲存；要保留的進度請 commit 並 push 到自己的 GitHub repo。
