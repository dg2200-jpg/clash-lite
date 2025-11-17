# Clash-lite — Minimal Clash Royale–style Prototype

A minimal prototype of a Clash Royale–like game using Phaser 3 + TypeScript. Features:
- 2-lane arena with two towers per side
- Card-based unit spawning with elixir cost and regen
- Basic units that move toward enemy towers, deal damage, and die
- Local single-player vs AI (no authoritative server yet)
- Simple client-server WebSocket skeleton (optional) for future online multiplayer

This is a starting point — extend cards, units, animations, audio, matchmaking, authoritative server, networking, replays, etc.

Getting started (dev)
1. Install:
   npm install

2. Run dev server:
   npm run dev

3. Build:
   npm run build

Project structure
- public/index.html — static entry
- src/ — TypeScript source
  - main.ts — Phaser boot
  - scenes/BootScene.ts, GameScene.ts
  - entities/Unit.ts, Tower.ts
  - cards/Card.ts, CardManager.ts
  - ui/HUD.ts
- server/ — optional simple WebSocket server skeleton

Notes
- Assets are generated shapes (no external images) so you can run straight away.
- To make multiplayer authoritative, create a Node server to run game simulation and exchange inputs; the server/ folder contains a tiny WebSocket skeleton to evolve.

License
MIT
