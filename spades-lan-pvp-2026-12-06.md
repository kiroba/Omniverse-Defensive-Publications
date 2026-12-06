# Defensive Publication (ride-along section, unnumbered) — Spades LAN PvP: Host-Authoritative Spades over a Local Network, Hidden Hands, and Post-Game Seed Reveal for Verifiable Fairness

**Status: First published December 6, 2026, in the Omniverse Defensive Publications repository (GitHub) and on Zenodo. This is a defensive publication: prior art, not a patent application, asserting no exclusive rights.**
**Author:** Kiro (Hactik Games Studios)
**Date drafted:** December 6, 2026
**Ride-along note:** This section carries no number of its own. Per Kiro's ruling (Dec 5, 2026), it rides along inside another publication rather than getting its own number. No numbered host publication was pending when Kiro tapped publish-now on Dec 6, 2026, so it is published here as an unnumbered section file, taking no number.
**Purpose:** This document is prepared deliberately, in enabling detail, to establish prior art. The mechanisms described below are intended to be dedicated to the public as prior art so that they remain available to all implementers and cannot later be claimed exclusively by any party. This publication is not a patent application and asserts no exclusive rights.

The subject is a player-versus-player Spades mode over a local network ("Spades LAN PvP") for the Idle Plaza game, specified December 4, 2026 (Hark's spec, "Spades LAN PvP, Dec 4"), with its five open questions ruled December 5, 2026 (Kiro, one tap, 12:11 PM), and built under Kiro's build go of December 5, 2026, 12:49 PM (build only, no merge) as draft pull requests #20 and #21 on kiroba/Idle-Plaza. The mode reuses the bots-only Spades engine already on Idle-Plaza main (pure Dart, deterministic seeded deal, standard scoring to 500, nil, bags, -200 loss, HeuristicBot, move log, save/resume). The novelty, if any, lies in the combination of the mechanisms below, not in any single one of them in isolation.

---

## 1. Host-authoritative table: fixed seats and fixed partners

- One phone hosts a table and is authoritative: it alone runs the engine. Guests never run the engine and never hold game state beyond what the host sends them.
- Seats 0–3 have fixed partners: 0&2 vs 1&3. Pairings are fixed at the table and never shuffle mid-game.
- The host takes seat 0 by default. The host can move players between seats in the lobby, which is how partners get picked.
- When the host presses Start, empty seats are filled by HeuristicBot. That allows 1 human + 3 bots, 2 humans + 2 bots, mixed tables, and a full table of 4 humans.
- No player can join after Start.

## 2. Transport, identity, and join: port 5078, WebSocket, QR or code

- The game runs behind a SpadesTransport interface, so the transport can be replaced without touching the game. The first implementation is a dart:io WebSocket on the local network. The code stays in Idle Plaza until a second game needs a shared table kit (ruled Dec 5, 2026); the SpadesTransport boundary is already there for the move.
- Default port 5078, with fallbacks across 5078–5087. Brawler keeps 5077, so both can run on the same phone at once. The bound port is in the pairing payload.
- Each player has an Ed25519 key. The v1 key is a minimal Idle Plaza key: a 32-byte seed generated on first use and stored in the app's SQLite key-value store under `spades.identity.v1`, like the app's other local data — not in Android secure storage. It migrates to omni_identity_kit later; the code carries a TODO for that migration. (Ruled Dec 5, 2026: the kit is doc-only, no consumable package exists yet, so Spades does not block on it.)
- Join paths:
  - **QR:** the pairing payload carries the session id, host key, IP:port, and protocol version. The host key is pinned from the payload.
  - **6-digit code + address:** a 6-digit code plus the host's IP:port, for when a scan is not possible.
- Handshake: signed hello / challenge / ready, with domain-separated signatures, then join → welcome or reject. Any signature mismatch, wrong code, or protocol mismatch closes the connection with a plain-words reason. A wrong pinned key is refused, and a wrong or missing code is refused on a private table.
- Messages are versioned JSON (v:1), each with a sequence number. Guests send intents only: bid, play, ready, leave, ping. The host broadcasts lobby, state, hand summaries, game over, errors, and pongs; each player's hand goes to that player only. The host validates every intent with the engine. Out-of-turn, illegal, not-your-seat, or stale (sequence) intents are rejected with a refusal reason and change nothing.

## 3. Hidden hands and the post-game seed reveal (the distinctive piece)

- A guest never receives another player's cards. Per-seat state carries that player's own hand only; every state a guest receives is checked against the hand dealt to that seat.
- The deal seed and the full move log are never sent during a game. No frame before game over carries the seed, the record, or the moves (verified by test).
- After game_over, the host reveals the seed and the log, so any player can check the deal afterwards and verify a fair deal. (Ruled Dec 5, 2026: reveal after game_over — the game is finished, so the seed cannot be abused.)
- Limitation, stated plainly: there is no commit-reveal. During play, guests trust the host's shuffle; the post-game seed lets anyone check the deal afterwards, but it does not prove fairness while the game is running. There is also no screen in the app yet that shows the revealed seed and log — the reveal exists in the protocol only.
- This combination — hidden-hand enforcement during play plus a post-game seed reveal for verifiable fairness — is the piece this publication timestamps.

## 4. Bots, drops, and reconnects

- Bots act after about 600 ms, so play is readable on every phone.
- Guest drop: after a 30-second grace period, a bot takes the seat. If the same key reconnects during the game, the player gets the seat back at the next turn boundary. A guest that cannot reach the host after 3 reconnect tries is shown "Host left the table." even if the guest's own Wi-Fi was the problem; Try to rejoin stays available until game over.
- Host drop: the game ends for everyone with "Host left the table." — whether the host closes the table or vanishes without a goodbye. There is no host migration in v1 (ruled Dec 5, 2026); migration is a later version.
- Turn timer: off by default, optional per table (45 seconds, then the bot plays).
- Timings kept from the draft build: a 15-second limit to send join, a 1.2-second pause after each trick, an automatic next deal after 4 seconds, and a 5-second WebSocket ping. These were not in the spec; they need a phone test.
- Persistence: the host keeps the current table's log locally. Guests keep nothing during the game. Online games are not resumed after an app restart in v1.

## 5. The LAN table broadcast: signed listings on the local network only

- A host announces a signed TableListing on UDP 5079 every 2 seconds, on the local network only.
- Guests see the tables in "Tables on this Wi-Fi" and tap Join; the host key is pinned from the listing.
- The LAN-only list checks signatures and ignores older copies, oversized packets, and junk packets. A table is forgotten after 8 seconds of silence.
- The broadcast is local-network only. Joining from a heard listing works; if the list is empty on real Wi-Fi (for example, Android needing a multicast lock, or guest / AP-isolated Wi-Fi), the QR and code join paths are the fallback.

## 6. Lobby and table UI

- The Spades Lounge sheet offers Play vs Bots, Host a table, Join a table, and Tables on this Wi-Fi.
- The host lobby shows a QR (host key pinned), the code and IP:port, seats with team labels and Move buttons, a private-table switch, the 45-second turn timer (off by default), and Start. Guests wait in a lobby with "Sit here" for open seats.
- The online table reuses the existing table screen, driven by remote state: you at the bottom, a connection dot with words (Connected / Reconnecting… / Not connected), "Waiting for …", refused-move reasons, Leave, and "Host left the table." with Try to rejoin.
- Controls are big tap targets (52–56 dp) throughout. Portrait is supported.
- At game over, guests see the winner and Back to the Lounge.

## 7. Security posture in v1 — stated plainly, not softened

- **LAN frames are plaintext in v1.** There is no encryption in the transport. Anyone on the same local network can read the traffic, including a player's own hand on its way to that player. LAN table listings are also readable by anyone on the network. V1 LAN play must not be described as private or encrypted.
- **The join code is a convenience code, not a secret.** It is 6 digits taken from sha256(tableId). Anyone who can see or guess the table id can derive the code — and the table id is in the QR code and in every LAN listing. Do not rely on it for access control. A wrong code is refused even on an open table, and a missing code is refused on a private table.
- Both flags are stated in the draft pull request bodies, in code comments, in docs/SPADES.md, and in an in-app notice. Both are flagged for security review before any public or party use.
- The player key's seed lives in the app's SQLite key-value store, not in Android secure storage (see §2).

## 8. What was built and tested

- Draft pull request #20 (feat/spades-net → main, v5.8.0+580): the net layer in plain Dart (`lib/src/spades/net/`) — host-authoritative SpadesTableHost and SpadesTableGuest, fixed partners, host seat moves, bot fill at Start, per-seat state, nack on refused moves, 30-second drop grace with bot stand-in and reclaim, optional turn timer, seed and log revealed after game over, "Host left the table." handling, the minimal IdleStore Ed25519 key, and the SpadesSession.rules parameter. Android arm64 CI build: success.
- Draft pull request #21 (feat/spades-lobby → feat/spades-net, stacked, v5.9.0+590): the lobby, LAN broadcast, and UI — the Lounge sheet, host lobby, QR/code join, signed UDP 5079 announcements, the LAN-only table list, and the online table screen. Android arm64 CI build (workflow_dispatch, since a stacked PR gets no automatic run): success.
- Both pull requests are drafts: not marked ready, not merged. Nothing from this build goes into the December 6 party build: no version tag, no release.
- Tests: 91 of 91 pure-Dart tests pass in the sandbox (Dart 3.13.7, real loopback sockets) — 72 existing, 15 new in test/spades_net_test.dart, 4 new in test/spades_lan_discovery_test.dart. The net suite was re-run 5 times with no flakes. Covered: a full 4-player game over sockets to game over; each guest receiving only its own hand; the seed appearing only after game over; illegal and out-of-turn moves refused; wrong pinned key and wrong/missing code refused; drop → bot takeover → rejoin; host close and host vanish both ending with "Host left the table." on every guest; 1 human + 3 bots; UDP listing round trip with signature verification plus forged, tampered, replayed, and oversized datagrams; a join from a heard listing; port fallback; and a player key that persists in its slot.
- `dart format` is clean on the touched files, and `dart analyze` is clean on all pure-Dart files. The Flutter screens could not be analyzed in the sandbox (no Flutter SDK); the CI release build is their only compile check.

## 9. Viability call

- Defensive-publication-only, not patentable. Host-authoritative card play over a local network, fixed partner seats, bot fill for empty seats, and QR / 6-digit-code joining are all known patterns, and no single mechanism here is claimed as novel.
- What is worth timestamping is the combination in §3: hidden-hand enforcement during play (per-seat state, no other player's cards, no seed or move log during the game) together with the post-game seed reveal that lets players verify a fair deal afterwards. That combination is the prior art this section records.

## 10. Open items

- **No phone test at all.** Nothing in §8 has been tried on a phone. The full phone-test list (two-phone QR join, code join, LAN list on real Wi-Fi, private-table code checks, seat moves, a full game across phones, drop and rejoin over Wi-Fi, host leave, turn timer, portrait/landscape, and the Brawler-on-5077 plus Spades-on-5078 same-phone check) is untested.
- **Widget tests not run.** The 7 existing table-screen widget tests were not run after the table screen refactor (CI has no flutter test; the sandbox has no Flutter). Their expected texts and keys were kept on purpose; they are inferred to still pass, unknown until run.
- **No UI for the revealed seed and log.** Guests receive them after game over, but no screen shows them yet — the reveal is protocol-only.
- **No commit-reveal.** Guests trust the host's shuffle during play (§3).
- **LAN broadcast on real Wi-Fi.** The UDP broadcast may need a multicast lock on Android and may be blocked on guest or AP-isolated Wi-Fi (inferred, not verified). The QR and code join paths are the fallback.
- **Rejoin wording.** A guest that cannot reach the host after 3 reconnect tries sees "Host left the table." even when the guest's own Wi-Fi is the problem (inferred acceptable for v1).
- **Build timings untested on hardware.** The 15-second join limit, 1.2-second trick pause, 4-second auto next deal, and 5-second WebSocket ping (§4) were kept from the draft build and need a phone test.
- **Results posting is a later item, not built.** Posting a signed result after game_over is not part of this build.
- **Spec status.** The five open questions in the Dec 4 spec were ruled Dec 5, 2026 (§§1–2, §3); the spec itself was not re-issued as a final document. This draft follows the spec as ruled and as built in draft PRs #20 and #21.

---

*End of publication — Spades LAN PvP (ride-along section, unnumbered). First published December 6, 2026.*
