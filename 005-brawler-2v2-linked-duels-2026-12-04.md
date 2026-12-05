# Defensive Publication No. 5 — Plaza-Brawler 2v2 Linked Duels: One Match, Two Simultaneous Duels, Mirrored Views, and QR Pairing

**Author:** Kiro (Hactik Games Studios)
**Date of publication:** December 4, 2026
**Purpose:** This document is published deliberately, in enabling detail, to establish prior art. The mechanisms described below are dedicated to the public as prior art so that they remain available to all implementers and cannot later be claimed exclusively by any party. This publication is not a patent application and asserts no exclusive rights.

The subject is a four-fighter player-versus-player mode ("2v2 Quick Fight") for a mobile fighting game ("Plaza-Brawler"), specified December 4, 2026 (spec v0.2). The mode reuses the base game's existing 1v1 combat, fighters, moves, arenas, and fixed button layout. The novelty, if any, lies in the combination of the mechanisms below, not in any single one of them in isolation. A full four-way free-for-all brawl is a separate, later design and is not described here as a built mechanism.

---

## 1. Linked duels: one match, two simultaneous fights

- Four real fighters enter one match, split into **two duels running simultaneously in the same arena**: Duel A and Duel B, started together by a single shared 3-2-1 countdown on one shared match clock.
- Inside each duel, nothing changes: same moves, damage, health, round timer, and controls as existing 1v1. The mode adds only the team layer.
- A duel ends when one fighter's health reaches zero, or the timer ends (higher health percentage wins that duel).
- Apart from the 2v1 Finish (§4), there is **no cross-duel damage, healing, buffs, or interference**. While both duels are live, duels affect each other only through the team result and the pressure of being watched.
- Team scoring (ruled Dec 4, 2026): the team with more duel wins; a tie is decided by total remaining health percentage. If both measures tie, the match is a draw — no winner, rematch offered first.

## 2. Foreground and background rings on one phone screen

- Each player's screen shows both duels at once: their own duel **foreground**, full-size in front (~65% of the play area), and their partner's duel **background**, live on a raised back ring (~35% of the play area), smaller and slightly softened so it never confuses the player's own fight.
- The background fight is live, not a replay, video loop, or decoration — its health bars and outcome are real. The player can tell in under one second of looking whether the partner is winning, even, losing, or done.
- The rings are separated by a low step/rope line and a slight drop in brightness and saturation on the back ring. No blur so heavy the background fight can't be followed. Background fighters, effects, and health bars never draw over foreground fighters or controls.
- A partner status strip carries one line only, e.g. "Partner winning" / "Partner down" / "Partner won their duel". When a background fighter drops below 25% health, their nameplate pulses once.
- The top HUD carries the timer centre, the player's team left, the enemy team right, and a small partner-health pip. The existing fixed button layout does not move, resize, or gain buttons.
- The foreground/background distinction must not rely on colour alone — size, position, brightness, and nameplates carry it as well.

## 3. Mirrored views: one match, two viewpoints

- The server/host holds **one match with four fighters and two duels**. Each client renders that same match from its own viewpoint. Pairings are fixed at match start and never shuffle mid-match: Duel A is always Player 1 vs. Player 3, Duel B always Player 2 vs. Player 4.
- On a player's phone, their own duel is foreground and their partner's is background. On the partner's phone it flips — their fight is foreground, the first player's is background. One match, two viewpoints.
- A builder must not build two separate matches and stitch them together. One match state, two duel states, four clients, two render viewpoints.
- Every client receives both duels' state. Foreground state is rendered in full; background state is rendered simplified: same models but reduced effects — no screen shake, no hit-flash fullscreen effects, muted hit sounds or none, smaller particles.

## 4. The 2v1 Finish setting: the only 2v1 in the game

