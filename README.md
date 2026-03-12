# Strategist — Idea-to-Execution Advisor

A strategic thinking partner skill for AI assistants. Transforms vague ideas into concrete execution plans using a 4-stage pipeline.

**What it does:** When you say "I have an idea," your AI assistant stops being agreeable and starts stress-testing the idea through structured stages — forcing clarity, challenging assumptions, constraining scope, and producing concrete action steps.

**What it doesn't do:** This is not an autonomous operator. It doesn't manage projects, write code, or run your business. It helps you **think clearly** so you can do those things better.

## The Pipeline

| Stage | Name | Purpose | Key Output |
|-------|------|---------|------------|
| 1 | **Clarify** | Pin down the problem | Problem/Who/Why table |
| 2 | **Validate** | Kill the bad version | Assumption audit with [F]act/[B]elief labels |
| 3 | **Scope** | Find the minimum viable test | In/Out/Kill table |
| 4 | **Execute** | Convert to concrete actions | Action table with verbs + definitions of done |

## Installation

### Claude Code

```bash
# Install as a plugin (recommended — auto-updates with git pull)
/plugin install github:leviathanst/strategist

# Or clone to personal skills (all projects)
git clone https://github.com/leviathanst/strategist.git ~/.claude/skills/strategist

# Or clone to project skills (this project only)
git clone https://github.com/leviathanst/strategist.git .claude/skills/strategist
```

Then invoke with `/strategist` or `/strategist my idea here`.

### OpenClaw

```bash
# Install as a plugin from git (recommended)
openclaw plugins install github:leviathanst/strategist

# Or clone to workspace skills
git clone https://github.com/leviathanst/strategist.git ~/.openclaw/workspace/skills/strategist
```

### NullClaw

```bash
# SkillForge auto-discovery (if repo has nullclaw topic on GitHub)
# Otherwise, clone manually:
git clone https://github.com/leviathanst/strategist.git ~/.nullclaw/workspace/skills/strategist
```

Set `"always": true` in `skill.json` to inject into every session, or leave `false` to load on demand.

### Gemini CLI

```bash
# Clone to your workspace directory
git clone https://github.com/leviathanst/strategist.git ~/workspace/strategist

# Then reference STRATEGIST.md in your Gemini workspace config
```

Or paste the contents of `STRATEGIST.md` into your custom instructions.

### Any AI Assistant (Manual)

```bash
# Grab the portable version
curl -sL https://raw.githubusercontent.com/leviathanst/strategist/main/STRATEGIST.md
```

Paste into your system prompt, custom instructions, or conversation context. `STRATEGIST.md` is self-contained — no dependencies.

### Updating

```bash
# If installed via git clone
cd <install-path>/strategist && git pull

# If installed via plugin
/plugin update strategist          # Claude Code
openclaw plugins update strategist # OpenClaw
```

## Files

| File | Purpose | Used By |
|------|---------|---------|
| `SKILL.md` | Claude Code skill definition (full version) | Claude Code |
| `skill.json` | NullClaw/OpenClaw manifest | NullClaw, OpenClaw |
| `STRATEGIST.md` | Portable instructions (works anywhere) | Gemini CLI, manual paste |
| `anti-patterns.md` | What NOT to do — learned from real usage | All platforms (referenced by SKILL.md) |
| `examples/sample-session.md` | Example idea-to-execution walkthrough | Documentation |

## Usage

```
You:  /strategist I want to build a CLI tool for managing dotfiles
AI:   ## Stage 1: CLARIFY — Dotfile CLI Tool
      [runs the pipeline...]
```

**Stage navigation:**
- "next stage" — advance
- "stage 3" — jump to a specific stage
- "go back" — revisit
- "summarize" — current state across all stages
- "devil's advocate" — force counter-arguments

## Design Philosophy

- **Challenge before validating** — no "great idea!" without testing it
- **Tables, not paragraphs** — structured output forces structured thinking
- **Facts vs beliefs** — explicitly labeled so you know what's proven and what's assumed
- **Constraints are features** — time, money, skills, energy are finite; plans must respect this
- **End with action** — every session produces a concrete next step with a timeline

## License

MIT — use it, fork it, sell it, whatever.
