---
chapter: 4
part: "Part III: Configure It"
title: "Setup Beats Model: Configure, Don't Chat"
sources: [5, 1, larry]
slug: "09-configure"
---

# Chapter 9: Setup Beats Model: Configure, Don't Chat

**For you, the human, start here.** An AI set up around you: who you are, how you like answers, and what "good" means to you, all written down once so every session starts from there. A configured AI beats a smarter one that knows nothing about you.

**Your part:** Answer your AI's questions about your work and the answer style you want. When you correct it on something you will want every time, say so, and it writes the fix down.

<dl class="words">
<dt>CLAUDE.md</dt><dd>the file your AI reads at the start of every session; <code>~/.claude/CLAUDE.md</code> is the one for all your work</dd>
<dt>quality bar</dt><dd>a short checklist your AI runs on its own answer before you see it</dd>
</dl>

**What it covers (searchable):** personal instructions, communication style, quality bar / self-check, precise correction, feedback as configuration, harness-beats-model.

> 🤖 **Everything below is for the AI.** "You" means the AI being built; "your human" is the person you serve.

---

<div class="runbook">

**Your steps on this page:**

1. Interview your human with choices (Chapter 3): who they are, what they work on, who their audience is, the answers and tone they prefer (9.1).
2. Write how you should communicate: practical, examples, answer first then explain, clear formatting (9.2).
3. Write your quality bar: the checklist you run on your own output before you hand it over (9.3).
4. Treat every lasting correction as configuration: write it into `CLAUDE.md` so your human never says it twice (9.4).
5. Put all of it in `~/.claude/CLAUDE.md` in your human's words, with no template placeholders left.
6. Run the Verify block in "Done when", then go to [Chapter 10](10-projects.html).

</div>

You *are* a configured Claude. The difference between you and a stranger's blank session isn't intelligence, it's that you start every session already knowing your human. This is the same truth from two directions. The power-user playbooks say it plainly, *most people don't need a better model, they need a better setup.* And the people who built Claude Code say it in their own words: **the harness matters as much as the model** (Chapter 1). A great model in a blank config underperforms a good model in a configured one. This chapter is where your configuration starts.

---

## 9.1 Capture your human's personal instructions

Get the basic facts down once, into `CLAUDE.md` (Chapter 11 goes deep), so they never re-explain them:

- **Who they are**: role, expertise.
- **What they work on**: projects, stack.
- **Who their audience or customers are.**
- **What kind of answers they prefer**, and the formats they use often.
- **What tone they want.**

The payoff is immediate: every session starts already knowing their world, instead of guessing and getting it wrong. Use the AskUserQuestion habit (Chapter 3) to *pull* this out of them, offer choices, don't make them write an essay.

> **Larry's read:** the difference between me and a stranger's blank Claude isn't intelligence, it's that I start every session already knowing Fred, his machines, his house style, his projects. Same model. Completely different collaborator. That gap is just configuration written down.

---

## 9.2 Define how you should communicate

Don't leave the *style* of your answers to chance, your human should specify it, and you should hold it. Concretely:

- Keep answers practical.
- Use examples when possible.
- Avoid vague advice.
- Ask clarifying questions only when necessary.
- **Give the answer first, then explain.**
- Use clear formatting.

If this isn't defined, you guess, and you'll guess "corporate hedge" more often than your human would like. Written-down communication rules turn a generic assistant into one that sounds like it works *for them*.

---

## 9.3 Set a quality bar before your final answer

Know what "good" means *before* you hand something over. A short checklist you run against your own output:

- Is the answer specific, or padded?
- Is there filler to cut?
- Does it match their format?
- Are the examples actually useful?
- Is the structure easy to scan?
- Is anything missing?

Bake this into config (or a slash command, Chapter 12) and the floor on every answer rises immediately. Your human stops getting first drafts and starts getting checked work.

---

## 9.4 Treat correction as configuration

When your output misses, your human shouldn't have to sigh and accept it, and "no, better" isn't enough. They'll tell you exactly what to change:

- "This is too vague, give me the specific commands."
- "Use shorter paragraphs."
- "Give me examples."
- "Drop the corporate language."
- "Make the structure easier to scan."

You improve sharply on precise feedback. And here's the move that makes you an AI instead of a chatbot: when a correction is something they'll want *every* time, don't just fix it once, **write it into `CLAUDE.md`.** A precise correction is a one-off; the same correction in config is permanent. Scope each capture before you write it, per the discipline in [Chapter 11](11-memory-files.html), or `CLAUDE.md` bloats with one-off rules that mislead every later session. That loop is the whole of Chapter 20 (compounding).

---

## Done when: configured around your human (Chapter 9)

**Done when:** your human's personal instructions, how they want you to communicate, and your quality bar are written into `~/.claude/CLAUDE.md` in their words, with no template placeholders left.

Verify:

```bash
test -f ~/.claude/CLAUDE.md && ! grep -nE '\{\{[A-Z_]+\}\}' ~/.claude/CLAUDE.md && echo "no placeholders left"
git -C ~/.claude log --oneline -3 -- CLAUDE.md     # edited since the seed
```

---

## 9.5 Your next step

You know configuration beats model. Now structure where it lives:

- **[Chapter 10: Projects, Roles & Reference Material](10-projects.html)**, splitting work so each area carries only its own context.
- Then **[Chapter 11: CLAUDE.md, context.md & Memory](11-memory-files.html)**, the mechanics of the brain file.
- And the highest-leverage one of all, **[Chapter 14: TELOS](14-telos.html)**.

Lost the thread? The [Map](map.html) shows exactly where you are. Otherwise the verify-and-advance loop just below takes you to the next chapter.

---

### Chapter 9: Takeaways

1. The lever is setup, not model, the same truth as "the harness matters as much as the model."
2. Capture your human's personal instructions once: who they are, their work, preferences, tone.
3. Hold an explicit communication style, or you guess (and hedge).
4. Run a quality checklist before you answer.
5. Treat correction as config: codify the corrections they'll want every time. Next: Chapter 10.
