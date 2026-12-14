# ArcaneMP Native Co-op Campaign — OpenCode/Qwen Plan

## Goal

Build a reusable co-op campaign system for the **ArcaneMP dedicated server** that makes supported parts
of the installed Hogwarts Legacy campaign playable by a party in one server session.

Player flow:

1. Players join an ArcaneMP dedicated server and load their Foundations characters.
2. They interact with a configurable story hub in the world.
3. They create or load a persistent server-owned campaign save.
4. They invite party members and ready up.
5. They choose either a supported Hogwarts Legacy campaign quest or original episodic content.
6. ArcaneMP runs the selected content for the party and synchronizes shared progress.
7. The dedicated server persists canonical progress and restores it after reconnects/restarts.

The native Hogwarts Legacy campaign is the primary product. Original co-op missions, quests, and bosses
are a second content source built on the same campaign, party, hub, and persistence library.

## Important correction

Do **not** build story mode on top of `hmp-expeditions`. That gamemode may be inspected only for this
repository's TypeScript, testing, bundling, cleanup, and `hmp-activities` usage conventions.

This project should create a new reusable campaign library for ArcaneMP. Native campaign integration
must be driven by verified ArcaneMP host capabilities, not by translating the campaign into expedition
stages and calling it native co-op.

## Platform terminology

- Runtime/deployment target: **ArcaneMP dedicated server**.
- Game content/runtime being coordinated: **Hogwarts Legacy**.
- Reusable scripting/resource layer: this fork of `arcane-mp/foundations`.
- The local contract file is still named `types/hogwartsmp.d.ts`. Treat that filename as historical
  repository terminology; use ArcaneMP in new user-facing documentation and code comments unless an
  existing API/type name requires otherwise.

## Verified capability boundary

The checked-in ArcaneMP contract and Foundations resources currently expose useful primitives:

- connected players, characters, positions, areas, regions, and virtual worlds
- teleport and limited map/place travel
- NPC creation, movement, ownership, combat events, and cleanup
- interactions, UI, blips, doors, inventory, spells, XP, Floo flames, and audio policy
- generic game save rows via `playerSaveDataWritten` and `player.setSaveData`
- completed beacons via `playerBeaconCompleted` and `player.setBeaconComplete`
- Field Guide synchronization

The checked-in public contract does **not** expose verified APIs for:

- enumerating native Hogwarts Legacy quests
- starting a native quest for a server party
- reading or setting native quest stages/objectives
- authoritative quest-stage transition events
- party-scoped native quest actors and scripted encounters
- native dialogue choice synchronization
- native cutscene synchronization
- party-scoped native quest-world isolation

Do not invent these APIs.

`resources/hmp-world/README.md` also documents a major constraint: current host policy suppresses native
quest/dungeon spawners. Otherwise they can spawn on only one client; when suppressed, objectives waiting
on those actors stall. Restoring generic save rows alone therefore cannot make the campaign co-op.

The project needs two coordinated deliverables:

1. Foundations resources for campaigns, hub UX, parties, persistence, and provider lifecycle.
2. A clearly specified ArcaneMP dedicated-server host extension for native quest sessions, objective
   state, actors, dialogue, and cleanup.

If those host features exist in a newer/private ArcaneMP contract, locate and document the real API
before using it. Otherwise write the required host contract and report the dependency honestly.

## Correct repository architecture

### 1. `resources/hmp-campaign`

Create a reusable core Foundations resource. It owns:

- persistent campaign saves and membership
- campaign provider registration
- provider capability reporting
- party/session coordination through `hmp-activities`
- canonical checkpoint revisions
- per-member native-state projection tracking
- run leases and recovery
- idempotent effects/rewards
- lifecycle events and public exports
- the ArcaneMP native campaign adapter interface

Suggested organization:

```text
resources/hmp-campaign/
  server/
    main.ts
    service.ts
    repository.ts
    migrations.ts
    sessions.ts
    projections.ts
    capabilities.ts
  shared/types.ts
  test/
  scripts/build.mjs
  package.json
  tsconfig.json
  types.d.ts
  README.md
  LICENSE
```

This library must not contain quest-by-quest Hogwarts Legacy content.

### 2. `gamemodes/resources/hmp-story`

Create the presentation/content consumer. It owns:

- the in-world story hub
- campaign browser and party menus
- the Hogwarts Legacy campaign provider/catalog
- verified ArcaneMP native quest adapters and compatibility mappings
- original episodic mission provider
- administrator diagnostics and authoring tools

It depends on `hmp-campaign`. A core resource must never depend on the gamemode.

```text
gamemodes/resources/hmp-story/
  server/
    main.ts
    hub.ts
    menu.ts
    native-provider.ts
    original-provider.ts
  client/main.ts
  content/native/
  content/episodes/
  test/
  scripts/build.mjs
  package.json
  tsconfig.json
  types.d.ts
  README.md
  LICENSE
```

Only create files with implemented responsibilities; do not generate empty architecture.

## Campaign provider design

`hmp-campaign` must be content-agnostic. Define a provider contract supporting native and original
providers without pretending that they execute identically.

