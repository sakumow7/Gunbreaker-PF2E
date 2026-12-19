# 2.0.0-beta.4 — PF2e 8.7.2

- Verified for PF2e 8.7.2 on Foundry 14.371 (8.7.2 requires 14.371). No code changes were needed: 8.7.2 changed no API this module uses.

# 2.0.0-beta.3 — journal and Reign fixes

- Execution and follow-up journals are now replaced, not merged. Before, a new action inherited the previous action's riders, so any Continuation after Eye Gouge (or another Continuation) failed with "Continuation damage was already claimed". Found in a live Forge showcase.
- Reign of Beasts matched its native damage card by exact roll JSON, which Dice So Nice annotations break; it now uses the same roll fingerprint as Continuation. It also no longer structuredClones the damage roll, which failed on rolls carrying predicate functions.

# 2.0.0-beta.2 — formula fix

- Gnashing Fang, Savage Claw, Wicked Talon, Sonic Break and No Mercy now scale with level brackets. Their `@actor.level-8` formulas resolved to 0 in PF2e, dropping the extra dice and the No Mercy bonus. Found in live Forge testing.

# 2.0.0-beta.1 — rework and animations

- No Mercy becomes a level 1 class feature; Continuation follow-ups become free actions; area combo and Fated Circle hit harder; scaling steps move to 14 and 20. See docs/DESIGN-v2.0.md.
- Royal Guard projects a 5-foot enmity aura (−1 to enemy attacks that ignore you). Heart of Stone resists 2 + level. Lion's Legend reaches legendary armor.
- Optional Sequencer/JB2A animations for Strikes, Continuation, area actions and buffs, cartridge pips and stance auras (scripts/fx.mjs, scripts/fx-catalogue.mjs).
- Encounter simulation (`npm run sim`, SIMULATION.md).
- Native actions accept 2.0 compendium items.

# Unreleased — Icon path repair

- Correct the missing cannon and worn-shield core icon filenames in 35 source documents, including class grant previews, effects and the tracker macro.
- Add `tools/repair-icons.mjs` for a GM to repair only these known paths in installed Gunbreaker compendia and imported world items; preserve custom images, rules and compendium locks.
- Both replacements were verified to load as 256×256 images in Forge.

# Unreleased — Persistent Forge playtest fixes

- Add a reusable private test-scene builder/console using real native actors, tokens, HP and combat events.
- Register the Gunbreaker weapon trait in PF2e's native attack-trait validation and correct Continuation's document-collection membership check.
- Keep damage evidence strict while tolerating observed Dice So Nice cosmetic metadata.
- Replace removed nested tracker gates atomically under Foundry's recursive flag merge behavior.
- 417 local tests pass; live observations and remaining acceptance gates are in docs/PLAYTEST-SCENE-2026-11-10.md. No release or installed-module update.

# Unreleased — Native dialog cancellation and Forge validation

- Correct native DialogV2 cancellation: explicit `false` prevents Cancel/Skip and unchecked verification boxes from becoming button action IDs. Apply the correction to owner/GM riders, the player panel, area review, movement, recovery and Heart of Stone damage pairing.
- Keep Concentrate on the Suppressing Fire action, excluding it from the effect-trait schema used to test immunities.
- Expand detached native QA with numerical calibrated Continuation IWR, temporary HP and origin-trait checks. Record live observations and limits in docs/LIVE-QA-2026-11-10.md.
- 411 local tests pass. The installed Forge module remains 1.3.0; candidate installation and real GM/player encounter acceptance remain pending.

# Unreleased — Relentless Rush

## Unreleased automation expansion

- Add native Lightning Shot, support powers, optional resource choices and Vortex Guard/Fated Resolve/Overpowered Round riders.
- Add encounter/stance lifecycle, GM recovery, migration application/field rollback and once-only Escort training.
- Expand no-replay, timing, stale-state and backup tests; record detached native checks in Forge 14.369 / PF2e 8.7.0.
- Keep release gates explicit: movement, external-action observation, complete reaction interception and full GM/player encounter testing are still pending.

