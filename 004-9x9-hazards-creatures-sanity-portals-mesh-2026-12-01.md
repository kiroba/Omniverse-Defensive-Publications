# Defensive Publication No. 4 — 9x9 Hazards, Creatures, Sanity, Portals, and Mesh Convergence

**Author:** Kiro (Hactik Games Studios)
**Date of publication:** December 1, 2026
**Purpose:** This document is published deliberately, in enabling detail, to establish prior art. The mechanisms described below are dedicated to the public as prior art so that they remain available to all implementers and cannot later be claimed exclusively by any party. This publication is not a patent application and asserts no exclusive rights.

The subject is the second bundle of systems for the maze-survival game engine ("9x9") whose master structure was published as Defensive Publication No. 2 (13 × 13 × 13 cubic lattice, concentric difficulty shells, hidden per-room timers, four heart rooms, keycard scarcity by construction). The novelty, if any, lies in the combination of the mechanisms below, not in any single one of them in isolation. All mechanisms below were ruled December 1, 2026, in the engine's slice-5 specifications.

---

## 1. Hazards and traps

- A hazard room carries exactly one hazard kind, rolled fresh every run, and the kind is **not shown** to the player — it is read from the room's architecture (spike pits in the floor, a glint across a doorway, a door that sits wrong in its frame). Room timers are hidden.
- The three kinds: **spikes** (pressure sensor, trigger stepping in, 15 HP), **laser** (motion sensor, trigger crossing it, 20 HP), **false door** (pressure sensor, disguised as a door, entering it hurts and the room does not change, 25 HP). Player health is 100 HP.
- Damage scales by difficulty band: Novice ×1, Adept ×1.25, Master ×1.5, Ultimate ×2 — a spike is 15 HP at Novice, 30 HP at Ultimate.
- **Hazards are not rearmed by themselves.** A fired hazard is spent for the match; the room stays a hazard room in its architecture but is inert until the Trap Master re-arms it (see §2).
- A false door's outcome is rolled per door at generation — fall in, crush, or cut in half — so no door is predictable.
- A hazard fires only when its sensor fires; a player who learns a room's sensor can cross it safely (stand still under a motion laser, step around the pressure plate). A probe can reveal the sensor without setting it off; a failed probe sets it off.
- Placed traps (trap kits): one kit = one trap; the trap travels with its room; liftable if unused; a fired trap is spent and cannot be lifted.

## 2. The Trap Master

- The Trap Master is a boss who **rearms hazards** and sometimes places new traps in places most players frequent. He is the answer to how the traps and false doors got there — they are his work.
- He is **the only enemy that learns all player behaviors** and plans accordingly to trap and kill each one. No other enemy learns — nightmares adapt per player; the Trap Master learns every player's behaviour and plans against each one.
- **He guards the portal gem** — kill him to access portals (see §5).

## 3. Creatures

### 3.1 Ecology: herders and hunters

- Outer-shell creatures are **herders** (move, pressure, process players — push them deeper, into hazard rooms, toward the Usher). Deep creatures are **hunters** (hunt and kill). If enough match time passes, some hunters migrate outward — danger expands outward rather than the map shrinking.
- A herder hit is never lethal on its own — a shove (displacement + small damage). A hunter hit is lethal intent, full damage, keeps coming.
- A herder drifts toward the nearest player, one room per hidden-timer expiry of its own room. A hunter moves toward the nearest player every tick.
- Bosses are huge, live in secret rooms players stumble upon; rooms unlock midway through the match; bosses wait inside; closer to the end they leave and start lurking. **One boss per level/band.** Bosses carry unique abilities other monsters don't have plus enhanced versions of shared abilities, and can spawn minions of certain deep creatures.
- Creatures are the 9x9's immune system, worse with depth. The 9x9 is a living, grown ecosystem; the heart is earth flesh (roots, bark, moss, soil), not animal flesh.

### 3.2 Transport chain: Usher, Pallbearer, Undertaker

- **Usher** grabs a player on entering its room and deposits them in a random room 1–2 shells deeper. No damage; the player keeps their gear. The Usher then goes dormant until its room's hidden timer expires.
- **Usher break-free:** a player can break an Usher grab by standing still. Breaking free **stuns the Usher for one hidden-timer cycle of his room**; he goes back to hiding to try again.
- **Pallbearer** (a second Usher variant): same grab, but deposits the player in a room adjacent to the Undertaker's room. The player is not told which room the Undertaker is in; they find out by reading the architecture.
- **Undertaker** portals the player into a room full of nightmares. It does not fight; it waits. If the player survives the nightmare room, they are spat out closer to the core: a random room one shell deeper than where they entered, in the deep where hunters actively hunt, are stronger, and take less damage.

