# Seavideo Setup

English | [简体中文](./README.zh-CN.md)

Bootstrap installer for Seavideo CLI and Agent Skills, for **Codex** and **Claude Code**.

Download: [`seavideo-setup.zip`](./seavideo-setup.zip)

## What this package does

`seavideo-setup` gets the local Seavideo CLI, business skills, and your current agent into a working state. It covers:

- Pre-install checks (Node, npm, CLI, current environment, sign-in status)
- Installing or upgrading `@seavideo/cli`
- Selecting the Seavideo service environment
- Guiding the user through OAuth sign-in
- Verifying the account, gateway, and CLI connectivity
- Installing the canvas engine on demand
- Installing the setup skill into the Codex / Claude Code skills directory

This package contains the **setup skill only**. The six business skills ship with the CLI under `dist/skills/` and are installed with `seavideo agent-skills add` after the CLI is installed.

## Requirements

| Item | Requirement |
| --- | --- |
| Node.js | `>= 22.12.0` |
| npm | Available |
| Network | Access to the npm registry and the Seavideo gateway |
| Platform | macOS / Windows / Linux |

## Quick start

### 1. Download and extract

Download [`seavideo-setup.zip`](./seavideo-setup.zip), extract it, and enter the `seavideo-setup/` directory.

### 2. One-step install

macOS / Linux:

```bash
cd seavideo-setup
bash scripts/setup.sh          # Install to the agent detected in the current project
bash scripts/setup.sh -g       # Install to the user-level agent skills directory
```

Windows PowerShell:

```powershell
cd seavideo-setup
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\setup.ps1
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\setup.ps1 -Global
```

Preview the install locations without writing anything:

```bash
bash scripts/setup.sh --dry-run
```

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\setup.ps1 -DryRun
```

`setup.sh` / `setup.ps1` run preflight checks, install the CLI when needed, and install the business skills bundled with the CLI. They do not sign you in.

## Manual install

If you prefer not to use the one-step script, run the steps individually.

### Install the setup skill

From the extracted `seavideo-setup/` directory:

```bash
# Codex, user scope
node scripts/install-skills.mjs --agent codex --scope user

# Codex, project scope
node scripts/install-skills.mjs --agent codex --scope project --project /path/to/repo

# Claude Code, user scope
node scripts/install-skills.mjs --agent claude-code --scope user

# Claude Code, project scope
node scripts/install-skills.mjs --agent claude-code --scope project --project /path/to/repo
```

| Agent | User scope | Project scope |
| --- | --- | --- |
| Codex | `$CODEX_HOME/skills/`, default `~/.codex/skills/` | `<repo>/.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `<repo>/.claude/skills/` |

### Install the CLI

```bash
npm install -g @seavideo/cli
seavideo --version
```

Mainland China users can use a mirror:

```bash
npm install -g @seavideo/cli --registry https://registry.npmmirror.com
```

The mirror applies to that command only; the setup scripts do not modify the global npm registry.

### Install business skills

```bash
seavideo agent-skills add       # Agent detected in the current project
seavideo agent-skills add -g    # User-level detected agent
seavideo agent-skills list      # Verify installed skills
```

## Connect to Seavideo

For first-time setup, run these in order:

```bash
# 1. Preflight
seavideo --version
seavideo env current
seavideo auth status

# 2. Select the standard China release environment (existing custom config is kept)
seavideo env ensure --preset cn-release --use
seavideo env current

# 3. Complete OAuth in the browser
seavideo login --oauth

# 4. Verify account and connectivity
seavideo auth status
seavideo whoami
seavideo doctor

# 5. First read-only call: valid JSON means success (an empty list counts)
seavideo canvas list --json
```

To use the canvas engine, install it separately (about 200 MB, on demand):

```bash
seavideo doctor
seavideo engine install
```

## Package layout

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

## Notes

- This package contains no account, password, token, or cookie. OAuth authorization is completed by the user in the browser.
- The setup scripts do not modify the global npm registry, global PATH, or shell configuration.
- The canvas engine is large and is not part of the normal onboarding flow; it is explained separately before installation.
- Skills upgrade with the CLI version, so the extracted package stays consistent with the CLI.

## Documentation

After extracting, read the bundled docs as needed:

- Install and PATH: `references/install.md`
- Install into Codex / Claude Code: `references/install-skills.md`
- Sign-in and environments: `references/authentication.md`
- Troubleshooting: `references/troubleshooting.md`
- Platform differences: `references/platforms/`

Official resources:

- Codex Skills: <https://developers.openai.com/codex/skills>
- Claude Code Skills: <https://code.claude.com/docs/en/skills>
