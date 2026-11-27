# DIC4 修改前後對照說明 (Revision Notes)

## 版本定義與來源交代
- **作者**：國立中興大學 張皓崴 (Hao-Wei Chang, National Chung Hsing University)
- **修改前 (Before v0)**：2026 年 11 月由 DIC3 提案直接翻譯與架構化之英文基準稿，共 2 頁，作為後續修訂的比較基準。
- **修改後 (After v1)**：依 OpenSpec 修稿規格完成之 IEEE 研討會論文完整草稿，共 6 頁。兩版本差異詳見 `paper/revision.diff`。

## Abstract 修訂重點
- **初稿問題**：僅簡短概述系統功能與期望，缺乏具體問題數據支撐，容易讓人誤解實驗已完成。
- **修訂稿調整**：採用標準 A-F 六段故事線結構。引入具體背景數據（監察院貴重儀器調查、韓國 2026 研究設備共享政策、Deloitte 2026 採購 AI 調查、$\tau$-bench 工具調用失敗率）。明確交代分工、先查庫存政策、確定性規則防護與雙軌殘值，並清楚註明成果均為預期目標（Expected Outcomes）。

## Introduction 修訂重點
- **痛點明確化**：拆解四大實務問題：P1 資訊斷裂、P2 價值不透明、P3 先買再說、P4 法規門檻高。
- **研究問題建立**：確立三個關鍵研究問題（Research Questions）：
  - **RQ1**：確定性規則引擎與 LLM 語意解析解耦如何抑制法規幻覺並降低執行成本？
  - **RQ2**：雙軌殘值模型在二手交易數據稀疏下能否提供可靠預測區間？
  - **RQ3**：強制庫存查詢機制如何有效阻擋不必要採購並維護稽核追溯？
- **明確貢獻**：條列本專案在 Agent 架構、殘值評估、採購流程管制及評估協定上的四大貢獻。

## Related Work 修訂重點
- **結構化分析**：同時平衡「AI Agent 技術（ReAct, Agentic RAG, $\tau$-bench, Entity Matching）」與「資產管理領域知識（財物標準分類、折舊壽命、二手市場定價、採購法規門檻）」。
- **文獻整理表**：加入包含 10 篇近年關鍵論文與官方報告之 Article Summary Table（涵蓋 Ref, Year, Problem, AI Method, Domain Knowledge, Dataset, Findings, Limitation）。
- **Research Gap 歸納**：清晰指出既有研究缺乏兼具台灣公立採購法規約束、庫存先查防護、雙軌殘值估計與不可竄改稽核軌跡之整合性 Agent。

## 方法與系統架構修訂重點
- **8 階段架構與雙子 Agent**：確立 Planner、Management Agent (M1–M4) 與 Procurement Agent (P1–P4) 的協同流程。
- **數學公式化**：嚴格定義法定帳面價值直線折舊公式 $V_{\text{book}}(t)$ 與市場價值非線性折舊公式 $V_{\text{mkt}}(t)$，並結合 Bootstrap 80% 預測區間。
- **演算法偽代碼**：提供 Algorithm 1 (LabSteward Agent Main Loop) 與 Algorithm 2 (Procurement Agent) 兩份具行號的結構化偽代碼。

## 評估協定修訂重點
- **明確標註研究狀態**：50 題情境任務測試集、pass$^4$ 穩定度檢驗、殘值 MAPE 評估與違規率指標均確立為前瞻評估協定（Prospective Protocol），不虛構偽造成績。
- **對照基準確立**：完整設定 B1 (人工 Excel)、B2 (單一 LLM)、B3 (純 RAG) 三個 Baseline 比較條件。
