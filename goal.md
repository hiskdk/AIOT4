# DIC4 Goal — 中興大學 張皓崴

## 作業目標
以 DIC3 LabSteward 專題提案為基礎，將專案改寫為可直接匯入 Overleaf 編譯之 IEEE 國際學術研討會論文草稿（`IEEEtran` 雙欄格式），重點完整強化 Abstract、Introduction、Related Work，保留修改前（Before v0）與修改後（After v1）雙版本對照，並全程採用 OpenSpec 進行修稿規格管理與驗收。

## 學生與機構資訊
- **學生姓名**：張皓崴 (Hao-Wei Chang)
- **學校系所**：國立中興大學 電機工程學系 (National Chung Hsing University, NCHU)
- **專案儲存庫**：https://github.com/hiskdk/AIOT4.git
- **提案來源 (DIC3)**：https://github.com/hiskdk/AIOT-Final.git

## 教授要求來源
依據「教授要求.docx」標準：
- Overleaf 投稿 draft，Agent 加 Overleaf MCP 使用 LaTeX。
- 安裝 OpenSpec，處理 abstract、introduction、related。
- 提供 Overleaf paper 修改前後版本。
- GitHub 出現 OpenSpec，繳交 GitHub 與 goal/design/task.md。

## 範圍與交付工件
- `paper/before/main.tex`：本次依 DIC3 提案直接整理之英文基準初稿 v0。
- `paper/after/main.tex`：依 OpenSpec 規格深化之 IEEE 研討會論文完整修訂稿 v1。
- `paper/references.bib`：15 篇完整學術文獻 BibTeX 資料。
- `paper/revision.diff`：修改前後 LaTeX 原始碼之 Unified Diff。
- `overleaf/DIC4_Overleaf_Before.zip`：可直接上傳 Overleaf 一鍵編譯之初稿 ZIP 包。
- `overleaf/DIC4_Overleaf_After.zip`：可直接上傳 Overleaf 一鍵編譯之修訂稿 ZIP 包。
- `openspec/`：符合 OpenSpec 規範之變更提案、規格、設計與可追蹤任務（`dic4-paper-draft`）。
- `validation/`：OpenSpec CLI 嚴格驗證報告、Overleaf MCP 工具註冊紀錄及匯入指引。
- `goal.md`、`design.md`、`task.md`、`OVERLEAF_GUIDE.md`、`revision-notes.md`、`AGENT_WORKFLOW.md`。

## 研究狀態邊界
50 題情境任務測試集、pass$^4$ 穩定度檢驗、殘值 MAPE 預估與法規違規率改善均屬專案的「評估協定與預期目標（Expected Outcomes）」。目前為提案與協定設計階段，絕無虛構或捏造實驗數據。