- Add the initial 8d6 fire emanation, ten-minute frequency and native all-damage Resistance effect until the next turn. Empty emanations are legal.
- Schedule one 4d6 fire blast at the next own turn with fresh current targets/saves, conditional on consciousness and a held gunblade. No additional action, MAP, frequency or Continuation consumption.
- Persist trigger identity and recovery state; reject duplicate, missed, stale and uncertain executions. Reconnect never retroactively fires an already-due blast.
- Add 18 tests for 164 passing local tests. Live Forge hook/expiry and GM/player acceptance remain pending; no release or live update.

# Unreleased — Bloodfest and Reign sequence

- Add native Bloodfest target validation, frequency, cartridge capacity/load and readiness reminders.
- Add Reign of Beasts, Noble Blood and Lion Heart with native Strike/MAP/damage rolls, existing action-predicated bonus dice, hit-or-miss combo progression and the shared one-step-per-turn limit. Require the parent Reign feat for follow-on steps.
- On a hit, choose up to two other enemies within reach and adjacent to the primary target. Resolve fresh native saves and one shared fire roll; do not inherit the primary critical multiplier or Calibration.
- Keep primary HP application on normal card controls after the workflow completes; apply reviewed secondary damage through the shared native IWR ports. Record both phases in one private journal and block uncertain repeats/rerolls.
- Add 16 tests for 146 passing local tests. Live Forge acceptance, Relentless Rush and the broader remaining scope are still pending; no release or live update is included.

# Unreleased — Saturation Fire line workflow

- Add Saturation Fire to native GM/player execution: one cartridge, calibrated damage, native basic Reflex saves, no MAP or Fated Brand opening. Make its existing cartridge cost explicit in the compendium rules text.
- Use Foundry v14/PF2e native region placement and covered-space token containment for the 30-foot line. The GM places its origin along the acting token's edge, aims, and confirms eligible enemies. Allies are excluded.
- Revalidate line shape, wall coverage, grid/level, token positions and enemy membership. Canceling before commitment spends nothing; post-commit changes preserve evidence and block replay.
- Remove owned preview regions after completion or cancellation; retain them for uncertain recovery. Reject simultaneous aiming and unsupported grids/elevations instead of guessing geometry.
- Add 11 tests for 130 passing local tests. Native region behavior and real GM/player acceptance still require live Forge verification. No release or live actor update is included.

# Unreleased — save powers and persistent damage

- Add Double Down (10-foot emanation), Danger Zone (one selected enemy), its automatic Blasting Zone upgrade, and Bow Shock to the native GM/player workflow.
- Commit cartridge costs and once-per-minute/ten-minute frequencies before saves. Blasting Zone uses Danger Zone's existing cooldown; it is not a separate selectable activation.
- Apply Bow Shock's initial damage and native persistent fire in one target application. Only failed saves receive persistent damage; critical failure does not double it. Native condition controls handle later ticks and recovery.
- Restrict Aetheric Calibration to listed components: Double Down changes type, while Danger/Blasting Zone and Bow Shock remain fire. Exclude the area-damage predicate from single-target Danger Zone and retain magical action traits in damage context.
- Recheck combat before each damage application and stop when target visibility changes. Add 14 regression tests, for 119 passing local tests; live Forge and GM/player acceptance remain pending.

# Unreleased — core area combos

- Add native Demon Slice, Demon Slaughter, Fated Circle and Fated Brand to the existing GM/player action path. Confirm enemy geometry, use the Gunbreaker class DC, and roll each activity's damage once.
- Resolve native Reflex outcomes and apply reviewed basic-save damage through contextual native IWR. Critical failure doubles save damage without treating it as a critical attack.
- Load Demon Slaughter's cartridge after all saves; retain only failed Circle targets for fresh Brand saves, with original-target/range and shared Continuation checks.
- Reserve source and affected actors together in the local GM queue. Persist per-save/per-application evidence in a GM-private journal, retaining a compact actor recovery marker; block uncertain or reconnected work rather than replaying it.
- Add 19 local regression tests, including a mocked native pipeline. Hidden enemies, exceptional save rules, optional riders and remaining area abilities require manual handling. Live Forge verification remains pending; no release published.

# Unreleased — Heart of Stone assisted reaction workflow

