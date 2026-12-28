# 硬碟壞掉之前，會不會先露出徵兆？

*Do hard drives warn us before they fail? An analysis of 116 million public daily drive records (Backblaze Drive Stats, 2025).*

用 Backblaze 公開的 2025 年全年資料（**115,936,784 筆**每日紀錄、4,327 次故障），檢查 SMART 能不能提早預警硬碟故障。

[![硬碟健檢中心](images/preview.gif)](video/drive-health-clinic.mp4)

▲ 把研究做成動畫：[硬碟健檢中心](video/drive-health-clinic.mp4)（2 分 29 秒）

## 重點發現

| 問題 | 結果 |
|---|---|
| 壞之前有徵兆嗎？ | 81.0% 有，**19.0% 毫無預警**，所以監控不能取代備份 |
| 能提早抓到嗎？ | 看「7 天內有沒有變嚴重」可抓到 **69.0%**，每抓到 1 顆約誤報 14 顆 |
| 模型有比較好嗎？ | 誤報一樣多時，只比簡單規則多抓 **3.4 個百分點**（95% 信賴區間 2.1～4.7） |
| 越老越容易壞嗎？ | 6～7 年對 1～2 年，直接比差 6.8 倍；**跟同型號比，只差約 1.6 倍** |

![故障前的徵兆](images/signs.png)

![年齡與故障率](images/age.png)

## 怎麼確認結果可靠

- **先重現官方數字**：2025 年第 3 季算出 29,431,703 個運轉天數、1,250 次故障，與 Backblaze 公布的完全相同
- **照時間切資料**：1～6 月訓練、7～8 月決定門檻、9～12 月考試
- **公平比較**：誤報一樣多時才比較做法；跟同型號比才看年齡
- **排除假故障**：官方說明有一款型號只是拔下來更新韌體，也被算成故障

## 檔案

| 檔案 | 內容 |
|---|---|
| [drive-failure-signs.ipynb](drive-failure-signs.ipynb) | 完整程式 |
| [report](report/drive-failure-signs-report.pdf) | 研究報告（5 頁） |
| [slides](slides/drive-failure-signs-slides.pdf) | 簡報（12 頁） |
| [video](video/drive-health-clinic.mp4) | 動畫短片 |

## 自己跑一次

在 Kaggle 匯入 Notebook，打開 Internet，按 Run All。程式會自動下載約 4.6 GB 的公開資料。使用 Python、pandas、PyArrow、LightGBM、SciPy、Matplotlib。

## 研究限制

- Backblaze 決定換硬碟時本來就會看 SMART，所以「有徵兆」的比例可能偏高
- 「故障」是指被換下或不再出現，不一定是機械損壞
- 只是一家公司的機房，不能直接套用到家用電腦或 NAS

## 製作分工

- **王巧宇**：選擇題目、在 Kaggle 執行分析、確認與理解結果
- **AI 助理（Claude）**：協助設計分析方法、撰寫程式、製作圖表、報告、簡報與影片

## 資料來源

[Backblaze Drive Stats](https://www.backblaze.com/cloud-storage/resources/hard-drive-test-data)，2025 年。本作品庫不包含原始資料，也沒有使用任何公司內部資料。
