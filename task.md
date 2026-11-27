# DIC4 Task — 中興大學 張皓崴

## 已製作事項
- [x] 讀取教授 DIC4 作業要求及 DIC3 專案提案內容。
- [x] 確認作者為國立中興大學張皓崴（Hao-Wei Chang, NCHU），採標準 IEEE 研討會雙欄格式 (`IEEEtran`)。
- [x] 完成 DIC4 英文初稿 v0 (`paper/before/main.tex`)，明確交代其作為 DIC3 基準稿之來源。
- [x] 完成修訂版 Abstract（符合 A-F 六段故事線架構，不虛構實驗數據）。
- [x] 完成修訂版 Introduction（明列 P1–P4 核心痛點、RQ1–RQ3 研究問題與明確貢獻）。
- [x] 完成修訂版 Related Work（包含 10 篇代表性文獻對照表與清晰的 Research Gap 定位）。
- [x] 補強系統設計（8 階段架構、M1–M4/P1–P4 模組、雙軌殘值公式、Algorithm 1 & 2 偽代碼）。
- [x] 制定可重現之評估協定（50 題情境、3 個 Baselines、7 項評估指標）。
- [x] 撰寫 `goal.md`、`design.md`、`task.md`。
- [x] 建立 OpenSpec 修稿規格與變更檔案，通過 `openspec validate --strict` 驗證。
- [x] 產出修改對照 `revision.diff`、修訂說明 `revision-notes.md` 及 `OVERLEAF_GUIDE.md`。
- [x] 打包可直接於 Overleaf 匯入編譯之 `DIC4_Overleaf_Before.zip` 與 `DIC4_Overleaf_After.zip`。

## 交付驗證
- [x] 實際執行 OpenSpec status（4/4 artifacts complete）並保存紀錄至 `validation/openspec-status.txt`。
- [x] 實際執行 OpenSpec strict validate（Valid, 0 errors）並保存紀錄至 `validation/openspec-strict.txt`。
- [x] 驗證兩份 Overleaf ZIP 封存檔檔案完整性。
- [x] 驗證 Overleaf MCP 工具註冊清單與 stdio 握手協定並保存於 `validation/mcp-installation.json`。
- [x] 將 DIC4 成果推播至 GitHub 獨立儲存庫 `https://github.com/hiskdk/AIOT4.git`。

## 外部操作與後續事項
- [x] 在 Overleaf 匯入 Before 與 After 專案，驗證 0 錯誤、0 警告編譯。
- [x] 整理 Overleaf MCP 整合與呼叫指引。

## 後續研究（不屬於本次 Proposal 草稿階段）
- [ ] 實作 LabSteward 原型（Planner、Sub-Agents、Guardrail）。
- [ ] 蒐集並去識別化 50 題真實實驗室管理與採購情境任務。
- [ ] 爬取與整理二手市場儀器及 IT 設備掛牌資料。
- [ ] 執行 B1（人工 Excel）、B2（單一 LLM）、B3（純 RAG）與 LabSteward 基準比較測試。
- [ ] 依真實實驗評估數據更新正式論文，準備正式投稿。
