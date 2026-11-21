---
name: verify-jelly-island
description: The formal-verification decision and checks for Jelly Island, the 3D jelly-ocean showcase. Use before reporting a change here done, and if it ever stores user data or adds login, money or sync.
---

# verify-jelly-island

- Scripts: "test": "node --test tests/*.test.js" "smoke": "node scripts/smoke-test.mjs" 
- Simulation tests: `tests/sim.test.js` (decay, no explosive heights), `tests/containment.test.js`. Visual changes need screenshots and a recording (agent-config `rules/verification.md`).

## Formal verification

No formal target (judged 2026-11-21): a showcase with no user state. Waves, springs, props and camera live in memory and are rebuilt on load (`src/main.js`, `src/sim/waveGrid.js`); the only stored value is a cosmetic colour theme (`src/theme.js`). A break is a visual glitch, which screenshots catch, not lost work, access or money.

```formal-coverage
{"none": "3D showcase with in-memory simulation only; the one stored value is a cosmetic theme: no saved work, login, money or concurrency", "checked": "1c593cf"}
```
