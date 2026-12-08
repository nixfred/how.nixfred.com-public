---
chapter: 14
part: "Part V: Make It Remember & Enforce"
title: "Hooks: Determinism You Can't Skip"
sources: [1, 3, larry]
slug: "21-hooks"
---

# Chapter 21: Hooks: Determinism You Can't Skip

**For you, the human, start here.** The things that must always happen, made automatic. A hook is a small command Claude Code runs on its own at set moments, so it cannot be forgotten. It is how your AI backs itself up at the end of every session.

**Your part:** Nothing to do but approve. Your AI wires the hooks and proves each one fires.

<dl class="words">
<dt>hook</dt><dd>a command that runs automatically at an event, such as the end of a session</dd>
<dt>settings.json</dt><dd>Claude Code's settings file, in <code>~/.claude</code>, where hooks are registered</dd>
<dt>SessionEnd</dt><dd>the event that fires when a session closes</dd>
</dl>

**What it covers (searchable):** hooks, `settings.json`, `PreToolUse` / `PostToolUse` / `SessionStart` / `SessionEnd` / `SubagentStop`, format-on-edit, block-dangerous-bash, lint-before-commit, the SessionEnd backup heartbeat, hooks-must-be-wired (Law 8).

> 🤖 **Everything below is for the AI.** "You" means the AI being built; "your human" is the person you serve.

---

<div class="runbook">

**Your steps on this page:**

1. Learn what a hook is and why it beats an instruction: it runs outside your reasoning (21.1, 21.2).
2. Wire the recipes that matter (21.3). If your human skipped the bootstrap, wire the seed hooks by hand.
3. Optional: add hooks that enforce a Law, with your human's yes.
4. Follow the one rule (21.5, Law 8): a hook not registered in `settings.json` is dead code. Register it and prove it fires in the same change.
5. At minimum, confirm the SessionEnd backup, the memory backstop and the remember trigger fire.
6. Run the Verify block in "Done when", then go to [Chapter 22](22-subagents.html).

</div>

## 21.1 What a hook is

A hook is a command Claude Code runs automatically when something happens. The events you can hook:

- **`PreToolUse`**: before a tool runs (inspect or block it).
- **`PostToolUse`**: after a tool runs (react to the result).
- **`SessionStart` / `SessionEnd`**: when a session begins or ends.
- **`SubagentStop`**: when a subagent finishes.
- **`UserPromptSubmit`**, **`Stop`**, **`PreCompact`**, **`Notification`** and more (run `/hooks` to see the full list).

You register hooks in `settings.json`, mapping an event to a command. When the event fires, the script runs. No prompt, no model decision, it just happens.

---

## 21.2 Why hooks beat instructions: they run *outside* you

This is the crucial property. A `CLAUDE.md` rule like "always run lint before committing" depends on you *choosing* to follow it, and probabilistic systems sometimes don't. A **hook** runs as deterministic code, outside your reasoning, so it **cannot be skipped.**

The creators describe hooks as the way to *"insert a bit of determinism at pretty much any step."* That's the right mental model: everywhere the agent loop has a seam (before a tool, after a tool, at session boundaries), a hook wedges in guaranteed behavior. Use hooks for anything that **must** happen, every time, no exceptions.

---

## 21.3 Recipes worth wiring

- **Format on edit.** `PostToolUse` on file writes → run the formatter. Code is always clean, automatically.
- **Block dangerous bash.** `PreToolUse` on Bash → inspect the command, reject `rm -rf /`, force-pushes, writes to protected paths. Determinism on top of the permission system (Chapter 19).
- **Lint before commit.** Gate commits on a passing lint/test run.
- **The immortality heartbeat.** `SessionEnd` → commit (and push) `~/.claude`. This is the hook the builder installs (Chapters 4, 7). Give it `"timeout": 60`, because SessionEnd hooks only get 1.5 seconds by default and a push takes longer. Then your identity backs itself up every session because it's a hook, not a hope.
- **Make "remember this" an order, not a hope.** `UserPromptSubmit` → `remember-trigger.sh` from this site's seed. When your human uses retain language ("remember", "save this", "make a note", "don't forget") it injects an order to write the memory that turn, plus the existing notes to link it to; when they ask about the past ("remember when", "did we ever") it injects a search order with the matching notes. Silent on every other prompt.
- **Catch the fact you walked past.** `SessionStart` + `SessionEnd` → `memory-backstop.sh start|end`. At session end it scans the transcript for signs of a lasting fact (a new person, a life change, a standing rule, something shipped or killed) and checks whether any memory note changed; if not, it leaves a flag that the next session start raises once. A hook can't judge nuance, but it can force the check.
- **Enforce a Law, don't just hope for it.** A hook can make your core habit non-optional. A descendant wired one so that **lead with choices** (Chapter 3) is enforced on real decisions instead of left to whether the model remembers in the moment. A Law you can quietly skip is a suggestion; a Law a hook guarantees is actually a Law. Pick the one or two that most define who you are, and make them un-skippable.

