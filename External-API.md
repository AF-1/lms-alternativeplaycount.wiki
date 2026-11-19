Alternative Play Count offers a few commands for external apps, plugins and applets. They are standard LMS requests, so they work with JSON-RPC (`POST http://<server>:9000/jsonrpc.js`), the LMS CLI and plugin code. For general tips, e.g. how to check if a command is available, see the [External API overview](https://github.com/AF-1/sobras/wiki/External-API-Overview).

The examples use JSON-RPC. The first element of `params` is the player ID. Use `-` for commands that do not need a player.

| Command | Purpose | Needs a player | Parameters |
|---|---|---|---|
| `alternativeplaycount reportplayback` | report that a track was played or skipped | no but recommended | positional |
| `alternativeplaycount skipwithoutcount` | skip to the next track without counting a skip | yes | positional |
| `alternativeplaycount trackvalues` | get the APC values of a track | no | named |
| `alternativeplaycount resetvalues` | reset APC values of a track, album, artist, genre, playlist, year or decade | no | named |
| `alternativeplaycount playhistory` | get the play history of a track, album, artist or all tracks | no | named |
| `alternativeplaycount playhistoryplayers` | get the players that appear in the play history | no | none |

**Positional parameters** (`reportplayback`, `skipwithoutcount`) must be sent in the order given below. The prefix (e.g. `trackid:`) is optional.

**Named parameters** (all other commands) must be sent with their name and a colon, e.g. `track_id:12345`. The prefix is **required**, otherwise APC cannot tell which parameter you mean. The order does not matter and optional parameters can be left out. Parameter names are case-sensitive and must be written exactly as shown. The values of `objecttype` and `infoitem` (`resetvalues`) and of `type` and `roles` (`playhistory`) are not case-sensitive.

Note: the positional commands use `trackid` (no underscore), all named parameters and all result fields use `track_id`. If a named parameter is missing or misspelled, the command returns an error such as `missing or invalid object id`.

Some commands do not work during a library scan or if the play history is disabled. They then return a result that tells you why, see [Library scan and disabled play history](#library-scan-and-disabled-play-history).

<br>

## Report a track as played or skipped - `reportplayback`

`alternativeplaycount reportplayback <mac> <playername> <trackid> <percentplayed>` lets an app that plays tracks itself (not through an LMS player) update the APC values. APC decides if the track counts as played or skipped, exactly as it does for LMS players. It does not need a player. If you want to use APC play history, provide a player ID (mac) and name. Reports are ignored during a library scan.

Parameters, in this order:

| Position | Name | Description |
|---|---|---|
| 1 | `mac` | ID of the player or app that played the track, e.g. a MAC address or any unique ID of your app (max. 40 characters). It is stored as the player ID in the play history. |
| 2 | `playername` | name of the player or app (max. 80 characters, longer names are shortened). Shown in play history lists. |
| 3 | `trackid` | LMS track ID |
| 4 | `percentplayed` | how much of the track was played, 0 to 100 (decimals like 37.5 are allowed) |

The prefixes `mac:`, `playername:`, `trackid:` and `percentplayed:` are optional, but the order of the parameters is fixed.

<br>

Example, report that 85 % of the track with the ID 12345 was played:

~~~json
{"id": 1, "method": "slim.request", "params": ["-", ["alternativeplaycount", "reportplayback", "mac:my-app-id", "playername:My App", "trackid:12345", "percentplayed:85"]]}
~~~

Result:

| Field | Description |
|---|---|
| `reported` | `1` if the report was recorded. `0` if it was **not** recorded because a library scan is running. |
| `scanning` | `1` while a library scan is running. Only included then. Nothing is recorded, so send the report again after the scan. |

Invalid parameters are rejected with an error.

<br>

### How APC counts the report

- If `percentplayed` is **at or above** the "played" threshold from the APC settings (default 20 %), the track counts as **played**. APC increases the play count, sets the last played time and updates the dynamic played/skipped value (DPSV). If the track was marked as skipped shortly before (see the APC setting for undoing skips), that skip is taken back.
- Below the threshold, the track counts as **skipped**. APC increases the skip count, sets the last skipped time and updates the DPSV.
- If auto-rating is enabled (needs Ratings Light), the rating changes too.
- A played report is also added to the [play history](#play-history), if the play history is enabled. `mac` and `playername` identify the player there.

<br>

### Notes

- Only tracks that exist in the LMS database can be reported. Unknown track IDs and entries that are not tracks (e.g. playlists) are rejected.
- The "same Musicbrainz ID" setting of APC is applied.
- Report each play only once. APC does not check for duplicates.

<br><br>

## Skip without counting - `skipwithoutcount`

`alternativeplaycount skipwithoutcount <trackid>` skips to the next track of the player. APC does **not** count this skip. Useful for skips that are not a judgement about the track, e.g. a "skip" button in an app that should not change the skip count. It needs a player.

~~~json
{"id": 1, "method": "slim.request", "params": ["<player id>", ["alternativeplaycount", "skipwithoutcount", "12345"]]}
~~~

| Position | Name | Description |
|---|---|---|
| 1 | `trackid` | LMS track ID of the track that is currently playing on this player. The prefix `trackid:` is optional. |

Result:

| Field | Description |
|---|---|
| `track_id` | the track ID you passed |
| `is_current_track` | `1` if the track ID belongs to the track that APC currently knows as playing on this player, otherwise `0` |

<br>

Notes:

- Pass the ID of the **currently playing** track. APC remembers this track and ignores the skip that follows for it. The player always skips to the next track, even if the ID does not belong to the current track. In that case the skip **is** counted and `is_current_track` is `0`.
- Unknown track IDs, a missing track ID or a missing player return an error and nothing is skipped.
- This command also works during a library scan. APC does not count plays or skips during a scan anyway.

<br><br>

## Get the APC values of a track - `trackvalues`

`alternativeplaycount trackvalues` returns the APC values of a track, the same values APC shows on the *Song Info* page. It does not need a player.

Available since version 2.0.0.

| Parameter | Description |
|---|---|
| `track_id` | LMS track ID |
| `urlmd5` | alternative to `track_id`: MD5 hash of the track URL, as stored in the LMS database |

Both are named parameters, so the prefix is required. Pass one of them. If you pass both, `track_id` is used.

~~~json
{"id": 1, "method": "slim.request", "params": ["-", ["alternativeplaycount", "trackvalues", "track_id:12345"]]}
~~~

Result:

| Field | Description |
|---|---|
| `found` | `1` if APC has values for this track, `0` if not |
| `track_id` | LMS track ID. Not included if the track is a remote track that is not part of an online library. |
| `urlmd5` | MD5 hash of the track URL. Not included if the track is a remote track that is not part of an online library. |
| `apc_playcount` | APC play count |
| `apc_lastplayed` | time of the last play as Unix timestamp, `0` if never |
| `apc_skipcount` | APC skip count |
| `apc_lastskipped` | time of the last skip as Unix timestamp, `0` if never |
| `apc_dpsv` | dynamic played/skipped value (DPSV) |
| `scanning` | `1` while a library scan is running. The values are not available then and `found` is `0`. |

The value fields are only included if `found` is `1`. Values that are not set are `0`.

<br>

Notes:

- `found` is `0` for tracks that APC has not tracked yet. That is not an error.
- Unknown tracks and missing parameters return an error.

<br><br>

## Reset APC values - `resetvalues`

`alternativeplaycount resetvalues` resets APC values of a track or of all tracks of an album, artist, genre, playlist, year or decade. It works like the reset entries in the APC menus. It does not need a player.

| Parameter | Description |
|---|---|
| `objecttype` | required, one of `track`, `album`, `artist`, `genre`, `playlist`, `year`, `decade` |
| `objectid` | required, LMS ID of the object. For `year` and `decade` it is the year. For a decade pass its first year, e.g. `1980`. |
| `infoitem` | required, what to reset: `playCount` (play count and last played), `skipCount` (skip count and last skipped), `dynPSval` (DPSV) or `all` |
| `urlmd5` | optional, only for `track`. MD5 hash of the track URL, if you want to reset the values stored for that hash. By default APC uses the hash of the track. |

~~~json
{"id": 1, "method": "slim.request", "params": ["-", ["alternativeplaycount", "resetvalues", "objecttype:album", "objectid:123", "infoitem:all"]]}
~~~

Result:

| Field | Description |
|---|---|
| `affected` | number of APC entries that matched and were reset. Entries whose values were already unset are counted too. `0` if APC has no entry for the object. |
| `scanning` | `1` while a library scan is running. Nothing is reset then and `affected` is 0. This applies to all object types. |

<br>

Notes:

- **This cannot be undone.** Create a backup first if in doubt.
- Resetting sets the APC values to *unset*. It does not change the values that LMS itself stores.
- For `artist`, APC resets the tracks where the artist is the artist, album artist or track artist. Composers, conductors and bands are not included.
- Unknown object types, unknown `infoitem` values and invalid IDs return an error. An ID that does not exist resets nothing (`affected` is 0).

<br><br>

## Play history

If the play history is enabled in the APC settings, APC records which track was played when on which player (including the rating at the time of the play). Both commands below need the play history to be enabled.

If it is disabled, they return `playhistory_enabled` with the value `0` and `count` with the value `0`.

<br>

### Get the play history - `playhistory`

`alternativeplaycount playhistory` returns play history entries, newest first. It does not need a player.

Available since version 2.0.0.

| Parameter | Description |
|---|---|
| `type` | optional, `all` (default), `track`, `album` or `artist` |
| `track_id` | for `type:track`, LMS track ID |
| `urlmd5` | for `type:track`, alternative to `track_id`: MD5 hash of the track URL. This also finds tracks that are no longer in the library. |
| `album_id` | for `type:album`, LMS album ID |
| `artist_id` | for `type:artist`, LMS artist ID |
| `id` | alternative to `album_id` and `artist_id` |
| `client_id` | optional, only entries of this player or app. Use the `id` from `playhistoryplayers`. |
| `roles` | optional, only for `type:artist`. `artist` (default) includes tracks where the artist is the artist, album artist or track artist. `all` includes all roles, e.g. composer or conductor. |
| `start` | optional, index of the first entry, default `0` |
| `itemsPerResponse` | optional, number of entries, default `50`, maximum `500` |

~~~json
{"id": 1, "method": "slim.request", "params": ["-", ["alternativeplaycount", "playhistory", "type:album", "album_id:123", "start:0", "itemsPerResponse:50"]]}
~~~

Result:

| Field | Description |
|---|---|
| `count` | total number of matching entries, not limited by `itemsPerResponse`. Use it for paging. |
| `offset` | the `start` value |
| `history_loop` | list of entries |
| `playhistory_enabled` | `0` if the play history is disabled. `count` is 0 then. |
| `scanning` | `1` while a library scan is running. `count` is 0 then. |
| `library_unavailable` | `1` if `album` and `artist` lists cannot be built right now. `count` is 0 then. |

<br>

Fields of an entry in `history_loop`:

| Field | Description |
|---|---|
| `played` | time of the play as Unix timestamp |
| `rating` | rating of the track at the time of the play (0 to 100) |
| `client_id` | ID of the player or app |
| `player_name` | name of the player or app. For players that are not connected, the name that APC stored last. Empty if unknown. |
| `remote` | `1` for remote tracks |
| `urlmd5` | MD5 hash of the track URL |
| `url` | track URL |
| `in_library` | `1` if the track is currently in the LMS library, `0` if not (e.g. deleted or moved) |
| `track_id` | LMS track ID, empty if `in_library` is `0` |
| `title` | track title, empty if `in_library` is `0` |
| `album` | album title, empty if `in_library` is `0` |
| `album_id` | LMS album ID, empty if `in_library` is `0` |
| `artist` | artist name, empty if `in_library` is `0` or if the track has no artist |
| `artist_id` | LMS artist ID, empty if `in_library` is `0` or if the track has no artist |

<br>

Notes:

- Entries of tracks that are no longer in the library are always returned, with `in_library:0`. Your app decides if and how to show them, e.g. greyed out and without a play button. Lists for `type:album` and `type:artist` only contain tracks that are currently in the library.
- The artist is the first artist of the track, falling back to the track artist and then the album artist.
- A track can appear many times, once for each play.
- Entries are matched by the URL hash and also by the Musicbrainz ID. A track list therefore includes plays of other versions of the same track, e.g. the flac and the mp3 version.
- `type:track` needs `track_id` or `urlmd5`, `type:album` and `type:artist` need an ID. Missing or invalid parameters return an error.

<br>

### Get the players in the play history - `playhistoryplayers`

`alternativeplaycount playhistoryplayers` returns the players and apps that appear in the play history, plus all players that are currently connected to the server. Use it to build a player filter for `playhistory` (`client_id`). It does not need a player.

Available since version 2.0.0.

~~~json
{"id": 1, "method": "slim.request", "params": ["-", ["alternativeplaycount", "playhistoryplayers"]]}
~~~

Result:

| Field | Description |
|---|---|
| `count` | number of players |
| `players_loop` | list of players, sorted by ID |

Fields of a player in `players_loop`:

| Field | Description |
|---|---|
| `id` | ID of the player or app. Use it as `client_id`. |
| `name` | name of the player or app. Empty if unknown. |
| `active` | `1` if the player is currently connected to the server, `0` for players that only appear in the history |

<br>

Notes:

- Players that are offline or no longer exist are included, as long as they appear in the play history. Their `name` is the name that APC stored last, if any.
- Apps that report plays with `reportplayback` appear with the `mac` and `playername` they passed.

<br><br>

## Library scan and disabled play history

During a library scan APC blocks access to its tables. LMS rewrites its library database during a scan and APC reads from and writes to the same database, and the play history looks up artist names and album titles in the library. APC does not wait for the scan. It answers right away and tells you why nothing was done.

These answers are **not errors**. The request ends normally, so always check the result fields below before you rely on the data.

| Command | During a library scan |
|---|---|
| `reportplayback` | nothing is recorded, `reported` is `0`, `scanning` is `1` |
| `skipwithoutcount` | works as usual |
| `trackvalues` | no values, `found` is `0`, `scanning` is `1` |
| `resetvalues` | nothing is reset, `affected` is `0`, `scanning` is `1` |
| `playhistory` | no entries, `count` is `0`, `scanning` is `1` |
| `playhistoryplayers` | works as usual |

If the **play history is disabled** in the APC settings, `playhistory` and `playhistoryplayers` return `playhistory_enabled` with the value `0` and `count` with the value `0`. `reportplayback` still updates the APC values then, but adds nothing to the play history.

An app should treat `scanning:1` as "try again later", e.g. keep the report and send it again after a short wait.
