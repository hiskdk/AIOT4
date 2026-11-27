# 中興大學 張皓崴 DIC4

本作業延續 [DIC3 LabSteward](https://github.com/hiskdk/AIOT-Final)，完成英文學術論文初稿及修訂稿，並用 OpenSpec 記錄修稿要求。採標準 IEEE 國際研討會雙欄格式 (`IEEEtran`)。本 repository 為 DIC4 獨立交付入口，論文、規格及匯入檔均由下方連結取得。

## 學生與專案資訊
- **學生姓名**：張皓崴 (Hao-Wei Chang)
- **學校系所**：國立中興大學 電機工程學系 (National Chung Hsing University, NCHU)
- **DIC4 獨立儲存庫**：https://github.com/hiskdk/AIOT4
- **DIC3 專案提案來源**：https://github.com/hiskdk/AIOT-Final

---

## 修改前／修改後對照 (Before / After)

| 項目 | 修改前：英文初稿 v0 (Before) | 修改後：IEEE 研討會完整修訂稿 v1 (After) |
| --- | --- | --- |
| **PDF 規格** | 基準初稿（2 頁） | 完整學術論文（6 頁，IEEEtran 雙欄） |
| **版本用途** | 本次依 DIC3 整理的英文基準稿 | 依 OpenSpec 修稿規格完成的學術論文草稿 |
| **修改重點** | 作為後續修訂的比較基準 | 強化 Abstract (A-F)、Introduction (RQ1-RQ3)、Related Work (10 篇文獻整理表與 Gap)、演算法偽代碼 (Alg. 1 & 2)、雙軌殘值公式與可重現評估協定 |
| **LaTeX 原始檔** | [before/main.tex](paper/before/main.tex) | [after/main.tex](paper/after/main.tex) + [references.bib](paper/references.bib) |
| **差異比對** | — | [revision.diff](paper/revision.diff) |
| **Overleaf 專案包** | [overleaf/DIC4_Overleaf_Before.zip](overleaf/DIC4_Overleaf_Before.zip) | [overleaf/DIC4_Overleaf_After.zip](overleaf/DIC4_Overleaf_After.zip) |
| **Overleaf 編譯** | 0 錯誤、0 警告 (`pdfLaTeX`) | 0 錯誤、0 警告 (`pdfLaTeX` + BibTeX) |

> 📖 **Overleaf 匯入指南**：請參閱 [OVERLEAF_GUIDE.md](OVERLEAF_GUIDE.md) 了解一鍵匯入與編譯步驟。  
> 🔍 **修訂具體說明**：請參閱 [revision-notes.md](revision-notes.md) 了解段落與論證強化細節。

---

## 教授要求與 DIC4 交付文件對照

本儲存庫完全滿足 DIC4 所有規範要求：

1. **`goal.md`**：[作業目標、教授要求來源、研究狀態與驗收條件](goal.md)
2. **`design.md`**：[DIC4 論文修訂規格與設計決策](design.md)
3. **`task.md`**：[可追蹤任務清單、交付驗證與後續研究邊界](task.md)
4. **`OVERLEAF_GUIDE.md`**：[Overleaf 匯入、編譯與 MCP 整合指引](OVERLEAF_GUIDE.md)
5. **`revision-notes.md`**：[修改前後逐項差異與學術論點修正說明](revision-notes.md)
6. **`AGENT_WORKFLOW.md`**：[Agent、OpenSpec 與 Overleaf MCP 協同工作流](AGENT_WORKFLOW.md)
7. **`openspec/`**：[OpenSpec 變更規格目錄（經 strict 驗證 100% 通過）](openspec/)
8. **`validation/`**：[OpenSpec CLI 驗證紀錄與 Overleaf MCP 工具清單](validation/)

---

## OpenSpec 規格驅動驗證

本專案使用 OpenSpec 進行論文修訂管理，變更提案 `dic4-paper-draft` 涵蓋完整 `proposal.md`、`design.md`、`tasks.md` 與 `spec.md`：

```bash
# 驗證狀態（4/4 產出完成）
openspec status --change dic4-paper-draft

# 嚴格驗證（0 錯誤、0 警告）
openspec validate --strict dic4-paper-draft
```

驗證記錄詳見 [`validation/openspec-status.txt`](validation/openspec-status.txt) 與 [`validation/openspec-strict.txt`](validation/openspec-strict.txt)。

---

## 儲存庫結構

```
AIOT4/ (https://github.com/hiskdk/AIOT4)
├── README.md                      # 本說明文件
├── goal.md                        # DIC4 目標與驗收標準
├── design.md                      # DIC4 論文設計規格
├── task.md                        # 可追蹤任務清單
├── OVERLEAF_GUIDE.md              # Overleaf 匯入與操作指引
├── revision-notes.md              # 修改前後逐項對照說明
├── AGENT_WORKFLOW.md              # Agent + OpenSpec + MCP 工作流
├── .gitignore
├── paper/
│   ├── before/
│   │   └── main.tex               # 修改前英文初稿 v0 (2 頁)
│   ├── after/
│   │   └── main.tex               # 修改後 IEEE 研討會論文草稿 v1 (6 頁)
│   ├── references.bib             # 15 篇完整參考文獻 BibTeX
│   └── revision.diff              # 修改前後 Unified Diff
├── overleaf/
│   ├── DIC4_Overleaf_Before.zip   # 修改前 Overleaf 一鍵匯入包
│   └── DIC4_Overleaf_After.zip    # 修改後 Overleaf 一鍵匯入包
├── openspec/
│   ├── config.yaml                # OpenSpec 專案配置
│   ├── specs/.gitkeep
│   ├── changes/
│   │   ├── archive/.gitkeep
│   │   └── dic4-paper-draft/
│   │       ├── .openspec.yaml     # 變更元資料
│   │       ├── proposal.md        # 修訂動機與範圍
│   │       ├── design.md          # 論文設計決策
│   │       ├── tasks.md           # 任務清單
│   │       └── specs/
│   │           └── academic-manuscript/
│   │               └── spec.md    # 規格與驗收場景
└── validation/
    ├── openspec-status.txt        # OpenSpec 狀態驗證日誌
    ├── openspec-strict.txt        # OpenSpec 嚴格驗證日誌
    ├── openspec-version.txt       # OpenSpec 版本號
    ├── mcp-installation.json      # Overleaf MCP 工具宣告清單
    ├── overleaf-evidence.md       # Overleaf 編譯與整合證據
    └── github-delivery.md         # GitHub 交付紀錄
```

---

## 學術誠信與安全聲明

1. **研究狀態誠實性**：本專案目前處於 Proposal 與系統評估設計階段，各項效能指標與目標數據（如 50 題測試集、pass$^4$ 穩定度）均為前瞻預期目標（Expected Outcomes），絕無任何捏造或虛構之已完成實驗結果。
2. **資安與隱私防護**：本儲存庫嚴格禁止上傳真實校內財產個資、帳號密碼、API 金鑰或未授權憑證。
