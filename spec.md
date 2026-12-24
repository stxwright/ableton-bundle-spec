---
layout: default
title: Format specification
permalink: /spec/
description: Empirical specification of Ableton Move/Note .ablbundle / Song.abl documents, verified against Live 12.4.17 Lite
---

{% raw %}
# Ableton `.ablbundle` / `Song.abl` format specification

Status: empirical specification, verified against **Ableton Live 12.4.17 Lite** (Windows, build
`2026-11-19_19ef3b958b`) on 2026-12-23/24. Every rule below was checked by generating a
mutated bundle and loading it into Live Lite (899 test cases), and by reading back Live's
model through its remote-script API where noted. Baseline structures were derived from
publicly shared real Move Sets/presets and a template captured from a real Move bundle.

Two kinds of rules must be distinguished:

* **Live loader rules** ("Live accepts/rejects"): what Live 12.4.17 actually does when it opens a
  local `.ablbundle` - this is what the rules in this document describe.
* **Strict ABL rules** (Move/Note/Cloud validator): a set of validation messages embedded in
  Live's executable that are **not** invoked when Live opens a local `.ablbundle`. Live is far
  more permissive than those strings suggest (for example it happily loads a MIDI track with 0
  devices, a Drum Rack with duplicate pad notes, a rack chain holding 2 devices, 6 effects in a
  chain, or a master Audio Effect Rack with 3 devices). They are still valuable as compatibility
  rules for Move/Note and are listed in section 9.

---

## 1. Container: `.ablbundle` = ZIP

An `.ablbundle` is a plain ZIP archive. A Set on Move is a folder; sharing it to Live zips that
folder. Root entries observed in real bundles:

```text
Song.abl            the Set document (JSON, see section 3)
BundleInfo.json     {"originalSampleUris": {}}   (written by Live/Move; optional)
Samples/<name>      one audio file per bundle-relative sampleUri used by Song.abl
manifest.json       (sampler2 diagnostic file; ignored by Live)
```

### 1.1 ZIP-level behaviour

| Aspect | Observed with Live 12.4.17 Lite |
|---|---|
| Compression | stored (no compression) and DEFLATE both load |
| Entry order | irrelevant (`Song.abl` first, `BundleInfo.json` first: both ok) |
| Extra files / directory entries | ignored (`manifest.json`, `README.txt`, `Samples/` dir entries: ok) |
| Duplicate `Song.abl` | first entry wins (second one ignored) |
| Missing `Song.abl` | rejected: `Failed to unpack ... (No document found in bundle)` |
| Missing `BundleInfo.json` | ok (Live then uses an empty original-sample map) |
| `Song.abl` with UTF-8 BOM | rejected: `Couldn't replace URI reference in '...Song.abl': Invalid value.` |
| Malformed `Song.abl` JSON | rejected: `Couldn't replace URI reference in '...Song.abl': <json error>` |
| Extended / unusual entry names | see sample names below |
| Set name in Live | derived from the **bundle file name** (`showcase.ablbundle` → `showcase*`), not from the Song |

### 1.2 `BundleInfo.json`

* Must be a JSON **object**; an empty `{}` is accepted.
* Only key with meaning: `originalSampleUris`. If present it must be an object whose
  **keys are valid URI references** and whose **values are URI strings**:

| Content | Result |
|---|---|
| `{"originalSampleUris": {}}` | ok |
| `{}` | ok |
| `[]` or `"x"` (valid JSON, not an object) | rejected: `Invalid JSON in BundleInfo.json.` |
| `{"originalSampleUris": null}` or `[]` | rejected: `Property "originalSampleUris" needs to be an object.` |
| malformed JSON | rejected: `Invalid JSON in BundleInfo.json.` (or the JSON parser's message: `Missing a name for object member.`) |
| `{"originalSampleUris": {"Samples/C3 Pluck.wav": "file:///.../x.wav"}}` | rejected: `Failed to parse URI: Unable to parse URI string.` (the **key** has a raw space) |
| `{"originalSampleUris": {"Samples/Other.wav": "file:///C:/Windows/win.ini"}}` | ok (key is valid, value `file:///...` accepted, unrelated key tolerated) |
| `{"originalSampleUris": {"Samples/X.wav": {"a": 1}}}` | rejected: `Invalid entry in "originalSampleUris" object.` |
| extra top-level keys | ignored (ok) |

`originalSampleUris` is Move's record of where a sample originally came from (display / relink
hint); Live does not use it to resolve samples from the bundle.

### 1.3 Sample resolution

Live unpacks the bundle to a temp directory (`%TEMP%/bundle-<pid>-<timestamp>-<rand>/`,
occasionally `abl-bundle-...`), rewrites every `sampleUri` found anywhere in `Song.abl` from a
URI to a path under that temp directory, and loads the JSON. Consequences:

* `sampleUri` values are **URI references** interpreted relative to the bundle root.
  `Samples/<percent-encoded file name>` matches the ZIP entry `Samples/<raw file name>`.
  Spaces or other reserved characters **must be percent-encoded in the URI**; the ZIP entry
  name itself is the raw file name (`Samples/C3 Pluck.wav`, *not* `Samples/C3%20Pluck.wav`).
* Percent-encoded ZIP entry names do **not** work (Live decodes the URI to `C3 Pluck.wav` but the
  unpacked file is called `C3%20Pluck.wav`).
* Sub-directories under `Samples/` work (`Samples/sub/dir/C3%20Pluck.wav`).
* UTF-8 names work (`Café.wav` entry + `Caf%C3%A9.wav` URI; URI is percent-decoded to a path).
* **Raw spaces / backslashes in a `sampleUri` are rejected**: `Invalid URI 'Samples/C3 Pluck.wav'`
  (`Error loading document: Invalid URI '...'`).
* Other relative forms load but simply fail to resolve to an existing file: `samples/...`
  (case matters), `C3%20Pluck.wav`, `/Samples/...`, `Samples/../x.wav`, `foo`.
  `ableton:/packs/...` URIs also load (used by real Move Sets; they resolve inside Live's core
  library if present, otherwise the sample is offline).
* `file:///C:/...` absolute URIs are **rejected** as `Invalid URI 'file:///...'`.
* **Missing sample files are non-fatal**: the Set still loads; Live logs
  `Exception: The file "<name>" could not be opened.` and the pad/sampler is simply offline
  (an audio clip without `sampleUri` even tries to open a file called `path`).
  Duplicate/case/URL quirks never abort loading.
* `Samples/` entries that are not referenced are ignored.

### 1.4 What Live does with an opened bundle

* Loading marks the Set **modified** (`name*` in the title bar). Switching to another bundle
  therefore first pops the standard `Save changes to "<name>" before closing?` dialog
  (`[Yes][No][Cancel]`).
* `Preset.ablpreset` in a local `.ablbundle`:
  * a `Preset.ablpreset` ZIP entry next to `Song.abl`/`BundleInfo.json` is **ignored** (loads the Set).
  * a ZIP with only `BundleInfo.json` + `Preset.ablpreset` (or only `Preset.ablpreset`) → rejected:
    `No document found in bundle` (Live does not fall back to `Preset.ablpreset`).
  * a device's `presetUri` is not resolved against bundle entries: `"Preset.ablpreset"` and
    `"ableton:Preset.ablpreset"` load (the device is built from its inline JSON; the Uri is
    informational).
  * the reverse *does* work: `Song.abl` may contain a **devicePreset document**
    (`$schema: .../song/1.5.1/devicePreset.json`, see section 2). Live accepts the document type,
    finds no song fields, and opens an **empty default Set** (1 MIDI track `1-MIDI`, no devices).

---

## 2. Document model and type coercion

`Song.abl` is parsed into Live's JSON document model. The parser is *schema-version aware* only
for dispatch (`unknown document type`); it does **not** validate against a fetchable schema.

* **Error message style** (from `Error loading document: ...`):
  * `missing member '<key>'` - a required key is absent
  * `expected an array: <key>` / `expected an object: <key>`
  * `cannot convert to int|double|bool|string: <key>` - wrong JSON type (numbers given as strings fail;
    ints are accepted where doubles are expected; floats where ints are required fail with *cannot convert to int*)
  * `Invalid URI '<value>'`
  * `Unknown id` - dangling reference (groove, device id, envelope parameter id)
  * `Unknown document type <<$schema>>` - malformed document URI
  * `Document invariant violation` - a model assertion failed (no detail in the log; details below)
* Unknown extra keys are ignored everywhere (tracks, clips, notes, devices, params).
* Almost every field of a track/clip/device is **optional with a default**; only a handful of keys
  are required (`kind` of track/device, note `noteNumber`/`startTime`/`duration`, `value` in a
  parameter object).
