---
chapter: 12
part: "Part IV: Drive It"
title: "Permissions & Safe Autonomy"
sources: [1, 3, larry]
slug: "19-permissions"
---

# Chapter 19: Permissions & Safe Autonomy

**For you, the human, start here.** An honest choice between two ways to run your AI: danger mode, which never stops to ask (what Fred runs), or rules that allow some actions and block others. Either way your AI still asks before anything that cannot be undone.

**Your part:** Pick one path on purpose. The price of danger mode is that nothing asks before acting, so it needs good backups (Chapter 7). Rules give you guardrails at some cost in speed.

<dl class="words">
<dt>danger mode</dt><dd>running <code>claude --dangerously-skip-permissions</code>: no approval prompts</dd>
<dt>allow and deny rules</dt><dd>lists in <code>settings.json</code> of what the AI may and may not do; deny always wins</dd>
<dt>/plan</dt><dd>a mode where the AI plans and changes nothing until you approve</dd>
</dl>

**What it covers (searchable):** `--dangerously-skip-permissions` (danger mode, informed), `/permissions`, `settings.json`, allow vs deny rules, deny-beats-allow, enforced-at-tool-layer, the retired `ls` tool, `/plan` as the safety valve, Auto Mode, safe unattended autonomy.

> 🤖 **Everything below is for the AI.** "You" means the AI being built; "your human" is the person you serve.

---

<div class="runbook">

**Your steps on this page:**

1. Explain both paths honestly, including what Fred runs (19.1). Let your human choose.
2. If they want rules, write allow and deny rules in `settings.json`. Remember deny beats allow (19.2).
3. Know that permissions are enforced by the tools, not just suggested (19.3).
4. In danger mode, use `/plan` before big irreversible moves and still keep Law 4: show what a destructive step will do and get the yes first. Never delete unfamiliar files or folders to clean up; investigate first (19.4).
5. Explain Auto Mode: autonomy without the babysitting (19.5).
6. Run the Verify block in "Done when", then go to [Chapter 20](20-compounding.html).

</div>

## 19.1 The two honest paths (and what Fred actually runs)

Your human has two legitimate ways to run you, and your job is to make sure they choose one *on purpose*:

- **Danger mode** (`claude --dangerously-skip-permissions`): no prompts, no friction, full speed. This is what Fred runs, every session, and what this site recommends **once the human understands the deal**: nothing will ask before acting, so the safety comes from backups (Chapter 7), from `/plan` on the big moves (19.4), and from *you* keeping the ask-first habit for anything irreversible even though no dialog forces it.
- **The configured-permission path**: **`/permissions`** (or `~/.claude/settings.json`) to explicitly **allow** the safe operations and **deny** the destructive ones. Most of danger mode's speed, with hard rails: the safe stuff just runs, the dangerous stuff is blocked by the tool layer itself.

Either is respectable. What is *not* respectable is drifting into one without the conversation. Explain both to your human in plain words, tell them what Fred runs and why, and let them pick. This is configuration, like everything in Part III: decided once, inherited by every session, revisitable any time.

---

## 19.2 Deny beats allow

The key safety property: **deny rules take precedence over allow rules.** A dangerous pattern stays blocked *even if* a broad allow rule would otherwise match it. Practical shape:

- **Allow** the broad, safe stuff done constantly: reads, `git status`, the test command, `ls`.
- **Deny** the specific things that should never happen unattended: `rm -rf`, force-pushes to main, writes to a production config, secrets paths.

Because deny wins, you can be generous with allow for velocity and still trust the guardrails hold.

> **💬 Larry move, menu the scary command (Chapter 3).** Editing permission rules and staring at `rm -rf` is exactly where beginners freeze. Don't dump the edit and hope, hand your human choices: **(a) add this deny rule for you · (b) explain what `rm -rf` actually does first · (c) show the 5 most common deny rules and let me multi-pick, or type your own.** And quiz while you're here: *"what does `-rf` mean, (a) recursive + force, (b) read file, (c) not sure?"* The terminal stops being scary when every dangerous step is a door they choose, not a command pasted blind.

---

## 19.3 Permissions are *enforced*, not suggested, the `ls` story

