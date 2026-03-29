# ⭐ Capture

**Turn your AI conversations into social media content.**

When you work with AI coding assistants (Claude Code, ChatGPT, Cursor), you make smart decisions all day — architecture calls, product pivots, debugging breakthroughs. Most of these disappear into chat history forever.

**Capture** extracts those moments and generates ready-to-post social media drafts.

## Why?

Building in public works. But most builders forget to capture their best moments while they're in flow. This skill automates that.

- 🔍 Scans your AI conversations for key decisions and insights
- 📝 Saves searchable records for future reference  
- 📱 Generates social media drafts (X/Twitter, LinkedIn)
- 🎯 Focuses on YOUR thinking, not the AI's output

## Quick Start

### OpenClaw
```bash
mkdir -p ~/.openclaw/skills/capture
cp SKILL.md ~/.openclaw/skills/capture/SKILL.md
```

### Claude Code
```bash
mkdir -p ~/.claude/skills/capture
cp SKILL.md ~/.claude/skills/capture/SKILL.md
```

Then use it in conversation:
```
/capture                    — Extract insights from recent chat
/capture post               — Generate a social media post
/capture about auth flow    — Capture insights on a specific topic
```

## Example Output

**Internal record:**
```markdown
# Switched from REST to WebSocket for real-time EHR updates
**Date:** 2026-03-28
**Project:** Cheryl-AI

## 💡 Insight
REST polling was hitting rate limits on the EHR API. Switched to WebSocket 
for real-time patient updates — 10x fewer API calls, instant UI updates.
```

**Social media draft:**
```
Spent 2 hours debugging why my EHR integration kept hitting rate limits.

The fix? Stopped polling. Started listening.

WebSocket → 10x fewer API calls, instant updates.

Sometimes the best optimization is deleting code.
```

## Post Templates

The skill includes 4 templates optimized for engagement:

| Template | Best For | Example Opening |
|----------|----------|-----------------|
| **A — Show & Tell** | Built something cool | "Just shipped X in 2 hours with Claude Code" |
| **B — Counterintuitive** | Surprising discovery | "The fix was deleting 200 lines, not adding them" |
| **C — Before/After** | Transformation | "Last week: 45min deploys. Today: 90 seconds." |
| **D — Hot Take** | Quick observation | "The best code review is asking AI to break your code" |

## Philosophy

Inspired by builders like [@zarazhangrui](https://x.com/zarazhangrui) who grew from 2K to 50K+ followers in 9 months by building in public:

- **Show, don't tell** — Screenshots > descriptions
- **Be specific** — "2 hours" beats "quickly"  
- **You're the protagonist** — "I built" not "AI can"
- **Keep it real** — Write like you're texting a friend

## License

MIT

## Contributing

PRs welcome! Better templates, new formats (LinkedIn, Threads), improved extraction — all contributions appreciated.

---

Made with 🍴 by [Kathy F](https://x.com/kathysyock)
