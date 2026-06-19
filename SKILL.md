---
name: threejs-browser-games
description: "Build interactive Three.js browser games and 3D web apps — multi-room worlds, stock tickers, chat bots, arcade scenes. Uses Vite + Three.js + vanilla JS."
platforms: [macos, linux, windows]
---

# Three.js Browser Games & 3D Web Apps

Build interactive 3D experiences that run in the browser — from multi-room worlds to arcade games to data visualizations.

## Quick Start

```bash
mkdir my-3d-app && cd my-3d-app
npm init -y
npm install three
npm install -D vite
```

### Project Structure

```
my-3d-app/
├── index.html          # Self-contained HTML with inline styles
├── vite.config.js
├── src/
│   ├── main.js         # Scene, camera, renderer, controls, animate loop
│   ├── rooms/          # Each room/scene as a module
│   │   ├── lobby.js
│   │   ├── office.js
│   │   └── game.js
│   └── utils/          # Shared utilities
│       ├── chat.js
│       └── ticker.js
└── dist/               # Build output (deploy this)
```

### Core Architecture Pattern

Each room exports `{ group, update }`:

```javascript
// rooms/myroom.js
import * as THREE from "three";

export function createMyRoom(scene) {
  const group = new THREE.Group();
  group.name = "myroom";

  // Build geometry...
  scene.add(group);

  function update(dt, t) {
    // Animate per frame (dt = delta time, t = elapsed)
  }

  return { group, update };
}
```

Main loop switches rooms by toggling `group.visible`:

```javascript
const rooms = {
  lobby: createLobby(scene),
  office: createOffice(scene),
};

function switchRoom(name) {
  Object.entries(rooms).forEach(([key, room]) => {
    room.group.visible = key === name;
  });
  currentRoom = name;
}

// In animate loop:
rooms[currentRoom]?.update?.(dt, t);
renderer.render(scene, camera);
```

## Lighting Setup (production quality)

```javascript
// Ambient
scene.add(new THREE.AmbientLight(0x404060, 0.4));

// Directional with shadows
const dirLight = new THREE.DirectionalLight(0xffeedd, 1.2);
dirLight.position.set(10, 15, 10);
dirLight.castShadow = true;
dirLight.shadow.mapSize.set(2048, 2048);
scene.add(dirLight);

// Per-room point lights
const pLight = new THREE.PointLight(0xfff5e0, 0.8, 15);
pLight.position.set(x, 9, z);
group.add(pLight);

// Neon glow effect
const neonMat = new THREE.MeshStandardMaterial({
  color: 0xff00ff, emissive: 0xff00ff, emissiveIntensity: 2
});
```

## Renderer Settings

```javascript
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.2;
```

## UI Overlay Patterns

All UI is HTML/CSS overlaid on the canvas (not Three.js UI objects):

- **HUD** — Fixed top-left: title + subtitle
- **Room selector** — Fixed bottom center: button group
- **Chat panel** — Fixed right side: message list + input
- **Stock ticker** — Fixed top: CSS animation scroll
- **Minimap** — Fixed top-right: 2D canvas drawing scene overview

## Vite Build & Deploy

```bash
# Build
node node_modules/vite/bin/vite.js build

# Deploy dist/ to any static host
# Netlify, Vercel, GitHub Pages, or your own server
```

## Optional: AAA Game Skills

For professional game production, integrate [majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills):

| Skill | Purpose |
|-------|---------|
| `threejs-game-director` | End-to-end orchestrator |
| `threejs-gameplay-systems` | Game loop, entities, input, collision, physics |
| `threejs-aaa-graphics-builder` | AAA visuals — materials, VFX, post-processing |
| `threejs-game-ui-designer` | HUD, menus, touch controls, responsive layout |
| `threejs-debug-profiler` | Debug + performance profiling |
| `threejs-qa-release` | QA verification + production build |

## Compatible With

Any AI coding agent that supports skill files:
- Codex CLI (`~/.codex/skills/`)
- Claude Code (`.claude/commands/`)
- KOPI O Agent (`~/.kopi/skills/`)
- Generic SKILL.md format