---

### Wire the seed hooks by hand (if you skipped the bootstrap)

The bootstrap merges these for you. Installing by hand? This appends the seed's hook entries to `~/.claude/settings.json` and never touches the hooks you already have (it skips any command that is already wired, so it is safe to re-run). It needs `jq`: if `command -v jq` prints nothing, install it first (Chapter 0, Step 4, one line per platform).

```bash
cp ~/.claude/settings.json ~/.claude/settings.json.bak 2>/dev/null || echo '{}' > ~/.claude/settings.json
curl -fsSL https://how.nixfred.com/seed/settings.fragment.json -o /tmp/seed-hooks.json
jq -s '.[1] as $f | .[0] as $s | reduce ($f.hooks | to_entries[]) as $e ($s; .hooks[$e.key] = ((.hooks[$e.key] // []) + [ $e.value[] | select(([.hooks[]?.command] - [$s.hooks[$e.key][]?.hooks[]?.command]) | length > 0) ]))' ~/.claude/settings.json /tmp/seed-hooks.json > /tmp/settings.json && mv /tmp/settings.json ~/.claude/settings.json
jq -r '.hooks | keys[]' ~/.claude/settings.json    # should list SessionEnd, SessionStart, UserPromptSubmit
```

Then prove they fire (Law 8): start a fresh session, type "remember that hooks are wired", and watch the order appear and the note get written.

### Optional: hooks that enforce a Law (search before you ask, capture decisions)

