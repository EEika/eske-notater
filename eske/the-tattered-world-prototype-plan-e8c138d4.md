+++
schema_version = 3
id = "01a2796f-01da-7321-8658-8319e8c138d4"
kind = "note"
state = "open"
created_at = "2026-12-15T11:20:47Z"
updated_at = "2026-12-15T11:20:47Z"
title = "The Tattered World - Prototype Plan"
tags = ["note", "tattered_world"]
log_seq = 1
+++

# The Tattered World — Prototype Plan

Dec 1, 2026 · @Espen Eika

## Purpose and principles

Find the fun first, then build the foundation under it. Each phase ends with a gate: a question that must be answered yes before moving on.

- **Fun before infrastructure.** The ledger, signing and sync only matter if an evening in the Tattered World is worth coming back to.
- **One verb at a time.** Prototype the smallest playable thing, playtest it with friends, then add the next.
- **Story-beat granularity.** An event only enters the ledger if it reads as a sentence of the story. Movement and combat ticks stay real-time.
- **Casual and kind.** Decay toward a floor, never to zero. Coming back after a break should feel like a homecoming, not a punishment.
- **I write the code.** AI is for inspiration, technical lookup and sparring: paste code in for review, not for generation.

## Phase 0: Tabletop session

Run one evening in the Tattered World as game master, with paper and dice, before writing more code. It is the cheapest playtest there is, and your friends are the target audience.

- [ ] Write down 5–10 moments you want friends to retell the next day ("we barely got home before the materials dissolved").
- [ ] Make simple paper rules: materials have a stability number, bonding raises it, time away lowers it.
- [ ] Prepare one expedition into the void and one walk home.
- [ ] Prepare one NPC village with a custom the players must learn (and perhaps a worshipped mundane item).
- [ ] Run the session and note what made them lean in and what made them bored.
- [ ] Afterwards, ask each friend: what was the best moment?

**Gate:** at least one moment came up that everyone wanted more of. That moment decides what Phase 1 builds.

## Phase 1: First playable verb

Build the smallest version of the best moment from Phase 0 in the existing Knute setup. The default candidate: one void, one unstable material, and the walk home with a friend.

- [ ] One zone (one room actor) with a void area and a safe area.
- [ ] One material that can be gathered in the void.
- [ ] Stability as plain state in the room actor: drops over time, rises while carried. No ledger yet.
- [ ] Visible feedback in Godot: the material flickers, cracks or fades as it destabilises.
- [ ] Two players over the existing client-commands and server-events.
- [ ] Playtest with one or two friends and watch, without explaining.

**Gate:** carrying something unstable home together is fun on its own, before any history, building or progression. If not, try the next moment from Phase 0 before building more.

Keep it deliberately hacky. This phase tests the feeling, not the architecture.

## Phase 2: knute-ledger crate

A new pure crate holds the event format: no async, no networking, no Godot, unit tests only. It can be built in parallel with Phase 1, since it is a good evening project on its own.

- [ ] `EventBody` with a version byte, kind, parents per stream `(StreamId, Hash)`, required signers and an approximate in-world time.
- [ ] Canonical encoding (look at `postcard` or `borsh`; never JSON).
- [ ] Event ID = BLAKE3 hash of the canonical body bytes.
- [ ] `SignedEvent` = body + signatures, kept outside the hash. Ed25519, ideally via iroh's own key types.
- [ ] Validation: hash matches, every required signer has signed.
- [ ] Tests: tampering breaks the hash, a missing co-signature is rejected, two transfers with the same parent are detected as a fork.

**Gate:** all tests pass, and you can explain to yourself why each field exists.

Keep it out of `knute-proto`: wire DTOs change often, but signed bytes must stay identical forever. Proto can carry `SignedEvent` as opaque bytes.

## Phase 3: Bonds and projections in Knute

Connect the ledger to the game: the room actor writes story beats, and stability is derived from them instead of being plain state.