* `$schema` recognition (regex used by Live's document reader:
  `^http://tech\.ableton\.com/schema/song/(\d+\.\d+\.\d+)/([A-Za-z]+)\.json$`): the host/path prefix
  and the version must match, and the document type name must be one Live knows:
  * `song` (`.../song/<x.y.z>/song.json`) - the Set document.
  * `devicePreset` (`.../song/<x.y.z>/devicePreset.json`) - accepted in `Song.abl`; it loads as an
    empty default Set.
  Anything else that is a string → `Unknown document type <...>` (e.g. `https://`, other host,
  other file name `other.json`).
  Missing `$schema`, a numeric `$schema`, and **any** version string (0.9.0 … 1.8.3 and even
  future `1.9.0`, `2.0.0`, `1.8.30`) load in Live 12.4.17 - no migration errors were logged.
  Use `1.5.1` (Move) or `1.8.3` (Move 2.0 / audio clips).

---

## 3. `Song.abl` top level

| Key | Type | Required by Live | Default / notes |
|---|---|---|---|
| `$schema` | string | no | `http://tech.ableton.com/schema/song/1.5.1/song.json` (or 1.8.3). Bad string → `Unknown document type`; doc type must be `song` or `devicePreset` (section 2) |
| `stepEditorResolution` | string | no | `"1/16"`; any string accepted (`1/8`, `1/32`, `bogus` all ok). Values seen: 1/4, 1/8, 1/16, 1/32 |
| `tempo` | number | no | 120.0 if missing. String → reject. **`0` hung the load and Live then crashed** (`EXCEPTION_ACCESS_VIOLATION` / `Aborting with crashdump`; a zero-tempo test hung the load and crashed Live, after which negative values were not retried). 20..999 tested ok, 1000 ok |
| `timeSignature` | object `{upper, lower}` | no | defaults to 4/4 when absent. `upper`/`lower` must be integers > 0 (0/4, 4/0 → invariant violation; null/string → `expected an object`). No upper bound found (33/4, 12/16, 1/1, 7/8, 3/4, 6/8 accepted and reported back by Live) |
| `globalGrooveAmount` | number | no | 0.0; 1, -1, missing all accepted |
| `rootNote` | int 0..11 | no | 0. -1 or 12 → invariant violation; string → cannot convert to int |
| `scale` | string | no | `"Major"`. Any string loads (`Lydian`, `major`, `bogus`, `""`); unknown names simply fall back |
| `melodicLayout` | string | no | `"inKey"` or `"chromatic"`; anything else loads (`bogus`) |
| `tracks` | array | no | missing → Live creates **one empty MIDI track `1-MIDI`**; `[]` loads (0 tracks) |
| `returnTracks` | array | no | `[]`. See section 5 |
| `masterTrack` | object | no | missing ok. `{color, isSelected, devices[], mixer{pan, volume}}`; `color` 0..25 (26 → invariant violation) |
| `scenes` | array of `{name, color}` | no | missing → effective scenes come from clipSlots (8 in template). `name` string, `color` null or int 0..25 (5 ok; 26, −1 → invariant violation) |
| `grooves` | array | yes if clips reference grooves | each `{id, name, base, loop{start,end}, events[{time}]}`. See section 7 |
| `metadata` | object | no | `{usedFeatures: [string]}`; unknown feature strings accepted; `null` → `expected an object: metadata` |

**Effective scene count** = `max(len(scenes), max over tracks of len(clipSlots), 1)`.
Live honours `clipSlots` longer than `scenes` (8 scenes + 9 slots → 9 scenes), 0 scenes → 1 scene,
8 scenes with shorter clipSlots → 8 scenes, `scenes` missing → 8 (from slots).

### 3.1 Live Lite edition limits (dialogs)

Live Lite enforces limits with a modal dialog (`[OK] [Upgrade Live]`) and then falls back to the
default Set (the bundle is **not** loaded):

| Limit | Value | Dialog text (read from screen) |
|---|---|---|
| Tracks (regular) | **8** | *"The number of tracks is limited to 8 in this edition of Live. Upgrade to another edition of Live to work with more tracks, instruments, and effects."* |
| Session View scenes | **16** | *"The number of Session View scenes is limited to 16 in this edition of Live. Upgrade to another edition of Live to add more scenes, instruments, and effects."* |
| Return tracks | **2** | *"The number of return tracks is limited to 2 in this edition of Live. Upgrade to another edition of Live to work with more return tracks, instruments, and effects."* |

8 tracks + 2 return tracks load fine (limits are independent). The scene limit applies to the
**effective** scene count (scenes array or clipSlots). 0..8 tracks, 1..16 scenes, 0..2 return
tracks all load.

### 3.2 Devices Live Lite flags as "limited or unavailable"

A Set containing **Wavetable** or **Echo** triggers a different dialog:

> *"This Set contains features that are limited or unavailable in Ableton Live 12 Lite.
> Details: The following devices cannot be used: Wavetable"* with buttons `[Close this Set] [Continue]`

* `Continue` loads the Set with the device present in the rack but unusable.
* `Close this Set` discards the bundle.
* No other tested device triggered it: drift, melodicSampler, drumRack/drumCell, autoFilter,
  autoShift, autoPan, redux2, erosion, channelEq, chorus, compressor, delay, limiter, phaser,
  reverb, saturator and racks all loaded silently in Lite.

---

## 4. Tracks

Every entry of `tracks` is an object with `kind` ∈ `{"midi", "audio"}` (missing `kind` →
`missing member 'kind'`; any other value → `invalid track kind <value>`).

### 4.1 MIDI track

```json
{
  "kind": "midi", "name": "", "color": 23, "isSelected": true,
  "isNoteRepeatOn": false, "noteRepeatRate": "1/16", "noteRepeatArpeggio": {"style": "chordRepeat"},
  "uiOctaveIndex": 4, "midiInputMode": "auto", "midiOutputEndpoint": null,
  "devices": [ ... ],
  "mixer": {"pan": 0.0, "solo-cue": false, "speakerOn": true, "volume": 0.0, "sends": []},
  "clipSlots": [ {"hasStop": true, "clip": null | {...}}, ... ]
}
```

* `kind` is the only key required by Live. Missing `name`, `color`, `isSelected`,
  `isNoteRepeatOn`, `noteRepeatRate`, `noteRepeatArpeggio`, `uiOctaveIndex`, `midiInputMode`,
  `midiOutputEndpoint`, `devices`, `mixer` or `clipSlots` all load (defaults).
* `color`: integer 0..25 (Move palette index; 0 = default/none). Outside → invariant violation.
* `isSelected`: boolean; none or several selected is accepted.
* `uiOctaveIndex`: integer ≥ 0 (−1 → invariant violation). Observed 0..5.
* `midiInputMode`: either the exact lowercase string `"auto"`, or an **array of MIDI input endpoint
  indices** (int 0..127).
  * other strings (`"Auto"`, `"auto "`, `""`, `"on"`, `"off"`, `"none"`, `"all"`, `"midi"`, …) →
    `Invalid MIDI input mode: <v>` (the converter compares against the literal `"auto"`).
  * array: elements must be integers; `[0]`, `[1]`, `[127]`, `[0, 1]`, `[]` load. Non-integers
    (`"auto"`, `"1"`, `1.5`, `1.0`, `true`, `null`, objects, nested arrays, ints > int32) →
    `cannot convert to int: endpoint index`. Integers outside 0..127 (`[-1]`, `[128]`) →
    `Invalid MIDI input endpoint: <n>`.
  * any other JSON type (`0`, `1`, `null`, `true`, `{}`) → `expected an array: midiInputMode`.
* `midiOutputEndpoint`: `null`, or an integer 0..127 (bit index into a 128-bit output-endpoint
  set; `0`, `1`, `2`, `127` load).
  * integers outside 0..127 but inside int32 (`-1`, `128`, `256`, `2147483647`, `-2147483648`) →
    `Invalid MIDI output endpoint`.
  * non-integers (`"0"`, `0.0`, `0.5`, `1.0`, `true`) and integers outside int32
    (`4294967295`, `2147483648`, `-2147483649`) → `cannot convert to int: midiOutputEndpoint`.
* There is no track-level `midiInputEndpoint` key: arbitrary values under that key are ignored
  (the "Invalid MIDI input endpoint" message belongs to the `midiInputMode` array above).
* `noteRepeatRate`: any string accepted (`1/16`, `1/8`, `foo`); `noteRepeatArpeggio.style`: any
  string accepted (`chordRepeat`, `bogus`).
* `mixer` fields (all optional individually; whole `mixer` optional):
  `pan` number (0.0; 1.0, 2.0 accepted), `solo-cue` bool, `speakerOn` bool (false = muted),
  `volume` **dB** (0.0 = unity; +100, −70, −200 accepted), `sends` array (see 5.2).
