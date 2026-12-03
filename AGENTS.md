# Plane ShootEmUp - Antigravity Agent Instructions

You are working on **Plane ShootEmUp**, a high-octane 3D arcade Shoot 'Em Up built with **Unity 6 (6000.3.22f1)**, URP, and the new Input System.

## Project Quick Facts
- **Unity Project Path**: `F:\Unity\Projects\Plane ShootEmUp`
- **Unity Version**: `6000.3.22f1` (Universal Render Pipeline)
- **Input System**: `com.unity.inputsystem` (version 1.20.0)
- **Git Repo**: `https://github.com/xunbreakablex/Plane-Shoot-Em-Up-Game.git`
- **MCP Server**: Unity MCP (`unityMCP` package `com.coplaydev.unity-mcp` + `mcpforunityserver`)

## Key Directives
1. **Genre**: Stage-based classic Shmup (WW1/WW2 planes, Darius-style mechanical bosses, wave patterns, powerups, bombs). **Never introduce Vampire Survivors / horde roguelite or rail space shooter mechanics.**
2. **Flight Model**: Agile Battlefront 2 style arcade flight feel (Mouse pitch/yaw, W/S throttle, A/D & Shift/Ctrl strafe, Space shoot). Fast pitch in both directions.
3. **Aircraft Registry**: Defined in `Assets/Scripts/Loadout/AircraftCatalog.cs` (9 presets).
4. **Bosses**: Mechanical / mythic procedural beasts (`BossBrain.cs`, `BossBuilder.cs`).
5. **Testing**: Protect `PlayerPrefs` before running bots or playmode tests. Test cheats are in `GameCheats.cs` via Atomic Console (press `` ` `` or F1).
6. **Skills Available**: Use `unity-mcp` skill (`.agents/skills/unity-mcp` or global) for interacting with the Unity Editor via MCP tools.
