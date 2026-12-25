# Game integrations (planned)

Game-specific optional hooks belong here only if supported by the game and approved for inclusion. Initial candidates: WoW Forever validation addon or test procedure, Skwirlert alert integration and independent PulseHaptics compatibility. Future native game/telemetry integrations must not compromise the receive-only firmware architecture. No external addons or game assets are bundled. See [integration design](../docs/GAME_INTEGRATION.md).

Future non-game connectors (desktop notifications, timers, calendar and supported applications) must remain opt-in and local where feasible; see [desktop and accessibility design](../docs/DESKTOP_ACCESSIBILITY.md).
