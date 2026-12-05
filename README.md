# Discord Game Badge Presence

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

Rich Presence and telemetry simulation scripts for Discord's beta profile badges: **Game Time (Dedicated)** and **Game Variety (Sampler)**.

| Game Time — Dedicated | Game Variety — Sampler |
| :---: | :---: |
| ![Discord Game Time Dedicated badge](assets/game-time-dedicated-anonymous.png) | ![Discord Game Variety Sampler badge](assets/game-variety-sampler-anonymous.png) |

> [!WARNING]
> **Educational & Research Use Only:** Modifying Discord client internals carries inherent risks. Use responsibly. Review [DISCLAIMER.md](DISCLAIMER.md).

---

## Badge Tiers & Targets

| Badge | Max Tier Target | Recommended Command |
| --- | --- | --- |
| **Game Variety (Sampler)** | **100+ Games** (Universalist / Mythic) | Run `multi-game-presence.js` |
| **Game Time (Dedicated)** | **5,000 Hours** (Max Badge Ceiling) | Run `game-time-presence.js` |

---

## Features

- **Game Variety (Sampler):** Fetches detectable games from Discord's official CDN list (`cdn.discordapp.com/detectables/games.json`).
- **Game Time (Dedicated):** Simulates local game presence and submits hourly playtime telemetry (1 game per hour, 1 hour per game).
- **Rich Presence Simulation:** Modifies Discord's local activity state to display a detectable game as currently being played.
- **Duplicate Prevention:** Tracks claimed game IDs in `localStorage` (`__multiGamePresence_claimed_ids`) so previously submitted games can be skipped.
- **Rate-Limit Handling:** Includes retry handling for HTTP 429 responses.
- **No Dependencies:** Pure JavaScript intended to run in the Discord Desktop console.
- **In-Memory Execution:** Does not intentionally write Discord tokens or credentials to disk.

### How the two scripts differ

Both scripts include local Rich Presence simulation and telemetry submission; the main difference is the submission strategy and timing:

- **`multi-game-presence.js`** claims a batch of games on load (default: 125 games × 1.5 hours) and rotates games every 23–38 minutes.
- **`game-time-presence.js`** spreads submissions out over time by claiming **one game per hour, with one hour assigned to each game**, and rotates the displayed game hourly.

**In short:** `game-time-presence.js` spreads submissions out over time, while `multi-game-presence.js` uses bulk claims. Displaying a game in Rich Presence does not, by itself, confirm that Discord has credited any playtime.

---

## Quick Start

1. Open Discord Desktop and press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>I</kbd> (or <kbd>Cmd</kbd> + <kbd>Option</kbd> + <kbd>I</kbd> on macOS) to open DevTools.

   > [!TIP]
   > If DevTools doesn't open on Discord Stable, enable it in `%appdata%/discord/settings.json` (`~/.config/discord/settings.json` on Linux) by adding `"DANGEROUS_ENABLE_DEVTOOLS_ONLY_ENABLE_IF_YOU_KNOW_WHAT_YOU_ARE_DOING": true`, or use Discord Canary / PTB / Vencord.

2. Go to the **Console** tab.
3. Paste the contents of either script and press <kbd>Enter</kbd>:

   - [`multi-game-presence.js`](multi-game-presence.js) — Handles game presence and Game Variety telemetry submissions.
   - [`game-time-presence.js`](game-time-presence.js) — Handles Game Time telemetry submissions.

*Run only one script at a time to prevent store conflicts.*

---

## Usage & Commands

### 1. Game Variety Badge (`multi-game-presence.js`)

```js
// Claim games (gameCount, hoursPerGame)
// Default on load: claims 125 unplayed games with 1.5 hours each
await window.__multiGamePresence.claim(125, 1.5);

// Spread hours across games (e.g., 35 games x 150 hours = 5,250 hours):
await window.__multiGamePresence.claim(35, 150);

// Advance Rich Presence to the next game in rotation:
window.__multiGamePresence.next();

// Inspect active game or stop:
window.__multiGamePresence.current;
window.__multiGamePresence.stop();
```

### 2. Game Time Badge (`game-time-presence.js`)

```js
// Starts automatically on load: simulates local presence and claims 1 game/hour (1h each)

// Advance Rich Presence to the next game in rotation:
window.__multiGamePresence.next();

// Inspect active game, claimed count, or reset claimed history:
window.__multiGamePresence.current;
window.__multiGamePresence.claimedCount;
window.__multiGamePresence.resetClaimed();

// Stop game time presence and restore store:
window.__multiGamePresence.stop();
```

---

## FAQ

### How long does it take for badges to update?

Badge updates may take time to appear. A successful HTTP response only means the request was accepted by the endpoint; it does **not** prove that Discord has credited the playtime or updated the badge. Actual processing times and eligibility rules are controlled by Discord and may change.

### Does this interact with Steam or game files?

No. These scripts do not launch games, modify Steam playtime, or interact with VAC. They operate within the Discord client.

### How do I stop and clean up?

Call `window.__multiGamePresence.stop()` to stop the running script and restore `RunningGameStore`.

Reloading Discord (<kbd>Ctrl</kbd> + <kbd>R</kbd>) clears in-memory changes and restores the client's local state.

---

## Disclaimer

This repository is an independent technical experiment and is not affiliated with, endorsed by, or sponsored by Discord, Valve, Steam, or Vencord. All trademarks belong to their respective owners. See [DISCLAIMER.md](DISCLAIMER.md) for full terms.

---

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).