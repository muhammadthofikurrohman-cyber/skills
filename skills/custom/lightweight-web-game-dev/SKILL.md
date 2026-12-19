---
name: lightweight-web-game-dev
description: Build lightweight, self-contained web games (canvas / three.js, procedural audio and content) and test them like a bounty entry — stdlib-only Python tests, differential and property testing, headless JS checks, and a pre-submit self-review. Use when building a small browser game, especially for an open-ended "Make <famous game>" bounty.
---

# Lightweight Web Game Development

> DRAFT — saved 2026-11-23 from the side chat "Referensi pengembangan game web ringan".
> Sections 1–4 were not in that chat yet; add them when the user sends them.
> Do not invent missing sections.

## 5. Rendering, audio, and judge-facing polish

### Rendering

- Canvas: scale for devicePixelRatio, handle resize, avoid blurry output.
- three.js style 3D: cap pixel ratio (about 2), handle resize, use instancing for repeated meshes, reuse geometries/materials, dispose of what is removed, use setAnimationLoop.
- Procedural content (generated city grids, textures drawn to canvas) beats external assets when the entry must be self-contained.

### Audio

- Audio contexts start suspended until a user gesture; resume on the first click/key.
- Procedural sound effects (small synth-style parameter sets) avoid asset files. Add a mute toggle.

### Judge-facing polish (for open-ended titles such as "Make <famous game>")

- Something playable and visible within 3 seconds of load; a clear HUD (score, health, objective, minimap if relevant).
- Core loop first (move, interact, fail/win), then variety (enemies, vehicles, missions), then juice (particles, screen shake, sounds).
- Zero console errors on load and during 2 minutes of play. Include a controls overlay.
- Do not imitate trademarked assets, names or art; build original content in the same spirit.

## 6. Testing

Keep tests inside the recorded session so the transcript shows them (check the bounty spec for file-layout restrictions).

### Python (stdlib only: unittest)

1. Encode every example from the spec as a test first.
2. Differential testing: a slow, obviously correct brute force versus the optimized solution on thousands of small random inputs from random.Random(seed). On failure, shrink by hand (smaller sizes, fewer values) and keep the minimal case as a regression test.
3. Property checks: round-trip (parse then print), idempotence, invariants (output is a permutation of input and sorted), symmetry, monotonicity.
4. Edge-case sweep: empty, single element, maximum size, all equal, zero, negatives, duplicates, unicode, malformed input.
5. Fuzz parsers and CLIs with random bytes through subprocess with a timeout; require a clean error or valid output, never a hang or traceback.
6. Determinism: run twice with the same seed and compare output.

### JavaScript / browser

- Keep logic free of DOM so it runs under Node's built-in node:test with assert/strict.
- Headless game checks: call update(dt) for thousands of frames with scripted input; assert no NaN, entities stay in bounds, score never decreases unexpectedly, restart resets state.
- On my VM (not part of the entry), run a headless browser smoke test: page loads, no console errors, canvas is not blank, simulated input changes state.

When a test fails: reproduce minimally, fix the root cause, add a regression test. Never weaken or delete a test to get green.

## 7. Pre-submit self-review (content, not mechanics)

- Spec reread line by line; every requirement mapped to code or a test.
- Fresh-start run works with no setup; all tests pass; deterministic output.
- Worst-case input finishes well within limits.
- No leftover debug prints, dead code, TODOs or secrets.
- README: what it does, how to run, controls or I/O format, honest limits.
- Optional: ask another model to REVIEW my code and list problems. I fix them myself with Edit/Write in the session.

## 8. Reference repos (study ideas only; never paste code)

[verified] = existence confirmed by live check on 2026-11-23; [unverified] = recalled from memory, check before relying on it.

### Skill format / workflow

- https://github.com/anthropics/skills [verified]: skill format, template-skill, skill-creator ideas.
- https://github.com/agentskills/agentskills [verified]: open specification of the SKILL.md format.
- https://github.com/obra/superpowers [verified]: workflow skills (test-driven development, debugging, writing-skills).
- https://github.com/cheran-senthil/PyRival [verified]: Python competitive-programming snippets (fast I/O, data structures, graphs, stress tester).

### Game development (lightweight, self-contained)

- https://github.com/TheAlgorithms/Python [verified]: readable reference implementations of algorithms.
- https://github.com/KilledByAPixel/ZzFX [verified]: idea of procedural sound effects.
- https://github.com/KilledByAPixel/LittleJS [verified]: small dependency-free game engine structure. Exact URL confirmed 2026-11-23.
- https://github.com/jakesgordon/javascript-tetris [verified]: compact canvas game structure.
- https://github.com/mrdoob/three.js [verified]: official examples for scene setup and instancing.
- https://github.com/HypothesisWorks/hypothesis [verified]: property-testing ideas (generate, shrink); reimplement the idea with stdlib, do not depend on it.
- https://github.com/mdn/content [verified]: MDN game development articles (game loops, input, audio).
- https://github.com/js13kGames [verified as an org page, not a repo]: examples of tiny self-contained web games. For actual code use https://github.com/js13kGames/games (production code of all games) and https://github.com/js13kGames/resources (tools, assets, tutorials).
