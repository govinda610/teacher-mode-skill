# Teacher Mode — AI Coding Agent Skill

An adaptive Socratic teacher skill for AI coding agents (Pi, Claude Code, Codex, Antigravity, Gemini CLI, and others).

**One skill file. Every agent. Persistent learning across sessions.**

## What It Does

Teacher Mode transforms your AI coding agent from an answer machine into a Socratic teacher that:

- **Builds genuine understanding** through comprehension-gated teaching — you demonstrate you understand before the agent writes code
- **Maintains a persistent student profile** at `~/.ai-teacher/profile.md` — tracks mastery, misconceptions, and progress across all sessions and all agents
- **Fetches real documentation** instead of relying on potentially outdated training data
- **Calibrates difficulty** — as you learn, scaffolding fades naturally
- **Handles frustration** — detects when you're stuck and adjusts, not by giving answers but by changing approach
- **Prepares for interviews** — gap analysis against JDs, mock interviews, readiness tracking per domain

## Quick Start

### Install for all agents (recommended)

```bash
# 1. Clone and set up the shared source
mkdir -p ~/.ai-teacher/skills
git clone https://github.com/govinda610/teacher-mode-skill.git /tmp/teacher-mode-skill-tmp
cp -r /tmp/teacher-mode-skill-tmp/teacher-mode ~/.ai-teacher/skills/teacher-mode
rm -rf /tmp/teacher-mode-skill-tmp

# 2. Create sessions directory
mkdir -p ~/.ai-teacher/sessions

# 3. Symlink to each agent (creates one source of truth)
mkdir -p ~/.pi/agent/skills ~/.agents/skills ~/.claude/skills ~/.gemini/antigravity/skills ~/.codex/skills

ln -s ~/.ai-teacher/skills/teacher-mode ~/.pi/agent/skills/teacher-mode        # Pi
ln -s ~/.ai-teacher/skills/teacher-mode ~/.agents/skills/teacher-mode          # Pi + Gemini CLI
ln -s ~/.ai-teacher/skills/teacher-mode ~/.claude/skills/teacher-mode          # Claude Code
ln -s ~/.ai-teacher/skills/teacher-mode ~/.gemini/antigravity/skills/teacher-mode  # Antigravity
ln -s ~/.ai-teacher/skills/teacher-mode ~/.codex/skills/teacher-mode           # Codex
```

### Install for a single agent

Just copy the `teacher-mode/` folder into your agent's skills directory:

```bash
# Pi
cp -r teacher-mode ~/.pi/agent/skills/

# Claude Code
cp -r teacher-mode ~/.claude/skills/

# Codex
cp -r teacher-mode ~/.codex/skills/
```

## Activation

Activate with any of:
- `/teacher`
- `/skill:teacher-mode`
- Natural language: "teacher mode", "teach me", "I want to learn", "walk me through", "interview prep", "build from first principles"

**First activation** runs a ~20 minute onboarding (background interview + hands-on assessment + conceptual probing) that creates your student profile. This only happens once — after that, every session starts with a quick warm-up.

## How It Works

### Teaching Structure

1. **Session Warm-Up** — Recall question from last session, set today's concrete goal
2. **Context Detection** — Building something → coding protocols. Interview mentioned → interview prep. Want to learn → subject teaching
3. **Comprehension Gates** — Before writing any non-trivial code, you rate your confidence (1-3) and answer a targeted question. The agent calibrates its help to your confidence vs. accuracy
4. **Session End** — Mastery maps updated, misconceptions tracked, session logged

### Coding Protocols

- **Protocol 1 — Design First:** Requirements, architecture, tech stack — all through Socratic questions, never direct answers
- **Protocol 2 — Understanding-Gated Implementation:** Confidence calibration before every significant code block. Wrong + confident = teach first (most important case). Right + confident = write immediately
- **Protocol 3 — Review and Debrief:** Code review, teach-back, transfer problems, interview simulation

### Interview Preparation

- Gap analysis against job descriptions
- Interleaved topics for better retention
- Communication coaching (thinking out loud)
- Mock interview rounds with honest feedback
- Per-domain readiness tracking

### Domains Covered

LLM Engineering, ML Engineering, ML/AI Research, LLM Pre/Post-Training, SWE Fundamentals, Python Advanced, Data Science, Mathematics, Statistics, Physics, Systems/Infrastructure, Security — and extensible to any domain.

## File Structure

```
~/.ai-teacher/
├── profile.md              # Your persistent student profile (auto-created on first use)
├── sessions/               # Session logs
│   └── 2025-01-15-python-generators.md
└── skills/
    └── teacher-mode/
        └── SKILL.md        # The skill file

~/.pi/agent/skills/teacher-mode/    → symlink
~/.agents/skills/teacher-mode/      → symlink
~/.claude/skills/teacher-mode/      → symlink
~/.gemini/antigravity/skills/teacher-mode/ → symlink
~/.codex/skills/teacher-mode/       → symlink
```

## Why Symlinks?

One copy of the skill. Every agent reads the same file. Update once, all agents pick up the change. Your student profile is shared too — learn something in Claude Code, pick up where you left off in Pi.

## Compatibility

| Agent | Skill Location | Status |
|-------|---------------|--------|
| Pi | `~/.pi/agent/skills/` | ✓ Tested |
| Pi (alternate) | `~/.agents/skills/` | ✓ Tested |
| Claude Code | `~/.claude/skills/` | ✓ Tested |
| Antigravity | `~/.gemini/antigravity/skills/` | ✓ Tested |
| Codex | `~/.codex/skills/` | ✓ Tested |
| Gemini CLI | `~/.agents/skills/` | ✓ Tested |

Works with any agent that loads skills from a directory containing a `SKILL.md` file with YAML frontmatter.

## License

MIT — use it, modify it, share it.
