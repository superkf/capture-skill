# ⭐ Capture — Turn AI Conversations into Social Media Content

> Extract your best insights from AI collaboration sessions and turn them into shareable social media posts.

## What It Does

When you're working with AI (Claude Code, ChatGPT, Cursor, etc.), you make dozens of smart decisions — architecture calls, product pivots, debugging breakthroughs. Most of these disappear into chat history.

**Capture** finds those moments and turns them into:
1. **Internal records** — searchable insights for future reference
2. **Social media drafts** — ready-to-post content for X/Twitter, LinkedIn, etc.

## Usage

```
/capture                        — Review recent conversation, extract insights + generate post draft
/capture last 30                — Specify range
/capture about [topic]          — Specify topic
/capture post                   — Generate social media post only (skip internal record)
/capture list                   — List all recorded insights
```

## How It Works

1. **Scan conversation** — Reviews recent chat history (or specified range)
2. **Identify insights** — Finds YOUR core decisions, not the AI's output:
   - You corrected the AI's direction
   - You made an architecture/product decision the AI didn't suggest
   - You made a trade-off judgment call
   - A roadmap-level pivot happened in the discussion
   - Your intuition was later validated
   - You built something interesting with AI
3. **Save record** — Saves to `docs/insights/YYYY-MM-DD-topic.md`
4. **Generate social post** — Creates a ready-to-post draft
5. **Confirm** — Shows you what was captured + the post draft

## Internal Record Format

```markdown
# [Topic]
**Date:** YYYY-MM-DD
**Project:** [project name]
**Stage:** [design/architecture/refactor/debug/product definition/...]

## 💡 Insight
[Your core judgment — written from YOUR perspective, preserving your voice]

## 🔄 Context
[Background — what problem were you solving, what was the previous state]

## ⚡ Decision
[What you decided and why this direction over alternatives]

## 🎯 Why This Matters
[Impact on product/architecture/users/business]

## 📝 Conversation Summary
[Key conversation snippets, preserving your original words]
```

## 📱 Social Media Post Format

Inspired by builders like @zarazhangrui — practical, authentic, show-don't-tell.

### Post Rules:
1. **Hook first** — First sentence must make people want to read more (counterintuitive take / surprising number / interesting story)
2. **"I did X" not "AI can do X"** — You're the main character, not the tool
3. **Include numbers** — How long it took, how much you saved, what the result was
4. **Short sentences. Rhythm matters.** — Each sentence should stand on its own
5. **End with a hook** — Ask a question / tease what's next / leave curiosity
6. **Add screenshots** — Posts with images get 2-3x engagement
7. **Keep it real** — Write like you're texting a friend, not writing a press release

### Post Templates:

**Template A — Built something + show it off:**
```
[What I built] + [how long / what tools]
[One-line result]
[Screenshot]
```

**Template B — Counterintuitive discovery:**
```
[Counterintuitive opening line]
[Context / process]
[What I learned]
```

**Template C — Before/After contrast:**
```
[Before] → [After]
[One-line takeaway]
```

**Template D — Short hot take:**
```
[One powerful observation]
[Optional: one supporting line]
```

### ⚠️ Don't:
- No AI-speak ("In today's rapidly evolving landscape...")
- No hype words ("revolutionary" "game-changing" "mind-blowing")
- No empty advice ("just build!" without a concrete example)
- No walls of text — shorter > longer

## Core Principles

- **Focus on YOUR thinking, not AI's output** — You're the protagonist
- **Record "why", not just "what"** — The reasoning process is more valuable than the result
- **Preserve your voice** — How you said it matters; don't sanitize into corporate speak
- **Quality > Quantity** — Only capture genuinely insightful moments
- **Every post is an asset** — Social media content builds your personal brand over time

## Use Cases

1. **Build in public** — Daily posts showing your process and results
2. **Job hunting** — Demonstrate product thinking and technical judgment
3. **Product marketing** — Show the design thinking behind your product
4. **Personal brand** — Your thinking process IS the content
5. **Retrospectives** — Review past decisions and see which calls were right

## Installation

### For OpenClaw / Claude Code:
Copy this `SKILL.md` to your skills directory:
```bash
# OpenClaw
cp SKILL.md ~/.openclaw/skills/capture/SKILL.md

# Claude Code
cp SKILL.md ~/.claude/skills/capture/SKILL.md
```

### For other AI assistants:
Include the contents of `SKILL.md` in your system prompt or custom instructions.

## License

MIT — use it, modify it, share it.

## Contributing

PRs welcome! If you find a better post template or improve the extraction logic, please contribute back.
