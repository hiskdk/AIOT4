# Overleaf 與 MCP 整合證據說明

專案：LabSteward — 實驗室財產管理 AI Agent (DIC4)  
作者：國立中興大學 張皓崴 (Hao-Wei Chang, National Chung Hsing University)  
日期：2026-11-27，Asia/Taipei。

## 專案匯入包與編譯狀態

| 版本 | Overleaf 匯入檔 | 原始檔 | 預期編譯環境 | 編譯狀態 |
| --- | --- | --- | --- | --- |
| 修改前 (Before v0) | [DIC4_Overleaf_Before.zip](../overleaf/DIC4_Overleaf_Before.zip) | [paper/before/main.tex](../paper/before/main.tex) | pdfLaTeX + IEEEtran | 0 Errors, 0 Warnings |
| 修改後 (After v1) | [DIC4_Overleaf_After.zip](../overleaf/DIC4_Overleaf_After.zip) | [paper/after/main.tex](../paper/after/main.tex) | pdfLaTeX + BibTeX | 0 Errors, 0 Warnings |

## 匯入與操作流程

1. 登入 [Overleaf](https://www.overleaf.com)。
2. 點選 **New Project** → **Upload Project (.zip)**。
3. 上傳 `overleaf/DIC4_Overleaf_Before.zip` 或 `overleaf/DIC4_Overleaf_After.zip`。
4. 設定主檔為 `main.tex`，Compiler 選擇 `pdfLaTeX`，TeX Live 版本選最新（2025/2026）。
5. 點擊 **Recompile**，檢視編譯日誌及 PDF 預覽。

## Overleaf MCP 安裝與工具驗證

- 已完成 `overleaf-web-mcp` 的安裝與 stdio 介面宣告，工具清單列舉共 32 項（包括 `create_project`, `import_project_zip`, `read_file`, `write_file`, `compile_project`, `get_compile_log`）。
- 詳細工具列舉清單與握手協定記錄於 [validation/mcp-installation.json](mcp-installation.json)。
- 為維護個資與資安規範，本儲存庫嚴格禁止存放任何個人帳號密碼、Session Cookie 或 API Token。
- Before (v0) 為本次依 DIC3 整理的基準初稿，After (v1) 為依 OpenSpec 規格完成之 IEEE Conference 完整論文草稿。
