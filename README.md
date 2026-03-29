# claude-skills

A collection of Claude Code skills for ML experimentation and security analysis workflows.

## Skills

| Skill | Description |
|-------|-------------|
| [finetune-eval](finetune-eval/) | Full Qwen finetuning + LLM-as-judge evaluation pipeline for Slips IDS summarization |

---

## Installation

Each skill can be installed either globally (available in all projects) or locally (project-only).

### Global install (available everywhere)

```bash
git clone https://github.com/harpomaxx/claude-skills.git
mkdir -p ~/.claude/skills
cp -r claude-skills/finetune-eval ~/.claude/skills/
```

### Project-local install

```bash
git clone https://github.com/harpomaxx/claude-skills.git
mkdir -p /path/to/your/project/.claude/skills
cp -r claude-skills/finetune-eval /path/to/your/project/.claude/skills/
```

### Install a single skill

```bash
mkdir -p ~/.claude/skills/finetune-eval
curl -sL https://raw.githubusercontent.com/harpomaxx/claude-skills/main/finetune-eval/SKILL.md \
  -o ~/.claude/skills/finetune-eval/SKILL.md
```

After installation, restart Claude Code and verify the skill appears with `/skills`.

---

## Adding a New Skill

```
claude-skills/
└── my-skill/
    ├── SKILL.md      # Required — frontmatter + instructions
    └── README.md     # Recommended — usage docs
```

`SKILL.md` must start with YAML frontmatter:

```yaml
---
name: my-skill
description: What it does and when to use it
allowed-tools: Bash, Read, Write
---

# Instructions for Claude...
```
