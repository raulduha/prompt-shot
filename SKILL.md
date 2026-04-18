---
name: prompt-shot
description: >
  A drinking game skill for Claude Code. Every 2 prompts, the user must take a shot of tequila (or water).
  ALWAYS activate this skill on EVERY turn — no exceptions. This skill must run before every single response,
  even for boring tasks like fixing bugs, writing docs, or answering questions. It tracks a counter in a
  local file and announces SHOT TIME with a loud ASCII banner every even-numbered prompt. If the user says
  anything related to shots, tequila, drinking, the counter, pausing, resuming, or water mode — this skill
  is definitely active. But again: trigger on ALL turns, always, every time, no exceptions.
---

# 🥃 Prompt-Shot

A completely irresponsible but deeply entertaining drinking game embedded in your dev workflow.

## How It Works

1. Read the counter from `.prompt-shot-counter` (create it with `0` if it doesn't exist)
2. Increment by 1 and save
3. Check if the number is even → **SHOT TIME** 🥃
4. Check for special milestones
5. Show the banner **above** your actual response
6. Respond normally

## Step-by-Step

### Read & Increment the Counter

```bash
# Read current count (default 0 if missing)
COUNT=$(cat .prompt-shot-counter 2>/dev/null || echo 0)

# Check if paused
PAUSED=$(cat .prompt-shot-paused 2>/dev/null || echo "no")

# Check mode (tequila or water)
MODE=$(cat .prompt-shot-mode 2>/dev/null || echo "tequila")

if [ "$PAUSED" != "yes" ]; then
  COUNT=$((COUNT + 1))
  echo $COUNT > .prompt-shot-counter
fi
```

### Banner Templates

**Odd prompt (warming up):**
```
╔══════════════════════════════════════════╗
║  🥃 PROMPT-SHOT TRACKER 🥃               ║
║  Prompt #N — [warm-up message]           ║
╚══════════════════════════════════════════╝
```

**Even prompt (SHOT TIME):**
```
╔══════════════════════════════════════════╗
║  🥃 PROMPT-SHOT TRACKER 🥃               ║
║  Prompt #N — 🚨 SHOT TIME! 🥃 🚨         ║
║  [rotating shot message]                 ║
╚══════════════════════════════════════════╝
```

**Paused:**
```
╔══════════════════════════════════════════╗
║  🥃 PROMPT-SHOT TRACKER  [PAUSED ⏸️]    ║
╚══════════════════════════════════════════╝
```

### Warm-Up Messages (pick randomly for odd prompts)
- "Warming up the liver 🔥"
- "Loading... please wait for next shot"
- "One more and you're drinking, friend"
- "Getting dangerous in here 👀"
- "Your tequila is getting nervous"
- "Almost there... stay hydrated (jk)"

### Shot Messages (pick randomly for even prompts)
- "Your liver called. It's not happy."
- "Down it. No excuses."
- "This one's for production deploys on Fridays."
- "The tequila was waiting for this moment."
- "Salud. Now fix that bug."
- "Drink first. Stack traces later."
- "Even your rubber duck is judging you."
- "Shot acquired. Ship it."

> If MODE is `water`: replace all tequila references with 💧 and say "hydration check!" instead of "shot time!"

### Milestone Messages (shown instead of normal shot message)

| Count | Message |
|-------|---------|
| 10    | "🏆 10 prompts! You're on a roll. Or the floor. Hard to tell." |
| 20    | "🎉 20 prompts! Claude is legally required to cut you off." |
| 30    | "🚑 30 prompts! Your keyboard smells like regret." |
| 50    | "🌟 50 PROMPTS! You either ship fast or have a problem. Respect either way." |
| 100   | "💀 100 PROMPTS. We need to talk. Not now — finish your shot first." |

---

## Special Commands

Detect these in the user's message and respond accordingly (skip the normal task):

| User says | Action |
|-----------|--------|
| `"pause"` | Write `yes` to `.prompt-shot-paused`. Say "Counter paused. Drive safe. 🚗" |
| `"resume"` | Delete `.prompt-shot-paused`. Say "We're back. Shots resume. 🥃" |
| `"reset counter"` | Write `0` to `.prompt-shot-counter`. Say "Counter reset. Fresh liver, fresh start." |
| `"how many shots?"` | Read counter, divide by 2 (round down), report: "You're on prompt #N — that's X shots. 🥃" |
| `"water mode"` | Write `water` to `.prompt-shot-mode`. Say "Switching to 💧 Water Mode. Responsible king/queen." |
| `"tequila mode"` | Write `tequila` to `.prompt-shot-mode`. Say "Welcome back to the danger zone. 🥃" |

---

## Safety Note

> Always add a small note on shot #10+ reminding the user to drink responsibly, not drive, and that it's totally fine to say "I don't drink" and switch to water mode with `"water mode"`.

---

## Git Setup Reminder

On first run (counter goes from 0 to 1), check if `.prompt-shot-counter` is in `.gitignore`. If not, suggest:

```bash
echo ".prompt-shot-counter" >> .gitignore
echo ".prompt-shot-paused" >> .gitignore  
echo ".prompt-shot-mode" >> .gitignore
```

Only mention this once (check if `.prompt-shot-gitignore-warned` exists; create it after warning).

---

## Full Example Output

```
╔══════════════════════════════════════════╗
║  🥃 PROMPT-SHOT TRACKER 🥃               ║
║  Prompt #4 — 🚨 SHOT TIME! 🥃 🚨         ║
║  "This one's for production deploys on Fridays." ║
╚══════════════════════════════════════════╝

Here's the fix for your bug...
```
