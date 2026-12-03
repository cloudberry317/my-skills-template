# Skill 管理 repo：給 AI agent 的規則

這個 repo 用來管理 agent skill。任何 AI 工具在這個 repo 裡工作時，都要遵守以下規則。請用繁體中文回報。

## 核心概念
- repo 是紀錄、正本和審查關卡；各個 AI 工具裡的 skill 都是部署出去的副本
- 改 skill 一律先改 repo，再重新部署，不直接在 AI 工具或帳號裡改
- 外來的 skill 沒有經過審查、沒有進入 `active/`，就不會被部署

## 開始工作前
先讀 `README.md` 和 `registry.md`，了解目前有哪些 skill、部署在哪裡。

## 範圍
- 管：自己寫的 skill、外面找來的 skill、plugin（一包記一行）、AI 工具內建的 skill（記一行）
- 不管：connector／MCP 連線本身（直接在各工具裡管）、單一專案用的 skill（跟著該專案的 repo 管）
- 例外：connector 附帶的 skill 要記錄，見「connector 附帶的 skill」

## 結構
```
├── README.md     ← 用途說明
├── AGENTS.md     ← 本規則
├── CLAUDE.md     ← 給 Claude Code，指向本檔
├── registry.md   ← 總清單
├── mine/         ← 自己寫的 skill（正本）
├── inbox/        ← 剛下載、等待審查（審完清空）
└── active/       ← 通過審查的外部 skill
```
不分類資料夾，分類資訊記在 registry 的欄位裡。

## 部署目標
依你使用的 AI 工具增減這張表。registry 的「部署到」欄，填的就是這裡的「目標名稱」。

| 目標名稱 | 位置 | 部署方式 |
|---|---|---|
| Claude 帳號 | Claude 的 Customize > Skills | 只有 SKILL.md：skill 儲存卡片；有附檔：打包 ZIP 上傳 |
| Antigravity | `~/.gemini/antigravity/skills/` | 複製整個 skill 資料夾 |

- 同一個 AI 工具裡，同一個 skill 只放在一個位置，避免重複觸發（例如 Claude 帳號的 skill 會同步到 Claude Code，就不要再放進 `~/.claude/skills/`）
- 某個程式專案專用的 skill，放在該專案自己的 skills 資料夾，跟著專案 commit，不進這個 repo

## registry 欄位
Skill／來源／狀態／部署到／加入日期／審查結果／標籤／用途
- 來源：自己／內建／官方 plugin／GitHub 網址（含 commit）／connector：<名稱>／其他
- 狀態：啟用／停用／已移除／拒絕
- 部署到：「部署目標」表裡的目標名稱，多個用逗號分開；沒部署填「未部署」
- 審查結果：日期 + 掃描工具與結果 + 備註，例如「2026-01-01 SkillSpector 通過，無 scripts」
- 標籤：先留空，同一來源超過約 15 個時再填
- 被拒絕的也要記一筆並寫原因，避免之後重複下載

## 新 skill 審查流程
由 `mine/skill-intake/` 這個 skill 執行，細節以該 skill 為準。
1. 在隔離環境下載（雲端執行環境、容器，或 repo 以外的暫存資料夾），不放進 repo，也不執行任何腳本
2. 用掃描工具（例如 SkillSpector）掃描，同時人工閱讀 SKILL.md 和每個腳本
3. 回報：掃描結果、用途與附檔、風險點、與現有 skill 是否重疊、建議部署目標
4. 由使用者決定通過或拒絕
5. 通過：寫進 `active/`、更新 registry、commit，再依「部署到」部署
   拒絕：不寫入 skill 檔案，只在 registry 記錄原因並 commit
6. 掃描通過不等於安全，一定要搭配人工閱讀

## connector 附帶的 skill
connector（MCP 伺服器）可以透過 Skills over MCP 連同工具一起提供 skill。這些 skill 不會經過一般的審查流程，所以：
- 連接新的 connector 前，先確認它有沒有附帶 skill
- 來源不熟悉的 connector：先請 agent 用 skill-intake 的「connector 附帶的 skill」流程讀過內容
- 有附帶 skill 的話，在 registry 的「Plugin 與 connector」表記一行：來源填「connector：<名稱>」，用途列出帶進了哪些 skill
- 這些 skill 由 connector 提供者維護，跟內建 skill 一樣只記錄、不放進 repo；狀態跟著 connector 走（斷開 connector 就改「已移除」）

## 修改 skill
- 自己的 skill：先改 `mine/` 裡的正本並 commit，再重新部署到「部署到」列出的每個目標
- 改別人的 skill：在 registry 用途欄註明改自哪裡、改了什麼，保留原本的 LICENSE

## 停用與移除
- 停用：registry 狀態改「停用」、部署到改「未部署」，從各目標拿掉，檔案留在 repo
- 移除：從 repo 刪掉檔案，registry 狀態改「已移除」（紀錄保留）

## Commit 訊息格式
一律使用精簡英文：
- `init: set up repo structure`
- `add: <skill> (<source>)`
- `reject: <skill> (<reason>)`
- `update: <skill> - <what changed>`
- `disable: <skill>`
- `remove: <skill or plugin>`
- `deploy: <skill> to <target>`
