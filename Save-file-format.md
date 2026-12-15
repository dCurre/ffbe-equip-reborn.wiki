# Save file format

For developers of other FFBE projects: how to write a JSON file that the **Data import** page of
[FFBE Equip Reborn](https://ffbeequipreborn.com/) can import. If you only want to import your own save, read
[[Export and import data]].

- [Choose a format](#choose-a-format)
- [How a file is read](#how-a-file-is-read)
- [Ids](#ids)
- [Full save](#full-save): [roster](#roster), [inventory](#inventory-and-consumables),
  [vision cards](#vision_cards), [enhanced equipment](#exvius_equipment_growth), [Espers](#beasts),
  [progress](#progress), [Colosseum](#exvius_colosseum), [best scores](#best-scores)
- [Optional fields (not read yet)](#optional-fields-not-read-yet)
- [Complete example](#complete-example)
- [List files](#list-files)
- [Reference tables](#reference-tables)
- [Test your file](#test-your-file)

## Choose a format

| | Full save | List files |
|---|---|---|
| Shape | one JSON object | one JSON array per file |
| Content | units, consumables, inventory, vision cards, Espers, stages, missions | units, consumables, inventory (with vision cards) **or** Espers |
| Ids | catalogue rows with `fullSave`: those of [FFBE Offline](https://github.com/Elvlin/exvius-offline), checked | catalogue rows with `listFile`: those of the site |
| Pick it when | your project uses the same ids and layout as FFBE Offline | your project uses the ids of the site data, or has only part of the data |

## How a file is read

- A `.json` file, UTF-8, plain JSON (no comments, no trailing commas).
- One file per import. The site recognises the kind from the content, not from the name:
  1. an object whose `roster` is an array, where **every** entry has a string `master_id` and a number `level`:
     **full save**;
  2. otherwise an array, tried in this order: [units](#unit-list), [consumables](#consumable-list),
     [Espers](#esper-list), [inventory](#inventory-list). **Every** entry must pass the checks of a kind: one wrong
     entry and the file is not that kind;
  3. an empty array, or a full save with an empty `roster`, is refused as empty. Anything else is refused as
     unknown.
- The page shows what it found and what it ignores. Nothing is written until the user presses **Import**.
- The user must be logged in with Google: the data is saved in their Google Drive.
- An import **replaces** the data, it never merges the two. What a full save does not have is erased.
- Keys the site does not know are ignored. [Optional fields](#optional-fields-not-read-yet) are ignored too, for now.

## Ids

Every unit, item, vision card and consumable id you can write is in the **id catalogue**,
[`importIds.json`](https://ffbeequipreborn.com/ALL/importIds.json). Look up the entry there and write its `id`: you
do not have to build ids yourself. An extract:

```json
{
  "version": "2026.11.29.38",
  "units": [
    { "id": "100000105", "name": "Rain", "copy": "5★", "siteId": "100000102", "fullSave": true, "listFile": true },
    { "id": "800000105", "name": "Rain", "copy": "5★", "siteId": "100000102", "fullSave": true, "listFile": false }
  ],
  "items": [
    { "id": "302000100", "name": "Broadsword", "type": "sword", "siteId": "302000100", "fullSave": true, "listFile": true },
    { "id": "210000501", "name": "Storming Bevelle", "type": "visionCard", "siteId": "210000501", "fullSave": true, "listFile": true }
  ],
  "consumables": [
    { "id": "250000010", "fragmentOf": "Cloud (FFVII REMAKE)" }
  ]
}
```

| Field | In | Meaning |
|---|---|---|
| `id` | all | the id to write in your file |
| `name` | units, items | name on the site |
| `copy` | units | which copy the id is: `1★`–`7★`, `NVA` (awakened to NV), `NV` (born NV), `NV+` |
| `type` | items | kind of item; `visionCard` for the vision cards, `materia` for the materia |
| `siteId` | units, items | the unit or item the site stores |
| `fullSave` | units, items | `true`: the id can be written in a [full save](#full-save) |
| `listFile` | units, items | `true`: the id can be written in a [list file](#list-files) |
| `fragmentOf` | consumables | the units the fragment awakens (both formats) |

- Take a row with `true` for your format. In a full save an id without such a row is ignored: in FFBE Offline the
  same number can be another unit or item (`301002400` is a list file id; in a full save it is `870000001`).
- Write only the ids of the catalogue. Others are ignored, or imported as something you did not mean.
- Units and items are separate lists: the same number can be a unit and a vision card.
- `version` is the FFBE Offline release the full save ids were checked against.

If an entry is missing or wrong, [open an issue](https://github.com/dCurre/ffbe-equip-reborn/issues).

Other public data, with their own ids:

| File | Content |
|---|---|
| [`data.json`](https://ffbeequipreborn.com/ALL/data.json) | equipment and materia (`tmrUnit`: the unit an item is the TMR of) |
| [`espers.json`](https://ffbeequipreborn.com/ALL/espers.json), [`esperBoards.json`](https://ffbeequipreborn.com/ALL/esperBoards.json) | Espers and their boards |
| [`events.json`](https://ffbeequipreborn.com/ALL/events.json), [`storyChapters.json`](https://ffbeequipreborn.com/ALL/storyChapters.json), [`missionChallenges.json`](https://ffbeequipreborn.com/ALL/missionChallenges.json) | stages of the events and of the story, and their bonus objectives |

## Full save

| Key | Needed | If it is missing from the file |
|---|---|---|
| `roster` | **yes**, not empty | the file is not a full save |
| everything else | no | the site erases that data: a full save replaces all of it |

> **A full save replaces everything.** A section that is missing or empty (`[]`, `{}`) says that the user owns nothing
> of it, and the site erases what it had. A unit without `affinity_points` has its TMR / STMR complete; one without
> `favourite` is not a favourite.
>
> The units are always replaced by the ones of `roster`.

The enhanced copies of `exvius_equipment_growth` are added to the copies of `inventory.equipment`, so that count must
not include them.

Only `roster` is checked when the file is recognised. Respect the types below: a wrong type in another section
can stop the import or lose entries.

### `roster`

One entry for **each copy** owned: three copies of a unit are three entries.

| Field | Type | Needed | Meaning |
|---|---|---|---|
| `master_id` | string | yes | id of the unit **at the rarity of this copy** |
| `level` | number | yes | level of the copy: the Builder uses it (7★ and NV copies under 101 count as 101) |
| `affinity_points` | array of 2: number, numeric string or `""`; or `null` | no | TMR and STMR progress of the copy, 0 to 1000 (1000 = obtained). `""` = 0. Values are limited to 0–1000. `null`: the unit has no TMR in your game, counted as complete |
| `favourite` | `1` / `0` | no | favourite unit. One favourite copy is enough |
| `nv_ex_level` | number | no (0) | EX level of an NV copy, limited to 0–3 |
| `limit_ex_level` | number | no (0) | over levels, 0–10 |
| `lb_level` | number | no (maximum) | Limit Burst level |
| `stat_pots` | array of 6 numbers | no (0) | pots used, **doors included**: HP, MP, ATK, DEF, MAG, SPR |

**The unit id.** `master_id` is the `id` of a row of `units` in the [catalogue](#ids) with `fullSave`: every rarity
of a unit has its own id. For example, Rain:

| `master_id` | Imported as |
|---|---|
| `100000102` to `100000106` | base copy, 2★ to 6★ |
| `800000102` to `800000106` | the same copies, under their other ids |
| `100000107` | 7★ copy |
| `100000117` | NV copy (awakened) |

- Ids starting with `9` (moogles, items stored as units) are skipped and not counted.
- **Do not add Brave Shift forms** as entries: a form is not another copy. They are not in the catalogue.

**What the site stores**, per unit:

| Stored | From |
|---|---|
| base, 7★, NV and NV+ copies | the ids of the copies |
| TMR still to farm | copies with TMR below 1000 |
| STMR still to farm | 7★ and NV copies with STMR below 1000 |
| EX level | `nv_ex_level` of each NV copy |
| favourite | `favourite` |
| level, EX level, over levels, LB level, pots of the strongest copy of each rarity | `level`, `nv_ex_level`, `limit_ex_level`, `lb_level`, `stat_pots` |

The strongest copy is the one with the higher `level`, then EX level, over levels, pots and LB level. The Builder loads
these values when "Only owned units" is checked.

The skill enhancements of a copy are read from `exvius_sublimation.skills["<instance_id>"]`, an object
`{ "<base skill id>": "<skill id it is at>" }` (`instance_id` is the one of the `roster` entry). A copy that is not
listed, or a save without the section, has no enhancement.

Missing optional fields:

- `affinity_points` missing: the entry counts as complete (1000 / 1000).
- `affinity_points: null`: same as without it (complete). Use it for a unit that has no TMR in your game, so it is
  not listed as still to farm and the file shows it is on purpose.
- `favourite` missing: the unit is not a favourite.
- TMR moogles recorded on the site are erased (the save does not have them).

### `inventory` and consumables

```
inventory.equipment[] = { item_id, count }
inventory.items[]     = { item_type, item_id, count }
```

| Field | Type | Meaning |
|---|---|---|
| `item_id` | number or string | id of an `items` row of the [catalogue](#ids) |
| `count` | **number** | copies owned, **equipped ones included** |
| `item_type` | number | `20` consumable, `22` materia; every other type is ignored |

- `equipment` holds weapons, armour and accessories, **without the enhanced copies** (they go in
  [`exvius_equipment_growth`](#exvius_equipment_growth), and would be counted twice here).
- Materia are the `items` with type `22`.
- Consumables are the `items` with type `20` and a `count` above 0. Their ids are not checked. The Items tab of My inventory
  shows the ones the site knows (about 5100 consumables of the game); the others are stored, and the fragments of the
  [catalogue](#ids) also awaken the units.
- Equipment and materia entries with the same id are added up. Send one entry per consumable: of two with the
  same id only the last is kept.
- What each unit has equipped is not read.

### `vision_cards`

One entry for **each copy**.

| Field | Type | Meaning |
|---|---|---|
| `vc_id` | **string** | id of a `visionCard` row of the [catalogue](#ids) |
| `level` | number | level of this copy (stored for cards that have more than one level) |

### `exvius_equipment_growth`

The enhanced copies: one entry per copy.

```
exvius_equipment_growth.items["<any unique key>"] = { item_id, abilities: [ { id } ] }
```

| Field | Type | Meaning |
|---|---|---|
| `item_id` | string or number | id of the enhanced item |
| `abilities[].id` | string or number | [skill id of the enhancement](#enhancements) |

Each entry adds one copy of the item. Only the first 3 abilities are read; an unknown skill id is dropped, the copy
stays. Other fields (such as `kind`) are ignored.

### `beasts`

The Espers owned.

| Field | Type | Meaning |
|---|---|---|
| `esper_id` | string | [Esper number](#espers), `"1"` to `"21"` |
| `rarity` | number | 1 to 3. Another value: the Esper is left out |
| `level` | number | limited to the range of the rarity: 1★ 1–30, 2★ 30–40, 3★ 40–60 |
| `board` | string | [unlocked nodes, hexadecimal](#esper-board); `""` = none |

If at least one Esper number is known, the Espers of the file replace **all** those on the site: send every Esper
owned. SP spent is not checked.

### `progress`

| Field | Type | Meaning |
|---|---|---|
| `cleared_missions` | array of numbers or numeric strings | ids of the stages cleared: `dungeons[].missions[].id` in `events.json` and `storyChapters.json` |
| `cleared_challenges` | object: stage id → array of objective ids | bonus objectives completed |

Of an objective id only the **last digit** is read: the position of the objective in the stage.

- Positions can start at 0 (`11101010`, `11101011`, …) or at 1 (`109701011`, `109701014`, …).
- If the lowest digit of a stage is 0 the positions are counted from 0, otherwise from 1.
- So **always include the first objective** ("Complete the quest") of a stage you list. Without it, a stage counted
  from 0 with only `…2` would be read as the second objective instead of the third.
- A stage with an empty array is skipped.

Both lists replace the ones on the site when they are not empty. Stage ids the site does not list do no harm.

### `exvius_colosseum`

```
exvius_colosseum.rounds["<round id>"] = { boss_wins }
```

| Field | Type | Meaning |
|---|---|---|
| `rounds` | object: round id → object | the rounds you played |
| `rounds[id].boss_wins` | number | times the boss of the round was beaten; **more than 0** marks the round as completed |

The round id is `level * 10000 + rank * 100 + round`: level 1 Beginner, 2 Intermediate, 3 Advanced; rank 1 to 5 for
D, C, B, A, S; round 1 to 5. So `10101` is Beginner D-1 and `30505` is Advanced S-5. The ids are those of the
Colosseum tab of the Events page, which stores them with the cleared stages: the cleared stages of the site are
`progress.cleared_missions` plus the Colosseum rounds beaten, and a full save replaces them together. Other fields of
the rounds (`points`, `battles`, `wins`) are ignored.

### Best scores

The best score of a stage is shown in the Events page. Two sections are read; a stage without a score shows nothing.

| Section | Read | Stage |
|---|---|---|
| `exvius_tfa.seasons["<season>"]` (Clash of Wills) | `mission` and `best_score`, both numbers or numeric strings | `mission` is the id of the stage |
| `exvius_parade.seasons["<season>"].bests["<stage id>"]` (Dark Visions) | the score is in the field `7HSK9eBV` (name as written by FFBE Offline), a number or numeric string | the key of `bests` is the id of the stage |

Only scores above 0 are kept. A season of `exvius_parade` lists the stages of the episode, so a stage you never played can
hold the maximum score instead of 0: copy the field as the game wrote it. A full save without these sections erases the
scores stored on the site.

## Optional fields (not read yet)

The site **ignores** everything in this section today: it changes nothing in an import. The site may read some of it
in the future, so a project that has these data can already put them in its full save. The names and shapes are
those of FFBE Offline. All of them are in the [complete example](#complete-example).

### `source`

The only field of this page that FFBE Offline does not write. Add it if your file is made by another project.

| Field | Type | Meaning |
|---|---|---|
| `source.name` | string | name of your project |
| `source.version` | string | version of your project or of its export |

The import summary shows it ("Game: FFBE ReVision 2026-12-02"), so the user sees which file they chose. A file
without `source`, or without a usable `name`, is considered a file of FFBE Offline. The ids must be those of the
[catalogue](#ids) in every case.

### Units, equipment and teams

| Field | Type | Content |
|---|---|---|
| `roster[].instance_id` | string | unique key of the copy, used by the teams |
| `roster[].exp`, `total_exp` | number | experience |
| `roster[].lb_exp` | number | Limit Burst experience |
| `roster[].equipment` | object, slots `"1"` to `"6"` → item id (string, `"0"`: empty) | `1` weapon, `2` second hand, `3` head, `4` body, `5` and `6` accessories |
| `roster[].materia` | array of materia ids (string, `"0"`: empty) | equipped materia |
| `roster[].vision_card` | string: `"0-<user_vc_id>"`, or `""` | equipped vision card, one of `vision_cards` |
| `vision_cards[].user_vc_id` | string | unique key of the card copy |
| `vision_cards[].exp`, `total_exp` | number | experience of the card |
| `beasts[].exp`, `cp`, `reset_count`, `board_unlocked` | number, number, number, string | other data of an Esper |
| `party.active_deck` | number | team in use |
| `party.decks[]` | `{ id, name, members: [ { member_type, disp_order, instance_id } ] }` | saved teams; `instance_id` is the one of `roster`, `disp_order` the position (0 to 4), `member_type` 0 or 1 |
| `beast_decks` | object, team `"0"` to `"9"` → 5 numbers | Esper number of each position (0: none) |

### Account

| Section | Fields |
|---|---|
| `version` | number: version of the save format of FFBE Offline |
| `meta` | `slot`, `created_utc`, `client_build`, `note` (strings), `offline_started` (boolean), `overlay` (array) |
| `identity` | `user_id`, `handle_name` (strings) |
| `rank` | `level`, `exp`, `nrg` (numbers), `nrg_regen_anchor_utc` (string), `last_up` (`before_level`, `before_exp`, `before_nrg`, `to_level`, `to_exp`, `to_nrg`: numbers; `at`: string) |
| `currencies` | `lapis_free`, `lapis_paid`, `gil`, `friend_point` (numbers) |
| `profile` | `serial_login_count`, `player_emblem_id`, `gift_id` (numbers), `message`, `decorate_home_vc_id` (strings), `owned_emblems` (array of numbers) |
| `orbs` | `clsm`, `event`, `equip_grow`, `tfa`: each `{ point, anchor_utc }` |
| `counts` | `unit`, `storage`, `friend`, `equip_item`, `item`, `materia`, `material_item` (numbers) |
| `capacity_add` | the fields of `counts`, and `vision_card` (numbers) |
| `login_bonus` | `month`, `last_advance` (strings), `day` (number), `issued_rewards` (object: month → number) |
| `catchup` | `total_login_days`, `serial_days`, `ladder_bit`, `ladder_tier`, `campaign_day` (numbers), `last_advance`, `campaign_id` (strings), `welcome_done` (boolean), `granted` (array) |
| `anniversary` | `last_issued` (string), `issued_total` (number) |

> `identity` and `profile.message` are personal data. The site does not read them. Leave them empty in a file you
> share, for example to report a problem.

## Complete example

This file has every section, every case and every [optional field](#optional-fields-not-read-yet). It imports as
described in the comments and in the table below. **JSON has no comments:** to try the import, use
[full-save-example.json](https://raw.githubusercontent.com/wiki/dCurre/ffbe-equip-reborn/full-save-example.json),
the same file without them.

```jsonc
{
  // The project that made the file
  "source": { "name": "MyProject", "version": "1.0" },
  // Account: from here to "anniversary", slot, rank, currencies, capacities and login bonuses
  "version": 2,
  "meta": {
    "slot": "main",
    "created_utc": "2026-01-01T00:00:00Z",
    "client_build": "ver.9.0.0",
    "overlay": [],
    "note": "",
    "offline_started": true
  },
  // Personal data: leave it empty
  "identity": { "user_id": "", "handle_name": "" },
  "rank": {
    "level": 100,
    "exp": 0,
    "nrg": 100,
    "nrg_regen_anchor_utc": "2026-01-01T00:00:00Z",
    "last_up": {
      "before_level": 99,
      "before_exp": 0,
      "before_nrg": 0,
      "to_level": 100,
      "to_exp": 0,
      "to_nrg": 100,
      "at": "2026-01-01T00:00:00Z"
    }
  },
  "currencies": { "lapis_free": 1000, "lapis_paid": 0, "gil": 50000, "friend_point": 0 },
  "profile": {
    "serial_login_count": 1,
    "player_emblem_id": 0,
    "message": "",
    "decorate_home_vc_id": "",
    "gift_id": 0,
    "owned_emblems": []
  },
  "orbs": {
    "clsm": { "point": 0, "anchor_utc": "2026-01-01T00:00:00Z" },
    "event": { "point": 0, "anchor_utc": "2026-01-01T00:00:00Z" },
    "equip_grow": { "point": 0, "anchor_utc": "2026-01-01T00:00:00Z" },
    "tfa": { "point": 0, "anchor_utc": "2026-01-01T00:00:00Z" }
  },
  "counts": { "unit": 0, "storage": 0, "friend": 0, "equip_item": 0, "item": 0, "materia": 0, "material_item": 0 },
  "capacity_add": {
    "unit": 0,
    "storage": 0,
    "friend": 0,
    "equip_item": 0,
    "item": 0,
    "materia": 0,
    "material_item": 0,
    "vision_card": 0
  },
  "login_bonus": { "month": "2026-01", "day": 1, "last_advance": "2026-01-01", "issued_rewards": { "2026-01": 1 } },
  "catchup": {
    "total_login_days": 1,
    "last_advance": "2026-01-01",
    "serial_days": 1,
    "ladder_bit": 0,
    "ladder_tier": 0,
    "campaign_id": "",
    "campaign_day": 0,
    "welcome_done": false,
    "granted": []
  },
  "anniversary": { "last_issued": "", "issued_total": 0 },
  // READ. Required. One entry per copy owned; the units on the site are replaced by these
  "roster": [
    // Rain 2★, favourite 0, TMR to farm ("" = 0), with its experience, limit burst and what it has equipped
    {
      "master_id": "100000102",
      "level": 2,
      "affinity_points": [ "", "" ],
      "favourite": 0,
      "instance_id": "1000000000001",
      "exp": 0,
      "total_exp": 13,
      "lb_level": 1,
      "lb_exp": 0,
      "equipment": { "1": "302000100", "2": "0", "3": "404000200", "4": "0", "5": "0", "6": "0" },
      "materia": [ "504010010", "0", "0", "0" ],
      "vision_card": "0-2000000000001"
    },
    // Rain 5★ under its other id (full save only). Favourite, TMR obtained
    {
      "master_id": "800000105",
      "level": 80,
      "affinity_points": [ "1000", "" ],
      "favourite": 1,
      "instance_id": "1000000000002"
    },
    // Marie 7★. TMR obtained, STMR to farm (500 of 1000)
    {
      "master_id": "100005807",
      "level": 100,
      "affinity_points": [ "1000", "500" ],
      "favourite": 0,
      "instance_id": "1000000000003"
    },
    // Aileen 5★. The progress can be numbers too: TMR to farm
    {
      "master_id": "100005905",
      "level": 80,
      "affinity_points": [ 250, 0 ],
      "favourite": 0,
      "instance_id": "1000000000004"
    },
    // Aileen NVA (awakened to NV), EX level 2
    {
      "master_id": "100005917",
      "level": 120,
      "nv_ex_level": 2,
      "affinity_points": [ "1000", "1000" ],
      "favourite": 0,
      "instance_id": "1000000000005"
    },
    // Shiloh NV (born NV), STMR to farm
    {
      "master_id": "342000307",
      "level": 120,
      "nv_ex_level": 0,
      "affinity_points": [ "1000", "" ],
      "instance_id": "1000000000006"
    },
    // Shiloh NV+, EX level 3. Without affinity_points (or with null) the copy counts as complete
    { "master_id": "342000327", "level": 130, "nv_ex_level": 3, "instance_id": "1000000000007" },
    // Rain -Revenge of the Lost Nation- NV+, EX level 1
    { "master_id": "891000001", "level": 120, "nv_ex_level": 1, "instance_id": "1000000000008" },
    // TMR moogle (id starting with 9): skipped, not counted
    { "master_id": "904000103", "level": 1, "instance_id": "1000000000009" },
    // IGNORED: this id has no full save row in the catalogue
    { "master_id": "401008507", "level": 100, "instance_id": "1000000000010" }
  ],
  // READ. Stages cleared and bonus objectives
  "progress": {
    // ids of the stages cleared
    "cleared_missions": [ "1110101", "1110201", "10970101" ],
    // stage id: objective ids. Only the last digit is read, the position in the stage
    "cleared_challenges": {
      // positions counted from 0: all four objectives
      "1110101": [ "11101010", "11101011", "11101012", "11101013" ],
      // first and fourth
      "1110201": [ "11102010", "11102013" ],
      // positions counted from 1: first and fourth
      "10970101": [ "109701011", "109701014" ]
    }
  },
  // READ. Colosseum: Beginner D-1 beaten (boss_wins above 0), D-2 played but not completed
  "exvius_colosseum": {
    "rounds": { "10101": { "boss_wins": 1 }, "10102": { "boss_wins": 0 } }
  },
  // READ. Best score of a stage: a Clash of Wills season...
  "exvius_tfa": {
    "seasons": { "710401": { "mission": "71040101", "best_score": 50000 } }
  },
  // ...and a Dark Visions episode (the score is in the field "7HSK9eBV")
  "exvius_parade": {
    "seasons": { "955": { "bests": { "9550502": { "7HSK9eBV": "167400" } } } }
  },
  // READ. Every Esper owned; board is a hexadecimal string, one bit per node
  "beasts": [
    // Siren 3★ level 60, first two nodes ("e" = bits 0, 1, 2; bit 0 is the center)
    {
      "esper_id": "1",
      "rarity": 3,
      "level": 60,
      "board": "e",
      "exp": 0,
      "cp": 0,
      "reset_count": 0,
      "board_unlocked": ""
    },
    // Ifrit 1★ level 30, no node
    {
      "esper_id": "2",
      "rarity": 1,
      "level": 30,
      "board": "",
      "exp": 0,
      "cp": 0,
      "reset_count": 0,
      "board_unlocked": ""
    }
  ],
  // READ. One entry per copy
  "vision_cards": [
    // Acting Debut!
    { "vc_id": "208000201", "level": 1, "user_vc_id": "2000000000001", "exp": 0, "total_exp": 0 },
    // Storming Bevelle, first copy
    { "vc_id": "210000501", "level": 10, "user_vc_id": "2000000000002", "exp": 0, "total_exp": 1500 },
    // Storming Bevelle, second copy with its own level
    { "vc_id": "210000501", "level": 3, "user_vc_id": "2000000000003", "exp": 0, "total_exp": 0 },
    // a card written with its full save id
    { "vc_id": "873100001", "level": 1, "user_vc_id": "2000000000004", "exp": 0, "total_exp": 0 }
  ],
  // READ. Equipped items included, enhanced copies excluded
  "inventory": {
    // weapons, armour, accessories
    "equipment": [
      // Broadsword, 2 copies without enhancements
      { "item_id": 302000100, "count": 2 },
      // Bronze Helm
      { "item_id": 404000200, "count": 1 },
      // the dagger 301002400 of the site, written with its full save id
      { "item_id": 870000001, "count": 1 },
      // IGNORED: 301002400 has no full save row (see the line above)
      { "item_id": 301002400, "count": 1 }
    ],
    // item_type: 20 consumable, 22 materia, any other is ignored
    "items": [
      // consumable: Cloud fragment
      { "item_type": 20, "item_id": 250000010, "count": 142 },
      // count 0: not stored
      { "item_type": 20, "item_id": 250000020, "count": 0 },
      // materia: Libra, 3 copies
      { "item_type": 22, "item_id": 504010010, "count": 3 },
      // other type: ignored
      { "item_type": 23, "item_id": 999999999, "count": 1 }
    ]
  },
  // READ. The enhanced copies, one entry each (the key only has to be unique)
  "exvius_equipment_growth": {
    "items": {
      // ABI-MK2 Controller: Auto-Regen 4, MP cost -10%, MAG +15%
      "1520000000": { "item_id": "1100000702", "abilities": [ { "id": "417030" }, { "id": "916041" }, { "id": "410415" } ] },
      // third copy of the Broadsword: ATK +15%
      "1520000001": { "item_id": "302000100", "abilities": [ { "id": "410215" } ] },
      // Bowie Knife: special enhancement; the unknown skill 999999 is dropped
      "1520000002": { "item_id": "301001700", "abilities": [ { "id": "450950" }, { "id": "999999" } ] }
    }
  },
  // Saved teams; instance_id points to a copy of "roster"
  "party": {
    "active_deck": 0,
    "decks": [
      {
        "id": 0,
        "name": "Team 1",
        "members": [ { "member_type": 0, "disp_order": 0, "instance_id": "1000000000001" } ]
      }
    ]
  },
  // Esper number of each position of a team (0: none)
  "beast_decks": { "0": [ 1, 0, 0, 0, 0 ] }
}
```

| Entry | Result |
|---|---|
| `100000102`, `800000105` | two base copies of Rain (2★ and, translated to `100000105`, 5★). The first has the TMR to farm. Favourite |
| `100005807` | Marie 7★: TMR obtained, STMR to farm |
| `100005905` | Aileen 5★ base copy, TMR to farm (progress as numbers) |
| `100005917` | Aileen NVA, EX 2 |
| `342000307` | Shiloh NV, STMR to farm |
| `342000327` | Shiloh NV+, EX 3; no `affinity_points`, so complete |
| `891000001` | translated to `100045227`: NV+ copy, EX 1 |
| `904000103` | moogle: skipped, not counted |
| `401008507` | no `fullSave` row (another unit on the site): **ignored** |
| `302000100` | 2 copies plus 1 enhanced (ATK +15%) = 3 |
| `404000200` | 1 copy |
| `870000001` | translated to `301002400` |
| `301002400` | no `fullSave` row: **ignored** (write `870000001`) |
| `250000010` | consumable (Cloud fragment), 142 |
| `250000020` | count 0: not stored |
| `504010010` | materia, 3 copies |
| item type `23` | ignored |
| vision cards | `208000201` level 1; two copies of `210000501` (levels 10 and 3); `873100001` translated to `336000101` |
| `1100000702` | one copy with Auto-Regen 4, -10% MP, MAG +15% |
| `301001700` | one copy with its special enhancement (`450950`); the unknown skill `999999` is dropped |
| Esper `1` | Siren 3★, level 60, two nodes (`e` = center and the first two nodes) |
| Esper `2` | Ifrit 1★, level 30, no node |
| `10101`, `10102` | Colosseum: Beginner D-1 completed, D-2 not (no boss win) |
| `71040101`, `9550502` | best score 50,000 and 167,400 in the stage |
| [optional fields](#optional-fields-not-read-yet) | ignored |
| stages | 3 stages cleared; objectives 1–4 of `1110101`, 1 and 4 of `1110201`, 1 and 4 of `10970101` (counted from 1) |

The smallest valid full save is below. It replaces the units of the user with this one and leaves the rest as it is:

```json
{ "roster": [{ "master_id": "100000102", "level": 1 }] }
```

## List files

The format of the old FFBE Equip. Use the ids of the [catalogue](#ids) rows with `listFile`. Each file replaces
only its own kind of data.

### Unit list

One entry per copy, up to 9999.

| Field | Type | Needed | Meaning |
|---|---|---|---|
| `id` | string, 9–10 characters | yes | `id` of a `units` row of the [catalogue](#ids) with `listFile` |
| `level` | number, 0–130 | yes | level of the copy, used by the Builder with "Only owned units" |
| `tmr` | number, 0–1000 | yes | TMR progress |
| `stmr` | number, 0–1000 | no (1000) | STMR progress, for 7★ and NV copies |
| `exRank` | number | no (0) | EX level, limited to 0–3 |
| `favourite` | `true` | no | favourite; the favourites already on the site are kept too |
| `tmrId` | string, 1–10 characters | for moogles | id of the TMR item the entry is for |

Two ids starting with `9` are read; the others are skipped:

- `904000103`, TMR moogle: `tmr` is its value (250 = 25%), for the unit whose TMR item is `tmrId`;
- `904000115` with `tmr` below 1000: one more TMR to farm for the unit whose TMR item is `tmrId`.

The old fields `pots`, `doors` and `enhancements` are not used: leave them out (a wrong value rejects the file).

```json
[
  { "id": "100000105", "level": 80, "tmr": 1000, "favourite": true },
  { "id": "100005807", "level": 100, "tmr": 1000, "stmr": 500 },
  { "id": "100005917", "level": 120, "tmr": 1000, "stmr": 1000, "exRank": 2 },
  { "id": "904000115", "level": 1, "tmr": 100, "tmrId": "409006700" },
  { "id": "904000103", "level": 1, "tmr": 250, "tmrId": "409006700" }
]
```

### Consumable list

Up to 9999 entries. **Both values are strings.**

| Field | Type | Meaning |
|---|---|---|
| `itemId` | string, 9–10 characters | consumable id (the Items tab shows the ones the site knows; the fragments of the [catalogue](#ids) also count for the units) |
| `itemQty` | string, 1–10 characters | quantity |

```json
[
  { "itemId": "250000010", "itemQty": "142" },
  { "itemId": "250000020", "itemQty": "110" }
]
```

### Inventory list

Equipment, materia and vision cards together, up to 9999 entries.

| Field | Type | Needed | Meaning |
|---|---|---|---|
| `id` | string, 9–12 characters | yes | `id` of an `items` row of the [catalogue](#ids) with `listFile` |
| `count` | number | yes | copies. Use `1` for each enhanced copy and each vision card copy |
| `level` | number | vision cards | level of the card |
| `enhancements` | up to 3 strings of 3–12 characters | no | [skill ids](#enhancements) of one enhanced copy |

Entries with the same id are added up. An enhanced entry is a copy of its own: do not count it again in the plain
entry of the item. The ids `409026200` and `306002600` are skipped.

```json
[
  { "id": "302000100", "count": 2 },
  { "id": "302000100", "count": 1, "enhancements": ["410215"] },
  { "id": "1100000702", "count": 1, "enhancements": ["417030", "916041", "410415"] },
  { "id": "504010010", "count": 3 },
  { "id": "210000501", "count": 1, "level": 10 },
  { "id": "210000501", "count": 1, "level": 3 }
]
```

### Esper list

Same fields as [`beasts`](#beasts), with `id` instead of `esper_id`.

| Field | Type | Meaning |
|---|---|---|
| `id` | string, 1–2 characters | [Esper number](#espers) |
| `rarity` | number | 1 to 3 |
| `level` | number | see [`beasts`](#beasts) |
| `board` | string, up to 40 characters | [board](#esper-board) |

Up to 99 entries.

```json
[
  { "id": "1", "rarity": 3, "level": 60, "board": "e" },
  { "id": "2", "rarity": 1, "level": 30, "board": "" }
]
```

## Reference tables

### Enhancements

Stat bonuses:

| Stat | +1% | +3% | +5% | +7% | +10% | +12% | +15% | +20% |
|---|---|---|---|---|---|---|---|---|
| HP | 410001 | 410003 | 410005 | 410007 | 410010 | 410012 | 410015 | 100020 |
| MP | 410101 | 410103 | 410105 | 410107 | 410110 | 410112 | 410115 | 100050 |
| ATK | 410201 | 410203 | 410205 | 410207 | 410210 | 410212 | 410215 | 100080 |
| DEF | 410301 | 410303 | 410305 | 410307 | 410310 | 410312 | 410315 | 100140 |
| MAG | 410401 | 410403 | 410405 | 410407 | 410410 | 410412 | 410415 | 100110 |
| SPR | 410501 | 410503 | 410505 | 410507 | 410510 | 410512 | 410515 | 100170 |

Effects:

| Effect | Level → skill id |
|---|---|
| Auto-Regen | 1 → 417000, 2 → 417010, 3 → 417020, 4 → 417030 |
| Auto-Refresh | 1 → 417040, 2 → 417050 |
| Auto-Protect | 1 → 417060, 2 → 417070, 3 → 417080, 4 → 417090, 5 → 417100 |
| Auto-Shell | 1 → 417110, 2 → 417120, 3 → 417130, 4 → 417140, 5 → 417150 |
| MP cost | -5% → 916040, -10% → 916041 |
| LB gauge per turn | +1 → 916042, +2 → 916043 |
| Double stats | ATK/MAG +30% → 916044, HP/DEF +20% → 916045, HP/SPR +20% → 916046 |

Special enhancements (the effect depends on the item, and exists only for the items that have one):
451050, 451054, 451053, 451056, 451057, 451055, 451051, 451060, 450970, 451000, 450960, 451010, 450950, 450990, 450980, 914050, 914051, 914052, 451110, 451090, 451100, 451080, 914721, 914719, 914720, 914713, 914714, 914715, 914716, 914717, 914718, 914844, 914992, 914987, 914989, 914988, 914994, 910993, 914996, 914997, 914999, 915001, 915771, 915966, 916039, 916269, 915747.

### Espers

| Number | Esper |
|---|---|
| 1 | Siren |
| 2 | Ifrit |
| 3 | Shiva |
| 4 | Carbuncle |
| 5 | Diabolos |
| 6 | Golem |
| 7 | Ramuh |
| 8 | Titan |
| 9 | Tetra Sylphid |
| 10 | Odin |
| 11 | Lakshmi |
| 12 | Leviathan |
| 13 | Alexander |
| 14 | Phoenix |
| 15 | Bahamut |
| 16 | Fenrir |
| 17 | Anima |
| 18 | Asura |
| 19 | Kokuryu |
| 20 | Garuda |
| 21 | Bismarck |

### Esper board

`board` is a hexadecimal string. Each character is 4 bits, the highest first; bit 0 is the first bit of the first
character. A bit set to 1 is an unlocked node. Missing characters at the end count as 0. Example: `e` = `1110` =
bits 0, 1 and 2.

- Bit 0 is the center: it has no effect.
- Positions are the `position` values of the nodes in `esperBoards.json`. A bit where an Esper has no node is
  ignored.
- Unlocking an inner node also unlocks the nodes leading to it.
- A node of the outer ring (bits 61–72) is accepted only if all the nodes leading to it are unlocked.

```
 0: [0,0]      1: [-1,-1]    2: [0,-1]     3: [-1,0]     4: [1,0]      5: [0,1]
 6: [1,1]      7: [-2,-2]    8: [-1,-2]    9: [0,-2]    10: [-2,-1]   11: [1,-1]
12: [-2,0]    13: [2,0]     14: [-1,1]    15: [2,1]     16: [0,2]     17: [1,2]
18: [2,2]     19: [-3,-3]   20: [-2,-3]   21: [-1,-3]   22: [0,-3]    23: [-3,-2]
24: [1,-2]    25: [-3,-1]   26: [2,-1]    27: [-3,0]    28: [3,0]     29: [-2,1]
30: [3,1]     31: [-1,2]    32: [3,2]     33: [0,3]     34: [1,3]     35: [2,3]
36: [3,3]     37: [-4,-3]   38: [1,-3]    39: [-4,-2]   40: [2,-2]    41: [-4,-1]
42: [3,-1]    43: [-4,0]    44: [4,0]     45: [-3,1]    46: [4,1]     47: [-2,2]
48: [4,2]     49: [-1,3]    50: [4,3]     51: [-4,-4]   52: [-3,-4]   53: [-2,-4]
54: [-1,-4]   55: [0,-4]    56: [0,4]     57: [1,4]     58: [2,4]     59: [3,4]
60: [4,4]     61: [-5,-4]   62: [1,-4]    63: [-1,4]    64: [5,4]     65: [-5,-2]
66: [3,-2]    67: [-5,-1]   68: [4,-1]    69: [-4,1]    70: [5,1]     71: [-3,2]
72: [5,2]
```

## Test your file

1. Open **Data import** on the site and log in with Google.
2. Choose your file. Check the summary: how many entries of each section were found, and how many are "not known"
   (ignored).
3. **Cancel** leaves the account as it was. **Import** replaces the data: test on an account you can overwrite.
