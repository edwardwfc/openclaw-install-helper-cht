# OpenClaw Install Helper (繁體中文)

> **OpenClaw 遠端安裝輔助工具** — 透過 SSH 自動預裝依賴、配合 OpenClaw 官方自動安裝腳本 (`curl -fsSL https://openclaw.ai/install.sh | bash`) 完成安裝，持續引導直到通訊軟體正常運作。
>
> A Claude Code / OpenClaw skill that automates remote deployment via SSH — pre-installs all dependencies, guides through the OpenClaw official installer (`curl -fsSL https://openclaw.ai/install.sh | bash`), and continues until messaging apps are fully operational.

## 適用版本 / Compatibility

| 項目 | 版本 |
|---|---|
| OpenClaw | 2026.3.23-1 |
| 平台 / Platforms | Linux (Ubuntu/Debian), macOS, WSL |
| AI 工具 / AI Tools | Claude Code, OpenClaw |

## 這是什麼？ / What is this?

OpenClaw 官方提供了一鍵安裝腳本（`curl -fsSL https://openclaw.ai/install.sh | bash`），但幫朋友或同事遠端安裝時，最麻煩的不是這個腳本本身，而是：

- 缺少 Node.js、Homebrew、uv 等依賴元件，安裝中途失敗
- brew 權限問題、GPG 警告、PATH 設定不對
- 安裝完不知道怎麼設定 Telegram、群組規則、Agent 身份

這份 Skill 把整個流程自動化成 14 個 Phase，從 SSH 連線到安全收尾一條龍完成。

OpenClaw provides an official one-line installer (`curl -fsSL https://openclaw.ai/install.sh | bash`), but when helping others install remotely, the real challenges are missing dependencies, permission issues, and post-install configuration. This skill automates the entire 14-phase process from SSH connection to security cleanup.

## 核心功能 / Key Features

1. **預裝依賴** — Node.js 24、Homebrew、uv、17 個 Skill binary，全部在 OpenClaw 官方安裝腳本之前裝好
2. **TUI 自動操控** — 透過 tmux send-keys 操控 OpenClaw 安裝腳本的 TUI 向導，自動處理已知安全選項
3. **安裝後引導** — Telegram 配對、群組規則設定、Agent 身份（SOUL.md / IDENTITY.md）建立
4. **安全收尾** — 移除臨時 sudo 權限、鎖定設定檔、清理暫存腳本、提醒改密碼

## 安裝 / Installation

### Claude Code

將本目錄複製到 Claude Code 的 plugins 資料夾：

```bash
# 複製到 plugins 目錄
cp -r openclaw-install-helper-cht ~/.claude/plugins/openclaw-setup

# 或直接 clone
git clone https://github.com/edwardwfc/openclaw-install-helper-cht.git ~/.claude/plugins/openclaw-setup
```

### OpenClaw

```bash
clawhub install openclaw-install-helper-cht
```

## 使用方式 / Usage

在 Claude Code 中，用以下指令呼叫 Skill：

```
/openclaw-setup:install user@192.168.1.100
/openclaw-setup:install user@192.168.1.100:2222
```

或者直接用自然語言告訴 AI 助手：

```
幫我用 SSH 安裝 OpenClaw 到 user@192.168.1.100
```

AI 助手會自動讀取本 Skill 的 14 Phase 流程，逐步引導完成安裝。

Skill 會自動：
1. SSH 連入目標主機
2. 偵測作業系統（Linux / macOS / WSL）
3. 建立 tmux 直播 session
4. 安裝所有依賴元件
5. 執行 OpenClaw 官方安裝腳本並操控 TUI
6. 完成 Telegram 配對及群組規則
7. 建立 Agent 身份
8. 安全收尾

遇到需要你決定的地方（AI Provider、API Key、Telegram Token 等），會暫停等你輸入。

## 14 Phase 概覽 / Phase Overview

| Phase | 內容 | 自動/手動 |
|---|---|---|
| 1 | SSH 連線 + tmux 直播準備 | 半自動 |
| 2 | **基礎環境安裝（核心）** | 全自動 |
| 3 | OpenClaw 官方安裝腳本 + TUI 向導 | 半自動 |
| 4 | Onboard 補充設定 | 條件觸發 |
| 5 | Telegram Bot 配對 | 半自動 |
| 6 | Gateway 啟動確認 | 全自動 |
| 7 | 補裝 Skills | 全自動 |
| 8 | Doctor 健康檢查 | 全自動 |
| 9 | Telegram 群組規則 + 白名單 | 半自動 |
| 10 | Agent 身份設定 | 半自動 |
| 11 | 桌面 GUI 捷徑 | 全自動 |
| 12 | 目標用戶測試 | 手動 |
| 13 | 安全收尾 | 全自動 |
| 14 | 最終 SSH 測試 | 全自動 |

## 預裝的 17 個 Skills / Pre-installed Skills

clawhub, mcporter, oracle, gemini, openai-whisper, summarize, nano-pdf, himalaya, gog, obsidian, gifgrep, blogwatcher, xurl, video-frames, goplaces, songsee, wacli

## 安全注意事項 / Security Notes

- `sshpass` 密碼會出現在進程列表中，僅限受信任環境使用
- 安裝期間會暫時授予 NOPASSWD sudo，Phase 13 自動移除
- 暫存腳本 `/tmp/oc_step_*.sh` 在 Phase 13 自動清理
- 設定檔在安裝後自動鎖定為 `chmod 600`
- 安裝完成後會提醒目標用戶更改密碼並關閉 SSH 密碼登入

## 目錄結構 / Directory Structure

```
openclaw-install-helper-cht/
├── plugin.json                      # Plugin 定義
├── skills/
│   └── install/
│       └── SKILL.md                 # 安裝 Skill（14 Phase 完整流程）
├── README.md
└── LICENSE
```

## 授權 / License

[MIT License](LICENSE)

---

Made with Claude Code & OpenClaw 🥐
