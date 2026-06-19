# 🎮 Three.js Browser Games — AI Agent Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)

Build interactive 3D browser games and web apps from a single SKILL.md file. Works with any AI coding agent.

## What It Does

Turns a prompt like *"Build me a 3D stock exchange lobby with a live ticker"* into a fully working Three.js app with:

- 🏗️ Multi-room architecture (lobby, office, game room, etc.)
- 💬 Chat bot overlay
- 📈 Live stock ticker
- 🗺️ Minimap
- 🎨 Production lighting (shadows, neon glow, ACES tonemapping)
- 📱 Responsive UI overlays

## Quick Use

**With Codex CLI:**
```bash
cp SKILL.md ~/.codex/skills/threejs-browser-games/SKILL.md
codex "Build a 3D arcade game room with Three.js"
```

**With Claude Code:**
```bash
cp SKILL.md .claude/commands/threejs-browser-games.md
claude "Build a 3D arcade game room"
```

**With any agent:** Just paste the SKILL.md content as context.

## What's Inside

- `SKILL.md` — The complete skill file (architecture patterns, lighting, renderer config, UI overlays, build/deploy)
- Works offline, no API keys needed
- Pure Three.js + Vite, no framework lock-in

## Examples Built With This

- Multi-room Three.js world (lobby + office + game + stock exchange)
- 528KB dist, 134KB gzip — deploy anywhere

## License

MIT
