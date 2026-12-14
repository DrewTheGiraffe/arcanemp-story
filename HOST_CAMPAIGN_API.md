# Host Campaign API — Capability Audit (Milestone 0)

Evidence-based audit of the checked-in host contract (`types/hogwartsmp.d.ts`), the `hmp-world`
quest-spawner policy, and the `hmp-progression` save-data behavior, for the ArcaneMP dedicated-server
target. It answers one question: **what would ArcaneMP have to add so Foundations can launch and
synchronize one real native Hogwarts Legacy campaign quest for a co-op party?**

Rules followed (`OPENCODE_PLAN.md:385-396`): every capability claim cites a file and line; no API is
invented; no quest or save identifier is guessed; questions needing newer ArcaneMP source or live-game
instrumentation are listed explicitly; nothing here is scaffolding (`OPENCODE_PLAN.md:393`).

> **Where this document sits if the ArcaneMP core is closed-source.** The §5 host additions are a
> requirements contract, not an implementation plan for this repository: "The host document is a
> requirements contract until the ArcaneMP implementation and declarations exist"
> (`OPENCODE_PLAN.md:237-238`). If the ArcaneMP dedicated-server core is closed-source, **none of §5
> can be implemented here** — Foundations consumes the host contract it is given. Those additions then
> require ArcaneMP maintainer support or an updated public SDK/API declaration; until then the native
> provider stays disabled with a clear reason (`OPENCODE_PLAN.md:74-75`, `:344`). The plan's own
> instruction governs: "If those host features exist in a newer/private ArcaneMP contract, locate and
> document the real API before using it. Otherwise write the required host contract and report the
> dependency honestly" (`OPENCODE_PLAN.md:74-75`).

Evidence categories — every matrix row carries exactly one:

- **source-verified** — the checked-in contract, a resource's source, or a repository test proves the
  declaration or behavior.
- **declared, not live-tested** — the contract declares the member; nothing in this repository
  exercises it against a live host (this repo has no dedicated server, so live-runtime evidence is out
  of reach here).
- **client-reported** — the signal originates from a player's client. Foundations checks, rate-limits
  and caps such signals and never rewards from them (`COMPATIBILITY.md:139-143`).
- **missing** — nothing in the checked-in contract or any resource provides it. Per F7 the contract
  under-declares the host, so a missing row may be a declaration gap rather than a host gap; only
  newer source, maintainer documentation, or instrumentation distinguishes the two (§6).
- **proposed** — a §5 host addition. Exists in no checked-in source; named here only as a requirement.
- **unknown** — only newer ArcaneMP source, maintainer documentation, or live instrumentation can
  answer.

## 1. Evidence base

| Source | What it proves |
|---|---|
| `types/hogwartsmp.d.ts` (1422 lines) | The checked-in host contract: every typed global, event, and player method Foundations may call. |
| `COMPATIBILITY.md` | Host-version gating: HogwartsMP `1.11`+, ArcaneMP `1.18` (`@hogwartsmp/types` `1.18.0`), MafiaHub `16.2.0`+; Steam build ID `20773316` (`COMPATIBILITY.md:13`); the Epic Games copy is Experimental (`:14`); per-resource older-host notes (`:115-134`); client-reported event policy (`:136-145`). |
| `CHANGELOG.md` | Behavior history: quest-spawner closure (`CHANGELOG.md:928-934`), `gameSave` (`:42-44`), Arithmancy gate kind (`:45-49`), client-report policy (`:10-13`), `nativeIcons` (`:708-713`), travel policies (`:768-775`). |
| `resources/hmp-mysql/*` | The shared resource-owned SQL layer: promise-based pooled access, MySQL 8 / MariaDB, configured by `HMP_MYSQL_URL` or `data/hmp-mysql.json` (`README.md:3-12,23-45`). The plan mandates `hmp-mysql` migrations for the campaign tables (`OPENCODE_PLAN.md:245,249-257`). |
| `resources/hmp-world/*` | Encounter policy, world environment, sanctuary stations, and the locally declared `World`/`Sanctuary` globals. |
| `resources/hmp-progression/*` | XP/talents, FieldGuide snapshot/restore, and the `gameSave` capture/restore of story save rows and beacons. |
| `resources/hmp-worldstate/*` | The global keyed state store: shared across all players, keys 1-64 chars, values ≤256 chars (`README.md:3-8,108`). |
| `resources/hmp-activities/*` | Party lobby, roles, readiness, invitations, lifecycle. |
| `resources/hmp-npcs/*`, `hmp-interact/*`, `hmp-blips/*`, `hmp-ui/*`, `hmp-doors/*`, `hmp-core/*`, `hmp-characters/*` | The Foundations substrate a campaign resource would sit on. |
| `gamemodes/README.md`, `gamemodes/resources/hmp-expeditions/README.md` | Conventions for a gamemode resource (inspect-only; not a base — `OPENCODE_PLAN.md:21-28,309-311`). |
| `BETA_TESTING.md:193-194` | The one repository caveat naming quest completion: a **spell-cast** advisory check — "Cast a spell and confirm an `hmp:spells:cast` observer receives an advisory event; never attach money, damage, quest completion, or punitive action to this client-reported signal." It scopes the client-reported spell-cast event; it is not a general quest-completion event. |

