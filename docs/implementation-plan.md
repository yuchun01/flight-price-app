# 機票票價查詢網站（flight-price-app）實作計畫書

## 一、目標概述

為 [`yuchun01/flight-price-app`](https://github.com/yuchun01/flight-price-app) 建立一套輕量全端機票票價查詢網站，滿足以下核心需求：

1. **彈性查詢與期間掃描**：輸入出發地、目的地（支援繁體中文城市名稱與機場代碼自動補全）與日期，同時支援「固定日期（單程／來回）」與「期間掃描（預設上限 7 天，可擴充至 14 天）」，從 Google Flights 取得航班與票價，並支援一鍵下載 CSV 與 Excel（`.xlsx`）報表。
2. **多維度智能排序與推薦**：畫面頂部直接標出 **綜合評分最優、評價最好、最便宜、時間最短** 四大精選推薦航班，並提供 4 種排序頁籤與即時可調的「價格／時間／評價」三軸權重滑桿。
3. **透明評價體系（選項 A）**：以 Google Flights 即時回傳的客觀航程指標（直飛／轉機、總飛行時數、轉機等待時間、腿部空間、延誤提示、碳排放）為主，搭配**附出處年份與官方連結的 Skytrax 公開航司星級認證**計算評價分，絕不捏造乘客評論。
4. **100% 真實價格水位比較**：不內建任何人工估算的靜態三年均價表；即時顯示 Google Flights 官方的「偏低／差不多（正常）／偏高」行情判定，並透過本機 SQLite 資料庫自動保存每次真實抓取的價格快照，長期累積成近三年（1095 天）內的真實歷史均價與走勢，同時支援使用者手動設定目標參考價。
5. **全站繁體中文規範**：透過專案根目錄的 `GEMINI.md` 與 `.agents/rules/language.md`，確保全站介面、報表欄位、錯誤訊息、說明文件與後續對話回覆一律採用台灣繁體中文。

---

## 二、系統架構圖

```mermaid
flowchart LR
    U["使用者瀏覽器 (電腦 / 手機)"] --> FE["前端網頁 (React + TypeScript + Vite + Vanilla CSS)"]
    FE -->|"REST API (/api/*)"| BE["輕量後端 (Python FastAPI)"]
    BE --> CACHE["SQLite 快取與歷史庫 (data/flight_prices.db)"]
    BE --> SCORE["評分引擎 (客觀體驗 + Skytrax 公開星級)"]
    BE --> EXPORT["報表匯出 (CSV UTF-8 BOM / Excel .xlsx)"]
    BE --> P1["免費直連 Provider (fast-flights v3.1+)"]
    BE -.->|"選配：填入免費額度 Key"| P2["SerpApi Provider (google_flights)"]
    P1 --> GF["Google Flights"]
    P2 --> GF
    SCORE --> SKY["skytrax_ratings.json (僅公開認證星級與年份)"]
```

---

## 三、設計原則與現實限制說明

### 1. 100% 真實數據原則與首日顯示行為

本系統嚴格遵守不內建人工估算靜態均價表的原則。因此啟用初期查詢某條航線時，畫面呈現方式如下：

- **立即顯示**：Google Flights 官方價格水位判定（偏低／正常／偏高）；若選配啟用 SerpApi，額外顯示官方通常價格區間與近 60 天真實價格走勢。
- **本機累積近三年均價**：資料庫自第一次真實查詢起寫入快照（`price_snapshots`）。當累積樣本天數 **少於 2 天** 時，誠實提示「本機歷史紀錄剛開始累積（目前已記錄 X 天）」，絕不偽造估算均價；滿 **2 天起** 自動計算並顯示與歷來實測均價的漲跌百分比（統計視窗最長為過去 1095 天，即近三年）。
- **自訂目標價**：使用者可於介面手動輸入該航線的理想目標價，系統即時計算差距百分比。

### 2. 免費直連 Google Flights 的限流防護與選配擴充

- 預設採用完全免費、免 API Key 的 Python 開源套件 `fast-flights`（v3.1+）直連 Google Flights。
- 內建 SQLite **6 小時查詢快取**，相同條件於有效期限內直接讀取快取，避免重複發送請求。
- 期間掃描模式逐日抓取未命中快取之日期，並加上 **0.6～1.2 秒隨機節流間隔** 以降低限流風險；若單日請求失敗或遭限流，保留其餘成功日期並清楚列出失敗日期供重試，不會捏造假價格。
- 架構保留統一 Provider 介面，未來若希望獲得更穩定的結構化資料與完整 60 天官方走勢，只需在 `.env` 設定選配的免費額度 `SERPAPI_API_KEY`（每月 250 次免費查詢），即可無痛切換至 SerpApi。

---

## 四、詳細評分與資料規格設計

### 1. 評價分（`rating_score`，滿分 100）

- **航班客觀體驗分（`objective_score`，0～100 分）**：
  - **直飛／轉機友善度（最高 40 分）**：直飛 `40` 分；轉機 1 次 `24` 分（若轉機等待落在 60～180 分鐘舒適區間 `+4` 分，超過 360 分鐘或過夜轉機 `-6` 分）；轉機 2 次以上 `10` 分。
  - **飛行時數相對效率（最高 35 分）**：依同批查詢的最短時間 $T_{\min}$ 與最長時間 $T_{\max}$ 線性歸一化給分（最快 `35` 分、最慢 `7` 分；僅單一航班時給 `30` 分）。
  - **硬體與準點加減分（基準 18 分，範圍 0～25 分）**：
    - 經常延誤提示：`-8` 分
    - 腿部空間高於平均：`+4` 分；低於平均：`-3` 分
    - 碳排放低於航線平均超過 5%：`+3` 分；高於平均超過 15%：`-2` 分
    - Google Flights 標記為最佳推薦（`is_best`）：`+2` 分
- **Skytrax 公開航司星級分（`skytrax_score`，附 2026 年份與官方來源連結）**：
  - `5 星認證`（如長榮航空、星宇航空、全日空、日本航空、新加坡航空、國泰航空、卡達航空、大韓航空、韓亞航空、海南航空）：基準 `92` 分（名列 2026 World Airline Awards Top 10 再加 `4～8` 分，滿分 `100`）。
  - `4 星認證`（如中華航空等公開查證之 4 星航司）：基準 `78` 分（名列 Top 20 再加 `2～6` 分）。
  - `3 星認證`：基準 `62` 分。
  - **未收錄之航空公司**：標記為 `null` 並於介面顯示「無 Skytrax 認證紀錄」，該航班的評價分自動改為 **100% 採用客觀體驗分**，不猜測星級分數。
- **評價分合成公式**：
  - 有 Skytrax 公開認證資料：`0.60 × objective_score + 0.40 × skytrax_score`
  - 無 Skytrax 公開認證資料：`1.00 × objective_score`

### 2. 綜合評分（`composite_score`，滿分 100）與四大推薦切換

- 依同批查詢結果將「價格」與「總飛行時間」線性歸一化：
  - **價格分（`price_score`）**：最便宜 `100` 分、最貴 `20` 分（所有航班同價時給 `80` 分）。
  - **時間分（`duration_score`）**：最短時間 `100` 分、最長時間 `20` 分（所有航班同時長時給 `80` 分）。
- **綜合評分公式**：

$$
\text{綜合評分} = w_{\text{price}} \cdot \text{price\_score} + w_{\text{duration}} \cdot \text{duration\_score} + w_{\text{rating}} \cdot \text{rating\_score}
$$

- 預設權重：**價格 45% ＋ 時間 25% ＋ 評價 30%**。前端提供三軸權重滑桿，使用者拖動時即時重算分數並重排列表，無須重新呼叫後端。
- 畫面頂部提供 4 張精選推薦卡與對應排序頁籤：**綜合評分最優 / 評價最好 / 最便宜 / 時間最短**。

### 3. SQLite 資料表結構（`backend/data/flight_prices.db`）

1. **`search_cache`**：儲存完整查詢 JSON 快取，複合鍵為 `(origin, destination, trip_type, departure_date, return_date, seat_class, adults, currency, provider)`，預設有效期限 `6 小時`（可透過「強制重新抓取」略過快取）。
2. **`price_snapshots`**：每次真實抓取成功後自動寫入價格快照，欄位包含 `recorded_at`、`recorded_date`、`origin`、`destination`、`trip_type`、`departure_date`、`return_date`、`seat_class`、`currency`、`lowest_price`、`median_price`、`avg_price`、`flight_count`、`google_price_level`、`google_typical_low`、`google_typical_high`、`provider`。
3. **`route_targets`**：儲存使用者自行設定的各航線目標價與備註。

### 4. 近三年（1095 天）實測價格水位判定規則

- 撈取過去 `1095` 天內同航線、同行程類型、同艙等與同幣別的真實快照進行統計。
- **累積天數 `< 2` 天**：誠實顯示樣本累積中，不顯示偏高或偏低結論。
- **累積天數 `>= 2` 天**：計算今日最低價相較歷史實測均價之漲跌百分比：
  - 低於 `-5%`：**偏低**
  - 介於 `-5%` 至 `+5%`：**差不多**
  - 高於 `+5%`：**偏高**

---

## 五、預計建立的專案檔案結構

### 1. 專案規範、設定與啟動腳本

- `GEMINI.md`：專案層級繁體中文與資料真實性規範。
- `.agents/rules/language.md`：`always_on` 繁體中文語言規範。
- `README.md`：完整繁體中文說明、系統架構簡介、環境需求、啟動方式與選配 `SERPAPI_API_KEY` 說明。
- `.gitignore` 與 `.env.example`：忽略 `.venv/`、`node_modules/`、`backend/data/*.db`、`.env`；範例檔列出 `SERPAPI_API_KEY`（選配）、`CACHE_TTL_HOURS=6`、`MAX_SCAN_DAYS=14`、`DEFAULT_CURRENCY=TWD`。
- `scripts/dev.sh`：一鍵同時啟動後端（`8000` 埠）與前端（`5173` 埠）開發伺服器。

### 2. Python FastAPI 後端（`backend/`）

- `backend/requirements.txt`：`fastapi`、`uvicorn[standard]`、`pydantic`、`pydantic-settings`、`httpx`、`fast-flights>=3.1.0`、`openpyxl`、`pytest`。
- `backend/pytest.ini`：測試執行設定。
- `backend/app/config.py`、`database.py`、`models.py`：環境設定、SQLite 自動建表與索引、完整 Pydantic Schema（支援固定日期／期間掃描、單程／來回、幣別切換、評分明細、價格水位摘要）。
- `backend/app/data/airports.json`：80+ 熱門中英文城市與機場代碼清單（支援輸入「台北／桃園／東京／NRT」等關鍵字即時補全）。
- `backend/app/data/skytrax_ratings.json`：經查證之 Skytrax 公開航司星級與 2026 World Airline Awards Top 20 資料（每筆含 `verified_year: 2026`、`source_url` 與中英文別名對應）。
- `backend/app/providers/`：
  - `base.py`：統一 `FlightProvider` 抽象介面。
  - `fast_flights_provider.py`：免 API Key 直連 Google Flights（設定 `language="zh-TW"` 與對應幣別，回傳繁體中文錯誤訊息）。
  - `serpapi_provider.py`：選配 SerpApi Provider（設定 `SERPAPI_API_KEY` 後啟用，支援完整 `price_insights` 與 `price_history`）。
- `backend/app/services/`：
  - `search_service.py`：單日固定查詢與期間掃描（優先讀快取、隨機節流間隔、單日失敗容錯與部分結果保留）。
  - `scoring_service.py`：客觀體驗分、Skytrax 星級分、評價分、綜合評分與四大推薦挑選。
  - `history_service.py`：近三年（1095 天）真實快照統計與自訂目標價比對。
  - `export_service.py`：匯出含 UTF-8 BOM 之 CSV（確保 Windows Excel 開啟繁體中文不亂碼）與雙工作表 `.xlsx`（工作表一：航班總表；工作表二：每日最低價與水位摘要）。
- `backend/app/routers/` 與 `backend/app/main.py`：
  - `POST /api/flights/search`：執行固定日期查詢或期間掃描。
  - `POST /api/flights/export`：下載 `.csv` 或 `.xlsx` 報表。
  - `GET /api/history/{origin}/{destination}`：查詢航線近三年本機實測價格走勢與統計。
  - `PUT /api/history/target-price`：儲存或更新航線自訂目標價。
  - `GET /api/airports?q=...`：中英文城市與機場代碼自動補全。
  - `GET /api/airlines/ratings`：檢視收錄的 Skytrax 公開星級認證與來源連結清單。
  - `GET /api/system/status`：回報目前啟用的資料來源狀態、快取筆數與本機歷史快照總數。
- `backend/tests/`：`test_scoring.py`、`test_history.py`、`test_export.py`、`test_api.py`。

### 3. React + TypeScript 前端網站（`frontend/`）

- 以 Vite 建立 React + TypeScript 專案，安裝 `recharts`（圖表）與 `lucide-react`（圖示）。
- `vite.config.ts` 設定 `/api` 代理轉發至 `http://127.0.0.1:8000`。
- `index.html` 設定 `lang="zh-Hant"`、繁體中文標題與 Meta 描述，引入 `Noto Sans TC` 與 `Plus Jakarta Sans` 字體。
- `src/index.css` 採用 **Vanilla CSS 設計系統**（暖白雲霧灰底色、深海航空藍文字、航線藍綠主色、翡翠綠低價／暖琥珀高價標示、`tabular-nums` 等寬數字對齊，支援桌機與手機響應式版面）。
- 核心元件（`src/components/`）：
  - `Header.tsx`：品牌標題、資料來源狀態徽章、全域幣別切換（`TWD` / `JPY` / `USD` / `HKD`）。
  - `SearchBar.tsx`：固定日期／期間掃描切換、單程／來回切換、中文機場補全與一鍵互換、日期區間與停留天數設定、成人數／艙等／僅看直飛篩選。
  - `PriceInsightBanner.tsx`：三欄並列呈現 100% 真實價格水位（Google Flights 官方行情判定 ＋ 本機近三年實測累積均價與樣本天數 ＋ 自訂目標價即時差距）。
  - `HighlightCards.tsx`：4 張精選推薦卡（綜合評分最優／評價最好／最便宜／時間最短），點擊即切換對應排序頁籤。
  - `WeightControls.tsx`：可收合的三軸權重滑桿面板（價格／時間／評價＋一鍵重設預設 `45 / 25 / 30`）。
  - `RangeChart.tsx` 與 `HistoryChart.tsx`：期間每日最低價趨勢圖（點擊任一日可篩選當日航班）與本機 SQLite 累積歷史票價走勢圖（附目標價參考線）。
  - `FlightList.tsx`：航班卡片列表（航司與 Skytrax 認證年份／來源徽章、起降時間與機場、直飛／轉機、飛行時數、腿部空間／延誤／碳排標籤、分項評分明細條、票價與 Google Flights 外連）。
  - `ExportToolbar.tsx`：排序頁籤列、抓取時間與快取狀態、「強制重新抓取」按鈕、一鍵匯出 CSV / Excel（`.xlsx`）。

---

## 六、驗證計畫

### 1. 自動化測試

- **後端單元與整合測試**：
  ```bash
  cd backend && .venv/bin/pytest -v
  ```
  驗證評分公式、無 Skytrax 認證退回 100% 客觀分、真實歷史累積與樣本不足提示、CSV UTF-8 BOM 與雙工作表 Excel 匯出，以及 API 快取與期間掃描容錯。
- **前端型別檢查與建置驗證**：
  ```bash
  cd frontend && npm run build
  ```
  驗證 TypeScript 編譯與 Vite 生產建置皆零錯誤。

### 2. 實機連線與瀏覽器端對端檢查

- 實測 `fast-flights` 查詢熱門航線（例如 `TPE → NRT`），確認能正確解析真實資料並寫入 SQLite `price_snapshots`；若雲端環境出站連線受限或遭限流，確認後端與前端以清楚的繁體中文提示錯誤原因，不崩潰且不造假數據。
- 啟動前後端服務，透過瀏覽器驗證繁體中文介面、機場自動補全、4 種排序切換、權重滑桿即時重算、圖表互動、響應式版面與報表下載。
- 確認通過後再視需要產出環境初始化腳本與 Walkthrough 總結文件。

---

## 七、需要重新規劃的情況

- `fast-flights` v3.1+ 於執行環境安裝失敗，或實際回傳結構與規格不符導致無法穩定解析。
- 雲端環境對 Google Flights 連線全面受限，需要改由使用者決定替代資料來源（例如啟用選配之 SerpApi Key）。
- 審閱後希望調整預設權重、掃描天數上限、技術架構或新增雲端部署／登入功能。
