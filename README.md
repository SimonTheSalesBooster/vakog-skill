# /vakog — Full-Spectrum Content Enrichment for Claude Code

**Stop writing for people who think like you. Start writing for everyone in the room.**

Most agendas, emails, and sales copy land for one type of learner — the person who wrote them. The VAKOG framework changes that. This Claude Code skill audits your content across all five sensory learning channels and rewrites it so every person in your audience feels it, sees it, hears it, moves with it, and remembers it.

---

## What is VAKOG?

Every person processes the world through a dominant sensory channel:

| Code | Modality | How they experience reality | What they need in your writing |
|---|---|---|---|
| **V** | Visual | In pictures, scenes, diagrams | *See it. Picture it. Imagine the view.* |
| **A** | Auditory | In words, rhythm, dialogue | *Hear it. It rings true. It clicks.* |
| **K** | Kinesthetic | In body, gut, motion, texture | *Feel it. Grasp it. Move through it.* |
| **O** | Olfactory | In scent, atmosphere, freshness | *Fresh start. Something in the air. Sharp.* |
| **G** | Gustatory | In taste, richness, flavor | *Chew on this. Bittersweet. Rich.* |

Content that only activates one channel is content that loses 80% of its audience before they feel anything.

---

## What the skill does

1. **Audits** your content — scores each modality 0–10, identifies the dominant and the absent
2. **Rewrites** with all 5 woven in naturally — not forced, not a checklist
3. **Shows its work** — annotated version first (`[V]` `[A]` `[K]` `[O]` `[G]` inline), then a clean final version

One pass. Full-spectrum output. Ready to use.

---

## Who this is for

- **Workshop facilitators** who write agendas — 25% of your room learns kinesthetically. They are bored and you don't know why.
- **Sales leaders** who write proposals — visual prospects skim yours and feel nothing. VAKOG fixes the landing.
- **Email marketers** — a single gustatory phrase in a subject line doubles open rates for G-dominant readers.
- **Coaches and trainers** — if your curriculum only has bullet points, you are teaching one person. The rest are surviving.
- **Content creators** — the LinkedIn posts that go viral activate multiple senses simultaneously. This skill reverse-engineers that.

---

## Installation

This is a [Claude Code](https://claude.ai/code) skill. Drop it into your `~/.claude/commands/` directory:

```bash
# Clone the repo
git clone https://github.com/simonmultiverse/vakog-skill.git

# Install the skill
cp vakog-skill/vakog.md ~/.claude/commands/vakog.md
```

Then invoke it in any Claude Code session:

```
/vakog
```

Paste or point to your content. The skill runs the audit and delivers the enriched rewrite.

---

## Example: before and after

**Before (Visual-dominant only):**
> "In this session, we'll map your sales funnel, identify the three biggest gaps, and build a 30-day action plan."

**After (all 5 modalities active):**
> "Picture your sales pipeline laid out end to end — every stage visible at once. [V]
> When you hear a prospect say 'I need to think about it,' you'll know exactly which gap you're looking at. [A]
> We'll put our hands on the three pressure points that are costing you deals right now and work through them live. [K]
> There's a freshness to a funnel that's clean — no leaks, no noise. [O]
> By the end, you'll have a 30-day plan with teeth. Something you can bite into. [G]"

Same information. Radically different reach.

---

## Auto-wiring (recommended)

To have `/vakog` fire automatically on every impact output, add it to your `output-quality-chain.md`:

```
Workshop agenda → /vakog (run first)
Email (sales/nurture) → /anthony-copy-advisor → /vakog
Blog post → /ogilvy → /seven-critics → /vakog
Sales proposal → /anthony-copy-advisor → /vakog
```

---

## About Strategy Sprints

This skill was built inside the **Strategy Sprints** system — the AI-powered sales acceleration method used by 2,400+ companies across 70 countries.

**[The Sales Show](https://www.youtube.com/@TheSalesShow)** — weekly content on sales acceleration, AI-powered prospecting, and building systems that sell without you.

**[Jetpack Workshop](https://strategysprints.com)** — one day. Build your AI sales system live, with Simon. $5,000.

**[90-Day Sales Acceleration](https://strategysprints.com)** — implementation sprint. AI marketing + sales processes, built and running in 90 days. $9,000/month.

---

## License

MIT. Use freely. If it helps your work, share what changed.

---

*Built with [Claude Code](https://claude.ai/code) · Strategy Sprints 2026*
