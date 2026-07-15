# WWArialAssault

A Roblox aerial-combat game inspired by the Madagascar (2005) biplane-vs-balloons minigame.
Players spawn in a low-poly biplane on an aircraft-carrier deck / runway, take off, fly
(pitch / roll / yaw), fire machine guns with limited ammo, shoot balloons, and land to
rearm/refuel. Later: PvP dogfighting. Keyboard **and** gamepad.

- **Milestone 1 (current):** solo flight + balloons + ammo/refuel loop.
- **Milestone 2:** PvP dogfighting.
- **Milestone 3:** polish / art / sound / scoreboard.

## Where to start

Read [`docs/WWArialAssault-Windows-Handoff.md`](docs/WWArialAssault-Windows-Handoff.md) — it has
the full plan, the Windows/Roblox Studio setup, the project structure, and the TDD build order.

## Development

Roblox Studio is Windows/macOS only, so playtesting and integration tests run on Windows. The
pure-logic modules under `src/shared/` are headless-testable with `lune` and can be developed on
any OS. See the handoff doc for the two-tier testing strategy.

This repository is the sync point between machines — clone it on both Linux and Windows.
