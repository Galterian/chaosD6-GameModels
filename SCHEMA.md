# chaosD6-GameModels — definitions

One definition per file, `<kind dir>/<id>.json`, `id` = file name. A definition's identity is the sha256 of its
canonical JSON (`index.json`). Everything is set in the Warlords Battlecry 3 world; sprites are paths into
chaosD6-Resources (`assets/Sprites/...`).

| dir | schema | id | what |
|---|---|---|---|
| `races/` | `chaosd6.race/1` | `race_*` | a people: temper, village + person name parts, its buildings and NPCs, its village template |
| `buildings/` | `chaosd6.building/1` | `bld_<race>_*` | a race building: role, **bank** threshold (stat-buy, like the Dwarven Citadel), what it produces |
| `npcs/` | `chaosd6.npc/1` | `npc_<race>_*` | a villager / wanderer: role, home building, persona + lines, **agenda**, quests it gives, unit stats + deck |
| `monsters/` | `chaosd6.monster/2` | `mon_*` | a monster: its creature **card** (stats, life, deck, sprites) and its **agenda** |
| `villages/` | `chaosd6.village/1` | `vil_*` | a race's village template: layout, residents, cap, wanderers, reputation thresholds, quests |
| `quests/` | `chaosd6.quest/1` | `quest_*` | what a quest giver asks for (JsonLogic over the hero's archive) and what it gives |
| `charges/` | `chaosd6.charge/1` | `chg_*` | a Smith item: category (weapon / equipment / special / perk), kind, charges, effect + drawback text, picture |
| `lib/` | `chaosd6.agenda-lib/1` | `agenda_*` | named conditions + the role agendas definitions extend |

## Race

`{ schema, id, name, version, alignment, alignment_pct, temper, village, village_names: { prefix[], suffix[] }, person_names[],
buildings[], npcs[], card: { name, tags, resources } }` — a village is named prefix + suffix ("Silverleaf",
"Ashford"), its team is `"<Name> Village"`, its people are called "Aelindra, Elder of Silverleaf".

- `alignment_pct` (0..100, percent of good): High Elves 100 · Wood Elves 95 · Fey 85 · Knights 80 · Dwarves 75 ·
  Empire 70 · Barbarians 60 · Orcs 55 · Minotaurs 45 · Ssrathi 40 · Dark Dwarves 35 · Dark Elves 30 · Swarm 20 ·
  Daemons 15 · Plaguelords 5 · Undead 0. Two villages start at `100 − 2 × |gap|` with each other; under 40 they are
  at **war** (their people fight where they meet; the siege engines roll out). Every NPC carries its race's alignment; a
  hero starts at its character race's (50 for none) and moves ±5 with its deeds (helping an NPC: a quest, an envoy
  led, a wanderer walked home +5; attacking a villager who meant no harm −5). Monsters have none. A wanderer more
  than 30 apart from a hero is hostile to it. `alignment` (good / neutral / evil) picks the wall sprites.

## Building

`{ schema, id, name, version, race, role, bank: { stat, value }, blocks, produces: { npc, every_turns } | null, text,
card: { resources: { sprites: { base, construction?, info } } } }`

- `role`: `tower` (a watchtower / spire a hired builder raises), `centre` (the **relationship building** — exactly one per village, at the village centre: its card shows
  your reputation, the thresholds and the open quests), `keep`, `producer`, `temple`, `shop`, `lore`, `house`,
  `ministry` (the **Ministry of Foreign Affairs**: its card counts, live, how the village stands with every village
  found — a full village with a diplomat needs one).
- `bank`: the building is a fortress of that stat and value — stand within 1 hex and stat-buy it (a `stat` emission
  banks your stat once per action); at bank ≥ value it breaks (and costs you reputation with the village).
- `produces`: one unit of that NPC every `every_turns` turns while the village is below its cap (20 at most). The
  races of 2026-11-25 produce nobody: every resident who falls comes back instead (see Village).
