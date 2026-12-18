# NLP 自然語言處理 (115 S1) - 課程專案

本專案為 NLP 課程開發環境與實作練習區。

---

## 開發者資訊 (Developer Info)
* **學號**：U12627014
* **姓名**：林孟軒

## 硬體與環境狀態 (Environment Setup)
* **PyTorch 執行環境**：Windows CUDA 13.2 (桌機) / Windows CPU (筆電)

---

## 課程任務清單 (Task Checklist)

### Week 2：開發環境與專案架構初始化
請在完成下列任務後，將 `[ ]` 改為 `[x]`：
- [x] 成功建立 GitHub 帳號並 Clone 本專案至本機端。
- [x] 成功建立 `.venv` 虛擬環境，並透過 `.gitignore` 隱藏底層檔案。
- [x] 成功於虛擬環境內安裝通用套件清單 (`requirements.txt`) 與專屬硬體版本的 PyTorch。
- [x] 更新本 README 文件，填寫學號、姓名與 PyTorch 環境狀態。
- [x] 成功使用 Git 完成 `commit` 並 `push` 同步至 GitHub 雲端。

### Week 4 / 8: Data Ingestion & Topology-Aware Chunking
- [x] **環境建置與版控防護**：更新 `.gitignore` 成功阻擋原始 PDF 與暫存 JSON，並保留 `.keep` 目錄結構。
- [x] **資料擷取與合併**：任務 1-A 頁首頁尾清除、1-B 雙語標題合併、1-C 雙語條文合併 (完成者分別打勾)。
  - [x] 1-A
  - [x] 1-B
  - [x] 1-C
- [x] **結構健全度 (Mechanical Sanity)**：
  - [x] 拓撲錨定率
  - [x] 運用「中位數 (Median)」計算文本長度。
- [x] **語意品質 (Semantic Quality)**：
  - [x] (選修) 成功計算 Shannon Information Entropy (夏農資訊熵)，比較 Cleaned 與 Raw 資料的中位數資訊熵。
- [x] **觀測儀表板與報告**：
  - [x] 成功繪製 4 拼圖資料觀測儀表板 (4-Panel Dashboard)。
  - [x] 成功將核心評估指標匯出為根目錄下的 `metrics.json`。

### Week 9：期中資料前處理報告
- [x] 完成 `DATA_REPORT.md` 與 `reports/figures/` 對照截圖，建立 Release `v0.5-midterm`。

### Week 10：關鍵字檢索 (第 1 節)
- [x] 安裝 jieba、rank_bm25、scikit-learn、sentence-transformers，下載句向量模型 `bge-small-zh-v1.5` 至 `models/` (不上傳)。
- [x] 執行 `10_setup.ipynb`，自動更新 `.gitignore` 與 `requirements.txt`，預先計算 chunks 向量。
- [x] 完成第 1 節：jieba 斷詞、TF-IDF 檢索 (1-A)、BM25 檢索 `search_bm25` (1-B)。
- **新增檔案**：`notebooks/10_setup.ipynb`、`notebooks/10_vector_similarity.ipynb`

### Week 11：語意檢索與兩種檢索的比較 (第 2、3 節)
- [x] 第 2 節：完成 `cosine` 函式 (2-A) 與句向量檢索 `search_dense` (2-B)。
- [x] 第 3 節：以 10 個校規問題人工判斷 hit@3：TF-IDF 0.4、BM25 0.5、Dense 0.8；口語問題關鍵字檢索為 0，Dense 為 0.6。
- [x] 設計 2 個自訂問題並完成 3 題反思。
- **新增檔案**：`week10_retrieval_comparison.json`

### Week 12: Chunking Strategies & Vector Index
- [x] **依結構切塊**：執行 `src/rechunk_v2.py`，產生 `data/processed_v2/`（策略 C、D）
- [x] **固定長度 + 重疊**：完成 `fixed_chunks`（策略 B）
- [x] **向量索引**：儲存 `data/embeddings/week12_v2_emb.npy`（策略 D，第 14 週使用）
- [x] **自動評估**：完成 `hit_at_k`、`topk_chars`，比較 4 種策略

  | 策略 | hit@3 | hit@5 |
  |---|---|---|
  | A 第8週 | 0.75 | 0.79 |
  | B 固定長度+重疊 | 0.67 | 0.83 |
  | C 依條文(無標題) | 0.67 | 0.83 |
  | D 依條文+標題 | 0.71 | 0.88 |
- [x] **自己出題**：2 題，看 A、B、D 的排名
- [ ] (選做) 改一個設定再比較一次

### Week 13: API Key Setup Check
- [x] 申請 Groq API key，建立 `.env`（已加入 `.gitignore`，不上傳）
- [x] 執行 `13_api_check.ipynb`：不給條文時，模型把心理健康假答成 30 天（校規 7 天）
- **新增檔案**：`notebooks/13_api_check.ipynb`、`week13_api_check.json`

### Week 14: RAG Pipeline
- [x] **檢索 R**：retrieve，用第 12 週的索引（策略 D）取前 5 名
- [x] **組合提示 A**：build_prompt，只送中文 embed_text
- [x] **生成 G**：Groq openai/gpt-oss-120b，引用條號、找不到就說找不到
- [x] **11 題測試**：答對 5 / 8，校規沒有時說找不到 3 / 3
- [x] **自己出 3 題並親自查證**
- [x] （自學）Streamlit 網頁介面 app/app.py：加上姓名學號、3 個範例問題按鈕、側邊欄滑桿調整取前幾名條文；執行方式 `streamlit run app/app.py`；截圖見 app/screenshot.png