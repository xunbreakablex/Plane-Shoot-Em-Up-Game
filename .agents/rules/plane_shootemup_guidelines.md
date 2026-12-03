# Plane ShootEmUp - Project Guidelines & Rules

## 1. Project Overview & Core Direction
- **Engine**: Unity 6 (6000.3.22f1), Universal Render Pipeline (URP), new Input System (`activeInputHandler: 1`).
- **Genre**: Classic arcade stage-based Shoot 'Em Up (Shmup) with WW1/WW2/fantasy aircraft and Darius/Star Fox-inspired mechanical bosses.
- **CRITICAL - Vampire Survivors Mechanics Forbidden**: Do NOT implement XP gems, automatic card picks, passive level-ups, or horde survival mechanics. The user explicitly tested and rejected this. Keep the pure shmup loop: hand-crafted enemy formations, bullet patterns, boss encounters, pickups (P/S/M/B/+), bomb (B), score multiplier, and combo counter.
- **CRITICAL - Space Rail Shooter Forbidden**: A linear rail space shooter prototype with meteor corridors was tested and rejected (kept only on the `uzay-prototipi` git branch). Do NOT propose or switch to space rail mechanics.

---

## 2. Flight Feel & Controls (Arcade Style)
- **Design Philosophy**: Fast, agile, arcade flight feel inspired by Star Wars Battlefront 2. Realism/physics-heavy stalls are disabled in default mode.
- **Default Control Scheme**: **MOUSE** (`PlaneController.ArcadeFlight`):
  - **Mouse**: Direct FPS-like pitch and yaw aiming with smooth damping (0.16s), automatic visual banking.
  - **W / S**: Throttle (Accelerate / Decelerate). W/S is NOT forward-back strafe by default.
  - **A / D**: Strafe Left / Right (slide with slight roll).
  - **Shift / Ctrl**: Strafe Up / Down (vertical slide without nose tilt).
  - **Space**: Primary weapon FIRE.
  - **Right-Click**: Camera Zoom (`aimZoom` 1.7x).
  - **Q / E**: Removed/unused in Mouse scheme.
- **Pitch Rate Targets**: Nose up and nose down must both be responsive and agile:
  - Glider: ~70°/s
  - WW1 Fighter: ~90°/s
  - WW2 Fighter: ~110°/s
  - Kartal (Heavy Jet): ~115°/s
  - Atmaca (Jet): ~125°/s
  - Shark (Baby Shark): ~140°/s
- **Speed**: Never reduce the cruise/boost speeds of aircraft. User previously requested faster speeds across all models.

---

## 3. Aircraft & Unlocks Architecture
- **Source of Truth**: `Assets/Scripts/Loadout/AircraftCatalog.cs` defines all aircraft, slot limits, HP multipliers, and unlock criteria.
- **Active Aircraft (9 presets)**:
  1. Glider / Planör (Unlocked by default)
  2. WW1 Fighter (Unlocked by default)
  3. WW2 Fighter (Unlocked by default)
  4. Atmaca / Hawk Jet (Stage 1 Mid-boss: Jet)
  5. Kartal / Heavy Jet (Stage 2 Mid-boss: Crab)
  6. Yavru Köpekbalığı / Baby Shark (Stage 1 End-boss: Shark)
  7. Uzay Jeti / Space Jet (Stage 4 Mid-boss: İblis / Demon)
  8. Roket / Rocket (Stage 5 Mid-boss: Melek / Angel)
  9. Hayalet / Stealth Wing (Model 8, Stealth preset)
- **Adding New Aircraft**:
  1. Add to `PlanePreset` enum in `PlaneController.cs`.
  2. Configure `DataOf` in `PlaneController.cs` (speed, turn rate, cruiseAoA, health).
  3. Configure `PlaneBuilder` mesh/dimension arrays.
  4. Add catalog entry in `AircraftCatalog.All`.
  5. Update `CreateAircraft.cs` (menu `Tools > Create New Aircraft`).
  6. Add prefab references to `CombatManager.modelPrefabs` and `HangarController.modelPrefabs`.

---

## 4. Test Hygiene & PlayerPrefs Protection
- **CRITICAL**: Running playmode or automated test bots modifies persistent user progress (`PlayerPrefs`):
  - Keys: `PlaneShootEmUp.Unlocks.v1`, `PlaneShootEmUp.Loadouts.v1`, `HighScore`, `Wins`, `Runs`, `HangarHelpSeen`.
- **Golden Rule**: BEFORE executing tests or automated runs, back up these keys. When testing concludes, restore user progress. Do NOT leave tests overwriting the player's legit high score or unlocking all bosses/planes irreversibly.
- **Background Playmode Note**: In background, Unity freezes frames unless stepped. Use `EditorApplication.isPaused = true` with update callback `EditorApplication.Step()`, or speed up with `Time.timeScale = 3-4`.

---

## 5. Development Tools & Release Stripping
- **Flags**: Test shortcuts and cheat bridges are guarded by `DevBuild.Enabled` (`#if UNITY_EDITOR || DEVELOPMENT_BUILD`):
  - **R**: Quick respawn (full HP + shield + 2s invulnerability).
  - **P**: Place on runway.
  - **1-8 / Tab**: Instant aircraft swap mid-combat.
- **Atomic Console**:
  - Test commands located in `Assets/Scripts/DevTools/GameCheats.cs`.
  - Console prefab in `Assets/Atomic Console/Resources/Atomic_Console.prefab`.
  - Key: Backtick (`` ` ``) or F1.
  - After adding/editing cheat commands, execute Unity menu: `Tools > Atomic Console > Generate Assembly`.
  - Cheat commands: `god`, `heal`, `power`, `bombs`, `scrap`, `stage <N>`, `skipstage`, `boss`, `killall`, `killboss`, `bosshp`, `unlockall`, `lockall`, `slots`, `info`.

---

## 6. Communication & Ambiguity Protocol
- When user requirements are ambiguous or have multiple viable architectural paths, present **2 to 4 concrete, actionable choices** with pros/cons before writing code.
- If the ambiguity does not affect the outcome or has a standard convention, proceed with the best practice and explicitly state the assumption.