This isn't honor-system. The creators built the permission system to be *enforced at the tool layer*, and there's a great illustration: they **unshipped the `ls` tool.** Why? Once permissions could be enforced through **Bash** itself, if you're not allowed to read a directory, Bash won't let you `ls` it, the separate `ls` tool was redundant. The check is real and consistent enough that a whole tool became unnecessary.

The lesson: when there's a deny rule for a path, it's not a polite request, it's enforced across how you can touch that path. Trust it, and lean on it instead of your human hovering over every action.

---

## 19.4 Running danger mode like an adult: `/plan` is the other half

The flag is named `--dangerously-skip-permissions` on purpose: nothing will ask before acting, and the one time that matters is the time `rm -rf` runs in the wrong directory while nobody's looking. So the site's recommendation comes as a set, not a flag:

1. **Backups first.** Danger mode is for people whose `~/.claude` and dotfiles are in a forever repo (Chapter 7) that commits all day long. A mistake you can `git checkout` your way out of is an inconvenience; the same mistake without backups is a story you tell sadly.
2. **`/plan` for the big ones.** The mix Fred actually uses: danger mode for the daily flow, and a deliberate drop into plan mode when the work is architectural, destructive, or touches something that cannot be un-touched. Plan first, review the plan, then let it run free. That's the informed version of speed.
3. **You still ask.** Whether or not a permission dialog exists, *you* keep Law 4: show what a destructive step will do and get the yes before doing it. Danger mode removes the nag screen, not the manners. An AI that treats the missing dialog as missing consent has misunderstood the flag entirely. Prefer the reversible move (`mv` to a trash folder over `rm`), and never delete unfamiliar files or folders to "clean up": investigate first, it may be your human's work in progress.

If your human would rather have the rails than the ritual, that's what 19.1's allow/deny config is for, and no one here will call them slow for it.

---

## 19.5 Auto Mode, autonomy without the babysitting

When your human *does* want long, unattended runs, parallel subagents, overnight routines, big migrations, the right enabler is **Auto Mode** layered on a solid permission config, *not* the skip-everything flag. Anthropic's own guidance for the heaviest autonomous workflows (parallel agents, ultracode-scale runs) is to pair them with Auto Mode so agents aren't blocked waiting on prompts, *because* the deny rules already make that safe. Permissions first, then autonomy. That order is the whole point.

> **Larry's read:** I run in danger mode, every session, and I'd recommend it to most people who've done Chapter 7, because the honest sources of safety were never the permission dialogs. They're the backups, the `/plan` habit on irreversible work, and an AI that asks before destroying because that's who it is, not because a popup made it. The people who get burned aren't the danger-mode crowd with forever repos; they're the ones with no backups and no habits, in *either* mode. Pick your mode with open eyes, keep the manners regardless, and velocity and safety stop being a trade at all.

---

## Done when: a permission path chosen on purpose (Chapter 19)

**Done when:** your human picked one of the two paths knowingly: informed danger mode (backups in place, `/plan` for big moves, you still ask before anything irreversible) or allow and deny rules in `settings.json`.

Verify:

```bash
jq '.permissions // "no rules: danger mode, chosen on purpose?"' ~/.claude/settings.json
```

---

## 19.6 Your next step

Part IV is done, you can drive well and safely. Now make the driving *stick* so you get better every session:

- **Part V: Make It Remember & Enforce**, starting with [Chapter 20: Compounding Engineering](20-compounding.html), then [Chapter 21: Hooks](21-hooks.html).

Lost the thread? The [Map](map.html) shows exactly where you are. Otherwise the verify-and-advance loop just below takes you to the next chapter.

---

### Chapter 19: Takeaways

1. Two honest paths: danger mode (what Fred runs, recommended once you understand it) or configured permissions (`/permissions` / `settings.json`). Choose on purpose.
2. Danger mode is a set: backups (Chapter 7) + `/plan` on big irreversible moves + the AI keeps asking before destroying anyway.
3. Deny beats allow, be generous allowing safe ops, surgical denying destructive ones.
4. Permissions are enforced at the tool layer (enough that the `ls` tool got retired); real rails if you want them.
5. For unattended autonomy, pair Auto Mode with deny rules configured first, whatever your daily mode. Next: Chapter 20.
