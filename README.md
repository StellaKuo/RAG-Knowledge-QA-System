# RAG Knowledge QA System
生成式 AI 課程實作｜文件向量檢索與知識問答

## 專案簡介

本專案整理兩份原有課程 Notebook，呈現從文件擷取、Embedding、FAISS 語意檢索，到 AIsuite / Groq 大型語言模型與 Gradio 問答介面的學習實作。兩份作業保存的執行紀錄使用不同主題的教材，因此不宣稱目前已完成同一資料集的端到端驗證。

## 原作業內容與執行紀錄

| 作業 | 實際使用技術及內容 | 原始 Notebook 保存的執行結果 |
| --- | --- | --- |
| RAG 01：建置知識庫 | TXT 正文與 metadata 擷取、EmbeddingGemma 2、FAISS IndexFlatIP、匯出索引 | 工讀權益文件 16 篇、768 維向量；保存前後索引、文件對照、維度及精確搜尋檢查通過 |
| RAG 02：AI RMF 知識問答 | 載入既有索引、問題向量化、Top-k 檢索、AIsuite / Groq API、Gradio | AI RMF 文件 12 篇、768 維向量；「MAP是什麼？」取回 MAP 情境辨識文件（相似度 0.7897）；Gradio 有啟動紀錄 |

相似度只代表檢索排序，不等於模型正確率。上述數據來自上傳的原始執行紀錄（RAG 01 原始 cells 24、32；RAG 02 原始 cells 10、16、36），並非本次重跑測得。

## 兩份 Notebook 的既有流程

```mermaid
flowchart TD
    A[TXT 文件] --> B[正文與 Metadata]
    B --> C[EmbeddingGemma 2]
    C --> D[FAISS 索引]
    B --> E[文件與編號對照]
    D --> F[匯出索引 ZIP]
    E --> F
    F --> G[載入知識庫]
    H[使用者問題] --> I[問題向量化]
    I --> J[Top-k 精確檢索]
    G --> J
    J --> K[組合 Context]
    K --> L[AIsuite / Groq LLM]
    L --> M[Gradio 問答介面]
    J --> M
```

這是原程式設計的銜接方式，不代表兩份保存的執行紀錄已使用同一份資料集。

## 檔案

- [01_RAG_Knowledge_Base.ipynb](01_RAG_Knowledge_Base.ipynb)：原課堂知識庫建置 Notebook。
- [02_RAG_Question_Answering.ipynb](02_RAG_Question_Answering.ipynb)：原課堂 AI RMF 問答 Notebook。

## 執行說明

1. 將第一份 Notebook 開啟於 Google Colab，另備原課堂授權的 TXT 教材 ZIP。原始資料未隨本作品集提供。
2. 依序執行，建立 FAISS 索引與匯出 ZIP。第一份程式目前的輸出設定為 `vector_db.zip`；舊執行紀錄是 `vector_embedding.zip`。第二份開頭說明列出的名稱不同，但上傳程式實際檢查 ZIP 格式及內部四個檔案，並不要求特定檔名。
3. 若要重現 AI RMF 範例，需準備相應的原始 AI RMF 教材、使用相容的建庫設定匯出索引，或使用原作業相容的 AI RMF 索引 ZIP；不要把工讀權益索引當成 AI RMF 資料。
4. 在第二份 Notebook 的 Colab Secrets 建立 `Groq` 金鑰並允許存取，依序執行。套件及模型能否使用取決於執行環境及 API 額度。
5. Gradio 的原始啟動設定會建立暫時公開連結，僅使用已授權公開的資料，展示結束後關閉服務。

## 限制與實際測試狀況

- RAG 01 保存的查詢「MAP是什麼？」取回工讀權益文件；這是問題與資料主題不符的例子，不當成命中正確答案。
- RAG 02 的原始執行紀錄顯示一次回答未附文件編號，且來源欄位為「未提供」。不能宣稱引用均正確、來源追溯已完全落實。
- 純 LLM 與 RAG 比較格保存的紀錄為跳過；測試題格只保存檢索結果，未完成全面的回答準確度評估。
- AI RMF 知識庫含測試題庫與標準答案文件；不將其檢索結果當作獨立評測證據。
- 目前為課程實作，非正式部署的企業系統，未證明模型效能提升或具備自主開發能力。

## 開發與整理方式

本作品以課堂 Notebook 為基礎，使用 AI 輔助實作與理解技術。這次作品集整理僅新增本 README、統一檔名、移除舊輸出與執行狀態、添加 Git 忽略規則；所有原始程式碼及 Markdown cell 內容保持不變。未新增測試資料、功能或實驗成果，也未重新執行 LLM API 或下載模型。

公開前須先確認課堂範本及教材的分享授權；遵守課程原始作者的署名與授權要求。
