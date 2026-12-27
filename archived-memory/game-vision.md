---
name: game-vision
description: "Project City core design vision agreed with the user (Nov 2026) — genre, look, tone, growing, risk, districts, co-op, relationships"
metadata:
  node_type: memory
  type: project
  originSessionId: 1da31cba-f0a2-4213-928c-dbdb789e6d93
  modified: 2026-11-23T04:02:22.006Z
---

Project City = Stardew-style small "open world" life sim set in a futuristic dystopian city (1984 / Brave New World inspiration). Player pursues whatever goals matter to them. **Solo developer.**

Decisions (2026-11-22):
- Look: 2D top-down pixel art.
- Tone: player picks a side — comply and climb the system, or quietly resist; the city reacts.
- Growing = hydroponics, indoors (aerial surveillance spots outdoor/rooftop grows). Government provides everything, cracks down on unapproved growing. Player can buy a licensed farm + permits; anything grown/made outside the licensed farm is illegal (black market).
- Risk: a visible scale of risk; higher risk = higher reward; mostly fines and lost goods. Player must be able to understand risks before acting.
- Passive income: buy land/property, slow steady income that scales.
- Jobs: shift minigames + career skill paths with perks; switch anytime.
- Daily limit: clock + curfew (no energy bar) as starting point; being out past curfew is legal-risky. User may refine.
- Co-op penalties: only the caught player pays (personal record/penalties) even though resources are shared.
- Start: new arrival relocated by the state, given tiny flat + assigned job (natural tutorial).
- Endgame: open-ended, no ending; big milestones on each track.
- Real weather exists; government "campaigns" are reactions to player actions (crackdowns, bans, etc.).
- Districts: several, unlocked over time.
- Relationships: Stardew-style friendship/romance; trust builds, NPCs form suspicions and opinions from player actions.
- Bribery: both quick on-the-spot bribes (choose amount, see odds) and long-term relationships with specific officers.
- Co-op money: one shared wallet; fines come out of it, but criminal record/other penalties are personal.
- District unlocks: permits/clearance (legal track) vs forged papers/smuggler routes (dark track).
- Activities: decorate/upgrade homes (incl. hidden grow-rooms), cooking & crafting, explore & scavenge, city events & festivals (state + underground).
- First contraband: real coffee (grown) and banned books/media (made).
- Day length: ~15 min real time.
- FIRST PLAYABLE PRIORITY: courier shift + optional smuggling + patrol stop with bribe.
- Patrol stop options: bribe, talk your way out. Items with secret compartments (concealment levels); patrol ranks (beat cop, sergeant, …) have different detection odds by experience. (No running/ditching chosen.)
- Combat: no fighting/killing in the city. Optional-but-important conflict in the UNDERCITY: city is built on older cities (modern Rome layers); sewers/ruins with tiered mobs, artifacts/old tech, underground trade routes and NPCs. Patrols rarely go below, only specific sectors under sensitive gov buildings. (Stardew-mines equivalent.)
- Assets: start with placeholders + free assets (CC0 etc.); buy packs only after the game is proven cohesive/fun.
- Map: the city is the Party's CAPITAL; only 5–7 interconnected zones like Stardew, no separate maps. Draft zone list in docs/DESIGN.md §8 (not yet confirmed).
- Government & control (docs/DESIGN.md §3b): 5 bureaus (working labels Records, Provision, Order, Wellness, Assignment), each with an NPC face. Surveillance = neighbors/informants, drones/cameras, visible Citizen Standing score. Contentment = rations, broadcasts, approved leisure, assignment/purpose. State drug: story/dialogue mostly; player has allotment and can take it but NO gameplay effect, NO daily chore. Citizen Standing can be BOUGHT (bribe officials or via resistance) so dark/money path can still progress story. Stopped without drug allotment on you = very small Standing ding (tentative item). NAMING RULE: names mean the opposite (like Ministry of Peace = war), original not 1984's; candidates in §3b. CONFIRMED names: Bureau of Transparency (records), Bureau of Choice (provision), Bureau of Liberty (order/police), Bureau of Opportunity (assignment), drug = Wake, Party face = Your Neighbor. Wellness bureau name still TBD (rejected: Awareness, Clarity; Feeling/Vitality/Spirit not chosen). Party name still TBD. Party knows black-market trends (not small deals) → drives campaigns.
- Dark paths are run by the government on purpose (controlled resistance as a pressure valve). Underground has its own dark-path vendors/NPCs.
- District 1: mixed starter district — housing, courier depot, market street, patrol checkpoint.
- First job to build: courier/delivery (route knowledge, doubles as smuggling cover).
- Two progression tracks: fully legal ("good") and fully dark side; players can mix, but there are basically two tracks.
- Co-op: optional, up to 4. MUST be built into the backend from the start. One player hosts; all players have full autonomy (assume trusted friends, no permission system). Shared resources likely; shared vs separate homes undecided. In-game chat required.
- Story: in progress (started 2026-11-22). Decided: faceless Party (name TBD, must be satirical double-entendre); face of Party = "common man" figure (name TBD); records bureau = "Bureau of …" (user rejected Continuity/Record/Clarity); Undercity = old city + former government the Party took over, unredacted history; player relocated by routine assignment; resistance secretly run by Party, only hinted, never confirmed. Names must be original, not 1984's. Full design now lives in docs/DESIGN.md — keep it updated.
- Story (2026-11-22): backstory novella "The Last Tenant of Unit 9" in docs/story/ (STORY_BIBLE.md, OUTLINE.md, novella/NN-*.md). Viewpoint = Wren Adair, the courier who had the player's Unit 9 flat a year earlier and vanished (user chose this). Tone = cozy with creeping dread (user chose). Plan: 12 chapters + epilogue, ~28k words; Ch.1 written as voice sample, awaiting user feedback before the rest. Names in the bible (Consensus, Freehold, Halloway, Bureau of Passion, Lamplighters, cast) are PROPOSED, not confirmed.
- Plan: asset hunting scheduled for 2026-11-23 (free/placeholder first).

**Why:** user's stated preferences; later design builds on them.
**How to apply:** don't re-ask these; propose systems that fit. Architect game state so co-op/networking works from day one. Keep scope realistic for one person.