* `clipSlots`: array of `{hasStop: bool, clip: object|null}`; `hasStop` and `clip` optional.
  Slot count need not equal `scenes`: shorter/longer are accepted (longer grows the Set's scene
  count, see 3). Each `null` clip is an empty slot (`{hasStop: true, clip: null}`).
* `name`: any string incl. unicode/emoji.

### 4.2 Audio track

```json
{"kind": "audio", "name": "", "color": 0, "isSelected": false, "devices": [],
 "mixer": {...}, "clipSlots": [...]}
```

* No MIDI fields (`isNoteRepeatOn`, `midiInputMode`, …). They may be present and are ignored.
* `devices` may hold **audio effects only** (e.g. `[channelEq, saturator]` loads and shows a
  Channel EQ + Saturator on the audio track). An `instrumentRack`, `drumRack` or any leaf
  instrument on an audio track → **invariant violation**.
* Audio clips go on audio tracks (section 6.2). Live also accepts note clips on audio tracks
  (they are interpreted as audio clips and fail to find a sample named `path` unless `sampleUri` is set).

---

## 5. Return tracks and master

### 5.1 Return tracks (`returnTracks`)

Real Move Sets have `returnTracks: []`. The `tracks`-style structure works and is fully
functional in Live:

```json
{"kind": "return", "name": "Room Reverb", "color": 14, "isSelected": false,
 "devices": [ {audio effect or audioEffectRack} ],
 "mixer": {"pan": 0.0, "solo-cue": false, "speakerOn": true, "volume": 0.0, "sends": []},
 "clipSlots": []}
```

* `devices` may contain audio effects and `audioEffectRack`s; instruments, `instrumentRack`,
  `drumRack`, `drift`, `melodicSampler`, `drumRack` etc. → invariant violation.
* `kind` is not checked by Live (missing or `foo` loads; `"return"` is canonical). `name`,
  `color`, `mixer`, `devices`, `clipSlots` are all optional.
* Return tracks become real Live returns: Live's remote-script API reports names `A-<name>`, `B-<name>` with their
  effects. Live Lite allows at most **2** (section 3.1).
* A return track's own `mixer.sends` obeys the same send-count rule as regular tracks.

### 5.2 Sends

* `mixer.sends` has one entry per return track: `{"isEnabled": bool, "amount": <dB>}`
  (`amount` is dB, e.g. `0.0`, `-70.0` = off; Live converts to linear gain: −6 dB ≈ 0.5).
  `isEnabled` / `amount` may be omitted (defaults); `amount` must be a number.
