# WWArialAssault — Windows Handoff & Build Plan

> **Purpose of this file:** Move this to your Windows machine, then open Claude Code there
> and say *"read WWArialAssault-Windows-Handoff.md and continue the plan."* It contains the
> full project plan **plus** the Windows-specific setup so you can do everything (write code,
> run headless logic tests, AND run Roblox Studio) in one environment.

---

## 0. TL;DR — What this project is

A **Roblox aerial-combat game** inspired by the Madagascar (2005) biplane-vs-balloons
minigame. Players spawn in a low-poly biplane on an aircraft-carrier deck / runway, take off,
fly (pitch / roll / yaw — straight-ahead, side-to-side, up/down), fire machine guns with
**limited ammo**, shoot **balloons**, and **land to rearm/refuel**. Later: PvP dogfighting.
**Keyboard AND gamepad.**

- **Milestone 1 (build now):** solo flight + balloons + ammo/refuel loop.
- **Milestone 2:** PvP dogfighting.
- **Milestone 3:** polish / art / sound / scoreboard.

Status as of this handoff: **planning complete, no code written yet.** The Linux `~/WWArialAssault`
folder is empty. Everything starts fresh on Windows.

---

## 1. Why we moved to Windows

Roblox Studio is **Windows/macOS only** — no native Linux build. The parts that make a plane
actually fly (physics, Instances, input, rendering, replication) run **only** inside Studio or a
real Roblox server. On Linux we could TDD the pure-logic "brain," but never playtest the plane.

On Windows, **one environment does everything**: writes Luau, runs the fast headless logic tests
(`lune`), builds the place (`rojo`), runs Studio + `run-in-roblox` integration tests, and lets you
manually playtest with keyboard + Xbox controller. Claude Code runs natively on Windows
(PowerShell / Windows Terminal, plus the VS Code extension).

---

## 2. Windows setup checklist (do this first, once)

1. **Install Claude Code on Windows** (if not already): follow the installer for Windows
   Terminal / PowerShell, or use the VS Code extension.
