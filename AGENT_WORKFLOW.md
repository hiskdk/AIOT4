# Agent 修稿與 MCP 執行工作流 (Agent Workflow)

本文件記錄國立中興大學張皓崴（Hao-Wei Chang, NCHU）透過 Agent、OpenSpec 與 Overleaf MCP 進行論文修訂與規格驗收之工作流程。

## 1. 規格先行作業 (Spec-Driven Workflow)
1. **讀取與解析**：讀取教授 DIC4 作業規範與 DIC3 原始專案內容。
2. **初始化 OpenSpec**：
   - 建立 `openspec/config.yaml` 宣告變更範疇。
   - 建立 `openspec/changes/dic4-paper-draft/` 變更規格，撰寫 `proposal.md`、`design.md`、`tasks.md` 及 `spec.md`。
   - 執行 `openspec status` 與 `openspec validate --strict` 達成 0 錯誤、0 警告驗證。
3. **基準版本建立**：由 DIC3 內容轉換為英文初稿基準 `paper/before/main.tex` (v0)。
4. **學術修訂擴充**：依 OpenSpec 規格深化為 IEEE Conference 論文完整草稿 `paper/after/main.tex` (v1)。
5. **差異與封存**：自動產生 `revision.diff`，並打包 `DIC4_Overleaf_Before.zip` 與 `DIC4_Overleaf_After.zip`。

## 2. Overleaf MCP 連線與提示範本

本環境已配置 `overleaf-web-mcp` (v1.4.1)，宣告支援 32 項工具（包括專案匯入、檔案讀寫、編譯及歷史追蹤）。

### 透過 MCP 操作 Overleaf 之標準提示詞範本：

```text
請透過目前已連線的 Overleaf MCP 存取我的 LabSteward 專案：
1. 呼叫 list_projects 列出目前專案清單。
2. 匯入 overleaf/DIC4_Overleaf_After.zip 建立新專案「LabSteward DIC4 After」。
3. 呼叫 get_project_tree 檢驗 main.tex 與 references.bib 是否就緒。
4. 呼叫 compile_project 進行線上編譯，並取得 get_compile_log 檢查編譯狀態。
5. 驗證編譯結果為 0 Errors, 0 Warnings 後，呼叫 download_compile_output 取得正式 PDF。
6. 回報專案連結與工具呼叫摘要，嚴格遮蔽個人憑證與 Cookie。
```

## 3. 安全與隱私保護原則
- 遵守個資保護法與學術規範：本儲存庫嚴格禁止任何登入密碼、Token、Cookie 或未經授權之憑證上傳。
- 所有資產資料與使用者清單均經去識別化或採合成資料展示。
