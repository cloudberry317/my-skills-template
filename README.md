# my-skills-template

一套管理 agent skill 的 repo 架構，不限定使用哪一個 AI 工具。

這個 repo 有三個角色：
- **紀錄**：每個 skill 從哪裡來、為什麼裝、審查結果是什麼
- **正本**：最新、正確的版本以這裡為準，各個 AI 工具裡的都是部署出去的副本
- **關卡**：外來的 skill 沒經過審查、沒進到 `active/`，就不會被部署

## 結構

```
├── README.md     ← 本說明
├── AGENTS.md     ← 給 AI agent 的規則（部署目標、審查流程、commit 格式）
├── CLAUDE.md     ← 給 Claude Code，指向 AGENTS.md
├── registry.md   ← 總清單（所有 skill 的狀態都看這裡）
├── mine/         ← 自己寫的 skill（正本），內附 skill-intake
├── inbox/        ← 剛下載、等待審查（審完清空）
└── active/       ← 通過審查的外部 skill
```

不分類資料夾，分類資訊記在 registry 的欄位裡。

## 開始使用

1. **建立自己的 repo**：在 GitHub 按「Use this template」建立私人 repo，clone 到電腦上不會被雲端硬碟同步的資料夾。
2. **設定部署目標**：打開 `AGENTS.md` 的「部署目標」表，依你使用的 AI 工具增減，填上各工具的 skills 資料夾位置。
3. **讓你的 AI 讀到規則**：
   - Codex、Cursor、Antigravity 等會讀 `AGENTS.md` 的工具：直接在這個資料夾裡開啟即可
   - Claude Code：會讀 `CLAUDE.md`，它會指向 `AGENTS.md`
   - 有專案功能的聊天 AI（Claude 專案、ChatGPT Projects、Gemini 筆記本等）：把 `AGENTS.md` 的內容貼進專案指示，或寫「請先讀 repo 的 AGENTS.md」。前提是那個工具要能讀寫這個資料夾，才能執行審查和部署
4. **部署 skill-intake**：把 `mine/skill-intake/` 部署到你常用的 AI 工具，之後所有外來 skill 都由它審查。
5. **在 registry 記一筆 skill-intake**，commit：`init: set up repo structure`。

## 日常使用

- **加入外部 skill**：把 GitHub 網址給 AI，說「我想安裝這個」→ skill-intake 在隔離環境下載、掃描、人工檢查 → 回報 → 你決定通過或拒絕 → 寫進 repo、commit、部署
- **自己寫 skill**：放進 `mine/<skill名稱>/`，在 registry 記一筆，再部署
- **修改 skill**：一律先改 repo，再重新部署，不直接在 AI 工具或帳號裡改
- **停用或移除**：改 registry 狀態並 commit，再從各部署目標拿掉

掃描通過不等於安全，一定要搭配人工閱讀。

## 授權

本 template 以 MIT 授權釋出，見 `LICENSE`。你收錄的外部 skill 各自保留原本的授權。