2. **Clone the synced repo** (this is the sync point between Linux and Windows):
   ```
   git clone git@github.com:Bradslavens/WWAerialAssault.git
   cd WWAerialAssault
   ```
   (Public repo. Use the HTTPS URL `https://github.com/Bradslavens/WWAerialAssault.git` if you
   haven't set up an SSH key on the Windows box.) Work happens inside this clone; `git pull`
   before you start and `git push` when you finish so both machines stay in sync.
3. **Install Roblox Studio** from https://create.roblox.com/ (sign in with your Roblox account).
4. **Install rokit** (the toolchain manager, successor to aftman/foreman):
   https://github.com/rojo-rbx/rokit — grab the Windows release, then `rokit self-install`.
   `rokit` pins and installs all the CLI tools below per-project from `rokit.toml`.
5. **Tools rokit will manage** (added to `rokit.toml` during scaffold — step 3 of build order):
   - `rojo` — filesystem ⇄ Studio sync; builds `.rbxl` / `.rbxlx`.
   - `lune` — standalone headless Luau runtime → **Tier-1 logic tests** (the TDD loop).
   - `run-in-roblox` — runs a TestEZ suite inside real Studio headlessly → **Tier-2**.
   - `wally` — Luau package manager (pulls in TestEZ).
   - `selene` + `stylua` — lint + format.
6. **Rojo Studio plugin:** install the Rojo plugin inside Studio (Plugins tab or `rojo plugin install`)
   so `rojo serve` can live-sync files into an open Studio session.
7. **(Recommended) VS Code extensions:** Rojo, Luau Language Server (`luau-lsp`), Selene, StyLua.
8. **Xbox controller** (or any XInput gamepad) available for the controller playtest pass.

> If Claude Code on Windows can run these CLIs, it can drive the whole loop. `run-in-roblox`
> specifically **requires Studio installed** (that's why we're on Windows).

---

## 3. Architecture principle (the whole reason TDD works here)

**Strict split** so the "brain" is testable headless and only the physical layer needs Studio:

- **Pure logic modules** — deterministic, take/return plain data (numbers, vectors, tables);
  **no `Instance`, no physics engine**. These are the TDD target (Tier-1, `lune`).
  Covers: flight-force math, ammo/reload state, health/damage, scoring, spawn selection,
  balloon-wave layout, landing/refuel gating.
- **Thin Roblox adapters** — Scripts that wire the modules to Instances, physics, input, camera.
  Verified via Tier-2 (`run-in-roblox` + TestEZ) and manual Studio playtest.

This even makes flight partly testable: the force/torque math is a tested pure module; the
physics engine merely *applies* the force.

---

## 4. Testing strategy (two tiers)

- **Tier 1 — headless, fast TDD loop:** pure-logic modules tested with **lune**. Runs anywhere
  (including still on Linux if you want). This is where red→green→refactor happens.
- **Tier 2 — integration:** **run-in-roblox** drives a real Studio to run a **TestEZ** suite
  against the actual DataModel. Windows-only.
- **Manual playtest** in Studio Play mode: flight feel, collisions, camera, controller.

---

## 5. Project structure (Rojo)

```
WWArialAssault/
  rokit.toml                 # tool versions
  wally.toml                 # Luau deps (TestEZ, etc.)
  selene.toml  stylua.toml
  default.project.json       # game place (no tests)
  tests.project.json         # place variant that also mounts tests for run-in-roblox
  src/
    shared/    -> ReplicatedStorage.Shared      # PURE LOGIC MODULES (TDD target)
      flight/FlightModel.luau
      ammo/AmmoState.luau
      combat/Ballistics.luau   combat/Health.luau
      spawn/SpawnSelection.luau
      balloons/BalloonWaves.luau
      landing/RefuelState.luau
      scoring/Score.luau
    server/    -> ServerScriptService.Server     # authoritative adapters
      PlaneService, GunService, BalloonService, RefuelService, ScoreService
    client/    -> StarterPlayer.StarterPlayerScripts.Client
      InputController (keyboard+gamepad), FlightController, CameraController, HUD
  tests/
    logic/                   # lune specs mirroring src/shared (*.spec.luau)
    integration/             # TestEZ specs run via run-in-roblox
  lune/
    run-logic-tests.luau     # discovers + runs tests/logic
  assets/                    # low-poly placeholder model notes
```

Rojo service mapping: `src/shared`→`ReplicatedStorage.Shared`,
`src/server`→`ServerScriptService.Server`, `src/client`→`StarterPlayerScripts.Client`.

---

## 6. Milestone 1 systems

Each system = a **pure logic module (TDD first)** + a **Roblox adapter (playtest)**.

1. **Spawn** — `SpawnSelection` picks a free spawn slot from a list (carrier deck / runway-end
   positions). Adapter clones the biplane model, positions it, assigns network ownership to the
   controlling player.
2. **Flight** — `FlightModel`: given velocity, orientation basis, throttle, and control inputs
   (pitch/roll/yaw −1..1) + dt → target force/torque (arcade model: lift ∝ speed, drag, gravity,
   thrust). Fully unit-testable. Adapter (`FlightController`, client) reads input, calls the model,
   applies via `VectorForce`/`LinearVelocity` + `AlignOrientation` on the plane assembly the client
   network-owns. Camera follows behind (`CameraController`).
3. **Input** — `InputController` maps **keyboard and gamepad** to one action set
   (pitch/roll/yaw/throttle/fire) via `UserInputService`/`ContextActionService`. Analog stick →
   continuous axes; keys → stepped axes.
4. **Guns + ammo** — `AmmoState`: rounds, fire-rate gate, `fire()`, `isEmpty()`, `refuel()`;
   `Ballistics`: raycast direction/lead + tracer params. TDD'd headless. `GunService` (server)
   validates ammo, raycasts, applies damage, replicates tracers.
5. **Balloons** — `BalloonWaves`: deterministic spawn positions/counts per wave (testable).
   `Health` (1 hit → pop). `BalloonService` spawns balloon Instances, handles hit → pop → `Score`.
6. **Refuel/rearm on landing** — `RefuelState`: given grounded + speed<threshold + elapsed time →
   returns refilled ammo (gating logic testable). `RefuelService` detects ground contact on
   carrier/runway and drives it.
7. **Scoring/HUD** — `Score` module (testable); client `HUD` shows ammo, score, speed, altitude.

---

## 7. Build order (TDD: red → green → refactor per module)

0. `git init`; scaffold repo + `rokit.toml` / `wally.toml` / rojo project files; wire
   `lune run lune/run-logic-tests.luau` and confirm an empty suite runs green.
1. **`AmmoState`** (simplest state machine) — establishes the TDD loop end-to-end.
2. `Score`, `Health`, `SpawnSelection`, `BalloonWaves`, `RefuelState` — pure logic, spec-first.
3. `Ballistics` + `FlightModel` math — spec-first (input vectors → expected outputs).
4. Server adapters (`PlaneService`, `GunService`, `BalloonService`, `RefuelService`,
   `ScoreService`) wiring modules to Instances; a placeholder low-poly plane, a carrier/runway
   baseplate, and balloon parts.
5. Client adapters (`InputController`, `FlightController`, `CameraController`, `HUD`).
6. Tier-2 TestEZ integration specs (services spawn a plane, ammo depletes, balloon pops, landing
   refuels).

---

## 8. Verification loop

- **Tier-1 (headless, every change):** `lune run lune/run-logic-tests.luau` — all logic specs
  green. This is the TDD loop.
- **Lint/format:** `selene src` and `stylua --check src`.
- **Build:** `rojo build default.project.json -o WWArialAssault.rbxl`.
- **Tier-2 (Studio):** `run-in-roblox --place WWArialAssault.rbxl --script
  tests/integration/run.server.luau` — TestEZ suite passes against a real DataModel.
- **Manual playtest (Studio Play):** spawn on carrier → take off → fly with **keyboard**, then
  re-verify with an **Xbox controller** → shoot balloons → empty the guns → land on
  carrier/runway → confirm refuel → take off again. Check camera in pitch/roll/yaw.

---

## 9. Roadmap beyond M1

- **M2 — PvP dogfighting:** multiple players, plane-vs-plane damage, respawn, harden network
  ownership / anti-cheat (server-authoritative hit validation).
- **M3 — Polish:** controller tuning, HUD/sounds, low-poly art pass, scoreboard/leaderstats.

---

## 10. Open follow-ups (not blocking)

- Provide/choose a low-poly biplane model, or start with a primitive-part placeholder.
- Decide carrier vs. runway (or both) for the M1 spawn/landing surface.
- Optional: set up a git remote so you can sync Linux ⇄ Windows if you ever switch back.

---

## 11. First thing to do on Windows

In your new project folder, tell Claude Code:

> "Read WWArialAssault-Windows-Handoff.md. Verify rokit/rojo/lune/run-in-roblox are installed,
>  then do build-order step 0 (scaffold + green empty test suite), then step 1 (`AmmoState` TDD)."

That reproduces exactly where we intended to start.
