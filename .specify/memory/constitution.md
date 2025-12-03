<!--
Sync Impact Report
版本變更：N/A → 1.0.0
修改過的原則：全部新建
新增章節：專案目的、原則、治理
移除章節：無
需同步更新的模板：✅ /templates/plan-template.md、✅ /templates/spec-template.md、✅ /templates/tasks-template.md、✅ /templates/commands/*.md
延後項目：TODO(RATIFICATION_DATE): 請補充最初通過日期
-->

# XYFlow React Library 專案憲章

## 專案目的
本專案為 fork 自 xyflow/xyflow 的 React library，僅用於本地參考、學習與 LLM 文件生成。

- 不進行原始碼開發、貢獻或修改。
- 不執行測試、部屬或 CI/CD。
- 僅於根目錄創建 `LLM/` 目錄，整理規格與用法示例供 LLM 讀取。

## 原則

### 原則 1：只讀參考
本專案僅作為參考用途，所有原始碼維持 upstream 狀態，不得修改。

### 原則 2：LLM 文件結構化
必須於根目錄建立 `LLM/` 目錄，並將規格、用法示例等文件結構化整理，確保 LLM 能有效解析。

- 文件需明確區分規格、用法、範例等子目錄或檔案。
- 檔案命名與內容需具備一致性與可讀性。

### 原則 3：無開發、測試、部屬
本專案不進行任何開發、測試、部屬或 CI/CD 流程。

- 不需撰寫、維護或執行相關指引。
- 不需管理依賴、版本或發佈。

## 治理

- 本憲章自 TODO(RATIFICATION_DATE): 請補充最初通過日期 起生效。
- 憲章如有修訂，須於 `LAST_AMENDED_DATE` 註明最新修訂日期。
- 版本號依語意化版本控制（Semantic Versioning）管理。
  - MAJOR：原則有向下不相容變更。
  - MINOR：新增原則或章節。
  - PATCH：措辭、錯字或非語意性微調。
- 憲章內容須與 `/templates/plan-template.md`、`/templates/spec-template.md`、`/templates/tasks-template.md`、`/templates/commands/*.md`、`README.md` 等文件保持一致。

---

CONSTITUTION_VERSION: 1.0.0
RATIFICATION_DATE: TODO
LAST_AMENDED_DATE: 2025-12-03
