# Quick start | FDE Copilot 0.6.2

[简体中文](QUICKSTART.md) · [Home](../README.en.md)

## 1. Requirements

Windows x64; an agent with authorized local terminal and filesystem access; a normal parent directory where a new project may be created. WorkBuddy has been tested through natural language; Codex, Claude Code, and OpenClaw have engineering layout/tool tests only. No system Python or extra model API key is required. Follow organizational security policies without disabling security software or bypassing execution restrictions.

## 2. Obtain the distribution

From [GitHub Releases](https://github.com/nightboy87/FDE-Copilot/releases), obtain `FDE-Copilot-0.6.2-Windows-x64-Skill.zip` and a digest from a trusted source. The SHA-256 for version 0.6.2 is:

```text
fa812d10d76f1dee69a06703e45a161114ed71cca597fa8a1763a5383e1fb44c
```

Stop if the source or digest cannot be verified. Do not execute unknown attachments. An internal checksum list alone is not proof of authenticity.

## 3. Ask your agent to install

Give the ZIP to your agent and specify an authorized parent directory for a new project. Example:

```text
Please install this FDE Copilot skill package.
The issuer's SHA-256 is:
fa812d10d76f1dee69a06703e45a161114ed71cca597fa8a1763a5383e1fb44c
Verify the package, read AGENT-INSTALL.md, and handle installation.
Use a new project; do not modify existing projects, other skills,
or global settings. Tell me how to obtain a license if needed.
```

The agent should verify the archive and internal checksums, then follow the environment checks and installation protocol. Without a valid license, `NEEDS_LICENSE` (exit code 3) is expected: a device request is created, but no project is installed.

## 4. Obtain a license

Email the request file to jt870104@gmail.com using the [free 30-day trial application guide](TRIAL-LICENSE.en.md). A license binds the device, release identity, and validity period. Do not post requests, machine information, or licenses to public issues, model chats, or logs. Keep the license file outside both the target project and extracted installer kit.

When you receive a valid license, give the agent its local path:

```text
I have received the license file at the local path I specified.
Please resume installation and verify the new project and tools.
```

`INSTALL_VERIFIED` (exit code 0) indicates successful installation and local checks. If the installer returns `BLOCKED` or is interrupted, preserve the actual errors and state. Do not delete existing projects, bypass licensing, alter signed assets, or blindly retry.

## 5. Run a real task

Open the newly installed project directory as the agent workspace, not its parent. Start a new session and check discovery of all six `fde-*` skills. For example:

```text
We want to reduce manual customer complaint classification and routing.
Help us assess the opportunity, starting with the business facts we need.
```

CLI smoke tests alone do not demonstrate host skill discovery. If skills are missing, check the selected workspace, project-skill support, and actual tool paths.

## 6. Maintenance

Keep the original ZIP and extracted kit; follow `AGENT-INSTALL.md` for verification, renewal, or recovery. Close relevant host and project tasks and obtain explicit user confirmation before maintenance using a new valid license. Preserve business files. Direct overwrite migration across releases, signing identities, or devices is unsupported. Tool licensing is not production authorization.