### 3.3 Herder marks and sanity

- Herders can **mark** a player they take or lead away. A mark can inflict sanity loss — and **decreased sanity lets a player see things like portals**. Sanity is a new system; its scale, what a mark costs, the threshold at which portals become visible, recovery, and what else sanity affects are not ruled here.

### 3.4 Nightmares

- Nightmares behave differently for every user ever, adaptive, never the same first encounter twice, yet similar in kind and unique to each player.
- Nightmares are seeded by the player's identity (Halo / account id), never the match seed — the same player in a different run meets a nightmare assembled from the same seed: similar in kind, never the same first encounter twice.
- A nightmare is assembled from a shared trait pool of **8 traits**: familiarFace, stillness, counting, echo, heldBreath, habit, gaze, humming. A nightmare draws 2–3 traits.
- The match tracks player habits (which direction the player usually turns, whether they run or walk, whether they test rooms or barge in); the `habit` trait, when drawn, uses them.
- **Traits are learned only by surviving** — only if the user survives will they know.
- No item or ability counters a nightmare directly. The only counter is to break the habit it is tuned to.

### 3.5 Bosses by band

| Band | Boss | Unique ability |
|---|---|---|
| Beginner (S2) | **The Gardener** — root-mass that tends the outer shells, pruning players the way it prunes rooms | **Prune:** severs one of the player's carried items (not keycards) and plants it in the room as bait |
| Intermediate (S4) | **The Cartographer** — has walked every room and remembers the map the players cannot see | **Unmap:** for one hidden-timer cycle, the player's learned marks go dark (chalk marks unreadable) |
| Veteran (S6) | **The Undertaker's Twin** — the thing the Undertaker delivers players *from*, not to | **Wake:** wakes every Passenger in the maze at once (Passengers move only during room shifts; under Wake they move now) |

- Boss rooms are secret rooms, so a boss cannot be reached before the midpoint. Lurking: closer to the end of the match, the boss leaves its room and starts lurking — moving one room per tick toward the nearest player.

### 3.6 The mimic family

Seven variants, a family, not a single creature:

- **The Extra** — mimics a player's figure and behaviour (stands still, follows without really attacking, blends into a group), then bursts into its true form to strike. Tells: misleads the player (randomly away from anything useful, or toward enemies and traps); induces random panics — randomly shooting at things and running away (the panic signature depends on the player it mimics). Deep bands, rare. Friendly-fire twist: a mimic wearing your face means your own team might shoot you.
- **Fetch** — the more deadly version of the Extra. Disguise is perfect, moves are perfect; the only tell is how close it gets to you, in a creepy uncanny way — that closeness is the warning, and that is when it strikes. Takes a team of 2–3 to kill; always deep in the maze.
- **Changeling** — changes form frequently (companion, another player, another creature). Always stays a safe distance away: it lures, never closes. Does not attack. Successfully hunting and killing it drops valuable loot.
- **Doppelganger** — mimics a team if one is formed; if not, takes on the form of a player. Always travels in packs of 4. Very weak, low health — but fast, cunning, elusive. Sneaks up from different directions. Tell: uses items, but wrongly used.
- **The Double** — always takes on the form of a boss; not as strong as a real boss — a decoy for the real boss. True form is only ever seen in death. Full sequence: form 1 mimicking a boss; at 1/4 health lost runs and changes to another random boss (form 2); at 1/2 health lost melts into the group, pretends to be a player (form 3) — trick: brings in the Usher to take a real player away and swaps places with them; if the swap succeeds it is in the group and the player is gone deeper; if it fails, players spot it, it takes damage and runs, and the fight picks back up as the player who did the most damage (form 4); at 3/4 health lost takes the form of the player who did the most damage — personal, knows their moves. Health: one shared encounter bar, but fresh per stage — each stage gets its own new health bar, and each successive bar is smaller.
- **The Mannequin** — moves only when unobserved, freezes when looked at. Looks like you — only a mannequin version. Many, many, many of them. Always in a room or corridor, waiting for a player to see one. Seeing one instantly triggers horde mode: the player who sees one is targeted by all of them; if 2 or more players see one, they are all targets.
- **Samesies** — does the player's last game actions. Perfectly mimicking the player — it replays what that player did in their last game.
- **Counterplay:** hush-moss hides you a bit, not long, and not all creatures are affected by it; decoy figure (a hologram of a generic character) — bait is perfect, the mimic takes that form and becomes obvious; Compass of roots points at the mimic and shows the true mimic — the rarest and hardest to obtain of the three. Companion sensing is a stat check on the companion's senses, not automatic — sensing the wrongness is not guaranteed.

