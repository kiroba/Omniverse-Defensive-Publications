# Defensive Publication No. 6 — Plaza-Brawler Endless Mode: Wave Escalation, Item Pickups, Boss Waves, Two-Player Co-op, and the Projectile Special Combo

**Author:** Kiro (Hactik Games Studios)
**Date of publication:** December 5, 2026
**Purpose:** This document is published deliberately, in enabling detail, to establish prior art. The mechanisms described below are dedicated to the public as prior art so that they remain available to all implementers and cannot later be claimed exclusively by any party. This publication is not a patent application and asserts no exclusive rights.

The subject is a wave mode ("Endless") for a mobile fighting game ("Plaza-Brawler"), specified December 5, 2026 (spec v0.5). The mode reuses the base game's existing 1v1 combat, fighters, moves, arenas, and fixed button layout. The novelty, if any, lies in the combination of the mechanisms below, not in any single one of them in isolation. A separate 1v1 continuous mode ("Survive", an endless ladder of best-of-3 stages built in PR #49) is a different mode and stays different; Endless does not replace Survive, and the two modes do not share rules beyond the base 1v1 combat.

---

## 1. Waves and scaling: one more fighter, then rising strength

- Wave 1: 1 opponent on screen. Wave 2: 2 opponents. Wave 3 onward: 3 opponents — 3 is the max on screen.
- A wave is cleared when all of its opponents are beaten. The next wave then begins.
- After wave 3, the opponent count stays at 3, but opponent health and damage keep rising each wave. The fighter mix varies too.
- The exact per-wave health/damage step is a tuning value — no number was ruled. Start small and tweak as we go.
- Wave opponents are drawn from the 12 playable signs, varied across waves — not the same fighter repeated wave after wave.
- Fighter variations in the mode are wanted if they can be had — what kind of variations (looks, stats, moves) is not specified yet; open.

## 2. Items — the intro to item use

- Endless is where items first appear in a fight. Four items, all ruled:

| Item | Effect |
|---|---|
| Small heart | Small health boost |
| Big heart | Huge health boost |
| Fist | Moderate power increase |
| Shield | Moderate defense increase / less health damage taken |

- Hearts give their health boost on pickup.
- Items spawn on two triggers: every 30 seconds, and every 5th opponent. Start there and tweak as we go.
- Effect magnitudes are qualitative only — small / huge / moderate. No numbers were ruled; numbers are tuning values.
- **Fluidity (ruled Dec 5, 2026):** items stay fluid, not predictable, so fighters make balancing choices. (a) Which item spawns is not a fixed rotation — it varies. (b) Fist and shield durations vary too — how long they last is not fixed. How durations vary (e.g. random length per pickup) is still open, as is how a player picks an item up (walk-over, tap, or button — not ruled). This supersedes an earlier ruling that fist/shield last until the wave ends.

## 3. Boss waves

- A boss wave comes every 10th wave: wave 10, wave 20, wave 30, and so on.
- Ophiuchus is the original first boss. Ophiuchus is not in the regular wave rotation — he is the 13th sign, boss-only, not playable.
- Ophiuchus can spawn minions: smaller versions of the fighters, up to 3 of them.
- Boss plus up to 3 minions breaks the 3-opponent max on purpose — the boss wave is the exception to §1.
- Open: whether later boss waves repeat Ophiuchus or introduce other bosses. Only the first boss is ruled.

## 4. Two-player co-op on separate battlefields

- Both Endless and Survive expand to 2P, on the same co-op model: each player fights on their own battlefield, like the 2v2 linked duels — two phones linked, each player seeing their own fight foreground.
- **Endless 2P:** both players fight Endless on their own battlefields.
- **Survive 2P:** each player fights their own 1v1 ladder battlefield.
- If one player goes down, the other keeps fighting alone. The run ends only when both players are down.
- Solo rules are unchanged: 1P Endless ends when the player goes down; 1P Survive ends on one loss.
- Phones (Android): 2P is two phones linked. Local multi-controller play on one Android device is not assumed possible. Desktop: multiple controllers can attach, so local multi-controller co-op is possible there. Desktop is the exception, not the phone route.
- Open: wave sync between the two battlefields in Endless 2P — whether both players advance waves together or independently. Not ruled.

## 5. Run flow and end conditions

- Endless has no final win. A run goes until the player is down (1P) or both players are down (2P).
- Wave clear → next wave, with the scaling in §1.
- Open: whether player health refills (partly or fully) between waves — not ruled. Open: best-wave persistence (proposal: persist best wave the way Survive persists its best run — not ruled). Open: rewards for waves cleared — not ruled. Open: title-screen placement (proposal: an Endless tile like the Survive tile — not ruled).

## 6. Projectile special combo (new mechanic, game-wide)

- A projectile special attack triggered by a direction plus LP + HP + LK. This is the first special combo in the game.
- Input as ruled: a sequence — direction, then LP, then HP, then LK, in that order. Timing: 1 second between button presses — a starting value, try it and tweak.
- Every fighter gets it.
- It costs 25% of the special meter. It does moderate damage (qualitative, no number ruled).
- Each fighter has a different direction to produce the projectile — the required direction differs per fighter and is assigned randomly, fixed per fighter. The actual direction assignment per fighter is open, to be set at build.
- Distinct from the existing directional specials (special button + direction, Nov 16 design) and from the normal attack-string combos (e.g. LP·LP·HP) — this one is a special that costs meter and fires a projectile.
- Scope as ruled: game-wide — the combo lives in every mode, not Endless-only.

---

*End of Defensive Publication No. 6.*
