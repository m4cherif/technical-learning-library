# Technical Learning Library

**A personal technical learning library by Mohamed Cherif.**

The Technical Learning Library is a structured, openly browsable index of technical learning resources, organized by discipline and maintained to a consistent documentation standard.

---

## Contents

- [About the library](#about-the-library)
- [Categories](#categories)
- [Learning paths](#learning-paths)
- [How the library is organized](#how-the-library-is-organized)
- [Resource labels](#resource-labels)
- [Contributing](#contributing)
- [License and usage](#license-and-usage)

## About the library

The library brings these technical learning materials together in one place. Each resource has a dedicated page describing its scope, format, prerequisites and curriculum, with a link to where the full material is available.

The library is intentionally limited to technical disciplines. Its scope and editorial rules are defined in the [Content & Documentation Policy](CONTENT_POLICY.md).

## Categories

| # | Category | Focus | Courses |
| --- | --- | --- | --- |
| 1 | [AI & Machine Learning](01-ai-machine-learning/README.md) | ML foundations, deep learning, generative models, reinforcement learning, LLM engineering, MLOps | 26 |
| 2 | [Software Engineering](02-software-engineering/README.md) | Frontend, backend and APIs, databases, DevOps and cloud, security, testing | 26 |
| 3 | [Python & Programming](03-python-programming/README.md) | Python and its data ecosystem, JavaScript and TypeScript, shell and tooling | 11 |
| 4 | [AI Governance](04-ai-governance/README.md) | Responsible AI, risk management, safety and compliance | 1 |
| 5 | [Automation & AI Agents](05-automation-ai-agents/README.md) | Workflow automation, AI agents, MCP, agentic coding tools | 13 |
| 6 | [Technical Guides](06-technical-guides/README.md) | Practical how-to guides, setup walkthroughs, reference material | 0 |
| | **Total** | | **77** |

The complete inventory, with module counts, levels and links, is in the [Course Catalog](CATALOG.md).

## Learning paths

**[Claude Code series](05-automation-ai-agents/claude-code-series/README.md)** is a five-course sequence on agentic software development with Claude Code, from core workflow to MCP integration.

1. [Claude Code Fundamentals](05-automation-ai-agents/claude-code-series/01-claude-code-fundamentals/README.md)
2. [Claude Code Skills & Slash Commands](05-automation-ai-agents/claude-code-series/02-claude-code-skills-and-slash-commands/README.md)
3. [Claude Code Subagents & Parallel Workflows](05-automation-ai-agents/claude-code-series/03-claude-code-subagents-and-parallel-workflows/README.md)
4. [Claude Code Hooks, Verification & Safety](05-automation-ai-agents/claude-code-series/04-claude-code-hooks-verification-and-safety/README.md)
5. [Claude Code MCP Integration & Professional Workflows](05-automation-ai-agents/claude-code-series/05-claude-code-mcp-integration-and-professional-workflows/README.md)

The first course assumes familiarity with Git and GitHub. [The Git & GitHub Masterclass](02-software-engineering/git-and-github-masterclass/README.md) covers that background.

## How the library is organized

```text
technical-learning-library/
├── README.md                    Library home (this page)
├── CATALOG.md                   Complete course inventory
├── CONTENT_POLICY.md            Scope, sourcing and documentation rules
├── CONTRIBUTING.md              How to propose and add content
├── 01-ai-machine-learning/
├── 02-software-engineering/
├── 03-python-programming/
├── 04-ai-governance/
├── 05-automation-ai-agents/
├── 06-technical-guides/
├── templates/                   Templates for new entries
└── assets/brand/                Image assets
```

Each category folder contains a `README.md` overview and one folder per resource. Each resource folder contains a `README.md` describing the resource and, where rights allow, companion materials.

## Resource labels

Every resource page states its source:

| Label | Meaning |
| --- | --- |
| **Original Resource** | Published by Mohamed Cherif through official channels. This label does not assert legal ownership or rights. |
| **External Reference** | Third-party material that is linked, never copied. Credit goes to the original author. |

Difficulty levels (**Beginner**, **Intermediate**, **Advanced**) are defined in the [Content & Documentation Policy](CONTENT_POLICY.md#difficulty-levels). Levels marked *(provisional)* are pending editorial review and may change.

## Contributing

Contributions are reviewed against the library's scope and quality standards. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License and usage

© Qnum AI & Technology. All rights reserved.

**No license has been granted.** This repository has no open-source or redistribution license. No permission is given to copy, redistribute, republish or modify its content, or the courses it describes, beyond what applicable law allows. Viewing the repository on GitHub does not grant any license.

Full courses are distributed separately through Gumroad and are subject to that platform's terms of access.

Third-party product names mentioned in this library, such as Claude, Supabase, FastAPI, n8n, Zapier, Git and GitHub, are trademarks of their respective owners. Their use here is descriptive only.

---

**Technical Learning Library** · A personal project by Mohamed Cherif

[GitHub](https://github.com/m4cherif) · [Courses on Gumroad](https://qnum.gumroad.com/)
