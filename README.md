# The Legend of the Lost Emerald
A grade 3-6 underwater archilogy practices games for shipwrecks in the great lakes

![WebGL Build](https://github.com/fielddaylab/shipwreck/workflows/WebGL%20Build/badge.svg)

## Change Log
1. Initial version (4/24/22)
2. Add sequence index (5/17/22)

## Telementry Events
* scene_load (sequenceIndex, appVersion, logVersion, missionId, scene, timestamp)
* checkpoint (sequenceIndex, appVersion, logVersion, missionId, status)
* new_evidence (sequenceIndex, appVersion, logVersion, mission id, actor, evidence id)
* open_evidence_board (sequenceIndex, appVersion, logVersion, mission id)
* evidence_board_click (sequenceIndex, appVersion, logVersion, missionId, evidenceType, factOrigin, factTarget, accurate)
* unlock_location (sequenceIndex, appVersion, logVersion, mission id)
* evidence_board_complete (sequenceIndex, appVersion, logVersion, mission id, evidence chain, feedback id)
* open_map (sequenceIndex, appVersion, logVersion, mission id)
* open_office (sequenceIndex, appVersion, logVersion, mission id)
* sonar_start (sequenceIndex, appVersion, logVersion, mission id)
* sonar_percentage_update (sequenceIndex, appVersion, logVersion, mission id, percentage [0-100])
* sonar_complete (sequenceIndex, appVersion, logVersion, mission id)
* dive_start (sequenceIndex, appVersion, logVersion, mission id)
* dive_exit (sequenceIndex, appVersion, logVersion, mission id)
* dive_moveto_location (sequenceIndex, appVersion, logVersion, mission id, dive node id, next node id)
* dive_moveto_ascend (sequenceIndex, appVersion, logVersion, mission id, dive node id)
* dive_activate_camera (sequenceIndex, appVersion, logVersion, mission id, dive node id)
* dive_photo_click (sequenceIndex, appVersion, logVersion, missionId, diveNodeId, accurate)
* dive_all_photos_taken (sequenceIndex, appVersion, logVersion, mission id)
* dive_journal_click (sequenceIndex, appVersion, logVersion, missionId, tasks, clickAction, actor)
* conversation_click (sequenceIndex, appVersion, logVersion, missionId, scene, clickType, character, clickAction)
* view_cutscene (sequenceIndex, appVersion, logVersion, mission id)
* view_dialog (sequenceIndex, appVersion, logVersion, mission id, dialog id)
* close_inspect (sequenceIndex, appVersion, logVersion, missionId, scene, itemId)

## OGD 1.0 Data Schema

This game logs through `com.fieldday.opengamedata-unity` 3.0.0-rc1, which emits the
**OpenGameData Event Standard Schema 1.0**. The endpoint and schema version are inherited from the
module and are not set by this game.

### Elements sent with every event

| Element | Source | Notes |
| --- | --- | --- |
| `game_id` | `appId` (`SHIPWRECKS`) | required |
| `session_id` | logger | required |
| `timestamp` | logger | required, `yyyy-MM-dd HH:mm:ss.fff±HH:mm` |
| `source_version` / `game_version` | `appVersion` | required |
| `schema_version` | module | required, inherited — not set by this game |
| `log_version` | `logVersion` | required |
| `session_sequence_index` | logger | per-event counter |
| `game_time` | logger | seconds since session start |
| `event_id` | `EventCode(eventCategories)` | **new** — standard catalog code, see below |
| `event_name` | call site | game-specific name |
| `event_data` | call site | per-event parameters, unchanged |
| `game_state` | `OpenGameState()` | `missionId`, `scene` |
| `game_segment` | `OpenGameSegment()` | **new** — `mission` |
| `player_id` / `instance_id` | — | **unset**: `SetUserId()` is never called (see below) |

`player_history` is **not** sent by this game, and after re-examining the code the original reason
has been replaced by a stronger one.

The enrichment round dropped it on cost: under schema 1.0 it rides the upload header once per
request (not per event), and because this game's `game_state` is only two short scalars, repeating
it at the logger's 0.2 s flush cadence measured +25.55% against the +20% budget in force at the
time. When David relaxed that budget on 2026-12-16 ("add whatever fields are needed to get a good
log"), this field was revisited — and the honest answer is that **there is nothing truthful to put
in it.**

The planned payload was `{sessions, missions_done}`, i.e. cumulative counters across visits. This
game cannot produce either:

- **There is no persistence of any kind.** No `PlayerPrefs`, no save file, nothing written to
  `Application.persistentDataPath`. The state classes under `_Code/System/State/` implement
  `ISerializedObject` but are only ever held in memory; nothing serialises them to disk. A fresh
  run therefore starts with no knowledge of any previous run.
- **There is no player identity.** `Logging.cs` declares `userCode` but never reads it, and
  `SetUserId()` is never called anywhere in the game, so `player_id` and `instance_id` go out
  unset. The claim in the previous version of this section — that cross-session progression stays
  recoverable "by grouping on `player_id`" — was simply wrong.

So `sessions` could only ever be `1` and `missions_done` only the count reached within the current
run, which `game_state.missionId` and the `checkpoint` events already describe. Sending it would
pay roughly +8% of the session payload to assert a constant, which is the same mistake as
bacteria's `game_configuration` (a build-time constant identical in every row) and pennycookvr's
`day` / `margo_mode` (already carried in `game_state`). Those stay dropped because they are
**redundant**, not because they were expensive — and this is now a case of the same kind, so it
stays dropped too.

Worth noting as a real gap rather than hiding it: cross-session progression for this game is
currently **not** measurable at all. Making it so needs a player id and some persistence, which is
a product decision and a separate piece of work, not a logging tweak. Filed as a note on the
Planka card.

A second observation from the same pass, left alone deliberately: `missionId` is written to
`game_state` *and* `mission` to `game_segment` on every event, so the mission identity is paid
twice. Removing one would be a behaviour change to logging that the migration PR deliberately
scoped out, so it is recorded here and on the card rather than changed inside this PR.

### `event_id` mapping

`event_id` costs nothing: schema 1.0 already sends `event_id` on every event, defaulting to `9999`
("logged without an event id"), so using a real 4-digit catalog code is a like-for-like swap.

| Event | `event_id` | Standard type |
| --- | --- | --- |
| `scene_load` | 1502 | Meta → StartApplicationTransition |
| `checkpoint`, `evidence_board_complete` | 3201 | Segmentation → EndSegmentQuestObjective |
| `dive_start` | 3100 | Segmentation → StartSegmentLevel |
| `dive_exit` | 3101 | Segmentation → EndSegmentLevel |
| `dive_moveto_location` | 3300 | Segmentation → EnterRegion |
| `dive_moveto_ascend` | 3301 | Segmentation → ExitRegion |
| `view_dialog` | 2110 | Dialog → StartDialog |
| `conversation_click` | 2113 | Dialog → AdvanceDialog |
| `view_cutscene` | 2010 | Narration → StartNarration |
| `evidence_board_click` | 4101 | PlayerAction → PlaceObjectValid |
| `dive_photo_click` | 4205 | PlayerAction → UseObject |
| `dive_activate_camera` | 4202 | PlayerAction → ActivateObject |
| `open_evidence_board`, `open_office`, `open_map`, `dive_journal_click` | 4701 | PlayerAction → OpenInterface |
| `close_inspect` | 4702 | PlayerAction → CloseInterface |
| `new_evidence` | 4503 | PlayerAction → Collect |
| `unlock_location` | 7400 | SystemAction → RevealInformation |
| `sonar_start` | 7301 | SystemAction → StartSimulation |
| `sonar_percentage_update` | 7122 | SystemAction → UpdateCounter |
| `sonar_complete` | 7306 | SystemAction → TerminateSimulation |
| `dive_all_photos_taken`, `dive_photo_fail` and other unmapped events | 9999 | no honest catalog match; left at the default |