**Contract limitation (material to every row below).** The contract is not the full host surface.
Globals that resources demonstrably use are absent from it: `World` and `Sanctuary` are declared
locally (`resources/hmp-world/server/main.ts:7-8`), and events such as `npcDied`
(`resources/hmp-npcs/README.md:161`) and `beastCaptured` have no typed overload in the contract's
`Events` list (`types/hogwartsmp.d.ts:726-797`); they reach handlers only through the generic
overload at line 798. A grep for `quest|dialogue|cinematic|cutscene|party` in the contract returns no
matches. The contract is therefore the **floor** of verified capability, not the ceiling: rows below
mark **missing** or **unknown** where a capability could exist on a newer host without being declared
here. This audit covers the checked-in contract only — not private or newer ArcaneMP builds.

## 2. Capability matrix

### 2.1 Identity, characters, sessions

| Capability | Status | Evidence |
|---|---|---|
| Accounts, characters, sessions, groups, metadata | source-verified | `resources/hmp-core/types.d.ts` (`HmpCorePlayer`, `HmpCorePrincipal`, `HmpCoreAccount`, `HmpCoreCharacter`, `HmpCoreSession`, `HmpCoreIdentityProvider`); proven-account-ID precedence (`resources/hmp-core/README.md:16-28`). |
| Character select/switch with server policy | source-verified | `resources/hmp-characters/README.md:146-157` (`hmp:character:may-switch` `{player, from, to, allow, reason}`, `hmp:character:selected` `{session, character}`). |
| `WEK_01` quest identifier | source-verified (documentation mention only) | `resources/hmp-characters/README.md:159-166`: the base game silently grants four cosmetic `_Basic` gear items during the first main quest **`WEK_01` (Walking With Weasley)**, and HogwartsMP "enters through `FreerideLoader::TryAutoLoad()` and never runs that mission." `WEK_01` is a quest-like identifier mentioned in repository documentation: it is **not** a catalog entry, is **not** required in any future quest catalog, and is **not** selected as the first proof quest — the plan defers that choice until identifiers can be discovered through legitimate ArcaneMP instrumentation (`OPENCODE_PLAN.md:330-331`). |

### 2.2 Travel, maps, virtual worlds

Dungeon/map travel carries an explicit three-tier status: **declared contract** (the member exists in
`types/hogwartsmp.d.ts`), **unit-tested behavior** (a repository test exercises the resource's logic
against mocks), and **live-runtime verified** (observed on a running host — **no such evidence exists
in this repository**).

| Capability | Status | Evidence |
|---|---|---|
| Map travel by package path | declared, not live-tested | Contract: `types/hogwartsmp.d.ts:414` (`travelToMap`), `:739` (`playerMapTravelComplete`). Unit-tested: `resources/hmp-admin/test/admin.test.ts:721-768` exercises `hmp-admin`'s travel routing — including the dungeon map `/Game/Environment/Azkaban/Maps/Azkaban_Dungeon` (`:724`) — against a **mocked** `travelToMap` transport (`:729`) and synthetic completion events (`:740-746,751`). That proves the resource's request/completion handling, not the live host. Live-runtime: unverified. |
| Named-place travel | declared, not live-tested | `types/hogwartsmp.d.ts:416-417`: only `travelToPlace("intro.gringotts" \| "intro.vault" \| "intro.cliffside")`. No quest-destination catalog. Same three tiers; the unit test covers place validation and outcomes (`admin.test.ts:730-733,749-759`). |
| Travel completion statuses | declared, not live-tested | `types/hogwartsmp.d.ts:241`: status `0` arrived, `1` superseded, `2` unavailable, `3` declined, `4` timed out, `5` failed, `6` level failed. `hmp-admin` maps them to action outcomes in its unit test (`admin.test.ts:740-752`: status 0 returns the `areaId`, status 3 fails with "does not have that map installed", status 6 still arrives). |
| Fast travel | source-verified (resource) / declared (host) | `types/hogwartsmp.d.ts:773` (`playerFastTravelRequest`); `hmp-world` policy `fastTravel` (default true) and `keepHealthOnTravel` (default false) at `resources/hmp-world/server/service.ts:19,137-138`, `server/config.ts:133-134,157-158`; dungeon keep-health `CHANGELOG.md:768-775`. |
| Per-player virtual world | declared, not live-tested | `types/hogwartsmp.d.ts:369,548,550,598` (`virtualWorld`, `setVirtualWorld`). `gamemodes/resources/hmp-expeditions/README.md:59-73`: instancing is **experimental**; a host that silently ignores the write leaves players in world 7000+ with enemies in world 0 (`:69-73`), so instancing is off by default (`:72`). |
| NPC per-world placement | source-verified | `resources/hmp-npcs/README.md:72-80` (`setVirtualWorld(id, resource, world, map?)`, HogwartsMP `1.10`+ for the map parameter). |

### 2.3 World policy, spawners, encounters

