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
| `player_id` / `instance_id` | `userCode` | per request |

`player_history` is intentionally **not** sent by this game. Under schema 1.0 it rides the upload
header once per request (not per event), and because this game's `game_state` is only two short
scalars, repeating it at the logger's 0.2 s flush cadence pushed the measured payload increase to
+25.55% — over the project's +20% budget. Dropping it brings the increase to +17.10% worst-case.
Cross-session progression is still recoverable by grouping on `player_id`.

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
