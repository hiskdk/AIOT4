# DIC4 Design — 中興大學 張皓崴

## Context
DIC3 來源為 https://github.com/hiskdk/AIOT-Final.git 。作者為國立中興大學張皓崴（Hao-Wei Chang, NCHU）。DIC3 為 LabSteward 實驗室財產管理與採購合規 AI Agent 提案。本次變更為英文學術論文撰寫與 OpenSpec 規格管理，不冒充實驗已完成。

## Goals and Non-Goals
### Goals
完成英文投稿草稿三個核心章節（Abstract, Introduction, Related Work）、前後對照（Before v0 vs After v1）、LaTeX 編譯及修稿規格。保留提案與協定性質，作者載明為國立中興大學張皓崴。

### Non-Goals
不製造虛構實驗數據或捏造已完成之 50 題基準測驗結果。

## Decisions
1. **論文格式**：使用標準 IEEE 國際研討會雙欄格式 (`\documentclass[conference]{IEEEtran}`)，A4 雙欄，內嵌數學公式與行號演算法，附 `references.bib`。
2. **版本歷史**：初稿為本次將 DIC3 內容轉成英文的基準稿 v0（2 頁）；修訂稿 v1（6 頁）以研究問題 (RQ1-RQ3)、文獻對照表 (Table I)、系統架構與可重現評估協定連接。
3. **作者署名**：作者署名為國立中興大學電機工程學系張皓崴（Hao-Wei Chang, National Chung Hsing University, hiskdk@github.com），載明學校隸屬。
4. **領域規則與確定性 Guardrail**：數值計算與合規門檻由確定性規則引擎讀取 `rules.yaml` 判定，LLM 僅做語意協調與解釋。
5. **雙軌殘值模型**：法定直線折舊 $V_{\text{book}}(t)$ 與市場指數折舊 $V_{\text{mkt}}(t)$ 並存，並以 Bootstrap 80% 區間表達不確定性。
6. **獨立 GitHub 儲存庫**：DIC4 交付於使用者指定之獨立儲存庫 https://github.com/hiskdk/AIOT4.git ，檔案直接位於 master 根目錄。原 DIC3 儲存庫（AIOT-Final）保持為專案提案來源。

## Artifact Flow
教授要求與 DIC3 → goal.md → proposal/specs/design/tasks → v0 (before) 與 v1 (after) → 來源核對與 diff → OpenSpec 驗證 → GitHub (AIOT4) → Overleaf 匯入與 MCP 證據。

## Verification
OpenSpec 2.0.0 為本次驗證工具，實際執行 status 與 strict validate。格式驗證代表工件符合 schema；LaTeX 編譯代表語法正確；兩者皆不代表後續實驗已執行完畢。
