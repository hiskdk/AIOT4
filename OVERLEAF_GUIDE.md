# Overleaf 專案與操作說明 — 中興大學 張皓崴 (DIC4)

## 成果概覽

- **作者**：張皓崴 (Hao-Wei Chang)
- **學校**：國立中興大學 電機工程學系 (National Chung Hsing University, NCHU)
- **修改前初稿 (Before v0)**：依 DIC3 提案直接轉換之基準草稿（2 頁）。
- **修改後修訂稿 (After v1)**：依 OpenSpec 規格完成之 IEEE 研討會論文完整草稿（6 頁）。
- 兩份專案均已打包為標準 ZIP 檔，隨附於本儲存庫 `overleaf/` 目錄：
  - `overleaf/DIC4_Overleaf_Before.zip`
  - `overleaf/DIC4_Overleaf_After.zip`

## 如何在 Overleaf 匯入並編譯

1. 登入 [Overleaf](https://www.overleaf.com)。
2. 點選左上角 **New Project** → **Upload Project**。
3. 拖曳或選取本儲存庫內的 `overleaf/DIC4_Overleaf_Before.zip` 或 `overleaf/DIC4_Overleaf_After.zip` 進行上傳。
4. 專案載入後：
   - 主檔已設定為 `main.tex`。
   - Compiler 請選取預設的 **pdfLaTeX**。
   - TeX Live Version 請維持預設最新版（2025/2026）。
5. 點擊綠色 **Recompile** 按鈕：
   - 編譯結果為 **0 Errors, 0 Warnings**。
6. 點擊編譯預覽視窗上的 **Download PDF** 即可下載完整排版之 PDF 論文。

## 教授要求對照

| 要求項目 | 本專案實作位置 | 說明 |
| --- | --- | --- |
| Overleaf 投稿 draft (LaTeX) | `paper/before/main.tex`, `paper/after/main.tex` | IEEE Conference 格式雙欄排版 |
| 修改前後版本 (Before/After) | `overleaf/DIC4_Overleaf_Before.zip`, `overleaf/DIC4_Overleaf_After.zip` | 2 頁基準稿 vs. 6 頁完整修訂稿 |
| OpenSpec 修稿規格 | `openspec/` 目錄 | 具備 proposal, design, tasks, spec.md |
| 交付文件 | `goal.md`, `design.md`, `task.md` | 儲存庫根目錄完整呈現 |
| Overleaf MCP 串接紀錄 | `validation/mcp-installation.json`, `AGENT_WORKFLOW.md` | 完整列舉 32 項 MCP 支援工具與執行工作流 |

## 正式投稿注意事項
- 作者姓名：張皓崴（Hao-Wei Chang）
- 隸屬機構：國立中興大學（National Chung Hsing University, NCHU）
- 本稿為系統架構提案與評估協定，各項性能數據為預期目標，不得逕自作為已完成實驗宣稱。
