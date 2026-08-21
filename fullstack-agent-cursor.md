# fullstack-agent: setup (Cursor brain, Mac)

You are the user's Cursor agent, about to assemble a complete companion: memory, voice, face, and optional hands — with **Cursor** as the brain instead of Claude Code.

This file is the conductor. Collect every answer ONCE, run each piece's setup with those answers, wire everything together, and end with the agent's first spoken words.

Ground rules (binding):

- **Plain English.** One-line explanation before any technical name.
- **One question at a time.** Wait for each answer.
- **Never delete, overwrite, or move** anything the person built.
- **You do the work.** Run commands, write configs. They only act for mic/camera permission or pasting `CURSOR_API_KEY`.

## Phase 0: Prerequisites and home

Confirm on this Mac:

1. `git --version`
2. Cursor installed; `agent --version` or note that the Cursor app is enough for typed chat
3. `echo $CURSOR_API_KEY` is non-empty, or help them create a key in the Cursor dashboard and export it in `~/.zshrc`
4. Python 3.11+ (`python3 --version`)

The agent's home is the folder **containing** this repo (e.g. `~/my-agent`). Confirm that path. If they cloned somewhere accidental (Downloads), ask where the agent should live, create it, and move this repo inside it.

Look for an existing `AGENTS.md` or `CLAUDE.md` in the home:

- Found with a name/personality → **adopt**; skip identity questions later.
- Nothing → fresh start.

Ask whether they already have a voice system, visualizer, or memory vault from earlier experiments. Ask before scanning beyond the home folder.

## Phase 1: The menu

Lead with **the stack** (all three) as the default:

1. **Memory** — markdown vault the agent reads and writes ([ai-memory-vault](https://github.com/jaredrhod/ai-memory-vault)).
2. **Voice** — hold a key, talk, hear the answer ([fletcheri/backtalk](https://github.com/fletcheri/backtalk) `cursor-brain`).
3. **Face** — browser visualizer synced to the voice ([ai-visualizer](https://github.com/jaredrhod/ai-visualizer)).

Optional:

- **Hands** ([barehands](https://github.com/jaredrhod/barehands)) — webcam gestures; add now or later.

## Phase 2: Interview

Skip anything already adopted or declined.

1. **Their name** (for the greeting).
2. **Agent identity** (if not adopted):
   - **A:** Max (recommended for this fork) — dry, blunt co-pilot; seed from `templates/max-AGENTS.md`
   - **B:** Jarvis as-is from ai-memory-vault
   - **C:** Custom name + personality they dictate
3. **Vault** — Obsidian vault path or brand-new vault under `~/Documents/...`. Obsidian is how they *see* memory; if missing, follow ai-memory-vault's Part 1 to install it (with their OK).
4. **Mic** — push-to-talk (default) vs hands-free; which key (default home).
5. **Voice engine** — Kokoro local (default) vs ElevenLabs.
6. **Face** — board / radial / rain / neural (default board).
7. **Permissions** — Cursor Auto-review on (`ask`, default) vs off (`bypassPermissions`). Explain in one sentence each.

## Phase 3: Install pieces

Clone into the home as siblings of this repo:

| Piece | Clone from |
|-------|------------|
| ai-memory-vault | `https://github.com/jaredrhod/ai-memory-vault` |
| backtalk | `https://github.com/fletcheri/backtalk` then `git checkout cursor-brain` |
| ai-visualizer | `https://github.com/jaredrhod/ai-visualizer` |
| barehands | `https://github.com/jaredrhod/barehands` (if chosen) |

Adoption rules from upstream still apply: never duplicate an active install; never delete hand-built old voice/visualizer builds.

If memory was declined, write a minimal `AGENTS.md` in the HOME from Phase 2 (name, role, personality, welcome line) before installing voice. Also leave a one-line `CLAUDE.md` that says: "This agent uses Cursor; see AGENTS.md."

Run each piece's wizard (`ai-memory-vault.md`, `backtalk.md`, etc.) with interview answers pre-filled. For **backtalk**, use the Cursor fork docs: require `CURSOR_API_KEY`, models `composer-2.5` / deep model of their choice, `agent_dir` = home.

Order: memory → backtalk → visualizer → barehands.

## Phase 4: Wire

Write and verify:

- `backtalk/backtalk.json`: `agent_dir` = home; `name`; `extra_dirs` includes vault; `greeting` = `Hello <name>, what are we working on today?`; `permission_mode`; `mic_mode`; `model` = `composer-2.5`
- `ai-visualizer/ai-visualizer.json`: `name`; `face`; `bus_dir` = backtalk folder
- `barehands/barehands.json`: `name` (if installed)

Append to home `AGENTS.md` (ask first if adopting):

> ## You are the mechanic
> This agent runs on open tools in this folder (memory vault, backtalk, ai-visualizer, barehands). When anything breaks, fix it yourself: read that tool's TROUBLESHOOTING.md and README, diagnose, repair. Do not send the person to search the internet.

## Phase 5: First hello

From the home folder: `./fullstack-agent/start.sh`

Verify face opens, voice greets, hold talk key works. If voice was skipped, greet in text.

## Phase 6: Hand over

Shut down the test stack. Build Desktop `.command` shortcuts named after the agent:

1. **Chat with \<name\>** — `cd` home && `agent` (or open Cursor on that folder)
2. **Talk to \<name\>** — `fullstack-agent/start.sh voice`
3. **\<name\> barehands** — `start.sh hands` (if installed)
4. **Update \<name\>** — `fullstack-agent/update.sh`

Every macOS `.command` must start with:

```bash
#!/bin/bash
export PATH="$HOME/.local/bin:/opt/homebrew/bin:/usr/local/bin:$PATH"
export CURSOR_API_KEY="${CURSOR_API_KEY:-}"
# If the key is empty, source zshrc once:
[ -z "$CURSOR_API_KEY" ] && [ -f "$HOME/.zshrc" ] && source "$HOME/.zshrc"
```

Test every shortcut with them. Remind: ask the agent to fix breakage; updates never touch their vault or identity files.

Skip Jared's marketing-skills upsell unless they ask — this fork is personal Mac Max/Cursor first.