| Capability | Status | Evidence |
|---|---|---|
| World environment (weather, clock, season, time scale) | source-verified | `resources/hmp-world/server/internal.ts:16-35` (`NativeWorld`), `resources/hmp-world/server/config.ts`, `resources/hmp-world/README.md`; globals declared locally (`resources/hmp-world/server/main.ts:7-8`), absent from the contract. |
| Boundary removal, ambient population, sanctuary stations | source-verified | `resources/hmp-world/README.md` (defaults remove native boundaries and suppress ambient population); `types/hogwartsmp.d.ts:674-683` (`Sanctuary.setNativeStations`); `COMPATIBILITY.md:122-127`. |
| Encounter policy `"suppressed" \| "server"` | source-verified | `resources/hmp-world/types.d.ts:24-29` (`HmpWorldEncounters`); `resources/hmp-world/server/config.ts` (default `"suppressed"`). |
| **Native quest spawners under both policies** | source-verified (closed) | `CHANGELOG.md:928-934` and `resources/hmp-world/README.md:43-49`: HogwartsMP `1.10`+ "keep every native spawner shut under both `encounters` policies, quest ones included" — quest fights, dungeon scripted waves, and the beast-cage rescue's poachers never spawn, and a quest whose objective waits on defeating them stalls at that step. `resources/hmp-world/types.d.ts:24-29` adds: hosts newer than `1.9.2` keep quest and dungeon spawners shut under both; `1.9`-`1.9.2` leaves them to the game, which spawns them on one client alone. `"server"` covers only Overland camps and roaming world events (`CHANGELOG.md:933-934`). |
| Quest spawner control (reopen, scope, list) | **missing** | No host member and no resource export reopens or scopes a native spawner; `setEncounterPolicy(policy)` is global with no world/session parameter (`resources/hmp-world/server/internal.ts:32`). |

### 2.4 NPCs, combat, actors

| Capability | Status | Evidence |
|---|---|---|
| Verified enemy catalog, modded enemies | source-verified | `resources/hmp-npcs/README.md:3-5,23-41` (`moddedEnemies`, class paths, `NPC.create` from ArcaneMP `1.16`); spawn API `:43-66`. |
| NPC ownership hand-off, claim verification | source-verified | `resources/hmp-npcs/README.md:86-93` (`setOwner`, ArcaneMP `1.18`+; `resources/hmp-npcs/server/service.ts:261-273`), `:181-198` (`verifyClaim`: managed NPC, same virtual world, distance, alive; `server/service.ts:524`). |
| NPC movement, follow | source-verified | `resources/hmp-npcs/README.md:103-145` (`moveAlong`, `follow`; HogwartsMP `1.10`/`1.11`+). |
| NPC death | source-verified (untyped) | `resources/hmp-npcs/README.md:161` (`npcDied` removes the NPC from `hmp-npcs`); no typed contract overload (`types/hogwartsmp.d.ts:726-797`), generic overload at `:798`. |
| NPC combat reports | client-reported | `COMPATIBILITY.md:136-145`; `resources/hmp-npcs/server/service.ts:41-45` (`npcSpellHit`, `playerDamaged`, `playerDied` with `killerNpcId`, relayed only when the claim passes `verifyClaim` and the rate limit); `resources/hmp-npcs/README.md:164-198`; "never to pay rewards or to override `pvpHit` and `pvpDefeat`" (`README.md:193-194`). |
| Server-placed props and characters (no AI) | declared, not live-tested | `types/hogwartsmp.d.ts:1201-1226` (`WorldObject.create`), `:1239-1259` (`Character.create`; clips/wand/prop HogwartsMP `1.11`+). |
| Party-scoped quest actors | **missing** | Nothing spawns, owns, or removes native quest actors; `hmp-npcs` manages only its own spawns (`resources/hmp-npcs/README.md:3-5,72-76`). |

### 2.5 Interaction, prompts, markers, UI