- There is a setting that enables a 2v1 after a loss in 2v2. That is the only time a 2v1 happens. Not mid-duel, not as a tag-in, not in 1v1 Quick Fight. (Ruled Dec 4, 2026.)
- "2v1 Finish", an ON/OFF toggle on the 2v2 mode-select screen, **OFF by default**. It is a match setting, not a personal advantage: matchmaking groups only players who chose the same value; the value is locked once the team-confirm screen shows it and is never switched mid-match.
- The trigger — the only time: one duel has ended with a loss (a fighter beaten by knockout, or lost on the timer decision). It can never trigger while both duels are still being fought. If both duels end at the same moment, no live duel is left to join, so no 2v1 starts.
- What happens: the winner of the finished duel keeps the health they ended with — **no heal, no reset** — and moves into their partner's ring. A banner announces it ("2v1 — [fighter name] joins the fight!"), the joining fighter spawns at the edge of that ring, and that duel is now 2 against 1 on one ring, fought with normal combat and the same shared match timer.
- Camera on the join: for the joining player and the lone fighter, the view reframes to that single ring, full-size. The finished ring is done and leaves the play view. The partner already in that duel keeps fighting without interruption.
- The beaten fighter stays beaten: spectates the 2v1; cannot re-enter, be revived, or be healed in any way.
- The 2v1 decides the match: if the lone fighter is beaten, the pair's team wins; if the lone fighter beats both, or the timer ends with the lone fighter ahead on total remaining health percentage, the lone fighter's team wins.
- When the setting is OFF and a player's duel ends first, that player spectates their partner's duel full-screen until it ends and cannot join it.
- The rule is the same when a slot is a bot: a winning bot can join as the second fighter, and a bot can be the lone fighter. The BOT tag stays visible.

## 5. Match flow

