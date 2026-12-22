# SCU_Kebbi_complete — 資科萬事通

> **東吳大學巨量資料管理學院資料科學系 專題實作（第六組）**  
> 專題題目：**資科萬事通：結合大型語言模型與機器人硬體之系務智慧導覽與知識庫建構**  
> 指導教授：邱嘉豪 教授  
> 專題成員：林佳陽、洪靖倫、張睿宸、黃昱睿、鄭凱峻
> 倉庫作者：鄭凱峻

本 Repository 為本次專題報告中 **資料搜集（網路爬蟲）**、**RAG（FAISS 向量資料庫）建構** 與 **Prompt 迭代** 之部分實作成果呈現。

---

## 專案目錄結構

```text
SCU_Kebbi_complete/
├── README.md
├── 報告相關檔案/
│   ├── 115資料科學系專題實作成果報告書（第六組）.pdf
│   ├── 成果報告書.html
│   ├── 最終版海報.pdf
│   └── 資科萬事通_正式_2.pptx.pdf
└── 畢業專題_爬蟲/
    ├── RAG_畢業專題.ipynb          # RAG 向量化、檢索流程與 Prompt 迭代紀錄
    ├── kebbi.py                    # macOS 終端機版 RAG 問答腳本（Groq）
    ├── g_kebbi.py                  # macOS 終端機版 RAG 問答腳本（Gemini）
    ├── w_kebbi.py                  # Windows 相容 LCEL 版 RAG 問答腳本（Groq）
    ├── w_g_kebbi.py                # Windows 相容 LCEL 版 RAG 問答腳本（Gemini）
    ├── dcard/                      # Dcard 爬蟲程式碼
    │   ├── a.py
    │   └── b.py
    ├── ig/                         # Instagram 爬蟲程式碼
    │   └── ig_img.py
    ├── thread/                     # Threads 爬蟲與清洗程式碼
    │   ├── a.py
    │   ├── b.py
    │   ├── c.py
    │   └── clean.py
    ├── type1/                      # 靜態網站、官網、大學問與學校文宣等資料（.txt / .csv）
    └── type2/                      # 社群媒體問答、FAQ 擴充題庫與訪談等資料（.csv / .txt）
```

---

## 一、資料搜集與爬蟲程式（`畢業專題_爬蟲/`）

### 1. 各網站爬蟲程式碼

| 資料來源 | 檔案路徑 | 說明 |
| :--- | :--- | :--- |
| **Dcard** | [`dcard/a.py`](畢業專題_爬蟲/dcard/a.py) | 使用 `undetected-chromedriver` 模擬瀏覽行為，搜尋「東吳資科」並擷取文章標題、時間與內文（測試版前 5 篇，輸出 `a_dcard.csv`）。 |
| **Dcard** | [`dcard/b.py`](畢業專題_爬蟲/dcard/b.py) | 進階動態滾動爬蟲，支援自動卡住偵測與即時寫入 CSV（目標上限 200 篇，輸出 `b_dcard.csv`）。 |
| **Instagram** | [`ig/ig_img.py`](畢業專題_爬蟲/ig/ig_img.py) | 使用 Playwright 攔截 API / GraphQL 回應並搭配 DOM 備援機制，爬取 `@scu_data_science` 貼文內文、發布時間與圖片（輸出 `東吳資科_IG貼文.csv` 與圖片）。 |
| **Threads** | [`thread/a.py`](畢業專題_爬蟲/thread/a.py) | 透過 Playwright 開啟瀏覽器手動登入並保存狀態至 `threads_state.json`。 |
| **Threads** | [`thread/b.py`](畢業專題_爬蟲/thread/b.py) | 讀取登入狀態爬取東吳資科官方帳號主頁（`@scu_data_science`），結合 Meta、DOM、Script JSON 與 Network JSON 擷取並去重。 |
| **Threads** | [`thread/c.py`](畢業專題_爬蟲/thread/c.py) | 針對 Threads「東吳資科」搜尋結果進行大量滾動爬取，保留含關鍵字與問答特徵之貼文。 |
| **Threads** | [`thread/clean.py`](畢業專題_爬蟲/thread/clean.py) | 清洗爬蟲輸出的 CSV／TXT 資料，過濾 `Photo by...` 圖片描述雜訊並重新編排流水號。 |

### 2. 資料夾分類說明（`type1` 與 `type2`）

* **`type1/`（共 40 份：37 個 `.txt`、3 個 `.csv`）**  
  內容大多來自**靜態網站與官方公開資訊**，包含東吳大學及資科系官網（首頁、學士班／轉學考招生、課程資訊、雙主修／輔系／實習與專題、畢業學分、獎學金與抵免要點、SJSU／ASU 國際交流、NVIDIA DLI 證照、宿舍與圖書館）、大學問網頁資料、學校宣傳文宣、官方 YouTube 說明會影片文字紀錄，以及整理後的 IG／Threads 貼文檔。
* **`type2/`（共 10 份：7 個 `.csv`、3 個 `.txt`）**  
  主要為**社群媒體與問答資料集**，由於包含大量問答對應資料，因此多以 `.csv` 檔案存放，包括 `Dcard_ai_clean_abstract.csv`、高中生／家長／育瑞 FAQ 擴充資料集、歷年學年度資料與院長訪談文字檔等。