| Capability | Status | Evidence |
|---|---|---|
| Server-authoritative "walk up and press F" | source-verified | `resources/hmp-interact/README.md:20-44` (zones, requirements, options, progress; position and requirements revalidated server-side, `:33`); ownership-scoped removal on `resourceStop` (`:37-39`). |
| Prompts on entities | declared, not live-tested | `types/hogwartsmp.d.ts:1131-1140` (`Hud.showPrompt`, `showPromptOn`, ArcaneMP `1.16`+); F-key swallow `:1068-1072` (`Game.setKeySwallowed`). |
| Map markers, search circles, audiences | source-verified | `resources/hmp-blips/README.md:1-8,10-66`; game-map icons ArcaneMP `1.16`+ (`:62-66`); native key `hmp:<resource>:<id>`, owner-only removal (`:31-37`). |
| Hiding native map icons (incl. quests) | source-verified | `resources/hmp-blips/README.md:192-193` and `CHANGELOG.md:708-713`: `nativeIcons` hides the game's own icons (shops, Floo Flames, collectibles, **quests**). |
| Map icon rules/labels | declared, not live-tested | `types/hogwartsmp.d.ts:1311-1318` (`MapIcons.setHidden`, `setLabel`). |
| Notifications, alerts, input dialogs, menus, progress | source-verified | `resources/hmp-ui/README.md:1-17,20-68`; Web views `types/hogwartsmp.d.ts:1049-1063`; `Game.notify` `:1067`. |
| Doors, gates, logical locks | source-verified | `resources/hmp-doors/README.md:3-9,24-51`; Arithmancy gate kind `arithmancyDoor` (ArcaneMP `1.17`, `CHANGELOG.md:45-49`); `doorUnlockRequest` `types/hogwartsmp.d.ts:744`; `gateSolved` is client-reported (`COMPATIBILITY.md:140-142`). |
| Cinematic staging primitives | declared, not live-tested | `Camera.fade` (`types/hogwartsmp.d.ts:1324`), `LocalPlayer.anchor` (`:1165`), `playClip` (`:1168-1169`), `Character.playClip` (`:1230`). Enough for authored staging; **not** native dialogue or cutscenes. |
| Native dialogue / cinematic / cutscene API | **missing** | No contract member; grep for `dialogue|cinematic|cutscene` in `types/hogwartsmp.d.ts` returns nothing. |
| Speech (incantation listening) | client-reported | `types/hogwartsmp.d.ts:1398-1410` (ArcaneMP `1.16`+; the `incantation` event names an id the resource listens for — the client's claim). `resources/hmp-spells/README.md:463`: "These events are client-reported and therefore forgeable, from any source." |

### 2.6 Progression, save data, persistence

| Capability | Status | Evidence |
|---|---|---|
| XP, levels, talents, reward ledger | source-verified | `types/hogwartsmp.d.ts:821-856` (`Progression`, `Talents`); reward references are idempotent per character (e.g. `hmp-expeditions:<session>:<character>`, `gamemodes/resources/hmp-expeditions/README.md:169-170`). Known limitation: NPC kill XP is paid on the killer's client and does not persist; durable kill XP is awarded via `progression.add` on `npcDied` (`resources/hmp-progression/README.md:19`). |
| FieldGuide snapshot / absolute restore | source-verified | `types/hogwartsmp.d.ts:857-901`: `snapshot()`, `restore(snapshot \| null)` — "Absolute, the way a save load is: nothing is collected, paid or granted again" (`:899`); result carries `reason`, up to 50 `mismatches`, and `needsTravel` (`:886-894`). `hmp-progression` wraps it as restore-then-collect: "the client must acknowledge it before any save is taken" (`resources/hmp-progression/server/fieldguide.ts:9-15`); client side `resources/hmp-progression/client/main.ts:96-110`; needs HogwartsMP `1.11`+ (`resources/hmp-progression/README.md:86-90`). |
| Story save rows (`setSaveData`) | client-reported | `types/hogwartsmp.d.ts:452-453`: `setSaveData?(owner, name, value \| null)` — "Writes one row of the game's misc save data into this player's game, now and after every load, for this connection"; **ArcaneMP `1.18`+**. A currently exposed native-state **projection channel**, not the only possible server persistence (F3). |
| Beacons (`setBeaconComplete`) | client-reported | `types/hogwartsmp.d.ts:454-455`: Merlin trials, Levioso statues; **ArcaneMP `1.18`+**. Same projection-channel role as save rows (F3). |
| Save-row / beacon reporting events | client-reported | `types/hogwartsmp.d.ts:776-779`: `playerSaveDataWritten`, `playerBeaconCompleted` — "Client-reported. ArcaneMP `1.18` or newer." `COMPATIBILITY.md:139-143`: checked, rate-limited, capped, never grant rewards. The repository's one caveat naming quest completion scopes the **spell-cast** advisory event: never attach "money, damage, quest completion, or punitive action" to it (`BETA_TESTING.md:193-194`). |
| `gameSave` capture/restore | source-verified | `resources/hmp-progression/README.md:92-119` (off by default; tables `hmp_progression_save_rows`, `hmp_progression_beacons`; names printable ASCII, owner ≤64, row/beacon ≤128, values ≤255 without control chars; burst 256 then 8/s, `gameSaveLimit` default 2000; "These are client claims, so the option is off by default and nothing is rewarded from them", `:110-111`); `resources/hmp-progression/server/repository.ts:207-250` (transactional writes under the profile lock, cap enforced); `resources/hmp-progression/server/gamesave.ts:5-8,15` (`BURST = 256`, `PER_SECOND = 8`, `PRINTABLE`, `CONTROL`, value ≤255); `CHANGELOG.md:42-44`. |
| Resource-owned SQL persistence (`hmp-mysql`) | source-verified | `resources/hmp-mysql/README.md:3-12,23-45`: shared promise-based SQL access, connection pool, MySQL 8 / MariaDB, server-only, inert without configuration. The plan mandates it for canonical campaign state: "Use `hmp-mysql` migrations in `hmp-campaign`" with tables `hmp_campaign_saves`, `hmp_campaign_members`, `hmp_campaign_progress`, `hmp_campaign_runs`, `hmp_campaign_projections`, `hmp_campaign_effects` (`OPENCODE_PLAN.md:245-257`). **This — not `hmp-worldstate` or `hmp-progression` — is where canonical campaign data belongs.** |
| Keyed world-state store (`hmp-worldstate`) | source-verified (global store, not campaign storage) | `resources/hmp-worldstate/README.md:3-8`: a keyed server-authoritative store **pushed to every client and shared across players** (one player's repair breaks it for everyone); keys 1-64 chars, values ≤256 (`README.md:108`; `types.d.ts:33`; `server/service.ts:8` `VALUE_MAX = 256`; `server/schema.ts:8` `state_value VARCHAR(256)`). `hmp-expeditions` had to store one key per stage "since a value holds at most 256 characters" (`gamemodes/resources/hmp-expeditions/README.md:112-114`). `systems.register` example `README.md:90`; `hmp_world_state` table `:129`. Usable for small global hub state; **too coarse and too capped for canonical campaign saves**. |
| `hmp-progression` campaign metadata API | **missing** | The resource exports only `progression`, `talents`, `flooFlames`, and `status` (`resources/hmp-progression/server/main.ts:30-33`); it exposes no campaign-save or campaign-metadata API. Its `gameSave` tables persist captured client claims (§2.6 above), not canonical campaign state. |
| **Native quest stage / objective / checkpoint state** | **missing** | No host member reads or writes quest stages; FieldGuide covers collections, challenges, locks, pages, beacons, keys (`types/hogwartsmp.d.ts:875-885`) — not quest progression. Save rows are opaque owner/name/value strings; no taxonomy maps them to quest stages (§6, Q5). |
| **Authoritative quest-completion signal** | **missing** | The only completion-adjacent signals are client-reported beacons and save rows, which "cannot authoritatively complete a quest or grant rewards" (`OPENCODE_PLAN.md:274-275`). |

### 2.7 Party, activities, spells, misc

| Capability | Status | Evidence |
|---|---|---|
| Lobby, membership, roles/teams, readiness, invitations, leader handoff, expiry, disconnect cleanup | source-verified | `resources/hmp-activities/README.md:3-6` (owns all of the above); explicitly does **not** own objectives, rules, damage, matchmaking, teleporting, instances, rewards, or UI (`:8-9`); scope modes incl. `virtualWorld`/`areaAndVirtualWorld` (`:102`; `types.d.ts:14,44-47`); `resources/hmp-activities/server/main.ts:19-25` (exports `definitions`, `sessions`, `invitations`, `status`; example definition `foundations:test-party`). |
| Session durability | source-verified | Activity session state is **ephemeral by design**; "the activity owner persists scores or history when it completes a session" (`resources/hmp-activities/README.md:9-10`; `types.d.ts:13` `HmpActivityState = "forming" \| "running" \| "completed" \| "cancelled"`). Canonical campaign saves must not live in activities or in `hmp-worldstate`/`hmp-progression` — they belong in `hmp-campaign`'s `hmp-mysql` tables (`OPENCODE_PLAN.md:245-257`). |
| Defined spells, spell lessons | declared, not live-tested | `types/hogwartsmp.d.ts:1332-1390` (`Spells.define`); `:1411-1421` (`SpellLearning.define` — client-only lesson, "it grants nothing"). |
| Keybinds, emote wheel | declared, not live-tested | `types/hogwartsmp.d.ts:1087-1130` (ArcaneMP `1.18`+). |
| World-space shapes | declared, not live-tested | `types/hogwartsmp.d.ts:1286-1309`. |
| Quest catalog / enumeration | **missing** | No host member lists native quests. |
| Party-scoped native quest session (start/stop/inspect) | **missing** | No host member starts or scopes a native quest. |
| Quest-stage transition events (server-observed) | **missing** | No typed or resource-forwarded event; `npcDied`-style events reach the server only via the generic overload (`types/hogwartsmp.d.ts:798`) and only for managed NPCs. |

## 3. Findings

**F1 — The contract has no quest surface.** No quest catalog, no quest start/stop, no stage or
objective state, no checkpoint events, no dialogue or cinematic primitives (`types/hogwartsmp.d.ts`
grep; §2.6, §2.7). The only quest-shaped facts in the repository are the `intro.*` travel places
(`types/hogwartsmp.d.ts:416-417`) and `WEK_01`, which is a documentation mention tied to a starting-gear
grant that HogwartsMP never runs (§2.1) — not a catalog entry, and not a selected proof quest.

**F2 — Native quest spawners are shut under both encounter policies on every supported host.**
`CHANGELOG.md:928-934`, `resources/hmp-world/README.md:43-49`, and `resources/hmp-world/types.d.ts:24-29`:
since HogwartsMP `1.10`, quest fights, dungeon scripted waves, and the beast-cage poachers never
spawn, and "a quest whose objective waits on defeating them stalls at that step." The policy is global;
there is no per-world or per-session scoping (`resources/hmp-world/server/internal.ts:32`,
`setEncounterPolicy`). Restoring generic save rows cannot make a quest co-op because the missing
actors are the objective itself. This audit covers the checked-in contract and resources; a private or
newer host could differ (§6).

**F3 — Save rows and beacons are client-reported native-state projection channels — not the only
server persistence, and not canonical campaign storage.** `player.setSaveData`/`setBeaconComplete`
(ArcaneMP `1.18`+) and their events are rate-limited, capped, and never rewarded
(`types/hogwartsmp.d.ts:452-455,776-779`; `COMPATIBILITY.md:136-145`;
`resources/hmp-progression/README.md:92-119`). They persist the misc save rows the game holds —
"Arithmancy doors, flying-key cabinets, moth frames, the Room of Admittance door and other story
beats" (`resources/hmp-progression/README.md:94-97`) — but carry no quest semantics: a row's
owner/name taxonomy is opaque and undocumented beyond those examples. They are the channels the
checked-in host currently exposes for projecting native state to a client; they are **not** the only
possible server persistence. Canonical campaign persistence is the resource-owned `hmp-mysql` layer
with `hmp-campaign` migrations (`OPENCODE_PLAN.md:245-257`), which exists today as a primitive
(`resources/hmp-mysql/README.md:3-12`).

**F4 — FieldGuide restore is the closest existing model for absolute state projection.**
`FieldGuide.restore` is "the way a save load is" with a structured result (`ok`, `reason`,
`mismatches`, `needsTravel`) (`types/hogwartsmp.d.ts:886-900`), and `hmp-progression` wraps it with a
restore-then-collect pattern — "the client must acknowledge it before any save is taken"
(`resources/hmp-progression/server/fieldguide.ts:9-15`). A quest-state projection should copy this
shape — server-held snapshot, client apply, acknowledge, bounded re-collect — but FieldGuide covers
collections/challenges/locks/pages/beacons/keys, not quest stages.

**F5 — Virtual worlds exist but are unproven for quest content.** `player.virtualWorld` and
`setVirtualWorld` are typed (`types/hogwartsmp.d.ts:369,548,550,598`), NPCs can be placed per
world+map (`resources/hmp-npcs/README.md:72-80`), yet `hmp-expeditions` documents instancing as
experimental because a host may silently ignore the write (`README.md:59-73`). Nothing proves native
quest actors, stage scripts, or dialogue respect a virtual world.

**F6 — Party primitives are ready; quest sessions are not.** `hmp-activities` owns lobbies, roles,
readiness, invitations, handoff, and cleanup, with a `virtualWorld` scope mode
(`resources/hmp-activities/README.md:3-10,102`; `server/main.ts:19-25`). What is missing is the host
side: a quest session scoped to a party and its world.

**F7 — The contract under-declares the host.** `World`, `Sanctuary`, `npcDied`, and other used members
are absent from the typed surface (§1). Any matrix row marked **missing** could be a declaration gap
rather than a host gap; only newer ArcaneMP source, maintainer documentation, or live instrumentation
distinguishes the two. This is why §6 exists, why the native provider must fail closed with a visible
reason rather than guess, and why §5 is a requirements contract for the ArcaneMP maintainers — if the
core is closed-source, those additions cannot be implemented in this repository (top callout;
`OPENCODE_PLAN.md:74-75,237-238`).

**F8 — Dungeon-map travel is declared and unit-tested, not live-verified.** `travelToMap` takes any
package path (`types/hogwartsmp.d.ts:414`), and `hmp-admin`'s unit test exercises travel routing
against the Azkaban dungeon path with a **mocked** transport and synthetic completion events
(`resources/hmp-admin/test/admin.test.ts:721-768`, mock at `:729`). No live-runtime travel evidence
exists in this repository. Party movement to a quest location is therefore plausible for known map
paths but unproven on a live host; the missing piece is knowing which path each quest starts at (F1).

## 4. Gap analysis against the plan's player flow

Plan step (`OPENCODE_PLAN.md:10-16`) → what exists → what is missing:

| # | Step | Exists today | Missing |
|---|---|---|---|
| 1 | Join, load a Foundations character | `hmp-core` + `hmp-characters` (§2.1) | — |
| 2 | Interact with a configurable story hub | `hmp-interact` + `hmp-ui` + `hmp-blips` (§2.5); small global hub state fits `hmp-worldstate` | — |
| 3 | Create/load a persistent server-owned campaign save | `hmp-mysql` shared SQL layer (§2.6); campaign tables are new `hmp-campaign` migrations (`OPENCODE_PLAN.md:245-257`) | The campaign schema and repository (Milestone 1); authoritative projection (F3, F4) |
| 4 | Invite party, ready up | `hmp-activities` (§2.7) | — |
| 5 | Choose a native campaign quest | — | Quest catalog + stable identifiers (F1) |
| 6 | ArcaneMP runs the content, syncs shared progress | Travel to known maps declared/unit-tested (F8); party scope modes | Quest session start/stop; stage/objective events; actor scoping (F1, F2, F5) |
| 7 | Server persists canonical progress, restores on reconnect/restart | `hmp-mysql` primitive; reward ledger; save-row/beacon capture (client-reported projection channels) | Authoritative completion; per-revision projection; checkpoint restore (F3, F4) |

## 5. Minimal ArcaneMP host additions

Every item below is **proposed**: the smallest change that closes one gap, in dependency order. Shapes
follow the plan's requirements (`OPENCODE_PLAN.md:205-235`) and the contract's existing idioms
(absolute apply + ack, `needsTravel`-style caveats, rate-limited claims). None of these exist in any
checked-in source. Per `OPENCODE_PLAN.md:237-238` this section is a requirements contract until the
ArcaneMP implementation and declarations exist — and if the ArcaneMP core is closed-source, these
additions cannot be implemented in this Foundations repository at all; they require maintainer support
or an updated public SDK/API (top callout; `OPENCODE_PLAN.md:74-75`).

**A. Quest catalog and stable identifiers** (read-only).
Host exposes: quest id, label, checkpoint/stage ids, whether the quest uses native spawners, and the
map/package path or named place where it starts. Dependency: none.
Acceptance: the catalog lists native quests with ids stable across a server restart; an unknown id is
refused with a reason. (`WEK_01` is not required — §2.1.)

**B. Party-scoped quest session.**
`QuestSession.start({ quest, players, world?, checkpoint? })`, `.stop(sessionId)`,
`.inspect(sessionId)`; server-authoritative, acknowledged with a session id and revision; stop removes
the quest's actors and restores the world. Dependency: A.
Acceptance: two players start one supported quest; both clients observe the same quest state; stop
leaves no actor behind.

**C. Authoritative stage/objective events.**
Server-observed `questStageChanged`, `questObjectiveCompleted`, `questCompleted`, `questFailed`, each
with quest id, session id, stage, participating players, and a monotonic revision. These must be the
host's own observations, not client reports (§2.6 claims stay claims). Dependency: B.
Acceptance: events fire on the server for every member of the session; a client-reported beacon during
the session changes nothing authoritative.

**D. Per-world spawner and actor scoping.**
The encounter/spawner gate becomes scopeable to a virtual world (or session), so quest fights and
scripted waves spawn **only** for the session's world, and two parties can run the same quest without
meeting. Dependency: B + proof that quest actors respect virtual worlds (F5, §6 Q3).
Acceptance: two concurrent sessions of the same quest; actors never cross; a player in world 0 sees
neither. Until proven, rely on the server-side lease below.

**E. Dialogue/cinematic observability and control.**
Start/stop native dialogue or a cutscene for the session, with a completion ack and per-member state;
at minimum an observable "in dialogue" state and a skip. Dependency: B.
Acceptance: both members see the same dialogue; the server knows when it ended; a refusal is acked
with a reason.

**F. Canonical quest-state projection.**
Server-owned writes (stage, checkpoint, flags) applied per member and acknowledged per revision, with
an explicit scope definition — per player, per session, per virtual world, or global — and a rule that
two parties never control the same quest actors. Pattern: FieldGuide's absolute restore + confirm +
bounded re-collect (F4). Dependency: B, C.
Acceptance: a member who disconnects mid-quest and rejoins is restored to the session checkpoint; a
stale revision is refused.

**Server-side concurrency — the `hmp-campaign` lease (no host API required).**
The single-live-native-session rule is an application concern of `hmp-campaign`, not a host addition:
the plan already places it server-side — "Launch atomically checks access/prerequisites and acquires
one campaign run lease" (`OPENCODE_PLAN.md:262`) and "Until ArcaneMP proves native quest isolation,
allow only one live native campaign session server-wide" (`:276`). Enforce it with `hmp-mysql` state
(e.g. a unique active-run constraint over `hmp_campaign_runs`, `:254-255`) plus the existing profile
lock idiom (`resources/hmp-progression/server/repository.ts:214-233`). ArcaneMP still owes B — safe
native-session start/stop/cleanup — so the lease can be released deterministically on stop, failure,
disconnect, and restart recovery.

**Older hosts.** Every addition above is ArcaneMP `1.18`-class surface at best. Foundations' rule
holds: feature-detect, and on any host where the required capability cannot be detected the native
provider answers `canLaunch(request): Promise<true | string>` (`OPENCODE_PLAN.md:166`) with a reason
string — it fails closed with a visible reason rather than degrading silently.

## 6. Open questions — newer source, maintainer confirmation, or live instrumentation

Each question names what resolves it: **(a)** newer ArcaneMP source, **(b)** ArcaneMP maintainer
documentation/confirmation, **(c)** live-game instrumentation on a supported host.

1. **Untyped quest events.** Does any supported host already raise quest-stage or objective events
   without a typed contract overload (like `npcDied`)? The contract exposes **no wildcard listener** —
   only typed events (`types/hogwartsmp.d.ts:726-797`) and one generic overload (`:798`) — so
   "capture every unknown event" is not possible from a resource alone. Resolving this needs (a), (b),
   host-side debug instrumentation, or **explicitly named candidate events** tested on a live host.
2. **Quest catalog contents.** Which quests exist, are their ids stable across patches, and which are
   co-op-capable at all? Needs (a), (b), or a catalog dump from a live host (c).
3. **Quest actors vs virtual worlds.** Do native quest spawners, stage scripts, and dialogue respect
   `virtualWorld`? Live test (c): two worlds, one quest each. Also gates §5-D.
4. **Per-world encounter policy.** Can `setEncounterPolicy` (`resources/hmp-world/server/internal.ts:32`)
   or a successor be scoped per world? Host source question (a).
5. **Save-row taxonomy.** Which `owner`/`name` values correspond to story beats and quest checkpoints?
   Live capture (c) of `playerSaveDataWritten` during instrumented quest runs; current documentation
   lists examples only — Arithmancy doors, flying-key cabinets, moth frames, the Room of Admittance
   door (`resources/hmp-progression/README.md:94-97`).
6. **Beacon names for checkpoints.** What beacon names (Merlin trials, Levioso statues, Incendio
   braziers — `resources/hmp-progression/README.md:96-97`) map to quest checkpoints, if any? Live
   capture (c) of `playerBeaconCompleted`.
7. **Dialogue observability.** Is there any host-observable dialogue/cutscene state today (player
   flags, events, `Game.lockControls` interplay)? Live instrumentation (c) or maintainer documentation
   (b).
8. **Epic vs Steam.** The Epic Games copy is marked Experimental (`COMPATIBILITY.md:14`) and its game
   data needs revalidation like any other build; quest behavior may differ per build. Confirm the
   proof quest on the supported Steam baseline (`COMPATIBILITY.md:13`, build ID `20773316`) before any
   adapter ships.
9. **Closed-source boundary.** Is the ArcaneMP dedicated-server core open enough for Foundations to
   implement §5, or do A–F require maintainer-side implementation and an updated public SDK/API
   declaration? Top callout; `OPENCODE_PLAN.md:74-75`.

## 7. What Foundations can ship today, without host changes

Not scaffolding for a mission engine — the plan forbids that (`OPENCODE_PLAN.md:391,393`). This is the
part of the player flow that is already supported, on which the campaign library and the **original**
episodic provider (second content source, `OPENCODE_PLAN.md:18-19`) can be built:

- Story hub: `hmp-interact` zones + `hmp-ui` menus + `hmp-blips` markers; small global hub state (hub
  placement, labels) fits `hmp-worldstate`. Canonical campaign state does not (§2.6).
- Party: `hmp-activities` definitions/sessions with roles and readiness (the `foundations:test-party`
  shape, `resources/hmp-activities/server/main.ts:24-25`).
- Campaign save: `hmp-campaign` migrations over `hmp-mysql` (`OPENCODE_PLAN.md:245-257`) — **not**
  `hmp-worldstate` (global across players, values ≤256 chars) and **not** `hmp-progression` (exports no
  campaign metadata API, `resources/hmp-progression/server/main.ts:30-33`). Rewards flow through the
  `hmp-progression` reference ledger (idempotent per character).
- Original providers: `hmp-npcs` (catalog-verified enemies, ownership, movement), `hmp-progression`
  (durable kill XP on `npcDied`), `hmp-doors`/`hmp-blips`/`hmp-ui` for gates, markers, and dialogue
  stand-ins. Original episodes reuse saves, parties, leases, and checkpoints but "do not define or
  emulate the native campaign adapter" and "must not become the abstraction that native quests are
  forced to imitate" (`OPENCODE_PLAN.md:309-311`).
- Native provider: an adapter behind the plan's `canLaunch(request): Promise<true | string>` boundary
  (`OPENCODE_PLAN.md:166`) that **fails closed on any host where the required capability cannot be
  detected** — answering "host lacks quest API <A–F>" with a visible reason — and becomes live only
  when §5 items exist and are detected. It must never silently substitute an Expedition-like
  recreation (`OPENCODE_PLAN.md:391`).

Conventions for the eventual `hmp-story` resource (from `gamemodes/README.md` and the
`hmp-expeditions` precedent, inspect-only): workspace at `gamemodes/resources/hmp-story`; config
`data/hmp-story.json` or `HMP_STORY_CONFIG`; TypeScript with unit + bundle tests; `npm run
release:check` enforces the dependency direction (a core resource never depends on a gamemode), the
Dockerfile `npm ci` stage, and `package-lock.json` (`gamemodes/README.md:34-38`); gamemodes release in
lockstep with the core pack (`gamemodes/README.md:16-20`).

## 8. Milestone 0 acceptance checklist

- [x] `HOST_CAMPAIGN_API.md` exists at the repository root (this file).
- [x] Capability matrix cites file:line for every row; no API is invented; every row carries exactly
      one evidence category (source-verified / declared-not-live-tested / client-reported / missing /
      proposed / unknown).
- [x] Travel claims use the three-tier distinction — declared contract / unit-tested behavior (mocked
      transport) / live-runtime verified (none in this repository) (§2.2, F8).
- [x] `WEK_01` is treated as a documentation mention only: not required in a future catalog, not
      selected as the proof quest (§2.1, §5-A).
- [x] The `BETA_TESTING.md:193-194` caveat is scoped to the client-reported **spell-cast** advisory
      event, not a general quest-completion event (§1, §2.6).
- [x] Canonical campaign persistence is `hmp-mysql` via `hmp-campaign` migrations; `hmp-worldstate`
      (global, ≤256-char values) and `hmp-progression` (no campaign metadata API) are documented as
      **not** campaign storage (§2.6, §4, §7).
- [x] Save rows and beacons are described as the currently exposed native-state projection channels,
      not the only possible server persistence (F3).
- [x] The single-live-native-session lease is `hmp-campaign` server-side concurrency design (no host
      API); ArcaneMP still owes safe native-session start/stop/cleanup (§5).
- [x] The fail-closed claim is scoped to "any host where the required capability cannot be detected,"
      not "every current host" (§5, §7).
- [x] No wildcard event capture is claimed; the paths to discover undeclared quest events are named
      (§6 Q1).
- [x] `hmp-world` quest-spawner policy audited under both encounter policies (§2.3, F2).
- [x] `hmp-progression` save-data behavior audited: `gameSave` capture/restore, save rows, beacons,
      FieldGuide (§2.6, F3, F4).
- [x] `hmp-expeditions` inspected for conventions only; no mission-engine scaffolding (§1, §7).
- [x] Minimal host additions A–F listed with dependency order and acceptance tests; the lease lives in
      §5's `hmp-campaign` concurrency note (§5).
- [x] Unknowns listed with the resolution path for each — newer source, maintainer documentation, or
      live instrumentation (§6).
- [x] Prominent closed-source statement: if the ArcaneMP core is closed-source, §5 cannot be
      implemented in this repository (top callout, F7, §6 Q9).
- [x] No commit, push, or GitHub-settings change; the deliverable is a working-tree file, and
      `git diff --check` / `git status --short` were run and are reported alongside this document.