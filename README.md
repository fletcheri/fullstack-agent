# fullstack-agent (Cursor brain fork)

Fork of [jaredrhod/fullstack-agent](https://github.com/jaredrhod/fullstack-agent) for **Mac**, with **Cursor** as the brain instead of Claude Code.

**Runs on:** Cursor (API key + local agent). Assembles memory, voice, face, and optional hands — same idea as Jared’s Jarvis stack.

[![Tour video](https://img.youtube.com/vi/FiOTrxq9ckM/maxresdefault.jpg)](https://www.youtube.com/watch?v=FiOTrxq9ckM)

Upstream tour still shows the product shape. This fork swaps the installer and voice brain to Cursor.

## What you get

| Piece | Source |
|-------|--------|
| Mind | [jaredrhod/ai-memory-vault](https://github.com/jaredrhod/ai-memory-vault) |
| Mouth | [fletcheri/backtalk](https://github.com/fletcheri/backtalk) `cursor-brain` (Cursor SDK) |
| Face | [jaredrhod/ai-visualizer](https://github.com/jaredrhod/ai-visualizer) |
| Hands (optional) | [jaredrhod/barehands](https://github.com/jaredrhod/barehands) |

Default personality seed: **Max** (`templates/max-AGENTS.md`).

## Mac install

Follow **[MAC-SETUP.md](./MAC-SETUP.md)**. Short version:

```bash
export CURSOR_API_KEY="..."
mkdir -p ~/my-agent && cd ~/my-agent
git clone -b cursor-brain https://github.com/fletcheri/fullstack-agent
cd fullstack-agent
agent "set me up"
```

## After setup

Desktop shortcuts: **Chat**, **Talk**, **Update** (and barehands if installed). Or from the agent home:

```bash
./fullstack-agent/start.sh voice
```

## Upstream / license

Installer UX and sibling tools are Jared Rhodenizer’s (AGPL-3.0). This fork’s Cursor wiring and Max template are maintained under the same license. Prefer contributing voice/brain fixes to `fletcheri/backtalk`; leave memory/face/hands improvements upstream when possible.