### 3. 外部 FAQ 資料表

專題所整理之完整 FAQ 題庫與人工審訂內容請參閱 Google Sheets：  
👉 [東吳資科 FAQ 整理試算表](https://docs.google.com/spreadsheets/d/1DV3F3eYMbcryfVZgBwVItSTzGTZTJ1nVQbHsTXlzd4Y/edit?gid=1191743381#gid=1191743381)

---

## 二、RAG 向量庫建構與 Prompt 迭代

資料搜集完成後，**RAG 文本切割、FAISS 向量轉換、檢索測試與 Prompt 迭代** 皆完整記錄於：  
👉 [`畢業專題_爬蟲/RAG_畢業專題.ipynb`](畢業專題_爬蟲/RAG_畢業專題.ipynb)

> [!TIP]
> Notebook 內包含完整的實作程式碼與實驗歷程（含 Groq、Gemini 與 Podcast 測試原型）；閱讀或修改程式時若有任何不清楚的地方，可以直接詢問 AI 協助解析。

### 1. RAG 與 FAISS 建構流程重點

* **文件載入與切割策略**：
  * `.csv` 檔案：保持**一列一筆 Document／Chunk**，維持問答與結構欄位完整。
  * `.txt` 檔案：使用 `RecursiveCharacterTextSplitter`（`chunk_size=800`、`chunk_overlap=150`）依段落與中文標點符號進行語意切割。
* **Embedding 與動態 FAISS 索引**：
  * 採用 `BAAI/bge-m3` 進行 L2 正規化向量嵌入（支援 CUDA GPU / Apple Silicon MPS / CPU）。
  * 依據 Chunk 筆數自動選擇 FAISS 索引結構：`< 10,000` 筆使用 `IndexFlatIP` 精確內積檢索、`10,000–99,999` 筆使用 `IndexHNSWFlat`、`>= 100,000` 筆使用 `IndexIVFFlat`。
* **跨庫檢索器**：透過自訂 `MultiVectorstoreRetriever`（`top_k=5`）支援載入多個本地 FAISS 向量庫並進行去重檢索。

### 2. Prompt 迭代演進（紀錄於 `RAG_畢業專題.ipynb`）

| 版本 | 核心調整重點 |
| :--- | :--- |
| **第一版 Prompt** | 建立「東吳資科系學長」口吻，要求嚴格依據檢索資料回答、禁止條列式並限制 80 字內輸出，以及保持校系比較的客觀態度。 |
| **第二版 Prompt** | 加入凱比機器人開發團隊身分辨識規則；導入「資料優先＋關鍵字與意圖推論」原則，區分已知事實與合理推論，避免資料未完全吻合時即機械式拒答。 |
| **第三版 Prompt** | 正式定名為「**資科萬事通**」學長；強化跨領域話題轉接與自然推薦東吳資科策略（先解答原問題再尋求資料科學／AI／大學生活連結）、對話歷史追問延續與拒絕推薦處理，並規範單次回答嚴格不超過 **100 字**（目標 50–80 字）。 |

### 3. 獨立終端機執行腳本

除了 Notebook 外，[`畢業專題_爬蟲/`](畢業專題_爬蟲) 目錄下亦提供可直接於本機終端機執行的完整 RAG 問答腳本（需於同目錄配置 `.env`，設定 `GROQ_API_KEYS` 或 `GEMINI_API_KEY`）：

* [`kebbi.py`](畢業專題_爬蟲/kebbi.py)：macOS 環境適用，串接 Groq API（`openai/gpt-oss-20b`）。
* [`g_kebbi.py`](畢業專題_爬蟲/g_kebbi.py)：macOS 環境適用，串接 Google Gemini API（`gemini-2.5-flash`）。
* [`w_kebbi.py`](畢業專題_爬蟲/w_kebbi.py)：Windows 環境適用（支援 UTF-8 編碼、中文路徑安全讀寫 FAISS 與 LCEL 架構），串接 Groq API（`openai/gpt-oss-20b`）。
* [`w_g_kebbi.py`](畢業專題_爬蟲/w_g_kebbi.py)：Windows 環境適用（LCEL 架構與中文路徑相容），串接 Google Gemini API（`gemini-2.5-flash`）。

---

## 三、報告相關檔案（`報告相關檔案/`）

其餘專題成果文件、簡報與海報皆存放於 [`報告相關檔案/`](報告相關檔案) 資料夾內：

* 成果報告書 PDF：[`115資料科學系專題實作成果報告書（第六組）.pdf`](報告相關檔案/115資料科學系專題實作成果報告書（第六組）.pdf)
* 成果報告書網頁版（可列印輸出 PDF）：[`成果報告書.html`](報告相關檔案/成果報告書.html)
* 專題展覽海報：[`最終版海報.pdf`](報告相關檔案/最終版海報.pdf)
* 專題報告簡報：[`資科萬事通_正式_2.pptx.pdf`](報告相關檔案/資科萬事通_正式_2.pptx.pdf)