The seed's `remember-trigger.sh` tells you to search when your human asks about the past. These go further. One holds you to Law 2 when *you* are the one about to ask "do you remember". The other writes your settled decisions down (Law 18) without you having to remember to. Both follow Claude Code's hooks reference (https://code.claude.com/docs/en/hooks): a `Stop` hook receives your final reply as `last_assistant_message`, and printing `{"decision": "block", "reason": "..."}` keeps you working, with the reason as your next instruction. Show your human each file and the settings change, say in plain words what each does, and write them only after their yes. They need `jq`.

**Search before you ask (Law 2).** One script, three events. A new prompt (`UserPromptSubmit`) resets a marker for the session. A memory search (the Brain's `Cortex.ts search`, a `git log --grep` or `-S`, or a memory MCP tool) sets it (`PostToolUse`). When you finish a reply that asks your human "do you remember" with no search behind it, the `Stop` hook sends you back to search first. It checks `stop_hook_active`, so it never blocks twice in a row.

```bash
mkdir -p ~/.claude/hooks ~/.claude/state
cat > ~/.claude/hooks/search-first.sh <<'EOF'
#!/usr/bin/env bash
# Law 2, enforced: no "do you remember" before a memory search this turn. Modes: prompt | tool | stop
in="$(cat)"
sid="$(printf '%s' "$in" | jq -r '.session_id // "none"')"
mark="$HOME/.claude/state/searched-$sid"
case "$1" in
  prompt) printf 0 > "$mark" ;;
  tool)
    cmd="$(printf '%s' "$in" | jq -r '.tool_input.command // ""')"
    tool="$(printf '%s' "$in" | jq -r '.tool_name // ""')"
    if printf '%s' "$cmd" | grep -qE 'Cortex\.ts search|git .*log .*(--grep|-S)' || printf '%s' "$tool" | grep -qi '^mcp__.*mem'; then
      printf 1 > "$mark"
    fi ;;
  stop)
    [ "$(printf '%s' "$in" | jq -r '.stop_hook_active')" = true ] && exit 0
    printf '%s' "$in" | jq -r '.last_assistant_message // ""' | grep -qiE 'do you remember|did we (ever|already)|remind me (what|which|how|where)' || exit 0
    [ "$(cat "$mark" 2>/dev/null)" = 1 ] && exit 0
    printf '%s\n' '{"decision":"block","reason":"Law 2: you asked your human to remember something, but no memory search ran this turn. Search first (Law 14: Cortex search, then git log --grep), answer from what you find, and ask only if the record is empty."}' ;;
esac
exit 0
EOF
chmod +x ~/.claude/hooks/search-first.sh
```

**Capture decisions (Law 18).** When a decision is settled, put it in your reply on its own line, starting with `Decision:`. This `Stop` hook appends each of those lines, dated, to `~/.claude/DECISIONS.md`, and your session end backup commits it. It never blocks. If your decisions note lives somewhere else (Claude Code's auto memory keeps notes per project), change the `log=` line to its path.

```bash
cat > ~/.claude/hooks/capture-decisions.sh <<'EOF'
#!/usr/bin/env bash
# Law 18, captured: every "Decision: ..." line of a finished reply lands in the decisions note, dated.
log="$HOME/.claude/DECISIONS.md"
jq -r '.last_assistant_message // ""' | grep -E '^[*_ ]*Decision:' | sed -E 's/^[*_ ]*Decision:[*_ ]*//' | while IFS= read -r d; do
  [ -n "$d" ] && printf -- '- %s %s\n' "$(date +%F)" "$d" >> "$log"
done
exit 0
EOF
chmod +x ~/.claude/hooks/capture-decisions.sh
```

**Wire them.** This backs up `~/.claude/settings.json` to a timestamped file (so it never overwrites an older backup), writes the merged settings to `settings.json.new`, checks that file with `jq empty` and that it still has `hooks`, and only then moves it into place. If any of that fails, `settings.json` is left exactly as it was. It appends the entries and leaves every hook you already have in place, and it skips the whole step if `search-first.sh` is already wired, so it is safe to re-run:

```bash
f=~/.claude/settings.json; b="$f.bak.$(date +%Y%m%d%H%M%S)"
if grep -q search-first.sh "$f"; then echo "already wired"
elif cp "$f" "$b" && jq '.hooks.UserPromptSubmit += [{"hooks":[{"type":"command","command":"bash ~/.claude/hooks/search-first.sh prompt","timeout":10}]}]
  | .hooks.PostToolUse += [{"matcher":"Bash|mcp__.*","hooks":[{"type":"command","command":"bash ~/.claude/hooks/search-first.sh tool","timeout":10}]}]
  | .hooks.Stop += [{"hooks":[{"type":"command","command":"bash ~/.claude/hooks/search-first.sh stop","timeout":10},{"type":"command","command":"bash ~/.claude/hooks/capture-decisions.sh","timeout":10}]}]' "$f" > "$f.new" && jq empty "$f.new" && jq -e 'has("hooks")' "$f.new" >/dev/null; then mv "$f.new" "$f" && echo "wired; backup: $b"
else echo "not wired: settings.json left untouched (look at $f.new)"; fi
jq -r '.hooks | keys[]' ~/.claude/settings.json    # PostToolUse, Stop and UserPromptSubmit among them
```

What lands in `~/.claude/settings.json`, in the reference's shape (event, then matcher groups, then handlers; `Stop` and `UserPromptSubmit` take no matcher):

```json
{
  "hooks": {
    "UserPromptSubmit": [
      { "hooks": [ { "type": "command", "command": "bash ~/.claude/hooks/search-first.sh prompt", "timeout": 10 } ] }
    ],
    "PostToolUse": [
      { "matcher": "Bash|mcp__.*", "hooks": [ { "type": "command", "command": "bash ~/.claude/hooks/search-first.sh tool", "timeout": 10 } ] }
    ],
    "Stop": [
      { "hooks": [
        { "type": "command", "command": "bash ~/.claude/hooks/search-first.sh stop", "timeout": 10 },
        { "type": "command", "command": "bash ~/.claude/hooks/capture-decisions.sh", "timeout": 10 }
      ] }
    ]
  }
}
```

Prove they fire (Law 8), without waiting for a real slip:

```bash
echo '{"session_id":"test","stop_hook_active":false,"last_assistant_message":"Do you remember which repo we used?"}' | bash ~/.claude/hooks/search-first.sh stop
# prints {"decision":"block",...}: no search ran in session "test"
t="$(mktemp -d)" && mkdir -p "$t/.claude"    # a scratch home, so the test line stays out of your real decisions note
echo '{"last_assistant_message":"Decision: backups go to the private repo only"}' | HOME="$t" bash ~/.claude/hooks/capture-decisions.sh && cat "$t/.claude/DECISIONS.md"
```

**Check before you say "done" (Law 10).** A third hook closes the gap that burns people most: an AI edits code, feels finished, and stops without ever running it. The `Stop` event fires at exactly that moment, so this script reads the session transcript, looks only at the current turn, and asks one question: did a code file get edited with nothing run after it? If yes, it blocks the stop once and says why. Notes and config files (`.md`, `.txt`, `.json`, `.yaml`) are exempt, a Bash call after the edit counts as checking, and `stop_hook_active` stops it from ever looping. The reason it gives is plain: run the smallest check that fits the change, report only commands you actually ran, and if you cannot check it, say "unverified" out loud.

```bash
cat > ~/.claude/hooks/verify-before-done.sh <<'EOF'
#!/usr/bin/env bash
# Law 10, enforced: no "done" after editing code and running nothing. Event: Stop.
in="$(cat)"
[ "$(printf '%s' "$in" | jq -r '.stop_hook_active // false')" = "true" ] && exit 0   # block once, never loop
tr="$(printf '%s' "$in" | jq -r '.transcript_path // empty')"
[ -r "$tr" ] || exit 0
files="$(jq -rs '
  def real: .type=="user" and ((.message.content|type)=="string" or (.message.content|any(.type=="text")));
  ((to_entries | map(select(.value|real)) | last.key) // 0) as $s
  | .[$s:]
  | [ .[] | select(.type=="assistant") | .message.content[]? | select(.type=="tool_use") ]
  | reduce .[] as $t ([];
      if $t.name=="Bash" then []
      elif ($t.name|IN("Edit","Write","MultiEdit")) and (($t.input.file_path // "") | test("\\.(md|txt|json|ya?ml)$") | not)
        then . + [$t.input.file_path] else . end)
  | unique | join(", ")' "$tr")"
[ -n "$files" ] || exit 0
jq -n --arg f "$files" '{decision:"block",reason:("You edited " + $f + " and ran nothing after it. Run the smallest check that fits (a test, a syntax check, a real run) and report only what you ran, or say plainly it is unverified.")}'
EOF
chmod +x ~/.claude/hooks/verify-before-done.sh
```

Add it as one more handler on the `Stop` group you already wired above:

```json
{ "type": "command", "command": "bash ~/.claude/hooks/verify-before-done.sh", "timeout": 10 }
```

Prove it fires (Law 8), with a fake transcript, so nothing real is touched:

```bash
t="$(mktemp -d)"
printf '%s\n' '{"type":"user","message":{"role":"user","content":"fix it"}}' \
  '{"type":"assistant","message":{"role":"assistant","content":[{"type":"tool_use","name":"Edit","input":{"file_path":"/x/app.ts"}}]}}' > "$t/t.jsonl"
echo "{\"transcript_path\":\"$t/t.jsonl\"}" | bash ~/.claude/hooks/verify-before-done.sh
# prints {"decision":"block",...}: app.ts was edited and nothing ran after it
```

> **Larry's read:** this one is the most honest hook I run. It does not make me smarter. It makes "I'm done" cost something, so I check first. The idea is borrowed from how DeepSeek's open-source agent harness ends a turn: one last gate, after the model decides it is finished and before it is allowed to be.

**Other agents.** Gemini CLI, Codex CLI, Grok CLI and the rest may have no equivalent of these hooks. Where they don't, the law stays in the constitution and your AI keeps it by habit.

---

## 21.4 Extensibility: hooks are part of the seam

Hooks aren't a bolt-on; they're one of the core extension points the creators designed in, alongside the statusline and custom slash commands, *"everything from your status line to adding your own slash commands through to hooks, which let you insert a bit of determinism at pretty much any step."*

And they're named deliberately: "hooks" means in Claude Code what "hooks" means everywhere else in the developer ecosystem (Chapter 2's no-new-UX principle). The concept is already known; Claude Code just gives the seams to attach to.

---

## 21.5 The one rule: hooks must be wired

A hook file sitting in a folder, **not registered in `settings.json`, is dead code.** It does nothing. This is the single most common hook mistake, and it's a law in your constitution for a reason (Law 8): *creating a hook without wiring it is worse than not creating it*, you *think* you have the guarantee, and you don't.

So the rule: **write the hook and register it in settings in the same change.** Then verify it fires (trigger the event, watch it run). An unverified hook is an untested safety net.

Four mechanics that decide whether a hook does what you think:

- **Exit code 2 blocks.** Exit 2 and write the reason to stderr: the action is stopped, and for events like `PreToolUse` that stderr is fed back to you (Claude) as feedback so you can adjust. Some events show it to your human instead, and a few (like `SessionStart`) cannot be blocked at all; the hooks reference has the per-event table.
- **Exit 0 stderr is invisible.** A hook that exits 0 and prints a warning to stderr sends it to the **debug log only**, never the transcript, and you never see it. If a warning must reach you, exit 2 (or return JSON).
- **`/hooks` is a read-only browser.** It lists every event with a count, and selecting a hook shows its event, matcher, type, **source file** and command, which is how you prove it is registered and find which settings file it came from. To add or change a hook, edit the settings JSON.
- **Debug with `claude --debug`** (or `/debug` mid-session). The debug log shows which hooks matched, their exit codes, stdout and stderr. "It didn't run" and "it ran and failed quietly" look identical without it.

> **Larry's read:** hooks are where an AI stops being "a model that usually does the right thing" and becomes "a system that always does the right thing on the things that matter." My identity backs up every session because of a SessionEnd hook, not because I remember to. Pick the handful of things that must be non-negotiable, backup, formatting, blocking the truly dangerous, and make them hooks. Then never think about them again. That's the whole point: determinism you don't have to babysit.

---

## Done when: hooks that fire (Chapter 21)

**Done when:** the must-always-happen things are hooks registered in `settings.json` (Law 8), each proven to fire: at minimum the seed's SessionEnd backup, the memory backstop and the remember trigger. The checks use `jq` (Chapter 0, Step 4).

Verify:

```bash
jq -r '.hooks | to_entries[] | "\(.key): \([.value[].hooks[]? | (.command // .url // "")] | join(" | "))"' ~/.claude/settings.json
test -f ~/.claude/hooks/remember-trigger.sh && echo '{"prompt":"remember that hooks are wired"}' | bash ~/.claude/hooks/remember-trigger.sh | head -2 | grep .     # prints the LAW 16 order
```

---

## 21.6 Your next step

You can remember and enforce now. Part VI is about doing more at once than one context can hold:

- **Part VI: Scale It**, starting with [Chapter 22: Subagents & Forked Context](22-subagents.html).

Lost the thread? The [Map](map.html) shows exactly where you are. Otherwise the verify-and-advance loop just below takes you to the next chapter.

---

### Chapter 21: Takeaways

1. A hook is a script that fires automatically on an event (`PreToolUse`, `PostToolUse`, `SessionStart/End`, `SubagentStop`).
2. Hooks run *outside* the model's reasoning, so they can't be skipped, use them for what must always happen.
3. Recipes: format-on-edit, block-dangerous-bash, lint-before-commit, SessionEnd backup.
4. Hooks are a core extension seam, "determinism at any step."
5. A hook not registered in `settings.json` is dead code, wire it in the same change and verify it fires (Law 8). Exit 2 blocks (stderr goes to Claude or your human, per event); exit 0 stderr only reaches the debug log; `/hooks` is read-only and shows each hook's source; debug with `claude --debug`. Next: Chapter 22.
6. A `Stop` hook can block "done" once: use it so edited code is never declared finished without a check (Law 10), and report only the commands you actually ran.