### 3.7 Grafts (abilities)

- Abilities are grafts — the ecosystem's own tissue, carried by a player, which is why the ecosystem smells it. Certain monsters attack certain players — those carrying certain abilities.
- **Only one ability per match; it must be found in the world to be unlocked.** Abilities must be obtained again every match — when a player leaves the labyrinth, the ability fades. Completing an ability's challenges while carrying it earns a **sigil**, a permanent mark; a sigil detects a nearby ability at roughly 4 rooms' range — except boss-room abilities, which sigils cannot detect. All abilities are equal in strength (flat, lateral).
- A second found graft cannot be taken, but can be led-to as a gift.
- A secret ability is randomly generated into a random boss room, randomly per round; it can be kept permanently and is not game-breaking — slight enhancements only.
- **Graft families (three families, three grafts each):**
  - **Sight** (help read the maze): *Farseeing* — chalk marks readable one room further away; *Keen Ear* — the room's hidden timer can be heard as a hum one room away; *Deep Read* — a tablet teaches two marks at once.
  - **Movement** (help move through the maze): *Soft Step* — steps do not trip pressure sensors the player has already probed; *Long Stride* — one extra room of movement per hidden-timer cycle; *Light Step* — moving does not raise room attention.
  - **Resistance** (help survive the maze): *Thick Skin* — the first hazard hit per match does half damage; *Deep Breath* — spore-cloud rooms do not damage the bearer; *Steady Heart* — panic passes twice as fast.
