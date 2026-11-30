# Defensive Publication No. 2 — 9x9 Maze Engine Mechanics

**Author:** Kiro (Hactik Games Studios)
**Date of publication:** November 30, 2026
**Purpose:** This document is published deliberately, in enabling detail, to establish prior art. The mechanisms described below are dedicated to the public as prior art so that they remain available to all implementers and cannot later be claimed exclusively by any party. This publication is not a patent application and asserts no exclusive rights.

The subject is a maze-survival game engine ("9x9"), implemented as a zero-dependency pure-Dart package. The engine's novelty, if any, lies in the combination of the mechanisms below, not in any single one of them in isolation.

---

## 1. Master structure: concentric difficulty shells in a cubic maze

- The master structure is a cubic lattice of **13 rooms per side** (13 × 13 × 13 = 2,197 cells), of which a fresh random generation occupies **659 rooms (~30%)** in any one instance.
- Rooms are organized into **concentric difficulty shells** by Chebyshev distance from the center: outer shells are beginner level (S1–S2), the next shells intermediate (S3–S4), then veteran (S5–S6), hardening step by step toward the center.
- Each generated instance carries a **per-instance difficulty band** (e.g., Novice / Adept / Master / Ultimate) that parameterizes generation and tuning for that instance.
- A generated map is exported as a Tiled-compatible JSON document (object layers for rooms, doors, and placed items), so the same map drives a 2D tile renderer and a 3D renderer without regeneration.

## 2. Hidden timers embedded in the room architecture

- Every room carries a **hidden rotation timer**, re-rolled on expiry, with elapsed events recorded by the room engine. Timer ranges shorten with depth: outer shells 4–7 minutes, mid shells 2–4 minutes, deep shells 60–120 seconds, heart rooms 30–60 seconds (default match length 60 minutes).
- **No timer is displayed on any wall or in any HUD element.** Players discover how rooms rotate by reading the rooms' architecture itself; rotation timing is random within the band for that shell.
- Timer expiry changes no doors and no room positions — the rotation is a timing pressure on movement and planning, not a rearrangement of the map.

## 3. Heart: four rooms, one exit, three decoys, holdout escape

- The center holds **four heart rooms**. Exactly one of them contains the exit control; the other three are **decoys with quiet buttons** — pressing a decoy button silently rotates the four heart rooms.
- Escaping is a **holdout, not a touch**: a player must stay in the correct room until the exit opens. What opens it is a hidden control or other mechanic that **differs each run** (randomized per match) — that variance is the replayability engine.
- The match is **not over until all players have left or died** — no early end, no last-player cutoff.
- An escaped player may **re-enter to rescue others**, re-entering in a random room near the nearest unescaped player with all gear intact; a rescuer must hold the room through another opening, and dying on the return run **forfeits the escape**.
- **Secret rooms** start locked and unlock at the match midpoint (half of match length, parameterizable).

## 4. Keycard engine: scarcity by construction

- Doors crossing into a deeper difficulty band are **locked** and require a keycard of that band; same-band doors and all heart doors are never locked.
- The engine guarantees **exactly one keycard per locked door** of a band, placed in a room of that band or an outer one, never deeper and never in a heart room — so the maze always holds exactly enough cards and **no soft-lock is possible**.
- Keycards are **single-use**: scanning a locked door consumes the card on success. Scanning with the wrong band's card **fails without consuming** it. Keys are found in the world, never crafted.
- The engine exposes a reachability check (breadth-first search through currently open doors only) so the game can verify at any moment which rooms are reachable with the cards held.
- In a representative generated instance, 136 locked doors carried exactly 136 placed keycards, with zero asymmetric doors.

## 5. Experience system

- Experience is awarded per match, with factors including kills, survival time, friendly fire, friendly kills, creature kills, companion kills, escape returns, and escape failures — each weighted between −3 and +3 times a base rate, where **base rate = XP ÷ level** and **level is derived from cumulative game XP**.
- Survival time pays a flat **0.25 XP per second** survived, independent of the base-rate multiplier.
- Escape returns carry the highest positive weight (+3); a return run that ends in death forfeits the escape.

## 6. Exporter, player controller, and renderer

- The exporter serializes a generated maze to Tiled JSON, including locked-door state, keycard placements, secret-room flags, and the heart rooms, so the map is a data artifact independent of the runtime engine.
- A player controller moves a player through doors (including up/down doors between layers), picks up keycards, and reports telemetry events (keycard found, room escaped) through a stub seam the host game implements.
- A 3D renderer (flutter_scene-based) renders the same map data as a walkable 3D space, with rooms as volumes and doors as passages, from the same exported data as the 2D tile view.

---

*End of Defensive Publication No. 2.*