- Home/Plaza: tap Quick Fight. Mode select: pick 1v1 (existing) or 2v2 Four-Fighter. Default highlight is the last mode played. The 2v1 Finish toggle sits on this same screen. 2v2 is a separate Quick Fight option — 1v1 stays untouched (ruled Dec 4, 2026).
- Matchmaking: looks for 1 partner + 2 opponents (target: match found in under 30 seconds; bot fill rules in §7 if it cannot). Players are matched only with players who picked the same 2v1 Finish value.
- Team confirm: all four names and fighters on one screen for 3 seconds, with a clear badge — "2v1 Finish: ON" or "2v1 Finish: OFF". No ready-up tap required. The setting cannot be changed after this screen.
- Fighter pick: the player picks their fighter (the partner's pick shows live with a check mark when locked). 15-second pick timer, then random/last-used fill.
- Load-in: both duels spawn together; a single shared 3-2-1 countdown starts both duels at the same instant.
- Match end: team result screen — both duel results, team result, XP/rewards as in the base game (no new currency for this mode).
- Next: three big taps — Rematch (same teams, if all stay), Quick Fight Again, Leave. Rematch needs all four to stay; if anyone leaves, fill or return to matchmaking.
- Solo queue is the normal case: the player queues alone and is given a partner. A player may also invite one friend as partner before queueing (party of 2 only). Parties of 3 or 4 are out of scope.

## 6. Networking and sync

- The mode stays inside the existing stack and networking approach. One match, two duel states, four player slots (P1–P4) with team and duel assignment. Authority reuses the existing 1v1 PvP authority model — no second authority model is invented.
- Foreground sync runs at the full 1v1 update rate. Background sync runs at a reduced rate (e.g. half rate plus interpolation) if the fight still reads smoothly.
- One shared match clock — both duels start and time out together. The server/host result is final for both duels; clients show the same team result.
- Lag in the background duel is more tolerable than in the foreground duel. When bandwidth is tight, the foreground wins. If background state stalls for more than 2 seconds, a subtle "reconnecting" icon shows on the back ring only — never blocking the foreground fight.
- If frame rate drops, the background degrades first — fewer particles, lower animation rate, simpler shadows. Foreground controls and responsiveness are never degraded.
- **The match rides the OmniNetwork.** PC and remote players join over the internet under the same mesh and the same sync; the Omni Node relay is the join path when players are not on the same LAN (§8). Nearby players use the local ladder; remote players ride the internet.

## 7. Disconnects, bots, and empty lobbies

- Partner disconnects: a bot takes over the partner's fighter in place, same health. Status strip: "Partner replaced by bot". The match continues.
- Opponent disconnects: same — bot takeover in that duel. No instant win.
- The player disconnects: rejoin within 30 seconds restores their fighter (a bot held it meanwhile). After 30 seconds, the match counts as their loss.
- Not enough humans: after 20 seconds searching, empty slots are filled with bots so Quick Fight starts. Bot slots are shown honestly with a BOT tag.
- Leaving mid-match counts as a loss for that fighter's duel; a bot takes over that fighter.
- Bot difficulty for fill slots matches the base game's existing bot/AI difficulty for Quick Fight. No separate bot tuning for this mode.

## 8. QR pairing: host a match, scan to join

- The walk-up way to start a PvP match with the people in front of you: one player hosts, the game shows a QR code, the challenger points their phone at it and is in. No friend codes to type, no searching a lobby list, no waiting on matchmaking. It follows the same pattern as the Omni Node "Pair a device" flow: a QR code first, with a short 6-digit code as the fallback when a scan is not possible.
- **What the QR code carries — a match reference, nothing secret:** Match ID (the ID of the one hosted match/lobby the host just created; random, single-match, worthless once the match ends or expires), Host ID (the host's public player/host identifier, so the joiner or the relay can look up where that match lives), Mode (1v1 or 2v2 Quick Fight, so the joining game opens the right lobby; the 2v1 Finish setting state travels with the lobby and is shown to the joiner before the fight), and Expiry (a short lifetime, recommended 5 minutes; an expired code joins nothing — the host shows a fresh one).
- **Hard rule — no secrets in the QR:** the QR code never carries a password, account token, login, payment detail, or any other secret — only the match reference above. Anyone who photographs the code can try to join that one lobby before it expires, and that is all they can do with it. The host can cancel the lobby and kill the code at any time.
- **How the join reaches the host:** (1) Same network first — if the joiner's phone can reach the host on the same local network, the join connects directly to the host on the LAN. (2) Omni Node relay when not on the same network — if a direct LAN connection is not possible, the join goes through the Omni Node relay, which looks the host up by the match reference in the QR code. Either way the player sees the same thing: scan, a brief "Joining [host name]'s match…", then the lobby. The game does not make the player choose a route, and a failed direct attempt falls through to the relay on its own before it shows an error.
- **Host and join flow:** Host taps PvP/Quick Fight, then Host a Match, picks the mode (and sets the 2v1 Finish toggle for 2v2 before the QR code is shown). The host screen shows one large QR code with its 6-digit code printed under it. The challenger taps Join by QR and points the camera at the host's screen; the code is read and the challenger is placed in the lobby. One QR code serves the whole lobby until it expires or the host cancels. The host never needs a separate code per player. If the lobby is already full, a later scan is told plainly — "This match is full" — and offered normal Quick Fight instead.
- **6-digit code fallback:** every hosted match also has a 6-digit code, shown under the QR code. On the Join screen, "Enter 6-digit code instead" is always visible. Typing the code joins the same lobby as scanning would. Wrong or expired code: say so plainly ("That code does not match a live match" / "This code has expired — ask the host for a fresh one"), let the player try again, never lock them out for typos. Camera permission denied: do not dead-end the player — send them straight to 6-digit entry and explain, in one line, that the camera is only used for scanning match codes. If both the LAN route and the Omni Node relay fail, show "Could not reach the host" with Retry and Enter Code options. Do not spin forever.

## 9. Plaza spectators (ruled Dec 4, 2026)

- A 2v2 match is watchable as a live spectator event from the Plaza Arcade, where the Brawler lives: bystanders see the same mirrored-view rendering — one duel foreground, the other background — and watch the match play out in the shared space.

## 10. Future update — Tournament Mode (planned, not built)

- Planned only: players enter a bracket, win matches to advance round by round, and one player — or one 2v2 team — comes out as tournament champion. Single-elimination is the expected shape (win and advance, lose and you are out). Bracket size, seeding, and any second-chance format are undecided.
- Formats to decide: whether tournaments run as 1v1, 2v2, or both; whether the 2v1 Finish setting is allowed, required, or banned in tournament matches; whether QR pairing is how players join their bracket matches at an in-person event.
- New screens it would need: tournament entry/lobby, a live bracket screen, round-by-round match flow, spectating other bracket matches, and a champion result screen. It gets its own spec — and its own decisions — before any work starts.

---

*End of Defensive Publication No. 5.*