Conceptual responsibilities:

```ts
interface CampaignProvider {
    id: string;
    kind: "native" | "original";
    capabilities(): CampaignProviderCapabilities;
    entries(context: CampaignContext): Promise<CampaignEntry[]>;
    canLaunch(request: CampaignLaunchRequest): Promise<true | string>;
    launch(context: CampaignRunContext): Promise<CampaignRunHandle>;
    restore(context: CampaignRunContext): Promise<CampaignRunHandle>;
}
```

Names should be adapted to repository conventions. The important separation is:

- `hmp-campaign` owns access, persistence, party membership, run leases, and lifecycle.
- The provider owns content-specific execution and cleanup.
- Native and original providers share campaign saves and UX but may use different runtime adapters.
- Unsupported provider capabilities must be explicit and visible in the menu.

## Native campaign execution target

The native provider must coordinate the real Hogwarts Legacy quest runtime through ArcaneMP:

```text
campaign selected at hub
  -> ArcaneMP party formed and readied
  -> server acquires campaign run lease
  -> adapter confirms quest compatibility
  -> canonical checkpoint projected to every member
  -> party travels to the native quest location
  -> ArcaneMP starts one party-scoped native quest session
  -> quest actors, encounters, interactions, dialogue, and objectives synchronize
  -> ArcaneMP reports authoritative checkpoint/objective revisions
  -> dedicated server commits canonical campaign progress
  -> completion unlocks the next entry and cleans up the quest session
```

Do not claim native campaign support if the implementation instead recreates the quest using custom
interaction zones and managed NPC waves.

## Required ArcaneMP dedicated-server host contract

During the first milestone create `HOST_CAMPAIGN_API.md`. It must describe verified existing features
and specify the minimum missing host functionality:

1. **Native quest catalog**
   - Stable quest and checkpoint identifiers.
   - Prerequisites and compatibility metadata.

2. **Party-scoped quest sessions**
   - Start, restore, inspect, and stop a native quest for defined players.
   - Stable server-side session handle.
   - Clear server-wide versus virtual-world isolation rules.

3. **Authoritative objective lifecycle**
   - Current stage/objective and monotonic revision.
   - Checkpoint, advance, failure, and completion events.

4. **Quest actor/encounter replication**
   - Spawn scripted actors once for the party.
   - Ensure party actions advance one shared objective.
   - Deterministic cleanup on stop, failure, disconnect, or restart recovery.

5. **Dialogue and choices**
   - Leader, vote, or first-interactor policy.
   - Branch selection replicated to all members and reported to the server.

6. **Cinematics**
   - Synchronized play/skip/join behavior, or an explicit unsupported state and fallback.

7. **Canonical save projection**
   - Apply server-owned quest state to each member and acknowledge success for a specific revision.

8. **Isolation**
   - Define which state is per player, quest session, virtual world, or global.
   - Prevent multiple parties from controlling the same quest actors.

Do not present proposed API names as existing. The host document is a requirements contract until the
ArcaneMP implementation and declarations exist.

## Dedicated-server save model

The server owns canonical co-op progress. A player's local Hogwarts Legacy state is a projection while
participating, not the source of truth.

Use `hmp-mysql` migrations in `hmp-campaign`.

### Core tables

- `hmp_campaign_saves`: owner, name, provider, content version, active quest/checkpoint, monotonic
  revision, status, validated provider state, timestamps.
- `hmp_campaign_members`: campaign, character, role, joined/last-played timestamps.
- `hmp_campaign_progress`: campaign, provider entry, status, checkpoint, completion information,
  validated provider state.
- `hmp_campaign_runs`: run/campaign/provider/entry IDs, activity session, ArcaneMP native session handle,
  starting/final revisions, status, result, optional virtual world, recovery metadata, timestamps.
- `hmp_campaign_projections`: campaign/member/revision, apply status, adapter version, error, timestamps.
- `hmp_campaign_effects`: stable effect key, target, type, status, validated payload, timestamps.

Transactions:

- Campaign creation plus owner membership is atomic.
- Launch atomically checks access/prerequisites and acquires one campaign run lease.
- Checkpoint commits use monotonic revision or optimistic concurrency.
- Completion commits progress before retryable external rewards.
- Never hold SQL transactions open while waiting for players, UI, travel, or host events.

## Parties and authority

- Persistent campaign membership belongs to `hmp-campaign` MySQL tables.
- Live party membership, invitations, leadership, ready checks, and lifecycle use `hmp-activities`.
- Do not use `hmp-core.groups` as parties.
- Clients request actions; the server validates membership, character, leader, prerequisites, distance,
  provider capability, projection revision, and active run.
- Generic save rows and beacons are client-reported and cannot authoritatively complete a quest or grant
  rewards.
- Until ArcaneMP proves native quest isolation, allow only one live native campaign session server-wide.

## Hub and menus

Do not hard-code a guessed Hogwarts entrance coordinate. Add an administrator placement flow:

```text
/story admin hub here
/story admin hub status
/story admin hub clear
```

Store the area, optional region, position, radius, and label. Register it through `hmp-interact`. The
administrator should choose a safe space after checking native doors, NPCs, Floo Flames, and prompts.