- A building **brings back** the residents whose `home` it is: one who dies (or a diplomat who stays abroad as an
  envoy) is reborn there 20 turns later (an outpost's `fighter` 50), while the building stands; the builder comes back
  from the centre.

## NPC

`{ schema, id, name, version, race, role, home, persona, lines: { greet[], quest[], thanks[], lore[], warn[] },
agenda, quests[], unit: { stats: { vitality, world, matter, will }, life, actions_per_round, deck_effects[],
innate_effect }, card: { name, tags, resources: { wbc3_*, sprites: { idle, walk, attack, death, fidget, info } } } }`

- `role`: `quest_giver`, `storyteller` (tells you about the Dimension), `builder`, `healer`, `guard`, `villager`,
  `wanderer` (roams 50–100 hexes from its village centre), `smith`, `wizard`, `mercenary` (follows a hero the village
  welcomes, when asked), `trader` (barters: its quests with `consume: true`), `dragon` (guards the centre building),
  `engineer` (builds siege engines for a price), `trap_seeker` (see below), `siege` (a siege engine: only ever a follower), `diplomat` (says
  where the other villages are — direction, walking time — and how they stand; a hero may lead it to one: there it
  stays as the envoy, the two villages +5 % with each other and the hero +5 % with both, once per hero and pair; its
  `sabotage` quest pays for a spy mission instead: −5 % between the two, the hero +5 % with the diplomat's village;
  needs a `home`, its Ministry), `fighter` (the village host: falls on the people of villages at war with its own; walks
  out only while its village is at war; back 50 turns after it falls).
- `roles` (optional, 2026-11-29): `[secondary…]` — roles the NPC absorbed besides its primary `role` (other ROLES,
  not `siege` / `wanderer`, none twice). It keeps the abilities of all of them: talk topics, heal, the diplomat's
  escort / spy, … (the 11-unit village: quest giver + `guard`, storyteller + `healer`, trader + `diplomat`).
- `repairs: { rounds 1..6 }` (a `builder`): `rounds` actions in a row of Empty Posture next to a broken building or
  wall hex of its village put it back (`vfix:` / the wall piece). Since 2026-11-29 the builder for hire also repairs
  (builder + mason merged: `builds` and `repairs` together). A village has at most two builders.
- `talk` (optional): `[ { id, ask, say[] } ]` — the NPC's own questions in its card, next to the ones its role gives
  (who are you · a storyteller's news, dangers and villages · a guard's gate and roads · a wizard reading your cards ·
  a smith's arms · a mercenary's hire · a trader's wares · its quests / barters · your standing · farewell). `say` is
  rotated; `{village}`, `{name}` are filled. Ids `who news danger villages enter standing magic arms hire wares seek bye` are
  the engine's.
- `builds` (a builder only): `[ { id, ask, building, power: { kind: stance (code P|B) | mend | draw | explore } } | { id, ask, wall: true } ]`
  — what a hero who hired it can order ("Build a Watchtower here."): the race building's look on a free hex next to the
  hero (never inside a village), walkable, with that power for whoever stands on it; `wall` raises a Barricade.
  Since 2026-11-30 the entry with id `tower` (or `tower: true`) is a REAL tower owned by the hero (chaosD6
  `game/js/player-towers.js`): it blocks, shoots the owner's enemies within 4 once a turn, has 4 HP, and is torn down
  like a fortress (stat buy 40 of the element picked at build time); at most 3 of a hero's towers stand, and a hire
  raises at most 30 wall hexes. Every hire serves 100 turns, then the NPC walks home.
  `build_max` (1..10): how many of its buildings stand at once (the oldest comes down; walls and towers aside). Its price is one of its
  `quests`: a `consume` quest whose `allies` reward names the builder itself ("Hire me — pay one effect card").
- `life` = round(Σstats / 10) (ruling 2026-10-28). `deck_effects` are effect ids the unit casts.
- `unit.tags` (optional): `flying` — the unit passes over walls, scenery and labyrinth walls but lands on an open hex
  (a monster tagged `flyer` flies too). `unit.breath: { range 1..3 }` (a dragon must have one): the Breath Attack —
  each Attack strikes every enemy within `range`.
- `siege` (exactly the `siege` role): `{ kind: catapult | ballista | ram, class, min, max, speed? | rounds? }`. The
  engine plays only Empty Posture / Empty Move; its class is ready again at the start of each turn.
  `catapult` (min ≥ 2, max ≤ 4, `speed` hexes per action 1..4): a stone flies to the target hex and deals 1 damage to
  an enemy standing there when it lands. `ballista` (1..3): a bolt flies along the line through the target, 1 damage
  to each enemy on hexes 1..max as it passes. `ram` (max 1, `rounds` 1..6): next to a wall hex (labyrinth wall,
  village wall, Barricade) or a fortress for `rounds` actions in a row, not moving, it breaks it; a village wall costs
  the hero `building_broken` relationship. A siege engine gives no quests and builds nothing.
- An `engineer` sells engines: a `consume` (and `repeatable`) quest whose `allies` reward is one siege npc ("Build me
  a Catapult — pay one effect card"). One engine at a time per hero.
- A `wanderer` far from its village asks a hero "Shall I walk you home?" — walked inside its village's cleared disc
  it is home: the hero +5 % with that village (and +5 alignment).
- `trap_seeker` (2026-11-29): the wanderer once walked home lives in its village as its trap seeker. `rescued_from`
  (required for this role, only for it): the id of a `wanderer` NPC of the same race; one trap seeker per wanderer. Its
  unit is the wanderer's with `classes: [class_cleric]` and three `effect_super_sense` in `deck_effects`; it keeps one
  Super Sense standing. For hire (`hire` topic, like a mercenary); hired, it answers "Search for traps in front of us"
  (topic id `seek`, the engine's): it walks next to the hex ahead of the hero and taps its Cleric class (traps within 3
  are disabled) every action until another command. Line kind `traps` (what it says when told to search).
- `traps` (a `wizard` only, 2026-11-29): `{ max 1..20, rearm_turns 0..200, kinds: [ { effect_id, mode, n?, range? } ] }`
  — the wizard lays up to `max` traps at its village's key hexes (the gate road, the approaches on the ring
  `clear_radius + 2`, chokepoints between the wall and `clear_radius + 4`). `mode`: `damage` (the effect's trap
  damage), `lock` (`n` 1..6 lost actions), `banish` (thrown `range` 5..30 hexes away from the village). Each trap is a
  world edit `vtrp:<village id>:<slot>:<gen>` of the wizard (a sprung one gets a `gone` edit; the slot is laid again
  `rearm_turns` later). Traps are seen by units not hostile to the village and sprung only by hostile ones. Line kind
  `traps` (said while laying). Goal `lay_traps` (below).
- Line placeholders: `{need}`, `{reward}`, `{village}`, `{village_dir}`, `{village_dist}`, `{lore}`, `{lore_dir}`.
- A villager's team is its village's `"<Name> Village"`.

## Agenda (JsonLogic)

`agenda: { uses: <lib agenda name>, params: { ... }, rules: [ { id, when, goal } ] }` — the unit's own `rules` are
tried before the library agenda's, its `params` override the library's. Each action the unit takes the goal of the
**first** rule whose `when` holds (the last rule must be `when: true`). `{"cond": "<name>"}` inside a `when` is
replaced by the library's named condition.

The context a `when` reads (missing → null):

| var | fields |
|---|---|
| `me` | `life, life_max, q, r, dist_home, role` |
| `home` | `q, r` |
| `foe` | nearest hostile unit: `id, dist, life, life_max, war` (`war` 1: a villager of a village at war with mine) |
| `friend` | nearest friendly unit: `id, dist, life, life_max` |
| `stranger` | nearest human hero not of my side: `id, dist, dist_village, rep, quests_open, quests_ready` |
| `leader` | the hero a follower follows: `id, dist` |
| `village` | `id, name, radius, cap, units, alarm, broken (1: a builder that repairs has something to mend), traps_left (a wizard with `traps`: how many it can still lay now, else 0), rep: { hostile, enter, ally_all }` |
| `raid` | only while I am in my village's raid party and it gathers or marches (2026-11-29): `dist` (to the target), `lead` (1: I lead), `phase` (`gather` / `march`), `kind` (`den` / `village`), `to: { q, r }`, `leader: { id, q, r, dist }`, `muster: { q, r }` (2 hexes beyond the gate guard's post) (condition `raiding`) |
| `turn`, `params` | the turn, the agenda params |

Goals (`goal.do`): `flee`, `attack`, `cast`, `defend`, `approach`, `talk` (`say`: greet / quest / thanks / lore /
warn; `complete: true` hands out a ready quest), `return`, `patrol`, `wander`, `roam` (`min`, `max`), `build`
(`ring`; inside a walled village: tend the wall), `heal`, `follow`, `post` (`at`: `gate` / `gate_inner` / `home` — go
there and hold it; `wall` — walk the ring just inside the wall), `repair` (the mason: the nearest broken building /
wall hex of its village), `raid` (with the village's raid: wait at the muster outside the gate while it gathers, then march — the leader walks onto a den, the others close in), `lay_traps` (a wizard with `traps`: walk to the next open trap site, one action of Empty Posture on it, then the trap is armed; out through the gate when the site is outside the wall), `idle`. Library agendas of 2026-11-25: `wall_guard`, `mason`, `fighter`, `diplomat`;
condition `foe_at_war`. 2026-11-29: every village agenda fights an enemy near (`fight`: `foe_near` → attack, each
with its own `alert`); nobody runs from a foe at war; `quest_guard` (quest giver + guard: walks the wall inside),
`storyteller_healer`; `me.dist_wall` (hexes past the wall ring) with condition `far_from_wall` (`params.wall_leash`,
3 for the gate unit and the dragon: they never go farther from the wall); `village_broken`. A quest giver or storyteller inside a walled village meets a stranger outside at the gate's
inner hex. The village agendas (`villager`, `storyteller_healer`, `wanderer`, `quest_guard`) have the rule `raid`
(`raiding` → `raid`) right after `fight` (`quest_guard`: after `alarm`).

## Quest

`{ schema, id, name, version, race, giver, need_text, need, consume, rewards[], repeatable }`

- `need`: JsonLogic over `{ player: { archive: [ { kind: 'effect'|'skill'|'creature', id, tags } ] } }` — e.g.
  "has a Fireball": `{"some": [{"var": "player.archive"}, {"and": [{"==": [{"var": "kind"}, "effect"]}, {"==": [{"var": "id"}, "effect_fireball"]}]}]}`.
  The hero may have to find the effect / skill / monster on the map first; the giver checks when the hero is within 2
  (next to it, or across the village gate).
- `consume: true` (a trader's barter): handing it in gives up the first archive card that meets `need` on its own;
  only by asking ("Trade … → …"), never by walking past. `repeatable: true`: it can be done again.
- `rewards[]`: `{ kind: 'reputation', value }`, `{ kind: 'allies', count, units[] }` (villagers join the hero and follow
  it), `{ kind: 'effect', id }`, `{ kind: 'skill', id }` (a card into the archive), `{ kind: 'enter' }`,
  `{ kind: 'sabotage' }` (a diplomat's `consume` quest only: one spy mission — "Spy on <village> for me").

## Village

`{ schema, id, version, race, size?, team: "{name} Village", radius, clear_radius, cap, layout: [ { building, at: [dq, dr] } ],
residents: [ { npc, at, post? } ], wanderers: { ring: [50, 100], npcs[] }, reputation: { unit: "percent", start,
hostile, enter, ally_all, building_broken, villager_attacked, trespass, threat_radius }, quests[], wall?, raid? }`

- `wall: { radius, gate: [dq, dr], name, text, sprites: { joint, horizontal, vertical } }` — an unpassable ring of
  `radius` (between `radius` and `clear_radius`) around the centre; the one gap is `gate`, a corner hex of the ring
  (on an axis: `[0, R]`, `[R, 0]`, `[R, -R]`, …). Corners draw `joint`, the two flat sides `horizontal`, the rest
  `vertical`. A walled village has exactly one resident with `post: "gate"`, standing right outside the gate
  (`gate × (R+1)/R`); give it the `gate_guard` agenda: it steps onto the gate to bar a stranger the village does not
  welcome yet and steps back for a welcome one. A resident with `post: "outside"` (the storyteller)
  waits between the wall and the cleared edge, never next to the gate, so a stranger gets quests and news there.
  `post: "centre"` (a dragon only) stands next to the centre building (distance 1) and guards it. `post: "wall"` (the quest
  giver + guard) starts on the ring just inside the wall (distance `radius − 1`) and walks it.
- A full village (2026-11-29) has 11 units, roles merged, in this slot order: 1 the gate unit, 2 the dragon, 3 quest
  giver + guard (`post: "wall"`), 4 storyteller + healer, 5 trader + diplomat, 6 the builder (for hire + repairs),
  7 engineer, 8 wizard, 9 smith, 10 mercenary, 11 the wanderer (`wanderers.npcs`); no fighters — everyone fights. The
  cap stays 20 (the fallen are reborn); the Ministry of Foreign Affairs in its layout. Layout 2's siege engines walk
  out only for a war party or while the village is attacked.
- `raid` (full villages only, 2026-11-29; game/village-raid.mjs): `{ den_radius: 50, cooldown_turns: 30, wait_turns: 25,
  max_turns: 150, respawn_turns: 50, max_party: 6, reward: 10, ally_price: 10, ally_units: 3, ally_radius: 150,
  party_roles: [quest_giver, storyteller, smith, wizard, engineer, wanderer] }` (integers; `party_roles` NPC roles, no
  `siege` / `dragon` / `fighter`, at least `max_party` of them). The GateKeeper prepares a raid when (a) a known den not
  broken lies within `den_radius` (or a found village is at war with it), (b) the village is at full strength (every
  resident slot alive; at its cap if it produces), (c) `cooldown_turns` passed since the last raid ended — one at a time.
  It asks the nearest hero (talk topic "Join the raid on <target>?", a HUD notice); the party (quest giver + guard
  leads; a rescued wanderer too) marches when a hero joins or after `wait_turns`. Success: the den broken, or the enemy
  village's GateKeeper killed — each joined hero alive gets +`reward` %. A raider who falls is ready again
  `respawn_turns` later. The trader + diplomat may call a village at peace within `ally_radius` of the target: it sends up
  to `ally_units` of its people, the two villages pay `ally_price` % of their relation. The GateKeeper never leaves.
  World edits: `vrd:` / `vrde:` (the raid, its end), `vrj:` (a hero joined), `vraid:` (+10), `vally:` (the allies'
  price), `dgone:` / `dden:` (a den guardian fallen / the den broken). An NPC's `lines.raid` (the GateKeeper's,
  `{target}` / `{hero}`) is said when a hero joins.
- Dens (2026-11-29, game/js/dens.js): a map dungeon named den / lair / hive / nest / burrow / warren has 2–3 guardian
  monsters (from the seed + hex, home = the den) instead of a lurker; it is broken for good when every guardian fell and
  a raider stood on it for one action. Towers (layout 2): 4 HP from world edits (`vtwr:` hits since the last rebuild);
  once a turn each standing tower throws a stone (1 damage) at the nearest enemy of its village within 4; an Attack from
  next to it or a siege shot takes 1 HP; a hero's first hit on a tower costs `building_broken`.

- `size: "outpost"` (was `"hamlet"` until 2026-11-28): a smaller village (no wall, a few buildings and people). The map picks a full template for a cell
  as always, then turns 40 % of the cells away from the spawn into the outpost of the same race (`OUTPOST_RATE`).
  A race needs a full village before it may have an outpost. Layout 2 (new dimensions, js/villages.js villageTemplate) halves every template on the fly: wall radius, building and resident distances, wanderer ring, threat radius; it adds 4 wall towers (N/E/S/W, `bld_<race>_tower`) and the siege engines of the race (`role: "siege"`) posted inside (`post: "siege"`).
- Offsets are axial hex offsets from the centre. The map (chaosD6 `game/js/villages.js`) puts one village per 200×200
  hex cell, ≥ 100 hexes from any other, and one near every spawn; its race is a hash pick among the templates.
- Relationship, in percent (0..100): a hero starts at 65 − |the hero's alignment (live) − the village race's
  `alignment_pct`| / 2, rounded half up (2026-11-29 #2: the same goodness 65, a gap of 50 → 40, 100 → 15; neither
  `start` nor `start_same_race` is read). Each raid of the village the hero joined and survived to its success adds `raid.reward` (+10). Each quest done adds its `reputation` reward
  (+5); hurting a villager (`villager_attacked`, −5, once per villager — a kill of the same one adds nothing), breaking
  one of its buildings (`building_broken`, −5) and each walk inside the wall below `enter` (`trespass`, −5) lower it.
  Under `hostile` (40) the village attacks the hero within `threat_radius` of its centre (a wanderer also within 6 of
  itself); at `enter` (70) the gate opens; at `ally_all` (90) every villager fights at the hero's side.
- Each village wears its own team colour (a hash of the map seed and the village, never green or red); the people of
  a village that counts you an ally (and its villagers following you) show the ally green.

## Monster

`chaosd6.monster/2` (since 2026-11-25 — the creature cards moved here from chaosD6 `data/creatures.json`):
`{ schema, id, name, version, race, temper, agenda, card: { name, tags[], resources, version, data, logic?, rebalance_links? } }`

- `card` IS the creature the game plays: `version` = the card's semver, `data` = { stats { vitality, world, matter,
  will }, life = round(Σstats/10) (ruling 2026-10-28), actions_per_round 1..4, dice_pattern, innate_effect,
  on_action_rider, behavior, deck_effects[] … }, `resources` = its WBC3 unit (wbc3_*, sprites, sounds), `logic` its
  JsonLogic block, `rebalance_links` the monsters / effects it is balanced against.
- chaosD6 compiles the cards into its catalog's `creatures` collection (served as `/data/creatures.json`); the
  card's version history before the move stays in chaosD6 git (`data/creatures.json`, a frozen record).
- `chaosd6.monster/1` (`{ …, creature, agenda }`, an agenda only) still loads: `creature` must be a /2 monster of this
  repo or a built-in chaosD6 creature — another body for the same card.

## Charge

`chaosd6.charge/1` (2026-11-29, memory project_smith_charges): an item a village **Smith** puts temporary charges on.
`{ schema, id: chg_*, name, version, category, kind, charges, text: { effect, drawback }, card: { resources } }`

- `category`: `weapon` (spent by an Attack), `equipment` (Block), `special` (Move), `perk` (Posture); Empty actions
  spend nothing. One item per category at a time; a new one replaces the old.
- `kind`: the rule the game applies (chaosD6 `game/charges.mjs`, all in the resolver): `bow`, `great_axe`, `spears`,
  `hammer`, `katana`, `shield`, `heavy_armour`, `parry`, `disarm`, `sunder`, `move_behind`, `sprint`, `squeeze`,
  `hide`, `charge`, `martial_arts`, `steal` — the engine's `CHARGE_KINDS` list; a kind it does not know fails the check.
- `charges`: 1..20 (Spears 10). The price is one skill card of the hero's deck (gone for this game, the profile keeps
  it). Charges are temporary: never in the profile, lost on death or when leaving the dimension.
- `text.effect` / `text.drawback`: the lines the Smith's menu and the action-card tooltip show.
- `card.resources.sprites.info.path`: the WBC3 unit picture shown over the A / B / M / P card with the charges left.
- A Smith offers the catalog's charges when its npc has the `smith` role (`npc.charges`: an optional id list to
  narrow it — smith only). `charges` is a reserved talk id.
