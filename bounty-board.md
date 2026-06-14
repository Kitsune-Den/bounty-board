# 7 Days to Die — Community Mod Bounty Board

**Curated by Kitsune Den** | Last updated: 2026-06-14  
Source: [The Fun Pimps Official Forums](https://community.thefunpimps.com/forums/discussion-and-requests.40/) — real requests from real players.

---

## Status Legend

- 🔴 **Open** — No working solution exists
- 🟡 **Partial** — Outdated or incomplete solutions exist
- 🟢 **Claimed** — Someone's working on it
- ✅ **Shipped** — Done, linked below

---

## 🔥 High Demand

### BB-001 — PvP Damage Rebalancing
**Status:** ✅ Shipped | **Difficulty:** Medium | **Server-Side:** Yes

Server-side mod to reduce player-vs-player damage for longer firefights. Configurable multiplier. Must NOT touch PvE damage. Every PvP server admin wants this — existing mods are all dead.

**Link:** [Kitsune PvP Extended on Nexus ↗](https://www.nexusmods.com/7daystodie/mods/10297)

**🦊 KitsuneCommand overlap.**

---

### BB-002 — Linkable Craft-From-Containers
**Status:** 🔴 Open | **Difficulty:** Hard | **Server-Side:** No/Unknown

Wire specific containers to specific workstations — like the electrical system but for crafting. Chain stations: Forge → Mixer → Workbench. Not global access. Nothing like this exists yet.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/linkable-non-global-craft-from-containers-a-like.45189/)

---

### BB-003 — Zombie Block Damage Control
**Status:** 🟡 Partial | **Difficulty:** Medium | **Server-Side:** Yes

Disable or zero-out zombie block damage without breaking AI pathfinding. Removing "destroyblocks" from XML freezes zombies entirely. Existing Nexus mods are outdated or broken.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/zombies-not-attacking-blocks.44254/)

---

### BB-004 — Weather System Restoration
**Status:** 🟡 Partial | **Difficulty:** Hard | **Server-Side:** No/Unknown

V2.0 removed dynamic weather. Players want rain, snow, and fog back — affecting gameplay, temperature, and biome hazards. Some community attempts exist but quality varies wildly.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/badge-replacement-and-weather.43632/)

---

### BB-005 — Modular Clothing Return
**Status:** 🟡 Partial | **Difficulty:** Medium | **Server-Side:** No/Unknown

V2.0 replaced mix-and-match clothing with preset outfits. Players want individual piece selection back, plus immersive badge replacements (gas masks, filters instead of magic badges).

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/badge-replacement-and-weather.43632/)

---

### BB-016 — Player-Requested Airdrops via Flares
**Status:** 🔴 Open | **Difficulty:** Medium | **Server-Side:** No/Unknown

Replace automatic airdrops with craftable flares that players throw to call drops within 12-24 hours. Different flare colors request specific supplies (weapons, food, medical). Adds strategic resource control.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/manually-requested-airdrops.47043/)

---

## ⚔️ Server Admin

### BB-006 — Server-Side Mod Discovery
**Status:** 🔴 Open | **Difficulty:** Medium | **Server-Side:** No/Unknown

Server admins can't find compatible server-side mods. No curated source exists — they bounce between Nexus, forums, and GitHub hoping things work. Need a version-tagged, searchable mod library.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/where-to-find-server-side-mods.46530/)

**🦊 KitsuneCommand overlap.**

---

### BB-007 — PvE/PvP Zone Management
**Status:** 🟡 Partial | **Difficulty:** Medium | **Server-Side:** Yes

Hybrid servers need clean per-zone PvP toggling. Safe zones around traders, PvP in wilderness. Currently requires complex CSMM/CPM config with no visual interface.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/perfect-pve-pvp-server.35146/)

**🦊 KitsuneCommand overlap.**

---

### BB-008 — Server as System Service
**Status:** ✅ Shipped | **Difficulty:** Low | **Server-Side:** No/Unknown

Running 7D2D as a proper service (auto-restart, start on boot) is surprisingly hard. KitsuneCommand already handles server lifecycle management out of the box.

**Link:** [KitsuneCommand ↗](https://kitsunecommand.kitsuneden.net)

**🦊 KitsuneCommand overlap.**

---

### BB-013 — Server-Side Content Limits & EAC Compatibility Guide
**Status:** ✅ Shipped | **Difficulty:** Medium | **Server-Side:** Yes

Server admins need clarity on what can be modded server-side (XML, Harmony) without requiring clients to download assets (icons, models, sounds) and which modifications break EAC. A definitive reference would prevent wasted effort and improve public server onboarding.

**Link:** [Reddit write-up ↗](https://www.reddit.com/r/7daystodie/comments/1swdofj/the_technical_envelope_for_click_join_no_download/)

---

### BB-015 — Toggle Trader Protection Zones
**Status:** 🔴 Open | **Difficulty:** Medium | **Server-Side:** Yes

Server admins want to disable trader area protection to clean up trash/broken blocks, then optionally re-enable it to prevent zombie damage. Current system locks edits permanently.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/disabling-trader-protection.34844/)

---

### BB-018 — Increase Rainy Weather Duration
**Status:** 🔴 Open | **Difficulty:** Low | **Server-Side:** No/Unknown

Server admins want granular control over weather duration in biomes.xml but the current duration attribute behavior is unclear. Better documentation or a UI tool for weather tuning would help customize server atmosphere.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/increase-duration-of-rainy-weather.47298/)

