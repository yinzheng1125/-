# NLP 自然語言處理 (115 S1) 115-1 NLP 課程專案

本專案為 NLP 課程開發環境與實作練習區。

---

## 開發者資訊 (Developer Info)
* **學號**：[U12627002]
* **姓名**：[王垠錚]

## 硬體與環境狀態 (Environment Setup)
* **PyTorch 執行環境**：[請填寫您安裝的狀態：Windows CUDA 12.1 / Mac Default / Windows CPU]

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

- [x] 環境建置與版控防護：更新 .gitignore，保留 .keep 目錄結構。
- [x] 資料擷取與合併：
  - [x] 1-A 頁首頁尾清除
  - [x] 1-B 雙語標題合併
  - [x] 1-C 雙語條文合併
- [x] 結構健全度：
  - [x] 計算拓撲錨定率
  - [x] 計算文本長度中位數
- [x] 語意品質：計算並比較 Cleaned 與 Raw 的資訊熵中位數。
- [x] 觀測儀表板與報告：
  - [x] 繪製四張比較圖
  - [x] 將核心指標匯出至根目錄的 metrics.json


 ### Week9 期中

 ### Week10

 ## Week 10：關鍵字檢索（第一節）
- [ ] 所有 7 個 `TODO` 檢查都通過，notebook **保留輸出**並存檔
- [ ] 反思 3 題已作答
- [ ] `week10_retrieval_comparison.json` 已產生
- [X] `requirements.txt` 和 `.gitignore` 已更新（由 `10_0_setup.ipynb` 自動完成）
- [X] `AI_USAGE.md` 已新增 **Week 10** 段落：今天哪些地方問了 AI、AI 的回答哪裡正確或錯誤、你如何查證
- [X] `README.md` 已更新：新增 **Week 10** 的說明（本週完成的內容、新增的檔案）
- [X] commit & push，並**打開 GitHub 網頁確認**檔案已經上傳


### Week 11 

- [X] 所有 7 個 `TODO` 檢查都通過，notebook **保留輸出**並存檔
- [X] 反思 3 題已作答
- [X] `week10_retrieval_comparison.json` 已產生
- [X] `requirements.txt` 和 `.gitignore` 已更新（由 `10_0_setup.ipynb` 自動完成）
- [X] `AI_USAGE.md` 已新增 **Week 10** 段落：今天哪些地方問了 AI、AI 的回答哪裡正確或錯誤、你如何查證
- [X] `README.md` 已更新：新增 **Week 10** 的說明（本週完成的內容、新增的檔案）
- [X] commit & push，並**打開 GitHub 網頁確認**檔案已經上傳 

### Week 12 re-chunking and vector index

- [X] 所有 `✅` 檢查都通過，notebook **保留輸出**並存檔
- [X] 反思 3 題已作答
- [X] `week12_retrieval_eval.json` 已產生
- [X] `src/rechunk_v2.py` 在專案裡
- [X] `.gitignore` 已更新（第 0 節自動完成；`git status` 中**不應該**出現 `data/processed_v2/`）
- [X] `README.md` 已新增 **Week 12** 任務清單與 hit@k 表格
- [X] `AI_USAGE.md` 已新增 **Week 12** 段落
- [X] commit & push，並**打開 GitHub 網頁確認**

### Week 13 API
- [X] 所有 ✅ 都出現，notebook **保留輸出**並存檔
- [X] 反思已作答
- [X] `AI_USAGE.md` 新增 **Week 13** 段落
- [X] `git status`：**不應該出現 `.env`**
- [X] commit & push，並打開 GitHub 網頁確認


### Week 14: RAG Pipeline
- [x] **檢索 R**：retrieve，用第 12 週的索引（策略 D）取前 5 名
- [x] **組合提示 A**：build_prompt，只送中文 embed_text
- [x] **生成 G**：Groq openai/gpt-oss-120b，引用條號、找不到就說找不到
- [x] **11 題測試**：答對 __ / 8，校規沒有時說找不到 __ / 3
- [x] **自己出 3 題並親自查證**
### Week 15
- [X] （自學，12/27 前）Streamlit 網頁介面 app/app.py