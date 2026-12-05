# CoolCity · v4.2（單一前端整合版）

CoolCity 是 **碳吉 TanJi** 的都市高溫調適、綠蔭地圖與民眾回報共創平台，協助民眾查詢當地氣溫、探索步行路線，並共同記錄街道上的真實遮蔭狀況。

## 主要功能

- **首頁氣溫查詢**：透過 Firebase Cloud Function（`getCwaTemperature`）查詢中央氣象署測站實測氣溫，支援定位或縣市／行政區查詢。
- **綠蔭地圖與調適分析**：
  - 以 Leaflet 呈現北大特區與臺北大學校區路網（`roads.geojson`）及部分道路行道樹紀錄。
  - 顯示經管理員審核通過、後端白名單過濾的公開民眾回報與照片（`listPublicReports`、`getPublicReportPhoto`）。
  - 內建可展開的「已核准回報統計（調適分析）」，呈現回報類型與遮蔭情形分布（最多 250 筆樣本，非官方統計）。
- **綠蔭回報**：支援手機拍照或選圖（前端自動縮圖）、地圖選點／GPS 定位微調、填寫現場遮蔭情形與公開同意，登入後送出審核。
- **步行探索（北大特區與臺北大學示範）**：
  - 依據本地路網、行道樹紀錄、已核准民眾回報與出發時段日照進行權重試算。
  - 提供「通勤少曝曬」、「散步遮蔭優先」、「最短距離」三種偏好，並可勾選「盡量避開階梯」，同時顯示最短距離對照線；超出示範區時自動切換一般公開路網估算。
- **會員中心與管理員審核**：
  - 支援 Google 與電子郵件註冊登入、驗證信重寄、密碼重設。
  - 提供**會員貢獻統計**（累積回報、已通過上架、審核中、未通過）與觀察員徽章回饋。
  - 管理員帳號（`admin: true`）可審核待審核回報，並使用「回報整理與 AI 摘要」（`analyzeApprovedReports`）。
- **小樹苗 AI 小幫手**：登入會員後可於右下角開啟對話，由 Firebase Cloud Function（`chatWithSeedling`）呼叫 Gemini 模型回覆，並控管每日使用額度。

---

## 儲存庫檔案結構

前端已整併為單一 `index.html`，保留以下核心檔案即可運作：

```text
.
├── index.html                  # 整合後的前端頁面（含 HTML / CSS / JS）
├── README.md                   # 專案說明與維護提醒
├── firebase.json               # Firebase 部署設定
├── firestore.rules             # Firestore 資料庫安全規則
├── storage.rules               # Firebase Storage 照片存取規則
├── assets/
│   ├── data/
│   │   └── roads.geojson       # 北大特區與臺北大學路網圖資
│   └── images/
│       ├── tanji-avatar.jpg    # 碳吉／小樹苗頭像
│       └── tanji-baby.jpg      # 首頁碳吉全身主視覺
└── functions/
    ├── index.js                # Firebase Cloud Functions 後端程式
    └── package.json            # Node.js 22 套件設定