- [ ] The room actor appends events for its zone (single writer per stream comes for free with actors).
- [ ] `Bonded` and `BondRenewed` events; decay calculated deterministically from `last_renewed` and elapsed time, never logged per tick.
- [ ] Encounter summaries: count usage in the actor, write one `FoughtTogether` beat when the encounter ends.
- [ ] Bilateral `Gift`: proposal via client-command, signature request via server-event, both signatures, then append.
- [ ] Item history transfers, the bond resets (or partly carries over for gifts).
- [ ] SurrealDB: an append-only `event` table (id = hash, raw signed bytes) plus graph edges as projections.
- [ ] A rebuild command that deletes all projections and recreates them from events.
- [ ] Print an item's history as text.

**Gate:** rebuilding projections gives the same state, and an item's printed history reads like a short story.

## Phase 4: Sanctuary and remembering

Add the first shared goal and let history become something players use, not just something stored.

- [ ] Sanctuary: a protected radius and a member capacity, both derived from accumulated bånd.
- [ ] A visible void edge that presses on the border.
- [ ] Expansion as a group ritual, recorded as one event.
- [ ] Taking in a new member as an event co-signed by existing members; guests stay temporarily.
- [ ] Decay toward a floor, plus a reunion bonus so re-bonding is faster than first bonding.
- [ ] Remembering at the campfire: players recall shared events from the ledger to strengthen a bond.

**Gate:** after a few weekly sessions, the group cares about its sanctuary and a week away does not feel punishing.

## Later, only when needed

These ideas are kept on file but not built until the earlier phases prove the fun.

| Idea | What it adds | Build when |
| --- | --- | --- |
| Cohort rules and treaties | Same event judged differently by different groups | A second group or NPC village exists |
| NPC villages with customs | Social puzzles, learning what is polite or a crime | Phase 0 shows players enjoy it |
| Relics and authored lore | Village history written as synthetic events, derived by the same code as player items | Item history works (Phase 3) |
| Witnesses and gossip | Reputation depends on what each observer knows | Several NPCs remember players |
| Room handoff | Moving players between room actors: the tent scene change, and the base for portals, pockets and wrecks | Right after the Christmas demo |
| Portals | Bonds between places: stable when used, collapse when abandoned; the world map as a graph of relations | Room handoff works |
| Pocket dimensions | Spaces bigger inside (the tent), sized by the owner's bånd; anchored to items; lost pockets with history | Room handoff works |
| Lost voidcraft and dungeons | Unstable industrial-era wrecks with time pressure, logbook lore, procedural parts; can be rescued as a mobile base | Portals or pockets work |
| Cross-host sync | A player's history travels between hosts, via a separate host-to-host ALPN; portals to other players' worlds | Players actually move between hosts |
| Trust weighting and sybil protection | Co-signatures weighted by the observer's bond with the signer | Strangers play together |
| Steam release | Invites carry the iroh endpoint ID, own iroh-relay, cloud saves | The game is fun for people other than your friends |

## Reference

**Key decisions so far**

- Event ledger, not a blockchain: signatures and hash links, no consensus or mining.
- Two kinds of traffic: real-time state on datagrams, story beats in the ledger.
- Room actors are the authority for their zone; entity streams follow the entity between zones.
- Bilateral events (bonds, gifts, oaths) require both parties' signatures.
- Canonical signed bytes are the truth; SurrealDB holds them unchanged plus rebuildable projections.
- Value comes from history over time and diversity of companions, which works against factory production.

**Storage estimate:** about 0.5 KB per event. Four friends playing 3 hours weekly at story-beat granularity is about 40 MB a year raw, roughly 100 MB with SurrealDB indexes. Logging every hit would be about 11 GB a year, so granularity matters more than storage.

**Open questions**

- What do players do in a typical evening? (Phase 0 answers this.)
- What does a bond to an item contain, compared with a bond to a person?
- Is a player's identity the same key as the device's iroh key, or a player key that delegates to devices?
- Does a base fade when its builders stop meeting?
- Aura (area of influence derived from bånd): is it the core verb for bonding, interaction and combat?
