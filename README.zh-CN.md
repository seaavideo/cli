# Seavideo Setup

[English](./README.md) | 简体中文

Seavideo CLI 与 Agent Skills 的引导安装包，适用于 **Codex** 和 **Claude Code**。

下载：[`seavideo-setup.zip`](./seavideo-setup.zip)

## 这个包做什么

`seavideo-setup` 负责把本机的 Seavideo CLI、业务 Skills 和当前 Agent 接到可以一起工作的状态，覆盖：

- 安装前预检（Node、npm、CLI、当前环境、登录状态）
- 安装或升级 `@seavideo/cli`
- 选择 Seavideo 服务环境
- 引导用户完成 OAuth 登录
- 验证账户、网关和 CLI 连通性
- 按需安装画布引擎
- 把引导 Skill 安装到 Codex / Claude Code 的技能目录

本包只包含**引导技能**。六个业务 Skills 随 CLI 的 `dist/skills/` 分发，装好 CLI 后由 `seavideo agent-skills add` 安装。

## 环境要求

| 项 | 要求 |
| --- | --- |
| Node.js | `>= 22.12.0` |
| npm | 可用 |
| 网络 | 能访问 npm registry 与 Seavideo 网关 |
| 平台 | macOS / Windows / Linux |

## 快速开始

### 1. 下载并解压

下载 [`seavideo-setup.zip`](./seavideo-setup.zip)，解压后进入 `seavideo-setup/` 目录。

### 2. 一键安装

macOS / Linux：

```bash
cd seavideo-setup
bash scripts/setup.sh          # 安装到当前项目检测到的 Agent
bash scripts/setup.sh -g       # 安装到用户级 Agent 技能目录
```

Windows PowerShell：

```powershell
cd seavideo-setup
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\setup.ps1
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\setup.ps1 -Global
```

只想看写入位置、不实际安装：

```bash
bash scripts/setup.sh --dry-run
```

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\setup.ps1 -DryRun
```

`setup.sh` / `setup.ps1` 会依次执行预检、按需安装 CLI、安装随 CLI 分发的业务 Skills；不会替用户完成登录。

## 手动安装

如果不想使用一键脚本，可以分步执行。

### 安装引导 Skill

在解压后的 `seavideo-setup/` 目录中执行：

```bash
# Codex 用户级
node scripts/install-skills.mjs --agent codex --scope user

# Codex 项目级
node scripts/install-skills.mjs --agent codex --scope project --project /path/to/repo

# Claude Code 用户级
node scripts/install-skills.mjs --agent claude-code --scope user

# Claude Code 项目级
node scripts/install-skills.mjs --agent claude-code --scope project --project /path/to/repo
```

| Agent | 用户级目录 | 项目级目录 |
| --- | --- | --- |
| Codex | `$CODEX_HOME/skills/`，默认 `~/.codex/skills/` | `<repo>/.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `<repo>/.claude/skills/` |

### 安装 CLI

```bash
npm install -g @seavideo/cli
seavideo --version
```

中国大陆网络可以使用镜像：

```bash
npm install -g @seavideo/cli --registry https://registry.npmmirror.com
```

镜像只对本次命令生效，安装脚本不会修改全局 npm registry。

### 安装业务 Skills

```bash
seavideo agent-skills add       # 当前项目检测到的 Agent
seavideo agent-skills add -g    # 用户级检测到的 Agent
seavideo agent-skills list      # 核对已安装内容
```

## 接入 Seavideo

首次接入按以下顺序执行：

```bash
# 1. 预检
seavideo --version
seavideo env current
seavideo auth status

# 2. 选择国服标准环境（已有自定义环境时保留原配置）
seavideo env ensure --preset cn-release --use
seavideo env current

# 3. 打开浏览器完成 OAuth 授权
seavideo login --oauth

# 4. 验证账户与连通性
seavideo auth status
seavideo whoami
seavideo doctor

# 5. 首个只读调用，返回合法 JSON 即通过（空列表也算）
seavideo canvas list --json
```

如需使用画布引擎，再单独安装（约 200 MB，按需执行）：

```bash
seavideo doctor
seavideo engine install
```

## 目录结构

```text
seavideo-setup/
├── SKILL.md
├── references/
│   ├── install.md
│   ├── install-skills.md
│   ├── authentication.md
│   ├── troubleshooting.md
│   ├── agents/
│   │   ├── codex.md
│   │   └── claude-code.md
│   └── platforms/
│       ├── macos.md
│       ├── windows.md
│       └── linux.md
└── scripts/
    ├── setup.sh
    ├── setup.ps1
    ├── preflight.sh
    ├── preflight.ps1
    ├── install-cli.sh
    ├── install-cli.ps1
    └── install-skills.mjs
```

## 说明

- 本包不包含账号、密码、Token 或 Cookie；OAuth 授权由用户在浏览器中完成。
- 安装脚本不会自动修改全局 npm registry、全局 PATH 或 shell 配置。
- 画布引擎体积较大，不属于普通接入流程，安装前会单独说明。
- 技能升级跟随 CLI 版本，避免解压包与 CLI 版本不一致。

## 文档索引

解压后按需阅读包内文档：

- 安装与 PATH：`references/install.md`
- 安装到 Codex / Claude Code：`references/install-skills.md`
- 登录与环境：`references/authentication.md`
- 常见故障：`references/troubleshooting.md`
- 平台差异：`references/platforms/`

官方资料：

- Codex Skills：<https://developers.openai.com/codex/skills>
- Claude Code Skills：<https://code.claude.com/docs/en/skills>
