# claude-skills

Agent skills for understanding code deeply, not just generating it.

[![skills.sh](https://skills.sh/b/Hbsnippet/claude-skills)](https://skills.sh/Hbsnippet/claude-skills)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

AI coding agents can produce a working feature in minutes. Understanding that feature well enough to debug it, extend it and defend its design is still on you. This repository contains skills that close that gap: they explain the code you are working on, visualize it, and test your understanding the way a senior engineer would.

## Skills

| Skill | Description |
|---|---|
| [`learn-repo`](./skills/learn-repo/SKILL.md) | Explains a repository, file, commit or branch with diagrams, then interviews you on it and tracks your progress over time. |

## Installation

### Any agent (Claude Code, opencode, Cursor, Codex and others)

```bash
# npm
npx skills add Hbsnippet/claude-skills

# bun
bunx skills add Hbsnippet/claude-skills

# pnpm
pnpm dlx skills add Hbsnippet/claude-skills
```

Add `-g` to install globally for all projects, and `-a claude-code` to target a single agent. With npm, Node.js 22.20 or later is required.

### Claude Code plugin

```bash
claude plugin marketplace add Hbsnippet/claude-skills
claude plugin install hamdan-skills@hamdan-skills
```

The plugin updates through `claude plugin marketplace update hamdan-skills`.

Use one installation method per agent to avoid loading the skill twice.

## learn-repo

`learn-repo` is read-only. It never modifies source files; it only writes its own notes to `docs/`.

### What it does

1. **Explains** what the code does, the stack, the project structure, and one request traced end to end.
2. **Visualizes** the architecture and the main flow as Mermaid diagrams, saved to `docs/ARCHITECTURE.md`.
3. **Analyzes design decisions**: why each was made, the trade-offs involved, and the alternatives.
4. **Flags risks**: bugs, missing pieces and fragile code, with `file:line` references.
5. **Interviews you**, one question at a time, with follow-ups on vague answers and no hints unless you ask.
6. **Tracks progress** in `docs/LEARNING.md`: score, weak topics and a practice exercise, so later sessions focus on your gaps.

### Usage

Open your agent in a project and use one of these prompts:

| Prompt | Scope |
|---|---|
| `teach me this repo` | Full walkthrough, diagrams and an 8 to 10 question interview |
| `learn-repo quick` | Short session with 3 questions |
| `learn-repo hard mode` | Failure, scale, debugging and change questions only |
| `learn-repo last commit` | The most recent commit |
| `learn-repo this branch` | All changes on the current branch compared to `main` |
| `learn-repo <path>` | A single file or folder |

A useful habit: after an agent writes code for you, run `learn-repo last commit` before merging.

### Interview levels

Questions increase in difficulty across seven areas:

| Level | Focus | Example |
|---|---|---|
| 1 | Code reading | What does this function do, line by line? |
| 2 | Flow | Trace one request from entry point to response. |
| 3 | Design | Why this approach, and what was traded off? |
| 4 | Failure | What happens if the database fails mid-request, or a message arrives twice? |
| 5 | Scale | At 100x traffic, what breaks first? |
| 6 | Debugging | A user reports a bug in production. Where do you look first? |
| 7 | Change | A new feature is requested. Which files change, and what could break? |

Each answer gets feedback in three parts: what was correct, what was missed, and how a senior engineer would answer.

### Output files

```text
docs/
├── ARCHITECTURE.md   Mermaid diagrams, updated each session
└── LEARNING.md       Session history: scope, score and weak topics
```

Diagrams render on GitHub and in VS Code with the *Markdown Preview Mermaid Support* extension.

## Repository structure

```text
.
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── skills/
│   └── learn-repo/
│       └── SKILL.md
├── LICENSE
└── README.md
```

## Contributing

Issues and pull requests are welcome, whether that's a bug report, a better interview question or a new skill. Please keep each skill focused, read-only by default where possible, and documented in this README.

## License

[MIT](./LICENSE)

---

Maintained by [Hamdan Bashar](https://github.com/Hbsnippet) · [@lukecodez](https://x.com/lukecodez)