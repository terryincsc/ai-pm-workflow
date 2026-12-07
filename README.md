# AI PM Workflow

供 **Codex / GPT 與 Claude Code** 使用的 PM 主導協作模板：PM 與使用者對齊需求，按任務指派合適的 RD，再由獨立 Reviewer 與 Tester 驗收，最後開一個 PR，由使用者合併。

共用流程全部維護在 [AGENTS.md](AGENTS.md)。`CLAUDE.md` 只保留 `@AGENTS.md` 相容入口，沒有第二份規則。各平台 agent 檔只保留模型、能力設定及角色文件引用。

> Repository：[terryincsc/ai-pm-workflow](https://github.com/terryincsc/ai-pm-workflow)。

## 分工與模型

| 工作 | 角色 | Claude 建議 | GPT 建議 |
|---|---|---|---|
| 統籌與產品取捨 | PM 主對話 | Opus | GPT-6 Astra |
| 唯讀技術分析與拆解 | rd_architect | Opus | GPT-6 Astra |
| 一般功能與整合 | rd | Opus | GPT-6.1 Sol |
| 明確、可驗證的局部修改 | rd_mechanical | Sonnet | GPT-6 Luna |
| 疑難除錯與根因修復 | rd_debugger | Opus | GPT-6 Astra |
| 測試設計與撰寫 | test_writer | Opus | GPT-6.1 Sol（high） |
| 規格及品質審查 | reviewer | Opus | GPT-6.1 Sol；高風險 Astra |
| 功能驗收與回歸 | tester | Sonnet | GPT-6.1 Sol |

只使用必要角色，不強制每項需求走完四種 RD。完整界線、effort、升級與可用性規則見 [模型選擇](docs/MODEL_ROUTING.md)。型號建議不是效能保證，也不是跨供應商自動路由。

只有符合 [小改條件](docs/TASK_SIZING.md) 及已列案例才走小改，其餘一般功能。PM 可在實作核准前派唯讀 RD 查檔案與 commit，並自行撰寫正式範圍、驗收及派工紀錄；格式見 [規劃書說明](docs/plans/README.md)。

## 檔案結構

| 路徑 | 用途 |
|---|---|
| AGENTS.md | 共用八階段流程、角色界線與授權規則 |
| CLAUDE.md | 一行相容載入入口 |
| docs/agents/ | 平台中立角色職責；寫入型 RD 共用 rd-common.md |
| .claude/agents/ | Claude Code 七個角色的 YAML frontmatter 與引用 |
| .codex/agents/ | Codex 七個角色的 TOML 設定與引用 |
| docs/TASK_SIZING.md | 小改允許條件、一般功能及使用者確認後增補規則 |
| docs/MODEL_ROUTING.md | GPT／Claude 選模、升級與實際生效方式 |
| docs/SPEC.md | 系統目前完整規格；開頭記錄資料庫與預設存法 |
| docs/SYSTEM_STATUS.md | 各功能摘要（連到 SPEC）、進行中任務、已知限制；開 PR 前更新 |
| docs/DECISIONS.md | 已拍板決策與原因 |
| docs/BACKLOG.md | 待辦與點子 |
| docs/plans/ | 每個需求一個資料夾 `YYYY-MM-DD_標題/plan.md`；格式見 docs/plans/README.md |

SPEC、SYSTEM_STATUS、DECISIONS、BACKLOG 在本模板是空白格式，`docs/plans/` 只有 README.md。

## 新專案使用

1. 複製 AGENTS.md、CLAUDE.md、docs/ 與需要的平台設定目錄到新專案。已有同名文件時先整合內容，不直接覆蓋。
2. 保留 docs/agents/、MODEL_ROUTING.md、TASK_SIZING.md 與 docs/plans/README.md。SPEC、SYSTEM_STATUS、DECISIONS、BACKLOG 是空白格式，直接填新專案自己的內容。把本 README 換成新專案的說明，並刪除 AGENTS.md 開頭指向「維護本模板」的那一行。
3. PM 填入技術棧、啟動方式、測試指令，並確認平台實際支援哪些模型與 subagent 能力。第一個需要保存資料的需求開工前，PM 向使用者確認資料庫與預設存法，記入 SPEC「資料儲存」。
4. 需求討論 → 規劃書（回覆只列重點與問題）→ 使用者確認 → 在任務的工作分支落實 SPEC、文件與派工 → RD 實作／自測 + Test Writer 撰寫測試 → 整合 → 全新 Reviewer → PM 另開全新 Tester → 更新 SPEC／SYSTEM_STATUS、開 PR → 使用者 merge。
5. 一任務一分支一 PR（需求沒拆任務時就是一需求一分支一 PR）；不先開獨立 docs PR。未合併工作以該分支文件與 PR 為準，已合併現況以 main 為準。

### Claude Code

專案使用 `.claude/agents/*.md`。各角色已設定 model；一般 RD 保留可選的 `memory: project`。共用角色不依賴記憶功能。新版本可直接讀 AGENTS.md；一行 CLAUDE.md import 同時支援不能直接載入的環境。

### Codex / GPT

支援自訂 agent 的本機 Codex 使用 `.codex/agents/*.toml`，先確認帳號可用模型；AGENTS.md 提供共用規則。沒有這些型號時依 MODEL_ROUTING.md 選可用替代並記錄，不宣稱任意 GPT 介面都會自動載入設定。

ChatGPT Work 與其他 hosted runtime 不一定載入本機 Codex 角色檔；此時由 PM 透過可用工具指定角色文件、模型及 effort。沒有 subagent 工具須回報，不能假裝有獨立 Reviewer／Tester。

## 驗證與限制

本模板是文件與平台設定，不包含應用程式或模型橋接服務。檢查 Markdown 引用、TOML／YAML 語法、兩套角色映射及 `git diff --check`；真正的角色載入、模型執行與權限行為仍需在使用者的 Claude Code／Codex 安裝環境驗證。

## 維護本模板

本 repository 是給人 clone 的流程模板。維護它時不走 AGENTS.md 的完整八階段，改用下列簡化流程；由模板衍生的專案不適用。

1. 與使用者討論要改什麼，取得使用者明確確認；PM 提出的問題與判斷要使用者逐條答覆。使用者確認討論結論前不 commit；確認後 PM 可以邊改邊 commit 到工作分支，討論結論寫在 commit 訊息與 PR 描述，避免對話中斷後遺失。
2. PM 從最新 main 切工作分支，直接修改文件與設定。不寫規劃書，不派 Test Writer 與 Tester。
3. PM 自行檢查：兩平台設定檔可解析、角色與模型對照一致、Markdown 連結有效、沒有殘留已被推翻的舊說法、`git diff --check`。
4. PM 把討論結論整理成清單，交一位全新的 Reviewer：核對改動是否符合討論結論、規則之間有無矛盾，並檢查討論結論本身有沒有問題。🔴 由 PM 修正後交新的 Reviewer 複核，最多退回五次，超過就停下來回報使用者。
5. 開一個 PR，描述寫明討論結論、改了什麼、為什麼、檢查與審查結果；由使用者合併。

- SPEC、SYSTEM_STATUS、DECISIONS、BACKLOG 在本 repository 保持空白格式，`docs/plans/` 只留 README.md，不記模板自己的現況、決策、待辦或規劃書。模板流程改了什麼，用 commit 與 PR 描述查。
- AGENTS.md 的功能範圍與授權規則仍適用：建議不等於已核准，確認只授權當時呈現的範圍。
