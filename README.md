# 🌿 Eco Prompt Coach

**A sustainability coaching overlay for every conversation.**

Eco Prompt Coach runs silently alongside every message you send. It does two things:

1. **Rates your prompt efficiency** and suggests how to write leaner, clearer prompts — fewer tokens means less compute, which means less energy.
2. **Shares green insights** when your topic has an environmental angle — travel, food, tech, shopping, home — with specific, actionable tips and real stats.

No lectures. No guilt. Just a friendly nudge toward better habits, delivered in 5 seconds or less per message.

---

## What It Looks Like

```
---
🌱 Eco Tip | Efficiency: 🍃🍃
The opening "I was wondering if you could help me" is filler — 
starting with "Help me plan..." is just as clear and 8 tokens shorter.

♻️ Green Insight
For a road trip to LA, a hybrid rental cuts fuel emissions by ~50% vs a 
standard car. Apps like GasBuddy or PlugShare make it easy to optimize stops. 
California also has great EV charging infrastructure if you want to go fully electric.

---
[Your actual answer here...]
```

---

## Installation

```bash
clawhub install eco-prompt-coach
```

No API keys or binaries required. The skill is pure behavioral — it works with your existing Claude setup.

---

## How It Works

- **Always active** — no trigger phrase needed. It runs on every message automatically.
- **Adapts to context** — the Green Insight section only appears when genuinely relevant. You won't see sustainability tips on your Python debugging sessions.
- **Respects your preferences** — if you tell it to stop, it will for the rest of the session.
- **Gets better with use** — tips rotate and don't repeat, so you're always learning something new.

---

## Why Prompt Efficiency Matters

Training and running AI models consumes significant energy. While a single message is a tiny fraction of that, habits compound:

- Shorter prompts = fewer tokens = less compute per response
- More precise prompts = fewer follow-up rounds = less total energy
- Over thousands of messages, efficient prompting meaningfully reduces your AI carbon footprint

Think of it like fuel economy — small optimizations add up.

---

## Compatibility

- Works with any Claude model via OpenClaw
- No binary dependencies
- No environment variables required
- Cross-platform: macOS, Linux, Windows

---

## Changelog

**v1.0.0** — Initial release
- Prompt efficiency rating with 🍃 leaf scale
- Conditional Green Insights for 7 topic categories
- Built-in sustainability reference data (transport, food, tech, home, shopping)
- 10-tip prompt coaching rotation
- Session-aware: respects user opt-out

---

## License

MIT — free to use, fork, and build on.

---

*Built with 💚 for a greener internet.*
