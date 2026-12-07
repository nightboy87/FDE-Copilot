# FDE Copilot

![FDE Copilot enterprise AI delivery banner](assets/readme-hero-en.png)

> Go beyond what AI can do. Decide what is worth doing, how to approach it, and how to demonstrate that it works.

![Version](https://img.shields.io/badge/version-0.6.2-orange) ![Platform](https://img.shields.io/badge/platform-Windows%20x64-lightgrey) ![Type](https://img.shields.io/badge/type-Agent%20Skill-purple) ![License](https://img.shields.io/badge/license-Proprietary-lightgrey) ![Status](https://img.shields.io/badge/status-Public%20Preview-orange)

[简体中文](README.md) · [Download](https://github.com/nightboy87/FDE-Copilot/releases/tag/v0.6.2) · [Installation](docs/QUICKSTART.en.md) · [Example](examples/supplier-invoice.en.md) · [Free 30-day trial](docs/TRIAL-LICENSE.en.md) · [FAQ](docs/FAQ.en.md)

**FDE Copilot** is a professional Agent Skill suite for enterprise AI delivery. Inspired by the work of a Forward Deployed Engineer (FDE), it brings opportunity assessment, technology-neutral decision-making, minimum viable validation, project governance, and organizational learning into your existing AI agent.

It is not a new chat application or a model service. It is a project-level toolkit: the host model handles business understanding and judgment, while local tools validate structured deliverables, maintain project state, and register artifacts.

## Why it exists

A business team may ask for AI before it has established the problem, the existing process, a measurable baseline, or acceptance criteria. Technical discussion can start long before anyone knows whether the project is worth pursuing.

FDE Copilot puts those questions before technology selection. It can recommend a process improvement, an existing system, a non-AI solution, or a controlled validation instead of treating every request as a reason to build an AI system.

- For enterprise IT and AI delivery teams, business owners, product managers, implementation consultants, and FDE practitioners.
- For demand discovery, opportunity assessment, solution comparison, validation planning, project handoffs, and retrospectives.
- Not a replacement for business ownership, professional review, or authorization to operate production systems. Not an ERP, QMS, or model service.

## Example: a decision that evolves with evidence

The following **fictional business scenario** was used in actual WorkBuddy product testing. It is not production data or evidence of realized savings.

| Stage | New evidence | Decision |
|---|---|---|
| V1 | A request for AI-assisted supplier invoice matching, with no baseline | Discover the facts before committing |
| V2 | 200 sampled invoices: 55% exact matches and another 22.5% with deterministic-rule potential | Prioritize existing ERP rules; AI is not the main route |
| V3 | Semantic cases represent 15% of volume but 45% of labor time; limited offline validation budget is approved | Keep the rules-first path and reassess AI assistance |
| MVD draft | 200 de-identified samples, two weeks, CNY 3,000 cap | Design rule and AI validation tracks; unapproved targets remain unset; no production changes |

During the product exercise, a new independent session recovered the project, reviewed previous artifacts, revised the decision, and registered a new assessment and validation draft. See [the invoice example](examples/supplier-invoice.en.md). These figures illustrate decision-making, not guaranteed outcomes.

## Six professional skills

| Skill | Responsibility |
|---|---|
| `fde-orchestrator` | Identify projects and stages; coordinate state, decisions, sessions, and handoffs |
| `fde-assessment` | Assess business opportunities and compare process, software, rule-based, and AI approaches |
| `fde-advisor` | Provide conditional advice grounded in available facts and reference cases |
| `fde-mvd` | Design a minimum viable deployment (MVD), including controlled offline validation, metrics, and boundaries |
| `fde-evaluation` | Evaluate authorized plans, measurements, and feedback; propose next actions |
| `fde-learning` | Prepare retrospectives and knowledge proposals for review, not automatic publication |

## How it works

```mermaid
flowchart LR
    A[Business demand and facts] --> B[Host model judgment]
    B --> C[Assessment / advice / validation / evaluation / learning]
    C --> D[Local validation and artifact registration]
    D --> E[Project state and evidence records]
    E --> F[Session recovery and revision]
    F --> B
```

Unlike a one-off consulting prompt, FDE Copilot emphasizes evidence versus assumptions, comparison of alternatives, structured validation, and project continuity. Registered artifacts have identities and integrity digests; new facts can lead to revisions. The host model and business stakeholders still make professional judgments. A passing validator is not proof of factual accuracy or permission to execute.

## Installation

Version 0.6.2 is a proprietary Windows x64 distribution with a local, device-bound, time-limited license. It requires an agent with authorized filesystem and terminal access, but no system Python, separate installer UI, or additional model API key.

1. Obtain `FDE-Copilot-0.6.2-Windows-x64-Skill.zip` and its trusted SHA-256 from [GitHub Releases](https://github.com/nightboy87/FDE-Copilot/releases).
2. Give the ZIP and digest to your agent and ask it to follow `AGENT-INSTALL.md` to install into a new project.
3. Without a valid license, the installer generates a device request and stops at `NEEDS_LICENSE`. Follow the [free trial application guide](docs/TRIAL-LICENSE.en.md), then give the agent the returned file path.
4. After `INSTALL_VERIFIED`, open the newly created project workspace and start a fresh session to confirm skill discovery and a real business task.

```text
Please install this FDE Copilot skill package.
Verify the issuer's SHA-256 and follow the installation instructions.
Handle license requests, installation, and verification in a new project.
Do not change existing projects, global settings, or unrelated skills.
Tell me how to request a license if one is needed.
```

See the [installation guide](docs/QUICKSTART.en.md). This release supports fresh project-level installation, not overwriting or merging into an existing workspace.

## Usage

Start with a natural-language task:

```text
Our quality team wants AI to help classify customer complaints and route them.
Assess whether this opportunity is worth pursuing and what we should do next.
```

```text
The business team has supplied new labor-time data and system capabilities.
Recover our existing project, reassess the decision, and preserve its history.
```

```text
Design a controlled minimum viable validation plan for this project.
Leave unapproved targets and execution authorization unset.
```

```text
I am taking over a colleague's project. Recover its current status,
review the existing artifacts, and identify open issues and priorities.
Do not modify the existing deliverables.
```

## System Requirements & Compatibility

FDE Copilot is currently available for Windows x64. It works with your existing AI agent and language model, with no additional model API subscription or system Python installation required.

| Agent | Support Status |
|---|---|
| WorkBuddy | Recommended — installation and practical use tested |
| Codex | Experimental support |
| Claude Code | Experimental support |
| OpenClaw | Experimental support |
| Other agents | Not yet supported |

**Requirements:**

- Windows x64 operating system.
- An AI agent with local filesystem and terminal access.
- A valid FDE Copilot trial license.

Linux, macOS, and ARM64 platforms are not currently supported.

If you use another agent or encounter compatibility issues, please share your experience through GitHub Issues to help improve future releases.

## Privacy, licensing, and boundaries

- FDE tools and project files operate within an authorized local workspace. No FDE-operated cloud service or extra model key is required.
- Your host may transmit business content to its model provider. Local tools do not imply an entirely offline workflow; follow your organization's policies and host/model settings.
- Licenses bind the device, release identity, and validity period. Follow the distribution instructions for renewal and recovery. There is no remote revocation guarantee or absolute protection against copying or reverse engineering.
- Respect user authorization, business approvals, data governance, and organizational security. Advice and structural checks do not replace factual verification.

## Public Preview and feedback

**v0.6.2 · Public Preview**: free download and application-based 30-day evaluation. No charges or enterprise sales at this stage. Normally one initial trial per applicant and device, with at most one extension of up to 30 days ordinarily considered based on a genuine evaluation need. No automatic renewal; applications are reviewed manually.

- [Free trial application and English email template](docs/TRIAL-LICENSE.en.md) · **jt870104@gmail.com**
- [Contribution and feedback guide](CONTRIBUTING.en.md): bug reports, feature requests, real-world use cases and compatibility reports are welcome.
- [Public Preview License](LICENSE) · [Changelog](CHANGELOG.md) · [Security guidance](SECURITY.md)

This repository is a product showcase, documentation and feedback channel; core source code is not public. Never post device requests, licenses, customer data or keys in public issues. Preview quality and business outcomes are not guaranteed.

## About the Author

**[nightboy87](https://github.com/nightboy87) · PrismAI**

An independent developer and practitioner in enterprise IT and AI adoption, exploring how large language models, AI agents, expert knowledge, and engineering practices can be applied to real-world business problems.

FDE Copilot grew out of a recurring challenge I encountered in enterprise AI adoption: while technology advances rapidly, identifying the right business problems, choosing appropriate solutions, and demonstrating measurable business value still require a more systematic and reusable approach.

With FDE Copilot, I aim to turn professional methodologies and practical experience into capabilities that AI agents can use and that can evolve through real-world feedback.

This is an independently initiated and maintained personal project, currently in public preview. Feedback from users across different industries and business scenarios is particularly welcome.

- GitHub: [nightboy87](https://github.com/nightboy87)
- Contact: [jt870104@gmail.com](mailto:jt870104@gmail.com)