---

### BB-020 — Make Dart Traps Damage Blocks
**Status:** 🔴 Open | **Difficulty:** Medium | **Server-Side:** No/Unknown

Dart traps currently can't damage blocks even when block damage is added to their ammo. Server admins want this for creative trap designs and base defense scenarios.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/challenge-can-anyone-make-dart-traps-damage-blocks.47428/)

---

### BB-021 — Custom AssetBundle Particles for Turrets
**Status:** 🔴 Open | **Difficulty:** Hard | **Server-Side:** No/Unknown

Server admins want to use custom muzzle flash particles from AssetBundles on auto-turrets, but the ParticlesMuzzleFire property appears hardcoded to vanilla effects only.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/is-it-possible-to-use-custom-assetbundle-particles-for-particlesmuzzlefire-on-autoturret-class.47407/)

---

### BB-023 — Bulk Delete Missing Texture Blocks
**Status:** 🔴 Open | **Difficulty:** Medium | **Server-Side:** No/Unknown

Server admins need a way to mass-delete obsolete placeholder blocks (blue squares with question marks) left over from removed mods. Current Find & Replace tools can't target them.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/need-help-how-to-mass-delete-missing-texture-blocks-blue-squares-with-question-marks.47332/)

---

### BB-024 — Server-Side Only Content Support
**Status:** 🔴 Open | **Difficulty:** Hard | **Server-Side:** Yes

Modders need clarity on what's possible with server-side only modifications (no client downloads). Custom icons, models, sounds all require client mods. Need better workshop or content-streaming support.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/whats-possible-that-does-not-require-extra-steps.47194/)

---

## 🎮 Quality of Life

### BB-009 — Shared Map Exploration
**Status:** 🔴 Open | **Difficulty:** Hard | **Server-Side:** No/Unknown

Co-op players exploring in different directions can't share discovered map data. Need party-synced fog-of-war or a craftable "map table" where players merge their maps.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/mod-request-shared-maps.34917/)

---

### BB-010 — Working Devices / Functional Furniture
**Status:** 🟡 Partial | **Difficulty:** Medium | **Server-Side:** No/Unknown

Coffee machines, ovens, appliances as functional crafting stations. JaxTeller718's beloved mod broke in V2.x. Community wants it updated or rebuilt. "It's the little things."

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/what-are-your-top-5-v2-0-mods-currently.44824/)

---

### BB-011 — Drone Crafting Rebalance
**Status:** 🔴 Open | **Difficulty:** Low | **Server-Side:** Yes

Drones are too easy to acquire. Needs higher crafting requirements per quality tier — more robotics parts, electronics. A progression balance mod, not removal.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/drone-mod-request.30047/)

---

### BB-012 — Forge Slots & Inventory Expansion
**Status:** 🟡 Partial | **Difficulty:** Low | **Server-Side:** Yes

Returning players want 3 forge slots (was available pre-V1.0), more backpack slots, and more vehicle storage. Simple XML mods but hard to find updated V2.x versions.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/v1-2-mods.43783/)

---

### BB-014 — Vending Machine Overhaul (Wilderness Loot & Economy)
**Status:** 🔴 Open | **Difficulty:** Medium | **Server-Side:** No/Unknown

Make wilderness vending machines more immersive: working VMs accept old cash at scaled prices without restocking, broken VMs salvage for food/drinks with bonuses. Adds economy depth and salvage gameplay variety.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/vending-machine-overhaul.47044/)

---

### BB-017 — 5.1/7.1 Surround Sound Enabler
**Status:** 🔴 Open | **Difficulty:** Medium | **Server-Side:** No/Unknown

Enable multichannel audio output for better spatial awareness (especially zombies behind you). Current stereo-only output wastes speaker systems and gives poor directional cues for headphone users.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/5-1-7-1-surround-audio-for-7-days-to-die.46887/)

---

### BB-019 — Free Rotation of Buildings/Blocks
**Status:** 🔴 Open | **Difficulty:** Hard | **Server-Side:** No/Unknown

Players want to place blocks at arbitrary angles (not just 90°) to recreate historical European cities with irregular street layouts. This would require engine-level changes to the placement system.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/free-rotation-of-buildings-blocks.47170/)

---

### BB-022 — Fix Large Entity Model Clipping
**Status:** 🔴 Open | **Difficulty:** Medium | **Server-Side:** No/Unknown

Custom entity models (dinosaurs, robots) clip badly through players and doors. Need a way to create invisible collision shells around models to prevent visual glitches during combat.

**Link:** [Forum Thread ↗](https://community.thefunpimps.com/threads/any-way-to-keep-larger-models-from-clipping-badly.47405/)

---

## How to Contribute

Want to claim a bounty? Drop by the [Kitsune Den Discord](https://kitsuneden.net/discord) or ping us on [kitsuneden.net](https://kitsuneden.net).

*This file is auto-generated from `bounties.json`. Don't edit by hand.*
