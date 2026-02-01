# CLAUDE.md

## Project Overview

**Commander: Joint Assault** is a browser-based tactical simulation game with a retro CRT terminal aesthetic. The entire codebase is AI-generated (OpenAI Codex and Google Gemini). Current version: 3.2.1.

## Repository Structure

```
Commander_ Joint Assault- version3.0.html      # Legacy version
Commander_ Joint Assault- version3.1.html      # Legacy version
Commander_ Joint Assault- version3.2.html      # Legacy version
Commander_ Joint Assault- version3.2.1.html    # Latest — primary development file
LICENSE                                         # AGPL-3.0
README.md                                       # Bilingual (EN/CN) documentation
```

The project is **entirely self-contained** — each HTML file includes all HTML, CSS, and JavaScript with zero external dependencies. There is no build system, no package manager, no test framework, and no configuration files.

## Technology Stack

- HTML5 / CSS3 / Vanilla JavaScript (ES6+ classes)
- Canvas API for rendering
- Web Audio API for procedural sound synthesis
- localStorage (key: `CMD_LAND_AIR_V32`) for persisting settings

## Code Architecture (v3.2.1, ~4135 lines)

Key classes in the single HTML file:

| Class | Purpose |
|-------|---------|
| `Game` | Core engine: game loop, rendering, state management |
| `Tank` | Ground unit logic and rendering |
| `Jet` | Air unit logic and rendering |
| `JetAI` | AI behavior for jet units |
| `AIController` | Opponent AI (A* pathfinding, flanking, retreat) |
| `Bullet` / `AirBullet` | Projectile types |
| `HomingMissile` / `AAMissile` / `Bomb` | Advanced weapons |
| `Particle` / `Shockwave` / `Smoke` | Visual effects |

Entry point: `initiateLaunchSequence()` → `startGame()`.

## Development Workflow

1. **Edit** the latest HTML file (`version3.2.1.html`) directly.
2. **Test** by opening the file in a modern browser — no build step required.
3. **Version** by copying the file with an incremented version number for major changes.

## Conventions

- All code lives in a single HTML file (inline `<style>` and `<script>` blocks).
- No external libraries or CDN links — everything is self-contained.
- UI text is bilingual (English and Chinese).
- CSS uses a CRT/terminal visual theme with custom properties.
- Game state and settings are saved to localStorage.
- The README is maintained in both English and Chinese.

## Things to Watch Out For

- Files have spaces in their names — always quote paths.
- There are no tests; verify changes manually in the browser.
- The game uses `requestAnimationFrame` for its main loop — changes to timing or rendering affect gameplay directly.
- Audio is synthesized at runtime via Web Audio API; browser autoplay policies may apply.
