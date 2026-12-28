# 林紀頡 (Sam Lin)｜個人履歷與《商業軟體應用》期末作品集

本專案延續期中個人履歷網站（原託管於 tiiny.site），並依據萬能科技大學《商業軟體應用》期末操作手冊要求，完整擴充四大互動式商業分析模組與個人 AI 數位履歷分身，部署於 GitHub Pages。

## 🌐 線上瀏覽網址

- **GitHub Pages 首頁**：[https://970530lin-cmd.github.io/resume/](https://970530lin-cmd.github.io/resume/)
- **台灣智慧醫療產業趨勢儀表板**：[industry.html](https://970530lin-cmd.github.io/resume/industry.html)
- **商業經營損益兩平 ✕ 獲利敏感度試算機**：[calculator.html](https://970530lin-cmd.github.io/resume/calculator.html)
- **企業財報與營運多維度戰情室（統一超 2912）**：[dashboard.html](https://970530lin-cmd.github.io/resume/dashboard.html)
- **互動式商務策略提案網頁簡報**：[pitch.html](https://970530lin-cmd.github.io/resume/pitch.html)

## 📁 檔案結構與功能說明

| 檔案 | 名稱 | 主要功能亮點 |
| :--- | :--- | :--- |
| `index.html` | 個人履歷首頁＋AI 數位分身 | 保留期中履歷架構與深淺色主題切換，新增「期末專案作品集」卡片導覽區，以及右下角純前端 **AI 數位履歷分身 (Chatbot Widget)**（含快速提問膠囊與專案一鍵跳轉）。 |
| `industry.html` | 產業趨勢動態視覺化儀表板 | 聚焦台灣智慧醫療與健康科技產業（2022–2026F），內建 Chart.js 市場規模成長折線圖、代表企業佔比圓餅圖、細分應用長條圖與 CAGR 估算指標。 |
| `calculator.html` | 損益兩平 ✕ 獲利敏感度動態試算機 | 以「健康輕食補給站」為情境，提供 4 組滑桿＋數值輸入框即時連動、3 張 KPI 卡片、Chart.js 總營收 vs 總成本交叉圖，以及動態 AI 經營決策建議。 |
| `dashboard.html` | 企業財報與營運多維度戰情室 | 採用**統一超 (2912)** 2024–2025 近 8 季公開合併財報，內建年度／季度切片器、動態樞紐對照表、雙軸複合圖與毛營益率趨勢圖，並支援 **SheetJS 匯入自有 CSV/Excel 資料**。 |
| `pitch.html` | 全螢幕互動式商務策略提案簡報 | 麥肯錫／BCG 顧問風格 6 頁互動簡報（封面、結論先行 KPI、財報趨勢圖表洞察、SWOT 四象限、Q1–Q4 行動方案、參考出處），支援鍵盤翻頁（←/→/空白鍵）、全螢幕與 PDF 匯出。 |
| `README.md` | 專案說明文件 | 記錄專案架構、部署網址、使用技術與公開資料引用來源。 |

## 🛠️ 使用技術

- **HTML5 + Vanilla JavaScript**（純前端架構，免後端、免安裝套件、免 API Key）
- **Tailwind CSS (CDN)** — 響應式排版與深淺色主題切換 (`darkMode: 'class'`)
- **Chart.js (CDN)** — 動態互動圖表（折線圖、圓餅圖、長條圖、雙軸複合圖）
- **SheetJS / xlsx (CDN)** — 支援企業財報 CSV / Excel 匯入與範本下載
- **Lucide Icons (CDN)** — 現代化向量圖示
- **GitHub Pages** — 免費靜態網站託管與公開部署

## 📊 公開財報資料引用來源

`dashboard.html` 與 `pitch.html` 示範數據採用 **統一超 (2912)** 2024 Q1 – 2025 Q4 合併財務資訊（單位：新台幣億元），僅供課程商業分析與作品集展示用途，非屬投資建議：

- [台灣證券交易所 公開資訊觀測站 (MOPS)](https://mops.twse.com.tw/)
- [Goodinfo! 台灣股市資訊網 — 統一超 (2912)](https://goodinfo.tw/tw/StockFinDetail.asp?RPT_CAT=IS_M_QUAR&STOCK_ID=2912)
- [財報狗 — 統一超 (2912) 財務分析](https://statementdog.com/analysis/2912)

## 📬 聯絡方式

- **姓名**：林紀頡 (Sam Lin)
- **學歷**：萬能科技大學 企業管理系（就學中）／振聲高級中學 資訊科（畢業）
- **經歷**：亞東紀念醫院 醫護員
- **Email**：`970530lin@gmail.com`