* Rule: `len(sends) <= len(returnTracks)`. More sends than returns →
  `too many sends: N, expected M` (e.g. `too many sends: 1, expected 0` when `returnTracks` is
  empty). **Fewer** sends than returns is accepted (missing sends
  default to off). Applies to track mixers, return track mixers and Drum Rack pad chain mixers
  (the expected count there is the number of the Drum Rack's `returnChains`).
* The same rule applies to every Drum Rack pad chain: a pad `sends` entry requires the Drum Rack
  to have a matching `returnChains` entry.

### 5.3 Master track

```json
"masterTrack": {"color": 7, "isSelected": false, "devices": [ ... ], "mixer": {"pan": 0.0, "volume": 0.0}}
```

* All keys optional (`{}` loads; missing `mixer`/`color` fine). `mixer.volume` is dB (0.0 default).
* `devices`: any chain of devices loads. Real Move Sets carry a 3-device chain:
  `audioEffectRack` named "Punch Glue" (one chain with `channelEq` then `compressor`, with
  macro mappings) + `saturator` + `limiter`.
* Live does not enforce any structure on master devices: 20 saturators, 12 effects of any kind,
  a rack with 1 or 3 devices, a rack with wrong order or 0/2 chains, etc. all load.

---

## 6. Clips

`clipSlots[i] = {"hasStop": true, "clip": <clip>|null}`. A clip is either a **MIDI clip** (has
`notes`) or an **audio clip** (has `sampleUri`); `kind` is inferred from presence of fields and the
track type. Missing clip fields default (all of these load when omitted: `name`, `color`,
`isEnabled`, `region`, `grooveId`, `notes`, `envelopes`, `stepEditorScrollPosition`,
`isPlaying`, `timeSignature`).

### 6.1 MIDI clip

```json
{
  "isPlaying": true, "name": "", "color": 7, "isEnabled": true,
  "region": {"start": 0.0, "end": 4.0, "loop": {"start": 0.0, "end": 4.0, "isEnabled": true}},
  "grooveId": 1,
  "notes": [{"noteNumber": 36, "startTime": 0.0, "duration": 0.25, "velocity": 100.0, "offVelocity": 0.0}],
  "envelopes": [],
  "stepEditorScrollPosition": 0.0,
  "timeSignature": {"upper": 4, "lower": 4}
}
```

| Field | Rules |
|---|---|
| `isPlaying` | bool. At most **one** clip with `isPlaying == true` per track, else *More than one clip playing in the same track*. `false` or absent = stopped (slot exists, not playing). Chord/empty slots don't count |
| `name`, `color`, `isEnabled` | optional; `color` 0..25 (26, −1, 1000 → invariant violation); `isEnabled` must be bool if present |
| `notes` | if key present must be an **array** (`null` → `expected an array: notes`; absent is ok) |
| `grooveId` | int or null. Must reference `grooves[].id`; unknown/0/dangling → `Unknown id`; `null` when `grooves` is empty also `Unknown id`; a non-null `grooveId` with no `grooves` key → `Unknown id`. `null` (or omitted) with a non-empty `grooves` loads |
| `envelopes` | array; see 6.3 |
| `region` | `{start, end, loop}`. `end` without `start` → `Only one of clip region start and end given`; `start` without `end` is accepted; `start`/`end` numbers with `end > start` (zero-length or inverted → invariant violation; negative start accepted, e.g. −1..4; start 2 end 6 accepted). `loop` optional inside: `start`/`end` must be given **both or neither** (`Only one of clip loop start and end given`), `isEnabled` optional bool. Loop may lie outside the region (8 > 4 ok, 2 < 4 ok); loop disabled ok |
| `stepEditorScrollPosition` | number, optional (0.0) |
| `timeSignature` | optional object `{upper, lower}`, both ints > 0: `3/4` loads; `0/4` → invariant violation |

**Notes**: `noteNumber` (int 0..127, required), `startTime` (number in beats, required; negative and
beyond-clip-end values are accepted), `duration` (number > 0, required), `velocity` (number
1..127 - 0, 200, −5 → invariant violation; may be omitted), `offVelocity` (number 0..127, optional;
200 → invariant violation). Floats where ints are required (noteNumber 60.7) → cannot convert to int.
Note-level **automations** (optional): object mapping controller name → breakpoint list
`[{"time": beats, "value": number}]`. Real Move Sets use `"PitchBend"` and `"Pressure"`; an
unknown name (`"Foo"`) or `{}` also loads. `time` is in beats relative to note start; vertical
steps are represented by duplicate times with different values.
* the value must be an object: `null`, `[]`, `"x"` → `expected an object: automations`.
* each series must be a non-empty array: object → `expected an array: automation`; `[]` →
  `Document invariant violation`.
* each point needs numeric `time` and `value`: missing key → `missing member 'time'` /
  `missing member 'value'`; wrong type → `cannot convert to double: time` / `... value`.

### 6.2 Audio clip (schema 1.5.1 and 1.8.3 both accepted)

```json
{
  "isPlaying": true, "name": "Audio Clip", "color": 7, "isEnabled": true,
  "region": {"start": 0.0, "end": 16.0, "loop": {"start": 0.0, "end": 16.0, "isEnabled": true}},
  "envelopes": [], "stepEditorScrollPosition": 0.0,
  "sampleUri": "Samples/C3%20Pluck.wav",
  "warping": {"markers": [{"seconds": 0.0, "beats": 0.0}], "tempoAfterLastMarker": 120.0},
  "gain": 0.0, "transpose": 0, "detune": 0.0
}
```

* `sampleUri`: bundle-relative URI (as everywhere). If absent on an audio clip, Live logs
  `The file "path" could not be opened.` and keeps going (non-fatal).
* `warping` optional object: `markers` array of `{"seconds": number, "beats": number}` (both keys
  required; missing → `missing member 'seconds'` / `'beats'`; strictly ascending order required,
  otherwise invariant violation; extra keys tolerated, e.g. `tempo`), `tempoAfterLastMarker`
  number (0, 9999 accepted - no range check observed). `warping: {}` and `warping` absent load.
* `gain` number (internal field name `clipGain`: string → `cannot convert to double: clipGain`),
  `transpose` must be an **integer** (1.5 → invariant violation), `detune` number.
* `color` 0..25; `region`/loop same rules as MIDI clips. Loop `isEnabled: true` loads with or
  without `warping`. No `grooveId` needed (grooves are not supported for audio clips; a non-null
  grooveId there is a warning).
* Audio clips on MIDI tracks load too; the audio track cannot contain instruments (section 4.2).
* `transpose`/`detune`/`gain` units: semitones / cents / dB.

### 6.3 Clip envelopes (automation) - solved: `parameterId` = `id` of a parameter object

```json
"envelopes": [{"parameterId": 2, "region": null,
               "breakpoints": [{"time": 0.0364, "value": 1}, {"time": 0.1308, "value": 2}, ...]}]
```

An envelope targets a **device parameter by its object `id`**. Parameter `id`s are part of the
document, not derived from device layout:

* On any device parameter (scalar or object form) an integer `"id"` field may be written on the
  parameter object: `"Voice_Transpose": {"value": 0, "id": 2}` (real Move Sets: `Macro0`:
  `{"value": 127.0, "presetValue": 127.0, "customName": "Filter Freq", "id": 7}`). A parameter
  without `id` cannot be automated; adding `id` to a parameter of a normal Song.abl and
  referencing it from an envelope works (arbitrary ids such as 100 work).
* There is **one document-wide object-id namespace per Song.abl**: groove ids and parameter ids
  share it.
  * a parameter `id` that equals an existing parameter id or a groove id (e.g. `id: 1` with the
    template's groove 1, or assigning id 2 twice) → `Duplicate object id`.
  * a non-integer `id` (`"10"`, `10.5`) → `cannot convert to int: id`. `0` and negative ids
    (`-1`) are accepted.
* `parameterId` resolution (per envelope):
  * no such id in the document → `Unknown id` (e.g. ids 1..20 on a plain template without tagged
    parameters; removing `id` from a parameter that an envelope still references → `Unknown id`).
  * the id names a non-parameter object (a groove) → `Object has wrong type`.
  * the id names a parameter on the **same track** (including parameters nested deep inside
    racks/Drum Rack pads or rack macros) → ok.
  * the id names a parameter on a **different track** → **Live crashes** (`EXCEPTION_ACCESS_VIOLATION`,
    reproducible on a freshly restarted Live). An envelope can only automate parameters of its
    own track.
* Two envelopes for the same `parameterId` in one clip →
  `Document invariant violation: more than one envelope for the same parameter (<name>)`.
  (The same id may be reused by different clips of the track.)
* `parameterId` is required int: missing → `missing member 'parameterId'`; `"2"` or `2.5` →
  `cannot convert to int: parameterId`.
* `breakpoints` is **required and must be non-empty**: a missing key or `[]` **crashes Live 12.4.17**.
  A single breakpoint is fine.
  * each entry `{time, value}`: numbers; missing `time`/`value` → `missing member 'time'` /
    `'value'`; strings → `cannot convert to double: time` / `cannot convert to double: <param name>`
    (Live names the target parameter for a bad value). Extra keys are ignored.
  * `time` is in beats from the clip start; values are in the parameter's internal units (vary per
    device: semitones, dB, Hz, normalised 0..1, ...). Real Move envelopes alternate horizontal and
    vertical steps: two consecutive entries with the same `time` change the value vertically.
  * times must be non-decreasing (`sorted`); a decreasing time → `Document invariant violation`.
    Equal times are the normal step encoding. Negative times and times beyond the clip end load.
* `region`: absent or `null`, or an object following the clip-region rules: `start` and `end`
  must both be given (or neither) → otherwise `Only one of clip region start and end given`;
  `{}` loads; a non-object (e.g. `"x"`) → `expected an object: region`. Real Move envelopes use
  `null`.
* Extra keys on an envelope are ignored.
* `envelopes: []` and absent load; `null` → `expected an array: envelopes`.

---

## 7. Grooves, scenes, colours, metadata

* **Groove** `{"id": 1, "name": "Swing 16ths", "base": "1/16", "loop": {"start": 0.0, "end": 4.0},
  "events": [{"time": 0.0}, {"time": 0.3333}, ...]}`. 16 events per bar for 1/16 base (swing
  positions: 0, 1/3, 1/2, 5/6, 1, ...). Only `id` matters to clip references.
  `loop` must have both `start` and `end` (or neither) → `Only one of groove loop start and end
  given`. `name`, `base`, `loop`, `events` may be omitted (loads). Multiple grooves with ids 1, 2
  load. Groove ids must be referenced consistently (see `grooveId` rules).
* **Scenes** `{"name": "", "color": null}`; `color` int accepted too. Scene names show up in Live.
* **Colours** are Move palette indices 0..25 (0 = none/default), not RGB (index 1..25 = red…pink).
  Checks: track `color`, clip `color`, audio clip
  `color`, master `color` (not verified for master but same model field). Out of range →
  invariant violation. Scene color non-null int accepted.
* **`metadata.usedFeatures`**: free-form list of strings (e.g. `"Compressor Device"`,
  `"Compressor Side Chain EQ"`, `"Drum Sampler Pitch > Env"`, `"Saturator BassShaper Curve Type"`);
  unknown strings and `[]` are accepted; `metadata` itself must be an object if present.

---

## 8. Devices

### 8.1 JSON shape

```json
{
  "presetUri": null, "kind": "drumCell", "name": "",
  "parameters": {"Enabled": true, "Volume": -13.2, ...},
  "deviceData": {"sampleUri": "Samples/01_kick.wav"}
}
```

* `kind` is required (`missing member 'kind'`). `name`, `presetUri`, `parameters`, `deviceData`
  are optional (missing → defaults / no data). Unknown `kind` strings load in Live ("foo",
  "operator", "simpler" all loaded), but are not in Live's device registry and trigger nothing.
  Registry kinds (from Live's binary): `drumCell`, `drift`, `melodicSampler`, `wavetable`,
  `autoFilter`, `autoShift`, `autoPan`, `channelEq`, `chorus`, `compressor`, `delay`, `echo`,
  `erosion`, `limiter`, `phaser`, `redux2`, `reverb`, `saturator`, `audioEffectRack`, `drumRack`,
  `instrumentRack`, `midiEffectRack` (+ internal mixer/test kinds `outputMixer`, `masterMixer`,
  `returnMixer`, `trackMixer`, `grooveAmount`, `fakeInstrument`, `testSampler`,
  `fakeAudioEffect`, `fakeReverb`). Of the internal kinds, only `grooveAmount` can be created
  from `Song.abl`: `outputMixer`, `masterMixer`, `returnMixer`, `trackMixer`, `fakeAudioEffect`,
  `fakeReverb`, `fakeInstrument` and `testSampler` are rejected with `Unknown device '<kind>'`
  (`fakeInstrument`/`testSampler` first count as an instrument, so `[drift, fakeInstrument]` in
  one chain fails with `Document invariant violation`).
  Completely unknown names (`"foo"`, `"operator"`, `"simpler"`) load but are **silently dropped**
  (a read-back through Live's remote API shows the chain empty after loading).
* Racks (`instrumentRack`, `audioEffectRack`, `drumRack`) in real sets also carry
  `lockId: 1001`, `lockSeal: <int>` (a preset seal/hash; arbitrary values load; optional).
  `presetUri` (`ableton:/packs/abl-core-library/...`) is informational for local bundles;
  even `"foo"` loads.
* `deviceData` is device specific: `{"sampleUri": ...}` for `drumCell`/`melodicSampler`,
  `{}` for most effects, wavetable carries `spriteUri1`, `spriteUri2`, `modulations` (omitting
  them loads; Live then falls back to default wavetables).
  * `wavetable.deviceData.modulations`: must be an **object** mapping parameter name →
    array of numbers (`[]` → `expected an object: modulations`). Each value must be an array
    (`0.5`, `null`, `{...}` → `expected an array: modulation`); elements must be numbers
    (`"x"` → `cannot convert to double: modulation value`). An empty object `{}`, an empty array,
    unknown parameter names and arbitrary lengths (14 tested) load; the array is a per-source
    modulation-amount vector, 13 entries for the known sources (Amp Envelope, Envelope 2,
    Envelope 3, LFO 1, LFO 2, Velocity, Key, Aftertouch, Pitch Bend, Mod Wheel, Random, Time,
    Amount). The exact display semantics are not exposed through Live's remote API
    (load-only verification).

### 8.2 Parameters

`parameters` is an object mapping parameter name → value. Optional: missing `parameters`
(or `{}`) gives defaults; partial maps are fine (missing params take defaults); unknown parameter
names are ignored; extra params (`"FooBar": 1.0`) load.

Value forms:

* Scalar: number, bool or string - type is enforced per parameter:
  * number parameters accept int or float; **strings/null → `cannot convert to double: <name>`**
  * bool parameters require JSON bool (`"yes"` → `cannot convert to bool: HighpassOn`)
  * string/enum parameters require a JSON string (int → `cannot convert to string: Filter_Type`)
  * enum values are *not* validated: unknown strings (`"Bogus"`, `DelayLine_CompatibilityMode: "X"`)
    load and fall back to the default choice.
  * out-of-range numbers (Gain 1000, MidFrequency −5, Ratio −5, DryWet 5, Volume +12,
    Ceiling 5.0) load and are clamped by the parameter. Ranges from schemas are advisory.
    **Measured clamping**: every numeric parameter of `drift`, `saturator`, `reverb`, `delay`,
    `compressor` (chain of 5) and `melodicSampler` was loaded at default ± 1e6 and read back
    through Live's remote API: all 151 non-quantized
    parameters came back inside `[min, max]` of the Live parameter; 140 sat exactly on the bound
    (`min` / `max`). The exceptions:
    * 11 parameters kept their default because Song.abl does not drive them at all
      (`delay`.`LFO Time/LFO Synced/LFO 16th/LFO Morph`, `compressor`.`S/C Gain`,
      `melodicSampler`.`Glide Time/Pan/Ve Loop/Ve Retrig/Fade Out/L Sync Rate`).
    * `melodicSampler.Voice_Filter_Resonance` is clamped to **[0.0, 0.9]** in the Song.abl model
      even though the Live parameter shows max 1.25 (0.9, 1.0, 1.25, 2.0 → 0.9).
    Quantized/enum parameters were not part of the numeric test; unknown enum strings fall back
    to the default (per-parameter fallback values for drift in section 8.5).
  * **integer parameters**: numeric parameters whose model type is an integer (template default
    is a JSON int, e.g. `drift.Global_Transpose`, `CyclingEnvelope_SyncedRate`,
    `melodicSampler.Voice_Transpose`, `phaser.Notches`) reject fractional numbers (`1.5`,
    `16.5` → `Document invariant violation`); integral floats (`1.0`, `12.0`, `16.0`) are
    accepted. `redux2.BitDepth` is an exception (accepts `16.5`); integer *strings* ("16")
    still fail with `cannot convert to double`.
* Object form (used by real presets for macro-mapped parameters):
  `{"value": <scalar>, "customName": "...", "presetValue": <number>, "macroMapping": {"macroIndex": 0, "rangeMin": ..., "rangeMax": ...}, "id": <int>}`
  * `value` is required: `{}` or `{"customName": "X"}` → `missing member 'value'`.
  * `id` (optional int) is the automation id referenced by clip envelopes (section 6.3);
    non-integer → `cannot convert to int: id`; duplicates / collisions with groove ids →
    `Duplicate object id`. Only parameters with an `id` can be automated.
  * `customName` string, `presetValue` number - accepted.
  * `macroMapping.macroIndex` must be 0..7, else `Invalid macro index (9)`. `rangeMin`/`rangeMax`
    numbers. Mapping a bool param or several params to one macro loads fine; strict
    preset validation in Move presets may be pickier (`duplicate modulation target ids`,
    `unexpected rangeMax on enum macro mapping`, `unexpected macro mapped parameter` strings exist).

### 8.3 Device graph rules actually enforced by Live's loader

* **At most one instrument per track "slot"**: an instrument is `drift`, `wavetable`,
  `melodicSampler`, `drumCell`, `drumRack`, `fakeInstrument`, `testSampler` (both later rejected as
  `Unknown device`), or a rack (`instrumentRack`/`audioEffectRack`) that contains an instrument in
  any chain, or a nested rack containing one.
  * two top-level racks on one MIDI track → invariant violation
  * two bare instruments at top level (`[drift, melodicSampler]`) → invariant violation
  * two instruments in one rack chain (`[drift, wavetable]`, `[drift, drumCell]`,
    `[drift, fakeInstrument]`, `[drift, testSampler]`) → invariant violation
  * **0 devices**, a bare `drift` device, a rack with 0 or 2 chains, a chain with only `[channelEq]`,
    a chain `[rack([drift]), delay, reverb]`, nested racks 2 levels deep, a rack with an empty
    inner chain - **all load**. The strict "MIDI track must have exactly one device / Device must
    be an instrument rack / Rack must have exactly one chain / Rack chain must have exactly one
    device / No instrument device in rack chain" strings are **not** enforced by the loader.
* **Audio tracks / return tracks may not contain an instrument, `instrumentRack` or `drumRack`**
  anywhere (audioEffectRack with no instrument is fine on both).
* **Audio effects**: all 14 effect kinds load in a track/rack chain in any quantity (1..6+ tested,
  no limit hit). `autoFilter`, `autoShift`, `autoPan`, `echo`, `erosion` have no corpus templates
  yet but load with `parameters: {}` (Echo is Lite-limited, see 3.2). `drumCell` as a second
  device in a chain counts as an instrument → invariant violation.
* **Drum Rack** (`kind: "drumRack"`, placed inside an `instrumentRack` chain in real sets):
  * `chains`: array of chains, each with `name`, `color`, `mixer`, optional `drumZoneSettings` and
    `devices`. **0 chains, 1 chain, 16, 17 chains all load.**
  * `drumZoneSettings`: `receivingNote` int ≥ 0 (float → cannot convert to int; −1 → invariant
    violation; 0..128 accepted; >127 warn only), `sendingNote` int 0..127 (128 → invariant
    violation), `chokeGroup` null or int ≥ 0 (0, 3 ok; −1 → invariant). **Duplicate
    `receivingNote` loads** (strict Move rule: "MIDI In Note N is used more than once"; also
    "out of range; must be between {} and {}" is not enforced).
  * Pad chain `devices`: Live accepts 0, 1 or many devices and any device kind (even a `drift` or
    nested `drumRack` inside a pad chain loaded). The strict rule says exactly one device and it
    must be `drumCell` ("Unsupported instrument '{}' in drum pad {} (must be Drum Sampler)").
  * `deviceData.sampleUri` optional; invalid URI fails (`Invalid URI 'not a uri'`).
  * `returnChains`: 0, 1, 2+ chains load, any number of devices, any effect kind (real Move kits
    have exactly one return chain with one `reverb`). **Pad chain `mixer.sends` length must not
    exceed `len(returnChains)`** → otherwise `too many sends: N, expected M`. Real kits set one
    send `{"isEnabled": true, "amount": -70.0}` per pad when a return chain exists.
  * Move-compat defaults: 16 pads on notes 36..51, `sendingNote: 60`, `chokeGroup: 1` for
    closed/open hats.
* **Racks**: `instrumentRack` is the normal single top-level device of a MIDI track, with one chain
  holding the instrument first and then 0..N audio effects (real Move sets: ≤2 effects after the
  instrument). Real sets also use a nested `instrumentRack` as a preset wrapper
  (`instrumentRack → chain → instrumentRack("Drift") → chain → drift` with `macroMapping`s on the
  inner instrument's parameters) - all loaded.
* **Device ordering on a MIDI track / rack chain** (violations → `Document invariant
  violation`):
  * allowed order: `[midiEffectRack ...] [grooveAmount ...] [instrument] [grooveAmount ...]
    [audio effects / audioEffectRack ...]`.
  * a `midiEffectRack` **after** an instrument is rejected: `[instrumentRack, midiEffectRack]`,
    `[instrumentRack, reverb, midiEffectRack]`, `[drift, midiEffectRack]` → invariant violation.
    Any number of MIDI effect racks **before** the instrument load (`[midiEffectRack, instrumentRack]`,
    `[midiEffectRack, midiEffectRack, instrumentRack]`, `[midiEffectRack, drift]`, `[midiEffectRack]` alone).
  * an instrument **after** an audio effect is rejected: `[reverb, instrumentRack]`,
    `[reverb, drift]`, `[midiEffectRack, reverb, instrumentRack]`, `[reverb, midiEffectRack, instrumentRack]`
    → invariant violation. Audio effects **after** the instrument load
    (`[instrumentRack, reverb]`, `[instrumentRack, reverb, delay]`, `[instrumentRack, audioEffectRack]`).
  * `grooveAmount` is accepted in every position and context: before/after the instrument,
    alone on a MIDI track, inside rack chains (`[drift, grooveAmount, delay]`), on audio tracks,
    return tracks and the master; its parameters load like any device's.
* **`midiEffectRack`** (kind `midiEffectRack`, `Enabled`/`Macro0..7` parameters + `chains`):
  * only a **top-level device on a MIDI track that precedes the instrument**; in an
    `instrumentRack`/`audioEffectRack` chain, a Drum Rack pad, an audio track, a return track or
    the master → invariant violation.
  * its `chains` must be **empty** (missing, `[]`, or chains with `devices: []`): a chain holding
    any device (`drift`, `reverb`) → invariant violation (no MIDI effect device kinds exist in
    the Song.abl device registry, so a non-empty MIDI effect rack cannot be expressed).
* **`audioEffectRack`**: used on the master for the "Punch Glue" rack
  (`chains[0].devices = [channelEq, compressor]` mapped to macros) and usable on tracks, audio
  tracks and returns with arbitrary content (`[compressor, reverb]`, `[delay, reverb]`, two
  chains, nested inside an `instrumentRack` chain - all load). A chain may not hold an
  instrument: `track devices = [audioEffectRack([drift])]` → invariant violation. The strict
  rule "Audio effect rack must have exactly two devices {Channel EQ, Compressor}" and "must
  have exactly one chain" are not enforced by the loader.

### 8.4 Instruments and effects catalogue

The parameter counts below are the default parameter maps of each device kind, extracted from
the cleanest real instance of each kind found in shared Move Sets/presets and refined with the
known parameter schemas (type, min, max, enum options for drift / wavetable / melodicSampler /
drumCell).

| kind | role | params | notes |
|---|---|---|---|
| `drift` | instrument | 83 | 50 numbers / 21 enums / 12 bools; fully swept (section 8.5); Drift available in Lite |
| `wavetable` | instrument | 101 | **Lite: feature-limitation dialog**; `deviceData` carries sprites + modulations |
| `melodicSampler` | instrument | 28 | single sample; `deviceData.sampleUri`; `Voice_Transpose` shifts root (C3 = 60); renders as Simpler in Live |
| `drumCell` | pad instrument | 43 | `Voice_*`, `Effect_*` (Effect_Type default "Sub Osc"/"Stretch" etc.), `Volume` dB |
| `drumRack` | instrument | 9 (macros) | chains = pads, returnChains, see 8.3 |
| `instrumentRack` | container | 9 | `Enabled` + `Macro0..7` |
| `audioEffectRack` | container | 9 | one chain, see 8.3 |
| `channelEq` | effect | 7 | Gain, HighShelfGain, LowShelfGain, MidGain (gain ratios; 1.0 = 0 dB), MidFrequency (Hz), HighpassOn |
| `saturator` | effect | 20 | Type, BaseDrive, DryWet, PostDrive, … |
| `compressor` | effect | 18 | Threshold (linear 0..1), Ratio, Attack/Release ms, Model RMS/Peak, Knee, SideChainEq_* |
| `delay` | effect | 28 | DelayLine_SyncL/R bool, DelayLine_SyncedSixteenthL/R **string** ("3"), Feedback, DryWet, Filter_* |
| `reverb` | effect | 33 | RoomSize, DecayTime (ms), DryWet (0..1), PreDelay, RoomType (SuperEco etc.) |
| `chorus` | effect | 14 | Mode Classic/Vibrato, Rate, Amount, DryWet, Feedback, Warmth |
| `phaser` | effect | 31 | Mode, Modulation_*, DryWet, Feedback |
| `redux2` | effect | 11 | BitDepth, SampleRate (Hz), Quantizer*, DryWet, filters |
| `limiter` | effect | 14 | Ceiling dB, Release ms, Lookahead "1.5 ms", Mode "Standard", Routing "L/R", Maximize |
| `autoFilter`, `autoShift`, `autoPan`, `erosion` | effects | - | no reference template; load with `parameters: {}` |
| `echo` | effect | - | **Lite: feature-limitation dialog**; loads with `parameters: {}` |

### 8.5 `drift` device parameters (full reference)

All 83 `drift` parameters as stored in a saved Live Set (`.als`) of a fresh default Drift
(saved with Live 12.4.17 Lite). Parameter names are identical in `Song.abl` and in the `.als`
XML, except the device on/off switch (`Enabled` in `Song.abl`, `<On>` in `.als`).

* **Type**: `number` (`(int)` = integer-valued, section 8.2), `bool`, `enum`.
* **Default**: the value of the untouched device in `Song.abl` notation; for enums the `.als`
  index of the default value is shown in brackets.
* **Range**: Live's `MidiControllerRange` from the `.als` (`min .. max`, Live's internal units:
  Hz, seconds, semitones, dB, normalised 0..1, ...). These ranges are authoritative; the
  parameter schema differs in a few places (envelope attack/decay/release reach 60 s, not
  20 s; `Filter_Resonance` max 1.01; `Filter_HiPassFrequency` 10..20480 Hz; mixer gains and
  noise level max 1.995).
* **Enum options** are listed in **Live's internal index order** (`0`, `1`, ... followed by the
  option string). A `.als` file stores that integer index; `Song.abl` stores the option string.
  All source dropdowns (`Filter_ModSource1/2`, `Lfo_ModSource`, `Oscillator1_ShapeModSource`,
  `PitchModulation_Source1/2`, `ModulationMatrix_Source1-3`) share one 8-value list
  (`0 Env 1 ... 7 Slide`), and the three `ModulationMatrix_Target*` dropdowns share one
  12-value list (`0 None ... 11 Main Volume`). The option lists in the schema files are
  incomplete for several of these. Unknown option
  strings load and fall back to a default choice (e.g. `Filter_Type` → `I`,
  `Oscillator2_Type` → `Sine`, `Oscillator1_Type` → `Saw`, `Lfo_Mode` → `Freq`).
* **Live API**: the parameter name reported by Live's remote-script API. Those 66 parameters are
  automatable (`AutomationTarget` in `.als`; all 48 numeric ones also have a `ModulationTarget`)
  and can be targeted by a clip-envelope `parameterId` (section 6.3). The 17 parameters marked
  `-` are stored as plain `<Name Value="..."/>` settings in `.als` and are not exposed through
  Live's Python/remote API: 14 enums (modulation sources/targets, voice mode/count), the numbers
  `Global_PitchBendRange` and `Global_SerialNumber`, and the bool `Global_HiQuality`.
* Verification: every one of the 83 parameters was also loaded with a wrong-typed value (typed
  converter error naming the parameter), all 21 enums with an unknown string, and the exposed
  numeric parameters at default ± 1e6 (all clamp to the bounds).

| Parameter | Type | Default | Range / options | Live API |
|---|---|---|---|---|
| `Enabled` | bool | `true` | `false` / `true` | `Device On` |
| `Filter_Frequency` | number | `20000` | 20 .. 20000 | `LP Freq` |
| `Filter_Resonance` | number | `0` | 0 .. 1.01 | `LP Res` |
| `Filter_Type` | enum | `I` (0) | 0 I, 1 II | `LP Type` |
| `Filter_HiPassFrequency` | number | `10` | 9.999999 .. 20480 | `HP Freq` |
| `Filter_Tracking` | number | `0.5` | 0 .. 1 | `Key > LPF` |
| `Filter_ModAmount1` | number | `0.1921613` | -1 .. 1 | `LP Mod Amt 1` |
| `Filter_ModAmount2` | number | `0.05647575` | -1 .. 1 | `LP Mod Amt 2` |
| `Filter_ModSource1` | enum | `Env 2 / Cyc` (1) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | - |
| `Filter_ModSource2` | enum | `Pressure` (6) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | - |
| `Filter_OscillatorThrough1` | bool | `true` | `false` / `true` | `Osc 1 Flt On` |
| `Filter_OscillatorThrough2` | bool | `true` | `false` / `true` | `Osc 2 Flt On` |
| `Filter_NoiseThrough` | bool | `false` | `false` / `true` | `Noise Flt On` |
| `Lfo_Mode` | enum | `Ratio` (2) | 0 Freq, 1 Time, 2 Ratio, 3 Sync | `LFO Mode` |
| `Lfo_Rate` | number | `4.194661` | 0.17 .. 1700 | `LFO Freq` |
| `Lfo_Ratio` | number | `3.5` | 0.25 .. 16 | `LFO Ratio` |
| `Lfo_Time` | number | `1` | 0.1 .. 60 | `LFO Time` |
| `Lfo_SyncedRate` | number (int) | `15` | 0 .. 21 | `LFO Synced` |
| `Lfo_Amount` | number | `1` | 0 .. 1 | `LFO Amount` |
| `Lfo_Shape` | enum | `Sine` (0) | 0 Sine, 1 Triangle, 2 Saw Up, 3 Saw Down, 4 Square, 5 Sample & Hold, 6 Wander, 7 Linear Env, 8 Exponential Env | `LFO Wave` |
| `Lfo_ModSource` | enum | `Env 2 / Cyc` (1) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | - |
| `Lfo_ModAmount` | number | `0` | -1 .. 1 | `LFO Mod Amt` |
| `Lfo_Retrigger` | bool | `false` | `false` / `true` | `LFO Retrig On` |
| `Oscillator1_Type` | enum | `Shark Tooth` (2) | 0 Sine, 1 Triangle, 2 Shark Tooth, 3 Saturated, 4 Saw, 5 Pulse, 6 Rectangle | `Osc 1 Wave` |
| `Oscillator1_Shape` | number | `0.7063492` | 0 .. 1 | `Osc 1 Shape` |
| `Oscillator1_Transpose` | number (int) | `0` | -2 .. 3 | `Osc 1 Oct` |
| `Oscillator1_ShapeModSource` | enum | `LFO` (2) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | - |
| `Oscillator1_ShapeMod` | number | `0.7460318` | -1 .. 1 | `Osc 1 Shape Mod Amt` |
| `Oscillator2_Type` | enum | `Saturated` (2) | 0 Sine, 1 Triangle, 2 Saturated, 3 Saw, 4 Rectangle | `Osc 2 Wave` |
| `Oscillator2_Detune` | number | `-5` | -7 .. 7 | `Osc 2 Detune` |
| `Oscillator2_Transpose` | number (int) | `0` | -3 .. 2 | `Osc 2 Oct` |
| `PitchModulation_Source1` | enum | `Env 2 / Cyc` (1) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | - |
| `PitchModulation_Source2` | enum | `LFO` (2) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | - |
| `PitchModulation_Amount1` | number | `-0.004952815` | -1 .. 1 | `Pitch Mod Amt 1` |
| `PitchModulation_Amount2` | number | `0` | -1 .. 1 | `Pitch Mod Amt 2` |
| `Mixer_OscillatorGain1` | number | `0.5000001` | 0 .. 1.995268 | `Osc 1 Gain` |
| `Mixer_OscillatorGain2` | number | `0.3730159` | 0 .. 1.995268 | `Osc 2 Gain` |
| `Mixer_OscillatorOn1` | bool | `true` | `false` / `true` | `Osc 1 On` |
| `Mixer_OscillatorOn2` | bool | `true` | `false` / `true` | `Osc 2 On` |
| `Mixer_NoiseLevel` | number | `0` | 0 .. 1.995268 | `Noise Gain` |
| `Mixer_NoiseOn` | bool | `false` | `false` / `true` | `Noise On` |
| `Envelope1_Attack` | number | `0.0009999997` | 0 .. 60 | `Env 1 Attack` |
| `Envelope1_Decay` | number | `0.9606912` | 0.005 .. 60 | `Env 1 Decay` |
| `Envelope1_Release` | number | `0.6` | 0.01 .. 60 | `Env 1 Release` |
| `Envelope1_Sustain` | number | `0.6984127` | 0 .. 1 | `Env 1 Sustain` |
| `Envelope2_Attack` | number | `0.2777416` | 0 .. 60 | `Env 2 Attack` |
| `Envelope2_Decay` | number | `7.909919` | 0.005 .. 60 | `Env 2 Decay` |
| `Envelope2_Release` | number | `1.884688` | 0.01 .. 60 | `Env 2 Release` |
| `Envelope2_Sustain` | number | `0` | 0 .. 1 | `Env 2 Sustain` |
| `CyclingEnvelope_Mode` | enum | `Freq` (0) | 0 Freq, 1 Time, 2 Ratio, 3 Sync | `Cyc Env Mode` |
| `CyclingEnvelope_Rate` | number | `4.999999` | 0.17 .. 1700 | `Cyc Env Rate` |
| `CyclingEnvelope_Ratio` | number | `1` | 0.25 .. 16 | `Cyc Env Ratio` |
| `CyclingEnvelope_Time` | number | `1` | 0.1 .. 60 | `Cyc Env Time` |
| `CyclingEnvelope_SyncedRate` | number (int) | `15` | 0 .. 21 | `Cyc Env Synced` |
| `CyclingEnvelope_MidPoint` | number | `0.5` | 0 .. 1 | `Cyc Env Tilt` |
| `CyclingEnvelope_Hold` | number | `0` | 0 .. 1 | `Cyc Env Hold` |
| `ModulationMatrix_Source1` | enum | `Pressure` (6) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | - |
| `ModulationMatrix_Source2` | enum | `Env 2 / Cyc` (1) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | - |
| `ModulationMatrix_Source3` | enum | `LFO` (2) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | - |
| `ModulationMatrix_Amount1` | number | `0.2269818` | -1 .. 1 | `Mod Matrix Amt 1` |
| `ModulationMatrix_Amount2` | number | `0` | -1 .. 1 | `Mod Matrix Amt 2` |
| `ModulationMatrix_Amount3` | number | `0` | -1 .. 1 | `Mod Matrix Amt 3` |
| `ModulationMatrix_Target1` | enum | `HP Frequency` (8) | 0 None, 1 Osc 1 Gain, 2 Osc 1 Shape, 3 Osc 2 Gain, 4 Osc 2 Detune, 5 Noise Gain, 6 LP Frequency, 7 LP Resonance, 8 HP Frequency, 9 LFO Rate, 10 Cyc Env Rate, 11 Main Volume | - |
| `ModulationMatrix_Target2` | enum | `None` (0) | 0 None, 1 Osc 1 Gain, 2 Osc 1 Shape, 3 Osc 2 Gain, 4 Osc 2 Detune, 5 Noise Gain, 6 LP Frequency, 7 LP Resonance, 8 HP Frequency, 9 LFO Rate, 10 Cyc Env Rate, 11 Main Volume | - |
| `ModulationMatrix_Target3` | enum | `None` (0) | 0 None, 1 Osc 1 Gain, 2 Osc 1 Shape, 3 Osc 2 Gain, 4 Osc 2 Detune, 5 Noise Gain, 6 LP Frequency, 7 LP Resonance, 8 HP Frequency, 9 LFO Rate, 10 Cyc Env Rate, 11 Main Volume | - |
| `Global_VolVelMod` | number | `0.5` | 0 .. 1 | `Vel > Vol` |
| `Global_ResetOscillatorPhase` | bool | `false` | `false` / `true` | `Osc Retrig On` |
| `Global_Envelope2Mode` | enum | `Env` (0) | 0 Env, 1 Cyc | `Env 2 Cyc On` |
| `Global_VoiceMode` | enum | `Stereo` (2) | 0 Poly, 1 Mono, 2 Stereo, 3 Unison | - |
| `Global_PolyVoiceDepth` | number | `0.8015873` | 0 .. 1 | `Poly Voice Depth` |
| `Global_StereoVoiceDepth` | number | `0.7` | 0 .. 1 | `Spread` |
| `Global_UnisonVoiceDepth` | number | `0.8015873` | 0 .. 1 | `Thickness` |
| `Global_MonoVoiceDepth` | number | `0.8015873` | 0 .. 1 | `Strength` |
| `Global_PitchBendRange` | number (int) | `7` | 0 .. 12 | - |
| `Global_SerialNumber` | number (int) | `0` | 0 .. 8388607 | - |
| `Global_DriftDepth` | number | `0.07249999` | 0 .. 1 | `Drift` |
| `Global_VoiceCount` | enum | `8` (1) | 0 4, 1 8 | - |
| `Global_Legato` | bool | `false` | `false` / `true` | `Legato On` |
| `Global_NotePitchBend` | bool | `true` | `false` / `true` | `Note Pitch Bend On` |
| `Global_Glide` | number | `0` | 0 .. 2 | `Glide Time` |
| `Global_Volume` | number | `1` | 0 .. 1 | `Volume` |
| `Global_Transpose` | number (int) | `0` | -48 .. 48 | `Transpose` |
| `Global_HiQuality` | bool | `false` | `false` / `true` | - |

---

## 9. Strict ABL validator strings (not enforced by local bundle open)

These strings live next to the bundle unpacking code in Live's executable and are the intended
validation rules for the Move/Note/Cloud hand-off. Testing shows **none** of them fire on local
`.ablbundle` opens (violations load fine), so treat them as Move/Note compatibility guidance:

```text
Drum Rack return chain must contain exactly one device, found {}
Drum Rack must have at most one return chain, found {}
Rack chain must have exactly one device, found {}
Rack must have exactly one chain, found {}
Unsupported instrument '{}' in drum pad {} (must be Drum Sampler)
Drum Rack chain must have exactly one device, found {} in drum pad {}
Drum Rack chain MIDI In Note {} is used more than once
Drum Rack chain MIDI In Note out of range; must be between {} and {}, found {}
Too many audio effects
No instrument device in rack chain
MIDI track must have exactly one device, found {}
Unsupported instrument device '{}'
Device must be an instrument rack
Too many audio effects in master track
Audio effect rack must have exactly two devices, found {}
Audio effect rack must have exactly one chain, found {}
Unsupported audio effect type '{}'
Unsupported audio effect rack structure. Must be {{Channel EQ, Compressor}}, found {{{}, {}}}
```

The unpack-stage strings that *are* enforced are listed in sections 1.1-1.3
(`No document found in bundle`, `Invalid JSON in BundleInfo.json.`, `Property
"originalSampleUris" needs to be an object.`, `Invalid entry in "originalSampleUris" object.`,
`Failed to parse URI: {}`, `Couldn't replace URI reference in '{}': {}`, `Cannot open document...`).

Document-model invariants that *are* enforced (module `live-model/FlipModelLib`, JSON load path)
emit only `Document invariant violation` in the log; the specific ones discovered by probing are
the **invariant violation** entries throughout this document (colours, ranges, track/clip rules,
clip playback, marker order, etc.).

---

## 10. Error catalogue (observed Live 12.4.17 Lite)

| Live log message | Meaning |
|---|---|
| `Exception: Failed to unpack <path>  (No document found in bundle)` | no `Song.abl` entry |
| `... (Invalid JSON in BundleInfo.json.)` / `... (Missing a name for object member.)` | malformed `BundleInfo.json` |
| `... (Property "originalSampleUris" needs to be an object.)` | `originalSampleUris` present but not an object |
| `... (Invalid entry in "originalSampleUris" object.)` | entry value not a string |
| `... (Failed to parse URI: Unable to parse URI string.)` | invalid URI in `originalSampleUris` key/value |
| `Exception: Couldn't replace URI reference in '...Song.abl': <json error or "Invalid value.">` | malformed `Song.abl` (or BOM) |
| `Error loading document: Unknown document type <...>` | `$schema` string doesn't match the song schema URI regex |
| `Error loading document: Invalid URI '<uri>'` | raw space/backslash in a `sampleUri` |
| `Error loading document: Unknown id` | dangling `grooveId` / empty `grooves` with clip `grooveId` / unknown envelope `parameterId` |
| `Error loading document: Object has wrong type` | an envelope `parameterId` names a non-parameter object (a groove id) |
| `Error loading document: Duplicate object id` | two parameters with the same `id`, or a parameter `id` equal to a groove `id` |
| `Error loading document: More than one clip playing in the same track` | two clips `isPlaying: true` on a track |
| `Error loading document: too many sends: N, expected M` | `mixer.sends` longer than return tracks (or Drum Rack return chains) |
| `Error loading document: invalid track kind X` | track `kind` not midi/audio |
| `Error loading document: missing member 'X'` | required key absent (`kind`, note `noteNumber`/`startTime`/`duration`, param object `value`, marker `seconds`/`beats`, envelope `parameterId`, breakpoint `time`/`value`, note-automation point `time`/`value`) |
| `Error loading document: expected an array/object: X` | wrong JSON type for a container (`envelopes`, `region`, `automations`, `automation`, `midiInputMode`, `modulations`, `modulation`, `notes`, `tracks`/`track`, `clipSlots`/`slot`, `clip`, `devices`/`device`, `scenes`/`scene`, …) |
| `Error loading document: cannot convert to double/int/bool/string: X` | wrong scalar type (`tempo`, `rootNote`, `noteNumber`, `receivingNote`, `midiOutputEndpoint`, `grooveId`, `Gain`, `HighpassOn`, `Filter_Type`, `id`, `parameterId`, `endpoint index`, `modulation value`, `time`, `value`, …) |
| `Error loading document: Invalid MIDI input mode: <v>` | track `midiInputMode` is a string other than `"auto"` |
| `Error loading document: Invalid MIDI input endpoint: <n>` | element of the `midiInputMode` array outside 0..127 |
| `Error loading document: Invalid MIDI output endpoint` | track `midiOutputEndpoint` int outside 0..127 (but inside int32) |
| `Unknown device '<kind>'` (no `Error loading document:` prefix) | internal/mixer/test device kind (`trackMixer`, `outputMixer`, `masterMixer`, `returnMixer`, `fakeAudioEffect`, `fakeReverb`, `fakeInstrument`, `testSampler`) |
| `Error loading document: Only one of clip region start and end given` | region has `end` but no `start` |
| `Error loading document: Only one of clip loop start and end given` | loop missing start or end |
| `Error loading document: Only one of groove loop start and end given` | groove loop missing start or end |
| `Error loading document: Invalid macro index (N)` | `macroMapping.macroIndex` outside 0..7 |
| `Error loading document: Document invariant violation` | model assertion (see sections 3-8 for the specific cases) |
| `Exception: The file "<name>" could not be opened.` | non-fatal: sample file missing/offline |
| (no Exception) + fallback to `DefaultLiveSet.als` | Lite edition limit dialog (8 tracks / 16 scenes / 2 returns) answered OK |
| dialog *"Changes will be lost. Proceed?"* | confirmation seen when switching Sets in some states; OK proceeds |
| dialog *This Set contains features that are limited or unavailable…* | Lite-limited device (Wavetable, Echo); Continue loads with device present |
| **crash / hang** (no exception; Live dies with `EXCEPTION_ACCESS_VIOLATION`) | `tempo <= 0`; envelope with missing or empty `breakpoints`; envelope `parameterId` that resolves to a parameter of a **different track** |

---

## 11. Resolved gaps and remaining open questions

Resolved by testing, binary inspection and read-back through Live's remote API (details in the
sections above):

1. ~~**Clip-envelope `parameterId` mapping.**~~ Solved (section 6.3): `parameterId` is the `id`
   field of a parameter object in the same Song.abl; ids share one namespace with grooves;
   same-track only (cross-track id crashes Live); unknown id → `Unknown id`; id on a groove →
   `Object has wrong type`; duplicate → `Duplicate object id`; duplicate envelope per parameter in
   a clip → invariant violation; missing/empty `breakpoints` crashes Live.
2. ~~**`Preset.ablpreset`**~~ Solved (section 1.4): ignored in local bundles; `Song.abl` holding a
   `devicePreset` document loads as an empty default Set.
3. ~~**Audio Effect Rack internals**~~ `audioEffectRack` with arbitrary effects loads on tracks,
   audio tracks, returns and master (two chains, nested in instrumentRack chain ok); an instrument
   inside its chain is rejected. Macro-mapping *behaviour* is still only load-verified.
4. ~~**Wavetable `deviceData.modulations`**~~ Format enforced and documented (section 8.1);
   display semantics are not exposed through Live's remote API, so the 13-slot source order
   comes from reference Move Wavetable presets, not from a Live read-back.
5. ~~**`midiEffectRack`, `outputMixer` etc.**~~ Fully verified: `midiEffectRack` works only as an
   empty top-level device before the instrument on a MIDI track; `outputMixer`/`masterMixer`/
   `returnMixer`/`trackMixer`/`fake*`/`testSampler` → `Unknown device`; `grooveAmount` loads
   anywhere; unknown names like `foo` load and are dropped.
6. ~~**Exact `midiInputMode` / `midiOutputEndpoint` values**~~ Solved (section 4.1): `"auto"` or
   array of endpoint indices 0..127; output endpoint null or int 0..127 (int32 conversion first).
7. ~~**Parameter clamping**~~ Measured for 151 numeric parameters of drift, saturator, reverb,
   delay, compressor, melodicSampler: clamped to the bound;
   11 parameters are not driven by Song.abl at all; melodicSampler resonance clamps at 0.9.
8. ~~**`drift` parameter coverage**~~ Complete reference (section 8.5): all 83 parameters
   individually type-checked; a fresh default Drift saved by Live as an `.als` project supplies
   the authoritative ranges and defaults; integer parameters reject fractions (`Document
   invariant violation`, also across other kinds); enum option index orders established by
   round-tripping every option through saved `.als` projects, which completed the incomplete
   schema option lists (sources: 8 values, Mod Matrix targets: 12 values); 66 parameters
   exposed by Live (48 clamped both directions), 17 Song.abl-only simple settings (`<On>` in
   `.als` for `Enabled`).

Still open / not verifiable locally:

9. **Strict ABL validator trigger**: not found via local `.ablbundle` open. Probably used by the
   Move/Note/Cloud paths; exact numeric limits for "Too many audio effects" are unknown.
10. **Audio effect / midiEffectRack compatibility on Move hardware** (4 tracks / 8 scenes on
    Move 1.x, available device set) was not tested on hardware; Live Lite limits (8/16/2) are tested.
11. **Macro-mapping behaviour** of arbitrary audioEffectRacks and grooveAmount parameter effects
    are load-verified only (no deeper runtime inspection).
12. **`track`-level or `trackMixer` embedded objects** — no evidence such structures exist in
    Song.abl; the mixer state is the `mixer` object on track/return/master.
13. **Enum option lists / fallback values for other kinds** (wavetable, melodicSampler, drumCell
    schemas) have not been swept parameter-by-parameter the way drift was (section 8.5); their
    type tables come from the schemas and spot checks. Integer-parameter behaviour was tested
    for all int-default parameters of the 16 reference templates.

{% endraw %}
