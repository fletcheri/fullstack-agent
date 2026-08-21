# Mac setup — Cursor-brain Jarvis stack

This fork lives at [fletcheri/fullstack-agent](https://github.com/fletcheri/fullstack-agent) (`cursor-brain` branch). Voice brain: [fletcheri/backtalk](https://github.com/fletcheri/backtalk) (`cursor-brain`). Memory / face / hands stay Jared’s upstream repos.

## One-time on your MacBook

```bash
# 1) Cursor API key (dashboard → API keys)
export CURSOR_API_KEY="..."
echo 'export CURSOR_API_KEY="..."' >> ~/.zshrc

# 2) Optional: Cursor Agent CLI
curl https://cursor.com/install -fsS | bash
# ensure ~/.local/bin is on PATH

# 3) Clone agent home
mkdir -p ~/my-agent && cd ~/my-agent
git clone -b cursor-brain https://github.com/fletcheri/fullstack-agent
cd fullstack-agent

# 4) Guided install (typed Cursor session in this folder)
agent "set me up"
# or open ~/my-agent/fullstack-agent in the Cursor app and say: set me up
```

The installer reads `AGENTS.md` → `fullstack-agent-cursor.md`, clones pieces beside this repo, wires configs, and leaves Desktop shortcuts.

## After install

| Shortcut | What it does |
|----------|----------------|
| Talk to Max (or your name) | Voice + face (`start.sh voice`) |
| Chat with … | Typed `agent` / Cursor in the home folder |
| Update … | `update.sh` |

Push-to-talk default key is **Home** (change in `backtalk/backtalk.json`).

## Identity

Default recommendation for this fork: **Max** — copy `templates/max-AGENTS.md` into the agent home as `AGENTS.md` during setup (or let the wizard do it).

Hermes Max on falcon can stay as-is; this Mac stack is separate.

## Requirements reminder

- Mic + speakers (first voice run downloads ~1 GB of local STT/TTS models)
- Obsidian for browsing the memory vault (wizard can install)
- `CURSOR_API_KEY` must be visible to Desktop `.command` launchers (export in `~/.zshrc`)
