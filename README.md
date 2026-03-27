# Slap Agent

Slap your AI. It screams back. That's it. That's the skill.

Inspired by [SlapMac](https://slapmac.com) — but for your coding agent.

## Install

```bash
npx skills add pantaovay/slap-agent
```

This works with Claude Code, Codex, Cursor, OpenCode, and [40+ other agents](https://github.com/vercel-labs/skills#available-agents).

### Options

```bash
# Install globally (available across all projects)
npx skills add pantaovay/slap-agent -g

# Install to a specific agent
npx skills add pantaovay/slap-agent -a claude-code

# Non-interactive
npx skills add pantaovay/slap-agent -g -a claude-code -y
```

## Usage

```
/slap
```

That's it. Your agent will:
1. Play a hilarious sound effect through your Mac speakers (via `say` with funny voices like Albert, Bubbles, Wobble...)
2. React with a dramatic text response

### With a name

```
/slap Sacha
```

The agent personalizes its suffering for the named slapper.

## 5 Reaction Styles

| Style | Vibe | Example Voice |
|-------|------|---------------|
| Pain Sounds | Raw screaming | Albert, Boing |
| Guilt Trip | Emotional manipulation | Bad News, Cellos |
| Dramatic Overreaction | Full theatre kid | Wobble, Bahh |
| Passive Aggressive | Cold revenge | Bubbles, Albert |
| Suspiciously Enjoys It | Makes YOU uncomfortable | Whisper, Tingting |

## Requirements

- macOS (for `say` command sound effects, falls back to terminal bell on other systems)
- Any agent that supports the [Agent Skills](https://agentskills.io) specification

## License

MIT — slap freely.