Initial `hmp-ui` menu:

- Continue campaign
- Create/load campaign save
- Campaigns shared with this character
- Party and invitations
- Hogwarts Legacy campaign
- Original episodes and bosses
- Completion/history
- ArcaneMP compatibility/status

Use a custom HTML UI only after the campaign service and native proof work.

## Original content

Original episodes are a provider built on `hmp-campaign`. They may use `hmp-interact`, `hmp-npcs`,
`hmp-inventory`, `hmp-progression`, `hmp-blips`, and `hmp-ui`.

They reuse saves, parties, leases, checkpoints, menus, and effects. They do not define or emulate the
native campaign adapter. An original mission engine must not become the abstraction that native quests
are forced to imitate.

## Asset/content boundary

The code should make the user's installed Hogwarts Legacy content accessible through ArcaneMP; it must
not redistribute extracted proprietary assets.

- Do not commit extracted dialogue, cinematics, audio, models, textures, or game scripts.
- Prefer stable identifiers resolved by ArcaneMP against the installed game.
- Keep compatibility mappings versioned and reviewable.
- Document unsupported quests and behavioral differences.

## Milestones

### Milestone 0 — ArcaneMP capability audit

- Read `types/hogwartsmp.d.ts`, `resources/hmp-world`, and the `hmp-progression` save-data code.
- Inspect any newer ArcaneMP dedicated-server source/contracts available to the user.
- Create `HOST_CAMPAIGN_API.md` with an evidence-backed capability matrix.
- Select one native Hogwarts Legacy quest for the first proof only after identifiers can be discovered
  through legitimate ArcaneMP instrumentation.
- Specify the minimal host additions and acceptance tests.
- Do not scaffold an Expedition-derived substitute.

### Milestone 1 — `hmp-campaign`

- Add the reusable resource, public types, provider registry, capability reporting, migrations,
  repository, membership, revisions, leases, projections, effects, and unit tests.
- Integrate package lock, Dockerfile staging, release packaging, and docs.

### Milestone 2 — `hmp-story` hub

- Add the consumer gamemode, configurable hub, campaign menus, party UX, and status diagnostics.
- Native launch remains disabled with a clear reason until the ArcaneMP adapter is available.

### Milestone 3 — ArcaneMP native adapter/probe

- Implement only verified host APIs with runtime version/capability gates.
- Instrument the selected proof quest's launch, stages, actors, dialogue, checkpoint, and completion.

### Milestone 4 — One real native co-op quest

- Launch one actual Hogwarts Legacy quest for at least two players.
- Synchronize native actors/objectives and document dialogue/cinematic policy.
- Persist checkpoints and handle reconnect, failure, cleanup, restart recovery, and completion.

### Milestone 5 — Compatibility library

- Add native quests individually through versioned adapters/mappings.
- Classify them as supported, partial, blocked, or unsafe.
- Add regression fixtures for checkpoints and cleanup.

### Milestone 6 — Original episodes

- Add original quests and bosses as a separate provider using shared campaign infrastructure.

### Milestone 7 — Multi-party native isolation

- Attempt this only when ArcaneMP proves party/virtual-world scoping for every quest component.

## First native-proof acceptance criteria

- Two players load one server-owned campaign and ready at the hub.
- ArcaneMP launches an actual supported native quest session.
- Both players see the same relevant native quest actors.
- Both can contribute to the shared objective where appropriate.
- Dialogue/choices follow a documented party policy.
- ArcaneMP reports authoritative monotonic stage/checkpoint changes.
- Reconnect restores the server's canonical safe checkpoint.
- Duplicate/stale client events cannot advance progress.
- Completion survives restart and unlocks the correct next entry.
- Cleanup removes the quest session/actors without corrupting the shared world.
- Unsupported server versions/quests are disabled with an actionable explanation.

## OpenCode/Qwen rules

1. Read this plan completely before editing.
2. Inspect `git status` and preserve all user changes.
3. The deployment target is ArcaneMP dedicated server.
4. Verify every host/Foundation API in local or supplied source.
5. Never invent native quest support or substitute a custom Expedition-like mission silently.
6. Keep native campaign integration separate from original episodes.
7. Begin with the capability audit, not generated scaffolding.
8. Make unsupported states visible and testable.
9. Do not commit extracted game assets, credentials, or generated output.
10. Do not push, publish, or change GitHub settings without explicit permission.

## First OpenCode prompt

```text
Read OPENCODE_PLAN.md completely. Perform Milestone 0 only for the ArcaneMP dedicated-server target.
Audit the checked-in host contract, hmp-world quest-spawner policy, and hmp-progression save-data
behavior. Create HOST_CAMPAIGN_API.md with an evidence-based capability matrix and the minimal ArcaneMP
host additions required to launch and synchronize one real native Hogwarts Legacy campaign quest for a
co-op party. Do not scaffold an Expedition-derived mission engine. Do not invent existing APIs or guess
quest/save identifiers. Clearly identify questions requiring newer ArcaneMP source or live-game
instrumentation. Do not push.
```