- Detect successful native damaging attacks, identify eligible protectors, and offer owner reaction choices with GM fallback.
- Bind each managed window to exact attack evidence; require explicit GM damage-card pairing. Apply one native Resistance rule in a contextual clone, preserving native IWR and origin effects without leaving resistance on the live actor.
- Serialize reaction costs with other module actor writes, persist uncertain application states, reject duplicate/late/rerolled responses, and require explicit continuation for unresolved prompts.
- Enforce Reserved Cartridge's regular reaction, Guardian’s Instinct starting on the first own turn, and Aetheric Ward's actual cartridge spend. These enforce the retained/proposed rules text rather than adding free uses.
- Keep the setting off by default. Ordinary damage buttons and other modules bypass this workflow; Bulwark movement, Shield Block combinations, split packets, unsupported critical spell rolls, and live GM/player tests remain pending.

# Unreleased — experimental player requests

- Route explicit player intents through Foundry ChatMessage creation events, using the workflow creator ID for permission checks. Default off; requires one active GM on the same scene.
- Open the native action panel directly from the tracker macro for players when enabled. Leave PF2e roll/damage dialogs on the GM client.
- Revalidate ownership and stale resource/turn snapshots; preserve the requesting player's selected target. Share one queue between native and GM manual tracker changes.
- Block uncertain deliveries and timeouts without retry; accept acknowledgements only from the selected GM's update events. Never replay old cards at startup.
- Delay lazy encounter initialization until a valid action commits, so canceled or invalid first actions leave resources unchanged.
- Add protocol, transport, concurrency, timeout and permission regression tests. Live GM/player verification is still pending; no release published.

# 1.4.0-beta.1 — design implementation and native core prototype

- Implement the approved rules revisions and three new selectable options plus Reserved Cartridge replacement.
- Retire Twin Cartridge and Overcharged Gauge with explicit migration choices; preserve compatible source IDs and custom actor data in a read-only migration plan.
- Update the resource engine for reaction-preserving Continuation, captured weapon dice, scaled capacity, Reserved Cartridge, daily preparation gates, numbered rounds and duplicate event IDs.
- Add native action-predicated damage rules and a GM-only core-action execution prototype with persistent failure recovery.
- Add mechanics, execution, migration and regression tests. Rebuild authored data, catalogue, rule reference and packs together.
- Full player automation and live Forge acceptance remain pending. No release or live actor migration is performed by this branch.

# Changelog

## 1.3.0 — Gunbreaker balance playtest

- Complete single-target and area combo routes plus Burst Strike at level 1. Begin encounters with one cartridge. Misses advance combos; finishers generate a cartridge after resolution.
- Add Heart of Stone at level 1; cartridges enhance ally protection. Royal Guard keeps its AC bonus without cutting damage.
- Reduce bonus damage, give area attacks explicit saves and two-action costs, and limit Gnashing/Reign sequences to one step per turn. Continuation requires a hit, the same target, the next action, and one use per round.
- Replace invalid weapon-proficiency rules with native proficiency subfeatures. Expert/master weapons at 5/13, armor at 7/15, master Fortitude at 9, expert/master Perception at 3/11, expert/master Will at 3/17, expert Reflex at 11, expert/master DC at 9/17. Correct greater specialization to 4/6/8.
- Add a d6 finesse Light Gunblade. Remove free versatile fire from normal gunblades.
- Rewrite all selectable feats: stronger Trajectory and No Mercy, explicit defensive resistance, defined Superbolide and Gunmetal Soul, shared cooldowns for upgrades, separate Noble Blood and Lion Heart actions, and Auroral Mastery.
- Replace chat-post mutations with an explicit tracker. Validate costs, combo windows, hit outcomes, targets, shared Continuation limits, learned actions, levels, and cooldowns. Store the entire transition in one actor flag update.
- Preserve existing item IDs and pack locations, repair links, rebuild LevelDB packs, add a tracker macro and complete standalone rules.
- Replace destructive historical generators with one reproducible build from canonical JSON. Add regression tests, package validation, and a damage comparison worksheet.

This is a playtest revision. Automated checks do not substitute for a live Foundry smoke test or encounter playtesting. See MIGRATION.md before updating existing actors.
