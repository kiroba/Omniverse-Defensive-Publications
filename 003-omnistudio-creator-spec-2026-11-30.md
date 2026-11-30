# Defensive Publication No. 3 — OmniStudio Creator: One Umbrella Pipeline, Universal Compiler, and the Item / Media-Asset Line

**Author:** Kiro (Hactik Games Studios)
**Date of publication:** November 30, 2026
**Purpose:** This document is published deliberately, in enabling detail, to establish prior art. The mechanisms described below are dedicated to the public as prior art so that they remain available to all implementers and cannot later be claimed exclusively by any party. This publication is not a patent application and asserts no exclusive rights.

The subject is a creator pipeline ("OmniStudio Creator") for producing games, media assets, and items for a shared mesh-distributed game universe ("the Omniverse"). The novelty, if any, lies in the combination of the mechanisms below, not in any single one of them in isolation. The umbrella specification (v0) was approved November 30, 2026; no implementation of the compiler or the items lane existed at the date of this publication.

---

## 1. One umbrella, one pipeline, lanes plug in

- A single pipeline serves every kind of thing a creator makes — games, media assets, items — through the same four stages: **Create** (make the thing in a desktop workbench), **Preview** (see it exactly as it will appear, before any editing surface or publish step), **Compile & Sign** (check the manifest, hash the contents, sign with the creator's key, write the package), and **Distribute** (the package propagates through a mesh, hash-anchored and content-addressable, deduped).
- The lanes differ in what the thing is and what rules it must pass — not in how it ships. There are no per-lane specifications and no job-specific compilers.

## 2. Universal compiler core, lane rules plug in

- One compiler core does the work identical for every lane: check the manifest, hash the contents, sign with the creator's key (Ed25519, enclave when one exists), write the package (`.omnimod`).
- Each lane supplies its own rule set to the core. An item checks its recipe and kind; a maze checks its config; a game checks its engine target. Only the validation differs; signing and packaging are never duplicated per lane.
- The compiler is pure Dart with zero engine imports, so it can travel with the mesh rather than being bound to one platform.

## 3. Items vs media assets — the line

- **An item is an owned, usable thing.** It is something a player has and does something with.
- **A media asset is a raw file an item can reference** — image, 3D model, audio file, video file, or GIF. It is the material underneath, not the thing itself.
- Item kinds are exactly three: **wearable** (worn by a character), **usable** (used, consumed, or triggered), and **placeable** (set down in a world).

## 4. Action is item-side and fixed; effect is setting-side and differs

- The **action** of an item is fixed and item-side: what you do with the item is scoped and limited, the same in every setting.
- The **effect** is setting-side and differs per game or setting, as that setting dictates. The setting does not change what you do with the item; it changes what happens when you do it.
- The item manifest therefore carries the item's identity, its kind, its action, and its asset references; effects live in per-setting bindings owned by the settings, not in the item. A setting that has not bound an effect for an item gets no effect from it.
- Worked example: a usable item whose action is smoking carries the same action everywhere, while its effect is calming a player during panic states in a survival setting, a focus bonus in a card setting, and a session notification in a shared-plaza setting.

## 5. Item manifest

- The manifest follows a template pattern (schema version, item id, version, title, description, author handle with Ed25519 public key and attestation badge, assets) and adds: `kind` (wearable / usable / placeable), a single fixed `action` per item in v0, hash-anchored media asset references, an optional `variant_recipe` (base item + seed + parameters — a variant is a recipe, generated on demand, never a stored asset unless a creator explicitly keeps it), and per-setting `effects` bindings.

## 6. Preview-first, validate-first

- Preview shows the thing exactly as it will appear before any editing surface or publish step.
- **Preview validates first, loads second:** manifest schema and signature are checked before any asset is loaded; only allow-listed asset types (image, 3D model, audio, video, GIF) are accepted; per-asset size caps apply; an invalid manifest means no preview, not a degraded preview (fail closed).
- **Preview never writes outside the package and never reaches the network.** Sandbox settings (direct internet access hard-locked off) are enforced for preview, not merely displayed.

## 7. Distribution over the mesh

- Packages and base items propagate through the mesh the same way: blobs hash-anchored to signed events, content-addressable storage underneath, deduped. An agent that lacks a copy picks it up from the mesh instead of generating or storing it locally.
- Local transfer uses a negotiated ladder: Bluetooth Low Energy for discovery, introductions, and tiny payloads (recipes, hashes); Wi-Fi Direct as the bulk baseline; same-LAN Wi-Fi when an access point exists; hotspot as fallback; Bluetooth Classic for tiny payloads only; Wi-Fi Aware opportunistic, never required. A platform vendor's nearby-connections API is explicitly not the route.

## 8. Security rules

1. **No real attestation before real signing.** Until the enclave signing path is real, slices sign with a clearly-marked development key and no package carries a human-verified badge.
2. **Packages are data-only. No build hooks, no scripts, no executables.** A package carries assets and a manifest — nothing that runs at load, install, or compile time.
3. **Preview validates first, loads second** (see §6).
4. **Preview never writes outside the package and never reaches the network** (see §6).
5. **Revocation is a signed event.** Revocation is a signed event on the chain, owner-only (or hub-requested with a two-unanswered-requests-plus-24-hours sever rule). Mesh nodes refuse a revoked package's hash at load. A revoked package stays revoked; there is no un-revoke.
6. **Keys live in the enclave when it exists; until then they live nowhere persistent.** No creator private key is written to disk in plaintext, ever.

---

*End of Defensive Publication No. 3.*