- **Graft smell by family:** Sight grafts draw the Extra (it mimics what you see; a player who sees further is a better model). Movement grafts draw the Threshold (a door-creature notices a player who slips through doors quietly). Resistance grafts draw hunters — the immune system attacks hardened tissue hardest. A grafted player is targeted first by hunters within 3 rooms.
- **Graft levels 1–3:** level is take-difficulty, not power — all grafts are equal in strength. A boss's graft level is set by its band — beginner boss carries level 3, intermediate level 2, veteran level 1. The lower the level, the harder it is both to steal and to kill for, so the deepest boss holds the hardest take. The secret ability sits outside the families and the levels.
- **Steal-vs-kill economy:** Clean kill — boss dies, graft is clean, listed abilities only; safe, less XP; no frenzy, nothing hunts the player. Steal (while the boss lives) — heightened abilities with negatives; the boss drops everything and actively hunts the thief; the graft makes the environment more hostile while the boss lives. If the thief escapes: effects are permanent for the rest of the match (environment stays increasingly hostile, accelerating) and the boss targets everybody, spamming minions until all players are dead or escaped. If others kill the boss, the frenzy ends but the stolen graft goes inert (heightened effects and negatives both switch off). Escaping with a stolen graft is worth more than the clean kill take. A theft alerts all bosses: combativeness rises, they guard their grafts harder, and they leave their spots early to hunt graft-thieves.
- **Heightened negatives:** a heightened graft carries all three — (1) it makes the bearer louder to every sensor; (2) it raises room attention twice as fast; (3) its challenge is harder — the sigil takes two completions instead of one.
- **Charged graft:** thief kills own boss → charged graft, 2× — but the charge also hits all enemy NPCs (the thief's own minions and hunters take the doubled effect too; the charge is not free). On exit the charge cools down. The kept graft has a visible aura and is the first trophy/prize a player can take out of the game and wear (cross-game, in the Plaza).

## 4. Items

- Two families: **use-items (gear)** and **learn-from items (lore)**. The 5-slot hotbar forces use-vs-learn choices. **Gear persists across matches while abilities fade.** Items left on a floor are slowly digested by the room.
- **Keycards take one of the 5 hotbar slots** — keycards + gear + lore compete for 5 slots, and planning is the point. A full hotbar means a card walked over stays on the floor.
- Load-in: a player's **first-ever run is naked**; after that, they choose per match whether to bring gear or go in naked.
- **Pruning tool: 3 clean cuts.** A cut removes one grown thing from the room (a remedy harvest, a light refill, a hazard's tendril, a graft's stem). Each cut raises the room's attention (a per-room counter: 0 at rest, +1 per cut). A spent tool (0 cuts left) is dead weight: it still takes a hotbar slot until dropped.
- **Remedies:** grown sap/poultice; one harvest per room per match; heals 25 of 100 HP, slow; nothing grows in the deep — no remedy spawns in veteran rooms (S5–S6) or the heart. Remedies grow only in beginner and intermediate rooms.
- **Light (glow-moss jar): fed by remedy sap** — one remedy dose refills the jar. Healing and seeing share one resource.
- **Chalk (marking tool): 6 marks per stick.** A mark is a short player-written note on the room. A mark stays on the room and travels with it through rotations. The mark is attached to the room object, not the cell.
- **Bait:** herders take it cleanly (a herder that finds bait eats it and leaves the player alone for the rest of that room's hidden-timer cycle); hunters only pause 2–3 seconds; bait is the only way to heal a companion.
- **Hush-moss:** hides you a bit, not long, and not all creatures are affected by it.
- **Decoy figure:** a hologram of a generic character, not a carved figure in the player's shape. Left in a room, it draws the Extra away from the player and makes hunters pause 2–3 seconds on arrival. Bait is perfect: the mimic takes the hologram's form and becomes obvious. 1 use.
- **Compass of roots:** it points at the mimic, showing the true mimic — and it is the rarest and hardest to obtain of the three counterplay items. It also leans toward the nearest room the player has already visited (a way back, not a way forward — it never points at the exit). 3 uses.
- **Tablets:** one tablet teaches one mark's meaning, permanently; reading = standing still and exposed; the tablet goes dark/spent once read. Learning is permanent — it survives the match and the player. Reading takes standing still; moving or taking damage interrupts the read (the tablet is not consumed — it can be read again). A read tablet is an empty stone; it still takes a hotbar slot until dropped.
- **Ancient-mark language: 12 marks, a dozen, learnable in a few runs.** The marks must be big enough to notice on a second pass through a room, but not on the first. Ancient markings translate into the organic tells of rooms and their changes. Every room carries a `markings` set, and every mark has a meaning the tablets teach. A player who has learned a mark reads its rooms' tells; a player who has not sees only decoration.
- **Remains:** a dead player's gear + wall marks + readable sigil; persist across matches where the player fell. Remains are the only items that do not digest and do not reset. **Remains persist by room shape, not by position:** the remains attach to the nearest room of the same shell and band in the new maze (the 9x9 remembers its dead approximately, not exactly).
- **Specimens:** creature parts (a Threshold hinge, a Passenger's still-hand, an Extra's wrong face). Study → the counter is learned permanently. A specimen can also be used as a detector — held up, it shivers when its creature is near (roughly 2 rooms). Studying takes the same stillness as reading a tablet.
- **Digestion:** items left on a floor are slowly digested by the room. Digestion is silent: no message, no trace. Dropped lore items digest like anything else — knowledge left on a floor rots. Remains do not digest. Dropping is deliberate: a player drops an item from a hotbar slot into the room they stand in. Dropped keycards are the generosity mechanic.

## 5. Portals

- A portal is not a teleporter and not a door. It is a place where the 9x9 has grown thin — a wound in the maze where two rooms that are not neighbours touch each other. **It is grown, not built** — the 9x9's own tissue, worn through by the facility's old tech pressing against it.
- **It is not chosen.** A player does not summon a portal, aim it, or pick a destination. A portal is found, like a keycard — it is there in the architecture, or it is not.
- **It is not safe.** The destination is a gamble — a safe room or a nightmare room, and the player does not know which before stepping through. Every portal use is a bargain with the maze.
- **It is not free.** Using a portal costs HP (10 HP; 15 HP at Ultimate, and the exit room's hazard, if any, is armed even if it was spent) **plus a portal gem** — the item the player has to find in the match. The gem is really rare, hard to find, and guarded by the Trap Master: kill him to access portals. The gem can also be found outside the Trap Master, but it is a very, very rare find.
- **It is not stable.** A portal pair is rolled fresh every run, and a portal that has been used goes dark — it does not stay open for the next player. The first player through gets the way out; the second finds a scar.
- A portal **bypasses a locked door** — that is its job. The portal's exit is past the locked door the entrance sits next to. The player who uses the portal skips the door entirely: no keycard spent, no scan.
- **Players cannot see portals initially.** Visibility depends on factors: if taken or led away and the herders can mark you, there is a chance your sanity might be inflicted. Decreases in sanity allow you to see things like portals. A portal is readable in the room's architecture only with light (the glow-moss jar shows tells darkness hides) or after the player has learned the portal mark from a tablet. Without light or the mark, the entrance looks like an ordinary wall.
- **The Master/Ultimate seed stays.** The seed guarantees the first door of a band is openable; portals cover the mid-band soft-locks — the player who missed a card three doors in, or spent the wrong card, or dropped one and watched it digest. The seed is the guarantee; the portal is the valve. Ultimate is the most difficult seed: the majority of rooms at max settings, all enemies on the level cranked to max settings.

## 6. Mesh convergence and solo matchmaking

- **Four modes: solo, duos, trios, 4-team survival.** In solo a player can work with other players to escape; cooperation carries over into every mode (allegiance is fluid, not mode-locked). Friendly fire is on.
- **Fluid allegiance:** there is no alliance mechanic in the engine — no team chat, no party lock, no betrayal flag. Allegiance is what players do: share a keycard, hold a door, mark a room, feed a companion. Friendly fire is on, so cooperation is a risk taken, not a mode granted.
- Difficulty is per run / per instance, not per player inside one dungeon. The band holds for the entire run and applies to everyone placed in that bracket.
- **Escape = staying in the correct room until the exit opens (a holdout).** What opens it is a hidden button or another mechanic, different each time (randomized per run). The match is not over until all players have left or died — no early end, no last-player cutoff.
- **Rescue wager:** an escaped player who returns wagers their escape — die on the return run and the escape is forfeited. Every escapee is offered the return; they re-enter in a random room near the nearest unescaped player, all gear intact.
- **Multiplayer is mesh as the host.** Host-driven or multihost-driven, it rides the mesh. Transport ladder: BLE → Wi-Fi Direct → same-LAN → hotspot → Bluetooth Classic → Wi-Fi Aware. A platform vendor's nearby-connections API is explicitly not the route. Mesh ports: :5005 mesh, UDP :9101 discovery.
- **Addendum (Dec 1, 2026): PC players connect over the internet — the OmniNetwork can ride the internet.** The mesh is not local-only: the same hostless-convergent match, the same snapshot-plus-event-log sync, also runs over internet transport for PC and other remote players. **Mobile edge players connect over the local mesh ladder — BLE, Wi-Fi Direct, same-LAN.** Nearby players use the local ladder; remote players ride the internet under the same mesh. **A mobile edge player beyond local radio range rides the internet like a PC player** — cellular or Wi-Fi internet carries the same mesh traffic, so distance does not cut a mobile player off from the match.
- **Hostless convergence is the authority model.** Every client runs the engines and they converge on the event log. The mesh is the host, whether the match is host-driven or multihost-driven — there is no separate host role to keep alive.
- **Fallbacks — the simple pair:** (1) **Catch-up:** a peer that drops and comes back takes the latest snapshot and replays only the log after it. (2) **Pause:** on a split (two groups converge separately) or a collapse (nobody can reach anybody directly), the match pauses until the mesh heals, and the longest log wins when it comes back. No merge, no relay.
- Hidden timers under convergence: the countdowns are never in the log — only the elapsed events (a timer fired in room X at time T). Every client derives the same hidden state from the same log, without ever seeing a countdown.
- The transport carries state, not logic. The engine exposes a serializable snapshot plus an event log; the transport moves them. The engine never imports a transport, never opens a socket, never knows how a packet arrived.
- What syncs: player positions, HP, escaped/alive (every tick); locked/open doors (on change); creature positions, HP, state (every tick); hazard armed/spent (on change); portal live/dark (on change); secret unlock (once, at the midpoint); graft/sigil state (on change); chalk marks (on change); remains (on change). What does **not** sync: room timers (remaining) — never; keycard placement — cards are found, not shared; each client learns them by walking over them. Carried counts sync.
- **Solo matchmaking hybrid:** solo instances start separate — traces only (chalk marks, remains). Crossing in real life (physical proximity via mesh) → the instances overlap and the other player appears as an **echo** — a fuzzy, warped Halo, limited assistance for v1. Staying together → **convergence:** a new seed is born, a new maze is made; both players' data floods in. Commit trigger: the players must be together for at least a minute. **Merge is subtractive:** items merge down from both instances; used or taken never reappears; hazards untriggered by either stay untriggered, triggered stay triggered — unless the Trap Master is present, who can re-arm them. Merging does not add — it only takes what's left from everything. Echoes become full Halos as the merge completes. Matched at the start → same seed, same maze from the beginning. Separation mid-merge: the merge completes with an 'incomplete' event stamp, merging ceases, and the original state (snapshotted before the merge) is used to recover after.

## 7. Experience

- Experience is awarded per match, with factors including kills, survival time, friendly fire, friendly kills, creature kills, companion kills, escape returns, and escape failures — each weighted between −3 and +3 times a base rate, where **base rate = XP ÷ level** and **level is derived from cumulative game XP**.
- Survival time pays a flat **0.25 XP per second** survived, independent of the base-rate multiplier.
- Creature kills pay +2 × base rate; companion kills cost −2 × base rate. Escape returns carry the highest positive weight (+3); a return run that ends in death forfeits the escape. Escaping with a stolen graft pays more than the clean kill take.

---

*End of Defensive Publication No. 4.*
