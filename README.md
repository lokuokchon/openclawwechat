# Openclawwechat

Openclawwechat 是以 OpenClaw 為基礎的個人 AI 助理專案，提供本地化與多渠道整合能力。

## 安裝方法

### 系統需求

- Node.js 22 以上
- macOS、Linux，或 Windows（建議使用 WSL2）

### 推薦安裝（安裝器腳本）

macOS / Linux / WSL2：

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

Windows（PowerShell）：

```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

完成安裝後執行新手引導：

```bash
openclaw onboard --install-daemon
```

### 手動安裝（已有 Node.js）

```bash
npm install -g openclaw@latest
```

然後執行：

```bash
openclaw onboard --install-daemon
```
