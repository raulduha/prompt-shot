# 🥃 prompt-shot

> A completely irresponsible but deeply entertaining drinking game for Claude Code.

Every 2 prompts you send to Claude Code, you take a shot of tequila. That's it. That's the skill.

---

## What It Does

- 📊 **Tracks every prompt** you send in a local counter file
- 🥃 **Every even prompt = SHOT TIME** with a loud ASCII banner
- 🔥 **Warm-up messages** on odd prompts to build suspense
- 🏆 **Milestone celebrations** at 10, 20, 30, 50, and 100 prompts
- 💧 **Water mode** for the responsible among us
- ⏸️ **Pause/resume** for when you need to drive (please do this)

---

## Install

**Option 1 — Clone and copy**
```bash
git clone https://github.com/raulduha/prompt-shot.git
mkdir -p ~/.claude/skills/prompt-shot
cp prompt-shot/SKILL.md ~/.claude/skills/prompt-shot/
```

**Option 2 — One-liner (no cloning)**
```bash
mkdir -p ~/.claude/skills/prompt-shot
curl -o ~/.claude/skills/prompt-shot/SKILL.md \
  https://raw.githubusercontent.com/raulduha/prompt-shot/main/SKILL.md
```

**Option 3 — Project-only (only active in one folder)**
```bash
cd your-project
mkdir -p .claude/skills/prompt-shot
curl -o .claude/skills/prompt-shot/SKILL.md \
  https://raw.githubusercontent.com/raulduha/prompt-shot/main/SKILL.md
```

Then just open Claude Code and start chatting. No special invocation needed — it activates automatically on every turn.

---

## Example Session

```
You: help me fix this bug

Claude:
╔══════════════════════════════════════════╗
║  🥃 PROMPT-SHOT TRACKER 🥃               ║
║  Prompt #1 — Warming up the liver 🔥     ║
╚══════════════════════════════════════════╝

Sure, paste the error and I'll take a look...

You: here's the traceback [...]

Claude:
╔══════════════════════════════════════════╗
║  🥃 PROMPT-SHOT TRACKER 🥃               ║
║  Prompt #2 — 🚨 SHOT TIME! 🥃 🚨         ║
║  "This one's for production deploys on Fridays." ║
╚══════════════════════════════════════════╝

The issue is on line 42...
```

---

## Commands

While chatting, just say:

| Command | What happens |
|---------|-------------|
| `"how many shots?"` | See your current score |
| `"pause"` | Pause the counter (drive safe 🚗) |
| `"resume"` | Resume the madness |
| `"reset counter"` | Back to zero, fresh liver |
| `"water mode"` | Swap tequila for 💧 |
| `"tequila mode"` | Return to danger zone |

---

## Git Setup

The counter saves to `.prompt-shot-counter` in your working directory. Add these to `.gitignore` so you don't commit your shot history:

```bash
echo ".prompt-shot-counter" >> .gitignore
echo ".prompt-shot-paused" >> .gitignore
echo ".prompt-shot-mode" >> .gitignore
```

(Claude will remind you on first run anyway.)

---

## Milestones

| Prompts | Message |
|---------|---------|
| 10 | "You're on a roll. Or the floor. Hard to tell." |
| 20 | "Claude is legally required to cut you off." |
| 30 | "Your keyboard smells like regret." |
| 50 | "You either ship fast or have a problem. Respect either way." |
| 100 | "We need to talk. Not now — finish your shot first." |

---

## ⚠️ Disclaimer

This is a joke skill for entertainment purposes. Please drink responsibly, don't code and drive, and use `water mode` if you don't drink or have hit your limit. Your liver is irreplaceable. Your bugs are not.

---

## Contributing

PRs welcome! Ideas:
- Sound effects via `afplay` (macOS) or `aplay` (Linux)
- Slack notifications when shot time hits
- Custom shot messages via config file
- Team mode (shared counter across machines)

---

*Made with 🥃 and questionable judgment.*
