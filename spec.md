---
layout: default
title: "Ableton .ablbundle / Song.abl format specification"
permalink: /
description: Reference for the Ableton Move/Note .ablbundle container and Song.abl document (Live 12.4.17).
---

{% raw %}
# Ableton `.ablbundle` / `Song.abl` format specification

Reference for the Ableton Move / Note bundle format: the `.ablbundle` ZIP container and the
`Song.abl` JSON document it contains, as read by **Ableton Live 12.4.17** (checked against Live
12.4.17 Lite on Windows, build `2026-11-19_19ef3b958b`). Written for tools that generate, read or
validate `.ablbundle` files.

* Field names and values are JSON. Optional fields take the documented default when omitted.
* *Reject* means Live refuses the whole document and logs one of the messages in section 10.
* Sections 1-8 describe Live's local bundle loader. Section 9 lists the stricter Move/Note/Cloud
  validation rules, which Live does **not** apply to local bundles.

---

## 1. Container: `.ablbundle` = ZIP

An `.ablbundle` is a plain ZIP archive. A Set on Move is a folder; sharing it to Live zips that
folder. Root entries:

```text
Song.abl            the Set document (JSON, see section 3)          required
BundleInfo.json     {"originalSampleUris": {}}                       optional
Samples/<name>      one audio file per bundle-relative sampleUri in Song.abl
other files         ignored (e.g. manifest.json, README.txt), any name
```

### 1.1 ZIP-level behaviour

| Aspect | Behaviour |
|---|---|
| Compression | stored and DEFLATE both work (any mix per entry) |
| Entry order | irrelevant |
| Extra files / directory entries | ignored |
| Duplicate `Song.abl` | first entry wins, later ones are ignored |
| Missing `Song.abl` | reject: `Failed to unpack ... (No document found in bundle)` |
| Missing `BundleInfo.json` | fine (Live uses an empty original-sample map) |
| `Song.abl` with UTF-8 BOM | reject: `Couldn't replace URI reference in '...Song.abl': Invalid value.` |
| Malformed `Song.abl` JSON | reject: `Couldn't replace URI reference in '...Song.abl': <json error>` |
| Set name in Live | derived from the **bundle file name** (`showcase.ablbundle` → `showcase*`) |

### 1.2 `BundleInfo.json`

A JSON object (empty `{}` is fine). The only key with meaning is `originalSampleUris`; if present
it must be an object whose **keys are valid URI references** and whose **values are URI strings**.

| Content | Result |
|---|---|
| `{"originalSampleUris": {}}`, `{}` | ok |
| `[]` or `"x"` (valid JSON, not an object) | reject: `Invalid JSON in BundleInfo.json.` |
| `{"originalSampleUris": null}` or `[]` | reject: `Property "originalSampleUris" needs to be an object.` |
| malformed JSON | reject: `Invalid JSON in BundleInfo.json.` (or the JSON parser message, e.g. `Missing a name for object member.`) |
| `{"originalSampleUris": {"Samples/C3 Pluck.wav": "file:///.../x.wav"}}` | reject: `Failed to parse URI: Unable to parse URI string.` (raw space in the **key**) |
| `{"originalSampleUris": {"Samples/Other.wav": "file:///C:/Windows/win.ini"}}` | ok (key valid; value `file:///...` accepted; unrelated key tolerated) |
| `{"originalSampleUris": {"Samples/X.wav": {"a": 1}}}` | reject: `Invalid entry in "originalSampleUris" object.` |
| extra top-level keys | ignored |

`originalSampleUris` records where a sample originally came from (display / relink hint);
Live does not use it to resolve samples from the bundle.

### 1.3 Sample resolution

Live extracts the bundle to a temporary directory (`%TEMP%/bundle-<pid>-<timestamp>-<rand>/`),
rewrites every `sampleUri` value anywhere in `Song.abl` from a URI to a path under that directory
and parses the JSON.

* `sampleUri` is a **URI reference relative to the bundle root**. `Samples/<percent-encoded name>`
  matches the ZIP entry `Samples/<raw name>`: spaces and other reserved characters **must be
  percent-encoded in the URI**, while the ZIP entry name is the raw file name
  (`Samples/C3 Pluck.wav`, not `Samples/C3%20Pluck.wav`).
* Percent-encoded ZIP entry names do **not** work (the URI decodes to `C3 Pluck.wav`, the file is
  called `C3%20Pluck.wav`).
* Sub-directories under `Samples/` work (`Samples/sub/dir/C3%20Pluck.wav`), as do UTF-8 names
  (`Café.wav` entry + `Caf%C3%A9.wav` URI).
* **Raw spaces or backslashes in a `sampleUri` are rejected**: `Invalid URI 'Samples/C3 Pluck.wav'`.
* `file:///...` absolute URIs are rejected: `Invalid URI 'file:///...'`.
* `ableton:/packs/...` URIs (written by Move for Core Library samples) are accepted; they resolve
  inside Live's library if present, otherwise the sample is offline. Unusual relative forms
  (`samples/...` with wrong case, `C3%20Pluck.wav` without `Samples/`, `/Samples/...`,
  `Samples/../x.wav`, `foo`) are accepted but do not resolve to a bundle file.
* **A missing sample is not fatal**: the Set loads and Live logs
  `Exception: The file "<name>" could not be opened.`; the device/clip is offline. An audio clip
  without `sampleUri` tries to open a file called `path`.
* `Samples/` entries that are not referenced by a `sampleUri` are ignored.

### 1.4 Other entries and opened-bundle behaviour

* Loading marks the Set **modified** (`name*` in the title bar); switching to another bundle
  first shows the standard `Save changes to "<name>" before closing?` dialog (`Yes`/`No`/`Cancel`).
* `Preset.ablpreset` in a `.ablbundle` is **ignored**; a ZIP with only `BundleInfo.json` and/or
  `Preset.ablpreset` is rejected with `No document found in bundle`.
* A device's `presetUri` is not resolved against bundle entries (`"Preset.ablpreset"` and
  `"ableton:Preset.ablpreset"` are accepted; the device is built from its inline JSON).
* `Song.abl` may hold a **devicePreset document** (`$schema` ending in `/devicePreset.json`,
  section 2): Live accepts the document type and opens an **empty default Set** (one MIDI track
  `1-MIDI`, no devices).

---

## 2. Document model and type coercion

`Song.abl` is parsed into Live's JSON document model. Validation is limited to JSON type coercion
and model invariants; no schema is fetched. Loader error messages (after the
`Error loading document: ` prefix):

| Message | Cause |
|---|---|
| `missing member '<key>'` | a required key is absent |
| `expected an array: <key>` / `expected an object: <key>` | wrong JSON type for a container |
| `cannot convert to int\|double\|bool\|string: <key>` | wrong scalar type (numbers as strings fail; ints are accepted where doubles are expected; non-integral numbers where ints are required fail with `cannot convert to int`) |
| `Invalid URI '<value>'` | malformed `sampleUri` |
| `Unknown id` | dangling reference (groove id, envelope `parameterId`) |
| `Object has wrong type` | envelope `parameterId` names a non-parameter object |
| `Duplicate object id` | parameter `id` collides with another parameter `id` or a groove `id` |
| `Unknown document type <<$schema>>` | `$schema` not a recognised document URI |
| `Document invariant violation` | model assertion failed (the cases are listed in sections 3-8) |

* Unknown extra keys are ignored everywhere (Song, tracks, clips, notes, devices, parameters).
* Almost every field is **optional with a default**. Required keys: `kind` of a track and of a
  device, note `noteNumber`/`startTime`/`duration`, `value` in a parameter object, envelope
  `parameterId` and `breakpoints`, breakpoint `time`/`value`.
* `$schema` recognition (Live's document reader regex
  `^http://tech\.ableton\.com/schema/song/(\d+\.\d+\.\d+)/([A-Za-z]+)\.json$`): host/path prefix
  and version must match, and the document type must be `song` or `devicePreset`:
  * `http://tech.ableton.com/schema/song/<x.y.z>/song.json` - the Set document.
  * `http://tech.ableton.com/schema/song/<x.y.z>/devicePreset.json` - accepted as `Song.abl`;
    loads as an empty default Set.
  * Anything else that is a string → `Unknown document type <...>` (e.g. `https://`, another
    host, `other.json`).
* Missing `$schema`, a numeric `$schema`, and any version string (`0.9.0` … `1.8.3`, also
  `1.9.0`, `2.0.0`, `1.8.30`) are accepted without migration errors. Use `1.5.1` (Move) or
  `1.8.3` (Move 2.0 / audio clips).

---

## 3. `Song.abl` top level

| Key | Type | Required | Default / rules |
|---|---|---|---|
| `$schema` | string | no | e.g. `http://tech.ableton.com/schema/song/1.5.1/song.json`. Bad string → `Unknown document type`; document type must be `song` or `devicePreset` (section 2) |
| `tempo` | number | no | 120.0. **`<= 0` hangs and then crashes Live 12.4.17** (`EXCEPTION_ACCESS_VIOLATION`) - never write it. Fractional values like 123.456 and 1, 19.9, 999.9, 1000 are accepted |
| `timeSignature` | object `{upper, lower}` | no | 4/4. Both integers > 0 (0/4, 4/0 → `Document invariant violation`; null/string → `expected an object`). Any positive values accepted (1/1 … 33/4, 12/16) |
| `rootNote` | int 0..11 | no | 0. Outside → `Document invariant violation`; float/bool/string → `cannot convert to int` |
| `scale` | string | no | `"Major"`. Any string is accepted; unknown names fall back |
| `melodicLayout` | string | no | `"inKey"` or `"chromatic"`; other strings accepted |
| `stepEditorResolution` | string | no | `"1/16"`; any string accepted (typical: 1/4, 1/8, 1/16, 1/32) |
| `globalGrooveAmount` | number | no | 0.0; any number (e.g. 1, -1) |
| `tracks` | array | no | missing → one empty MIDI track `1-MIDI`; `[]` → 0 tracks |
| `returnTracks` | array | no | `[]`; see section 5.1 |
| `masterTrack` | object | no | missing ok; `{color, isSelected, devices[], mixer}`; `color` int 0..25 (outside → `Document invariant violation`) |
| `scenes` | array of `{name, color}` | no | `name` string; `color` null or int 0..25 (outside → `Document invariant violation`) |
| `grooves` | array | if clips use `grooveId` | each `{id, name, base, loop{start,end}, events[{time}]}`; see section 7 |
| `metadata` | object | no | `{usedFeatures: [string]}`; arbitrary strings accepted; non-object → `expected an object: metadata` |

**Scene count** = `max(len(scenes), max over tracks of len(clipSlots), 1)`. `clipSlots` longer
than `scenes` grow the Set's scene count; `scenes` missing or empty with N slots gives N scenes.

### 3.1 Live Lite edition limits

Live Lite shows a modal dialog (`OK` / `Upgrade Live`) and falls back to the default Set (the
bundle is **not** loaded) when a limit is exceeded:

| Limit | Value | Dialog text |
|---|---|---|
| Tracks | **8** | *The number of tracks is limited to 8 in this edition of Live. Upgrade to another edition of Live to work with more tracks, instruments, and effects.* |
| Session View scenes | **16** | *The number of Session View scenes is limited to 16 in this edition of Live. Upgrade to another edition of Live to add more scenes, instruments, and effects.* |
| Return tracks | **2** | *The number of return tracks is limited to 2 in this edition of Live. Upgrade to another edition of Live to work with more return tracks, instruments, and effects.* |

The limits are independent (8 tracks + 2 return tracks load). The scene limit applies to the
**scene count** formula above (scenes array or `clipSlots`, whichever is longer).

### 3.2 Devices restricted in Live Lite

A Set containing **Wavetable** or **Echo** triggers a dialog with buttons `Close this Set` /
`Continue`:

> *This Set contains features that are limited or unavailable in Ableton Live 12 Lite.
> Details: The following devices cannot be used: Wavetable*

`Continue` loads the Set with the device present but unusable. All other device kinds (drift,
melodicSampler, drumRack/drumCell, the audio effects, racks) load silently in Lite.

---

## 4. Tracks

Each entry of `tracks` is an object with `kind` ∈ `{"midi", "audio"}`. Missing `kind` →
`missing member 'kind'`; other values → `invalid track kind <value>`.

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

* Only `kind` is required; every other key may be omitted (defaults apply).
* `name`: any string (unicode/emoji allowed).
* `color`: integer 0..25 (Move palette index, 0 = default/none). Outside → `Document invariant
  violation`.
* `isSelected`: bool; any number of selected tracks is accepted.
* `isNoteRepeatOn`: bool. `noteRepeatRate`: any string (`1/16`, `1/8`, …). `noteRepeatArpeggio`:
  object; `style` is any string (`chordRepeat`, …).
* `uiOctaveIndex`: integer ≥ 0 (−1 → `Document invariant violation`).
* `midiInputMode`: `"auto"` (exact lowercase string) **or** an array of MIDI input endpoint
  indices (integers 0..127).
  * any other string (`"Auto"`, `"auto "`, `""`, `"on"`, `"off"`, `"none"`, `"all"`, `"midi"`, …)
    → `Invalid MIDI input mode: <v>`.
  * array: elements must be integers (`[0]`, `[1]`, `[127]`, `[0, 1]`, `[]` are valid);
    non-integers (strings, floats, bools, null, objects, nested arrays, ints outside int32) →
    `cannot convert to int: endpoint index`; integers outside 0..127 → `Invalid MIDI input
    endpoint: <n>`.
  * any other JSON type (`0`, `1`, `null`, `true`, `{}`) → `expected an array: midiInputMode`.
* `midiOutputEndpoint`: `null` or an integer 0..127 (bit index into a 128-bit endpoint set).
  * integer outside 0..127 but inside int32 (−1, 128, 256, 2147483647, −2147483648) →
    `Invalid MIDI output endpoint`.
  * non-integers (strings, `0.0`, `0.5`, `true`) and integers outside int32 (2147483648,
    4294967295, −2147483649) → `cannot convert to int: midiOutputEndpoint`.
* There is no `midiInputEndpoint` key; unknown keys (including that one) are ignored.
* `mixer` (whole object optional; fields optional): `pan` number (0.0; any number), `solo-cue`
  bool, `speakerOn` bool (false = muted), `volume` number in **dB** (0.0 = unity; e.g. −70,
  +100 accepted), `sends` array (section 5.2).
* `clipSlots`: array of `{hasStop: bool, clip: object|null}`; both keys optional, a null `clip`
  is an empty slot. Slot count may differ from `scenes` (the longer one sets the scene count).

### 4.2 Audio track

```json
{"kind": "audio", "name": "", "color": 0, "isSelected": false, "devices": [],
 "mixer": {...}, "clipSlots": [...]}
```

* Same fields as a MIDI track minus the MIDI fields; MIDI keys, if present, are ignored.
* `devices` may contain **audio effects and `audioEffectRack` only**. Any instrument,
  `instrumentRack` or `drumRack` anywhere → `Document invariant violation`.
* Audio clips belong on audio tracks (section 6.2). Note clips written on an audio track are
  read as audio clips (they look for a sample named `path` unless `sampleUri` is set).

---

## 5. Return tracks, sends, master

### 5.1 Return tracks (`returnTracks`)

Optional; Move writes `returnTracks: []`. Structure and behaviour match regular tracks:

```json
{"kind": "return", "name": "Room Reverb", "color": 14, "isSelected": false,
 "devices": [ {audio effect or audioEffectRack} ],
 "mixer": {"pan": 0.0, "solo-cue": false, "speakerOn": true, "volume": 0.0, "sends": []},
 "clipSlots": []}
```

* `devices`: **audio effects and `audioEffectRack` only**; instruments, `instrumentRack`,
  `drumRack` → `Document invariant violation`.
* `kind` is not validated (`"return"` is canonical; missing or any value is accepted); `name`,
  `color`, `mixer`, `devices`, `clipSlots` are optional.
* Live shows return tracks as `<letter>-<name>` (`A-Room Reverb`) with their devices.
* A return track's own `mixer.sends` obeys the send-count rule (5.2).

### 5.2 Sends

* `mixer.sends` holds one entry per return track: `{"isEnabled": bool, "amount": <dB>}`.
  `amount` is dB (0.0 = unity, −70.0 = off; Live converts to linear gain, −6 dB ≈ 0.5).
  `isEnabled` and `amount` are optional (defaults); `amount` must be a number.
* **Rule:** `len(sends) <= len(returnTracks)`. More sends than return tracks →
  `too many sends: N, expected M` (e.g. `too many sends: 1, expected 0` when `returnTracks` is
  empty). Fewer sends than returns is accepted (missing sends default to off).
* The same rule holds for every Drum Rack pad chain, with expected count = number of the Drum
  Rack's `returnChains`.

### 5.3 Master track

```json
"masterTrack": {"color": 7, "isSelected": false, "devices": [ ... ],
                "mixer": {"pan": 0.0, "volume": 0.0}}
```

* All keys optional (`{}` is valid). `mixer.volume` is dB (0.0 default). `color` int 0..25
  (outside → `Document invariant violation`).
* `devices`: any chain of audio effects / `audioEffectRack`s is accepted (no count or structure
  limits; e.g. 20 saturators, mixed effects, racks with 0..N chains and any device order).
* Move's default master chain: an `audioEffectRack` named "Punch Glue" (one chain with
  `channelEq` then `compressor`, macro-mapped) followed by `saturator` and `limiter`.

---

## 6. Clips

`clipSlots[i] = {"hasStop": true, "clip": <clip>|null}`. A clip is a **MIDI clip** (has `notes`)
or an **audio clip** (has `sampleUri`); the kind is inferred from fields and track type. Every
clip field is optional with a default: `isPlaying` (false), `name` (""), `color` (0 or 7),
`isEnabled` (true), `region`, `grooveId`, `notes`, `envelopes`, `stepEditorScrollPosition` (0.0),
`timeSignature`.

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
| `isPlaying` | bool. At most **one** clip with `isPlaying: true` per track, else reject: `More than one clip playing in the same track`. `false`/absent = present but stopped |
| `name`, `color`, `isEnabled` | `color` int 0..25 (outside → `Document invariant violation`); `isEnabled` bool |
| `notes` | array (null → `expected an array: notes`; may be omitted) |
| `grooveId` | int or null; must match a `grooves[].id` → otherwise `Unknown id`. A null/omitted `grooveId` is accepted when `grooves` is non-empty; null when `grooves` is empty/missing is also `Unknown id` |
| `envelopes` | array; null → `expected an array: envelopes`; see 6.3 |
| `region` | object `{start, end, loop}`. `end` without `start` → `Only one of clip region start and end given` (**start without end is accepted**). Numbers with `end > start` (zero-length or inverted → `Document invariant violation`; negative start accepted, e.g. −1..4). `loop` optional object inside: `start` and `end` both or neither (`Only one of clip loop start and end given`); `isEnabled` bool; loop may lie outside the region |
| `stepEditorScrollPosition` | number |
| `timeSignature` | object `{upper, lower}`, both integers > 0 (0/4 → `Document invariant violation`) |

**Notes** (`notes[]`):

| Field | Type | Rules |
|---|---|---|
| `noteNumber` | int | required, 0..127 (outside → `Document invariant violation`; float → `cannot convert to int`) |
| `startTime` | number | required, beats; negative and beyond-clip-end values accepted |
| `duration` | number | required, > 0 (<= 0 → `Document invariant violation`) |
| `velocity` | number | optional, 1..127 (0, 200 → `Document invariant violation`) |
| `offVelocity` | number | optional, 0..127 (200 → `Document invariant violation`) |
| `automations` | object | optional, see below |

**Note-level automations** (`note.automations`, optional): object mapping controller name to a
breakpoint list `[{"time": <beats>, "value": <number>}]` (`time` is relative to the note start;
vertical steps use duplicate times with different values). Move uses `"PitchBend"` and
`"Pressure"`; any key name is accepted, and `{}` is valid.

* value not an object (`null`, `[]`, `"x"`) → `expected an object: automations`.
* each series must be a non-empty array: non-array → `expected an array: automation`; `[]` →
  `Document invariant violation`.
* each point needs numeric `time` and `value`: missing key → `missing member 'time'` /
  `missing member 'value'`; wrong type → `cannot convert to double: time` / `... value`.

### 6.2 Audio clip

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

* `sampleUri`: bundle-relative URI as in section 1.3. If absent, Live logs
  `The file "path" could not be opened.` and keeps going.
* `warping` (optional): object with `markers` - array of `{seconds: number, beats: number}`
  (both keys required: missing → `missing member 'seconds'`/`'beats'`; strictly ascending in
  both values, else `Document invariant violation`; extra keys ignored) - and
  `tempoAfterLastMarker` number (no range limit observed: 0, 9999 accepted). `warping: {}` and
  absent `warping` are valid.
* `gain` number in dB (JSON field `clipGain`; string → `cannot convert to double: clipGain`),
  `transpose` **integer** semitones (non-integer → `Document invariant violation`), `detune`
  number in cents.
* `color`, `region`, `loop`, envelopes: same rules as MIDI clips. `grooveId` is not used on
  audio clips (grooves are not supported there; a non-null `grooveId` is only a warning).
* Audio clips may also sit on MIDI tracks; audio tracks cannot contain instruments (4.2).

### 6.3 Clip envelopes (automation)

```json
"envelopes": [{"parameterId": 2, "region": null,
               "breakpoints": [{"time": 0.0364, "value": 1}, {"time": 0.1308, "value": 2}, ...]}]
```

An envelope targets a **device parameter by the parameter object's `id`** (section 8.2).

**Parameter ids**

* A parameter can be tagged with an integer `"id"` by using the parameter object form:
  `"Voice_Transpose": {"value": 0, "id": 2}` (Move writes e.g. `Macro0` as
  `{"value": 127.0, "presetValue": 127.0, "customName": "Filter Freq", "id": 7}`). Parameters
  without `id` cannot be automated. Any unique integer works (0 and negative values included).
* **One document-wide id namespace per `Song.abl`**: parameter ids and groove ids share it.
  * a parameter `id` equal to another parameter's `id` or to a groove `id` →
    `Duplicate object id`.
  * a non-integer `id` (`"10"`, `10.5`) → `cannot convert to int: id`.
  * removes/renames: an envelope id that no longer exists → `Unknown id`.

**Envelope fields**

* `parameterId` (required int): missing → `missing member 'parameterId'`; `"2"`/`2.5` →
  `cannot convert to int: parameterId`.
  * unknown id → `Unknown id`.
  * id of a non-parameter object (a groove) → `Object has wrong type`.
  * id of a parameter on the **same track** (including parameters nested in racks, rack macros
    and Drum Rack pads) → valid.
  * id of a parameter on a **different track** → **crashes Live 12.4.17**
    (`EXCEPTION_ACCESS_VIOLATION`). An envelope can only automate parameters of its own track.
* `breakpoints` (**required, non-empty**): missing key or `[]` **crashes Live 12.4.17**.
  * each entry `{time, value}`: numbers. Missing `time`/`value` → `missing member 'time'` /
    `'value'`; wrong type → `cannot convert to double: time` / `cannot convert to double:
    <parameter name>` (for a bad value Live names the target parameter).
  * `time` is in beats from the clip start; `value` uses the parameter's internal units (Hz, s,
    semitones, dB, normalised 0..1, …; see 8.5 for Drift). A single breakpoint is valid.
  * times must be **non-decreasing** (`t[i] >= t[i-1]`), else `Document invariant violation`.
    Equal times encode vertical steps (Move's envelopes alternate horizontal and vertical
    segments this way). Negative times and times past the clip end are accepted.
* `region`: absent, `null`, `{}` or an object with `start` and `end` (both or neither; one alone
  → `Only one of clip region start and end given`; non-object → `expected an object: region`).
  Move writes `null`.
* Extra keys are ignored. `envelopes: []` or absent is valid.

---

## 7. Grooves, scenes, colours, metadata

* **Groove**: `{"id": 1, "name": "Swing 16ths", "base": "1/16", "loop": {"start": 0.0, "end": 4.0},
  "events": [{"time": 0.0}, {"time": 0.3333}, ...]}`. `id` is what clips reference. `loop` must
  contain both `start` and `end` (or neither), else `Only one of groove loop start and end
  given`. `name`, `base`, `loop`, `events` may be omitted. For a 1/16 groove there are 16 events
  per bar (swing positions 0, 1/3, 1/2, 5/6, 1, ...).
* **Scenes**: `{"name": "", "color": null}`; `color` is null or an integer palette index 0..25.
* **Colours** are Move palette indices 0..25 (0 = none/default), not RGB; index 1..25 = red …
  pink. Range-checked on tracks, clips, scenes and the master (outside → `Document invariant
  violation`).
* **`metadata.usedFeatures`**: free-form list of strings (e.g. `"Compressor Device"`,
  `"Drum Sampler Pitch > Env"`); unknown strings and `[]` are accepted; `metadata` must be an
  object if present.

---

## 8. Devices

### 8.1 JSON shape and kinds

```json
{
  "presetUri": null, "kind": "drumCell", "name": "",
  "parameters": {"Enabled": true, "Volume": -13.2, ...},
  "deviceData": {"sampleUri": "Samples/01_kick.wav"}
}
```

* `kind` is required (`missing member 'kind'`); `name` (string), `presetUri` (null or string),
  `parameters`, `deviceData` are optional.
* **Known kinds** (`kind` values Live creates from `Song.abl`): `drumCell`, `drift`,
  `melodicSampler`, `wavetable`; `autoFilter`, `autoShift`, `autoPan`, `channelEq`, `chorus`,
  `compressor`, `delay`, `echo`, `erosion`, `limiter`, `phaser`, `redux2`, `reverb`, `saturator`;
  racks `audioEffectRack`, `drumRack`, `instrumentRack`, `midiEffectRack`; and the utility
  device `grooveAmount` (accepted in any position/context: MIDI track, chain, audio track,
  return, master).
* **Internal kinds rejected** with `Unknown device '<kind>'` (Live knows the names but cannot
  create devices from `Song.abl`): `outputMixer`, `masterMixer`, `returnMixer`, `trackMixer`,
  `fakeAudioEffect`, `fakeReverb`, `fakeInstrument`, `testSampler`. (`fakeInstrument` and
  `testSampler` also count as instruments, so `[drift, fakeInstrument]` in one chain fails with
  `Document invariant violation` first.)
* **Any other `kind`** (e.g. `"foo"`, `"operator"`, `"simpler"`) is accepted and silently
  dropped: the device does not appear in the Set.
* Racks also carry optional `lockId: 1001`, `lockSeal: <int>` (values are not validated).
  `presetUri` is informational and not resolved (`ableton:/packs/...`, `"foo"` are accepted).
* `deviceData`: device-specific object.
  * `drumCell`, `melodicSampler`: `{"sampleUri": "Samples/..."}` (optional; URI rules as 1.3).
  * most audio effects: `{}`.
  * `wavetable`: `spriteUri1`, `spriteUri2` (URIs) and `modulations`; without them Live uses
    default wavetables.
  * `wavetable.deviceData.modulations`: object mapping parameter name → array of numbers
    (non-object → `expected an object: modulations`; value not an array → `expected an array:
    modulation`; non-numeric element → `cannot convert to double: modulation value`). The array
    is a per-modulation-source amount vector, 13 sources in this order: Amp Envelope, Envelope 2,
    Envelope 3, LFO 1, LFO 2, Velocity, Key, Aftertouch, Pitch Bend, Mod Wheel, Random, Time,
    Amount. Empty object/array, unknown parameter names and other lengths are accepted.

### 8.2 Parameters

`parameters` maps parameter name → value. Missing `parameters` or `{}` gives device defaults;
partial maps are fine; unknown parameter names are ignored.

**Scalar form** (`"Gain": 0.5`). The JSON type must match the parameter type:

| Parameter type | Accepts | Wrong type → error |
|---|---|---|
| number | int or float | string/null/bool → `cannot convert to double: <name>` |
| bool | `true`/`false` | other → `cannot convert to bool: <name>` |
| string / enum | string | other → `cannot convert to string: <name>` |

* **Enums** are not value-checked: an unknown option string is accepted and falls back to the
  parameter's default choice (section 8.5 lists Drift's).
* **Out-of-range numbers** are accepted and clamped to the parameter's range (e.g. Gain 1000,
  MidFrequency −5, Ratio −5, DryWet 5, Volume +12, Ceiling 5.0). Clamping applies to all numeric
  parameters of the device kinds `drift`, `saturator`, `reverb`, `delay`, `compressor` and
  `melodicSampler`, with three notes:
  * `melodicSampler.Voice_Filter_Resonance` clamps to **0.0..0.9** (the Song.abl model range;
    the Live parameter itself shows max 1.25).
  * these parameters are not written by `Song.abl` and keep their defaults: `delay` LFO
    `LFO Time`, `LFO Synced`, `LFO 16th`, `LFO Morph`; `compressor` `S/C Gain`;
    `melodicSampler` `Glide Time`, `Pan`, `Ve Loop`, `Ve Retrig`, `Fade Out`, `L Sync Rate`.
  * where a per-kind parameter schema disagrees with Live's own model, the values here and in
    Live's `.als` files are authoritative.
* **Integer parameters**: numeric parameters whose model type is an integer (e.g.
  `drift.Global_Transpose`, `drift.CyclingEnvelope_SyncedRate`, `drift.Lfo_SyncedRate`,
  `drift.Oscillator1_Transpose`, `drift.Oscillator2_Transpose`, `drift.Global_PitchBendRange`,
  `drift.Global_SerialNumber`, `melodicSampler.Voice_Transpose`,
  `melodicSampler.Voice_Filter_FrequencyModulationAmounts_EnvelopeAmount`,
  `drumCell.Voice_Transpose`, `phaser.Notches`, `phaser.Modulation_SyncedRate`,
  `phaser.Modulation_SyncedRate2`, `wavetable.Voice_Global_Transpose`,
  `wavetable.Voice_Modulators_Lfo1_Time_SyncedRate`, `wavetable.Voice_Modulators_Lfo2_Time_SyncedRate`,
  `wavetable.Voice_Oscillator1_Pitch_Transpose`, `wavetable.Voice_Oscillator2_Pitch_Transpose`,
  `wavetable.Voice_Unison_VoiceCount`) reject fractional numbers (`1.5`, `16.5`) with
  `Document invariant violation`; integral floats (`1.0`, `12.0`, `16.0`) are accepted.
  `redux2.BitDepth` is the exception: it accepts fractions (16.5). Numeric strings ("16") fail
  with `cannot convert to double`.

**Object form** (used for macro-mapped and automation-tagged parameters):

```json
{"value": 127.0, "id": 7, "customName": "Filter Freq", "presetValue": 127.0,
 "macroMapping": {"macroIndex": 0, "rangeMin": 0.0, "rangeMax": 1.0}}
```

* `value` (required): scalar value as above. Missing → `missing member 'value'`.
* `id` (optional int): the automation id for clip envelopes (section 6.3). Non-integer →
  `cannot convert to int: id`; duplicate / groove collision → `Duplicate object id`.
* `customName` (string), `presetValue` (number): optional metadata.
* `macroMapping` (optional object): `macroIndex` integer 0..7, else `Invalid macro index (<n>)`;
  `rangeMin`, `rangeMax` numbers. `macroIndex` refers to `Macro0..Macro7` of the enclosing rack.

### 8.3 Device graph rules enforced by Live's loader

Rules that Live applies when opening a bundle (violations → `Document invariant violation`
unless noted). Rules used only by the Move/Note/Cloud schema are in section 9.

**Instruments and slots**

* An **instrument** is `drift`, `wavetable`, `melodicSampler`, `drumCell`, `drumRack`,
  `fakeInstrument`, `testSampler`, or any rack whose chains (at any depth) contain an instrument.
* At most **one instrument** per MIDI track and per rack chain: two top-level racks on one MIDI
  track, two bare instruments (`[drift, melodicSampler]`), or two instruments in one chain
  (`[drift, wavetable]`, `[drift, drumCell]`) → `Document invariant violation`.
* **Audio tracks, return tracks and the master** may contain audio effects and `audioEffectRack`
  only; any instrument / `instrumentRack` / `drumRack` → `Document invariant violation`.
* **Empty structures are valid**: a MIDI track with no devices, a rack with 0 or 2+ chains, a
  chain with no devices, a chain holding only `channelEq`, nested racks several levels deep or
  with an empty inner chain.

**Device ordering** (MIDI track top level and rack chains)

* Allowed order: `[midiEffectRack ...] [grooveAmount ...] [instrument] [grooveAmount ...]
  [audio effects / audioEffectRack ...]`.
* A `midiEffectRack` **after** an instrument → `Document invariant violation`
  (`[instrumentRack, midiEffectRack]`, `[drift, midiEffectRack]`). Any number of MIDI effect
  racks **before** the instrument is valid (`[midiEffectRack, instrumentRack]`,
  `[midiEffectRack, midiEffectRack, instrumentRack]`, `[drift]` preceded by one or more).
* An instrument **after** an audio effect → `Document invariant violation` (`[reverb,
  instrumentRack]`, `[reverb, drift]`). Audio effects after the instrument are valid
  (`[instrumentRack, reverb]`, `[instrumentRack, reverb, delay]`).
* `grooveAmount` is valid anywhere (before/after instruments, alone, in chains, on audio tracks,
  returns and master).

**Racks**

* `instrumentRack`: typical top-level MIDI-track device; one chain with the instrument followed
  by 0..N audio effects. Also usable nested inside another `instrumentRack` chain (Move wraps
  presets this way). No chain-count limit in the loader.
* `audioEffectRack`: usable on MIDI tracks (after the instrument), audio tracks, return tracks
  and the master, with arbitrary effects and any number of chains (Move's master "Punch Glue"
  rack is one chain `[channelEq, compressor]`). A chain may not contain an instrument.
* `midiEffectRack`: valid **only as a top-level device on a MIDI track before the instrument**.
  Anywhere else (rack chain, Drum Rack pad, audio track, return, master, after an instrument) →
  `Document invariant violation`. Its `chains` must be **empty** (absent, `[]`, or chains with
  `"devices": []`); a chain containing any device → `Document invariant violation`.

**Audio effects**

* All 14 effect kinds (`autoFilter`, `autoShift`, `autoPan`, `channelEq`, `chorus`, `compressor`,
  `delay`, `echo`, `erosion`, `limiter`, `phaser`, `redux2`, `reverb`, `saturator`) can appear in
  any quantity in track / chain / master device lists (no effect-count limit in the loader).
  `drumCell` placed after an audio effect still counts as a second instrument → invariant
  violation.

**Drum Rack** (`kind: "drumRack"`; in Move Sets wrapped in an `instrumentRack` chain)

* `chains`: pad chains, each an object with `name`, `color`, `mixer`, optional
  `drumZoneSettings` and `devices`. Any number of chains (0, 1, 16, 17 are accepted).
* `drumZoneSettings`: `receivingNote` int ≥ 0 (−1 → `Document invariant violation`; float →
  `cannot convert to int`; 0..127 valid, >127 warns only), `sendingNote` int 0..127 (outside →
  invariant violation), `chokeGroup` null or int ≥ 0 (−1 → invariant violation). Duplicate
  `receivingNote` values are accepted by the loader.
* pad `devices`: 0, 1 or more devices of any kind are accepted (even a `drift` or nested
  `drumRack`). `deviceData.sampleUri` is optional; an invalid URI fails (`Invalid URI '...'`).
* `returnChains`: any number of chains (0, 1, 2+), each with any number of devices. Move kits use
  one return chain with one `reverb`.
* Every pad chain's `mixer.sends` length must not exceed the number of `returnChains` →
  `too many sends: N, expected M`.
* Move layout: 16 pads on notes 36..51, `sendingNote: 60`, `chokeGroup: 1` for closed/open hats.

### 8.4 Instruments and effects catalogue

Default parameter counts per device kind:

| kind | role | params | notes |
|---|---|---|---|
| `drift` | instrument | 83 | full parameter reference in 8.5 |
| `wavetable` | instrument | 101 | Lite-restricted (3.2); `deviceData` carries sprites + modulations |
| `melodicSampler` | instrument | 28 | single sample; `deviceData.sampleUri`; `Voice_Transpose` shifts pitch; appears as Simpler in Live |
| `drumCell` | pad instrument | 43 | `Voice_*`, `Effect_*`, `Volume` dB; used in Drum Rack pads |
| `drumRack` | instrument | 9 (macros) | chains = pads, `returnChains`; see 8.3 |
| `instrumentRack` | container | 9 | `Enabled` + `Macro0..7` |
| `audioEffectRack` | container | 9 | `Enabled` + `Macro0..7` |
| `channelEq` | effect | 7 | Gain, HighShelfGain, LowShelfGain, MidGain (linear gain, 1.0 = 0 dB), MidFrequency (Hz), HighpassOn |
| `saturator` | effect | 20 | Type, BaseDrive, DryWet, PostDrive, … |
| `compressor` | effect | 18 | Threshold (linear 0..1), Ratio, Attack/Release ms, Model, Knee, SideChainEq_* |
| `delay` | effect | 28 | DelayLine_SyncL/R bool, DelayLine_SyncedSixteenthL/R string ("3"), Feedback, DryWet, Filter_* |
| `reverb` | effect | 33 | RoomSize, DecayTime (ms), DryWet (0..1), PreDelay, RoomType, … |
| `chorus` | effect | 14 | Mode Classic/Vibrato, Rate, Amount, DryWet, Feedback, Warmth |
| `phaser` | effect | 31 | Mode, Modulation_*, DryWet, Feedback |
| `redux2` | effect | 11 | BitDepth, SampleRate (Hz), Quantizer*, DryWet, filters |
| `limiter` | effect | 14 | Ceiling dB, Release ms, Lookahead "1.5 ms", Mode "Standard", Routing "L/R", Maximize |
| `autoFilter`, `autoShift`, `autoPan`, `erosion` | effects | - | load with `parameters: {}` (device defaults) |
| `echo` | effect | - | Lite-restricted (3.2); loads with `parameters: {}` |

### 8.5 `drift` device parameters

The 83 parameters of the `drift` instrument. Parameter names are identical in `Song.abl` and in
a saved Live Set (`.als`), where each parameter is an XML element; the only difference is the
device on/off switch (`Enabled` in `Song.abl`, `<On>` in `.als`).

* **Type**: `number` (`(int)` = integer-valued, section 8.2), `bool`, `enum`.
* **Default**: value of an untouched `drift` device in `Song.abl` notation; for enums the index
  (see below) is given in brackets.
* **Range**: Live's `MidiControllerRange` (`min .. max`, Live's internal units: Hz, seconds,
  semitones, dB, normalised 0..1, ...).
* **Enum options** are listed in Live's internal index order (`0`, `1`, ... followed by the
  option string). `Song.abl` stores the option string; a `.als` file stores the integer index.
  The source dropdowns (`Filter_ModSource1/2`, `Lfo_ModSource`, `Oscillator1_ShapeModSource`,
  `PitchModulation_Source1/2`, `ModulationMatrix_Source1-3`) all use the 8-value list
  `0 Env 1 ... 7 Slide`; the `ModulationMatrix_Target1-3` dropdowns all use the 12-value list
  `0 None ... 11 Main Volume`. An unknown option string is accepted and falls back to a default
  choice (e.g. `Filter_Type` → `I`, `Oscillator2_Type` → `Sine`, `Oscillator1_Type` → `Saw`,
  `Lfo_Mode` → `Freq`).
* **Live API**: parameter name reported by Live's remote-script API (`Device.parameters`). These
  66 parameters are automatable (`AutomationTarget` in `.als`; the 48 numeric ones also have a
  `ModulationTarget`) and are the only ones a clip-envelope `parameterId` (section 6.3) can
  target. The 17 parameters marked `-` are stored as plain `<Name Value="..."/>` elements in
  `.als` and are not exposed through Live's Python API: 14 enums (modulation sources/targets,
  voice mode/count), the numbers `Global_PitchBendRange` and `Global_SerialNumber`, and the bool
  `Global_HiQuality`.
* Note: some third-party parameter schemas list incomplete option lists for the source/target
  enums and a few different ranges (envelope attack/decay/release reach 60 s,
  `Filter_Resonance` max 1.01, `Filter_HiPassFrequency` 10..20480, mixer gains and noise level
  max 1.995); the values below are Live 12.4.17's.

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
| `Filter_ModSource1` | enum | `Env 2 / Cyc` (1) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | — |
| `Filter_ModSource2` | enum | `Pressure` (6) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | — |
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
| `Lfo_ModSource` | enum | `Env 2 / Cyc` (1) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | — |
| `Lfo_ModAmount` | number | `0` | -1 .. 1 | `LFO Mod Amt` |
| `Lfo_Retrigger` | bool | `false` | `false` / `true` | `LFO Retrig On` |
| `Oscillator1_Type` | enum | `Shark Tooth` (2) | 0 Sine, 1 Triangle, 2 Shark Tooth, 3 Saturated, 4 Saw, 5 Pulse, 6 Rectangle | `Osc 1 Wave` |
| `Oscillator1_Shape` | number | `0.7063492` | 0 .. 1 | `Osc 1 Shape` |
| `Oscillator1_Transpose` | number (int) | `0` | -2 .. 3 | `Osc 1 Oct` |
| `Oscillator1_ShapeModSource` | enum | `LFO` (2) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | — |
| `Oscillator1_ShapeMod` | number | `0.7460318` | -1 .. 1 | `Osc 1 Shape Mod Amt` |
| `Oscillator2_Type` | enum | `Saturated` (2) | 0 Sine, 1 Triangle, 2 Saturated, 3 Saw, 4 Rectangle | `Osc 2 Wave` |
| `Oscillator2_Detune` | number | `-5` | -7 .. 7 | `Osc 2 Detune` |
| `Oscillator2_Transpose` | number (int) | `0` | -3 .. 2 | `Osc 2 Oct` |
| `PitchModulation_Source1` | enum | `Env 2 / Cyc` (1) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | — |
| `PitchModulation_Source2` | enum | `LFO` (2) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | — |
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
| `ModulationMatrix_Source1` | enum | `Pressure` (6) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | — |
| `ModulationMatrix_Source2` | enum | `Env 2 / Cyc` (1) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | — |
| `ModulationMatrix_Source3` | enum | `LFO` (2) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | — |
| `ModulationMatrix_Amount1` | number | `0.2269818` | -1 .. 1 | `Mod Matrix Amt 1` |
| `ModulationMatrix_Amount2` | number | `0` | -1 .. 1 | `Mod Matrix Amt 2` |
| `ModulationMatrix_Amount3` | number | `0` | -1 .. 1 | `Mod Matrix Amt 3` |
| `ModulationMatrix_Target1` | enum | `HP Frequency` (8) | 0 None, 1 Osc 1 Gain, 2 Osc 1 Shape, 3 Osc 2 Gain, 4 Osc 2 Detune, 5 Noise Gain, 6 LP Frequency, 7 LP Resonance, 8 HP Frequency, 9 LFO Rate, 10 Cyc Env Rate, 11 Main Volume | — |
| `ModulationMatrix_Target2` | enum | `None` (0) | 0 None, 1 Osc 1 Gain, 2 Osc 1 Shape, 3 Osc 2 Gain, 4 Osc 2 Detune, 5 Noise Gain, 6 LP Frequency, 7 LP Resonance, 8 HP Frequency, 9 LFO Rate, 10 Cyc Env Rate, 11 Main Volume | — |
| `ModulationMatrix_Target3` | enum | `None` (0) | 0 None, 1 Osc 1 Gain, 2 Osc 1 Shape, 3 Osc 2 Gain, 4 Osc 2 Detune, 5 Noise Gain, 6 LP Frequency, 7 LP Resonance, 8 HP Frequency, 9 LFO Rate, 10 Cyc Env Rate, 11 Main Volume | — |
| `Global_VolVelMod` | number | `0.5` | 0 .. 1 | `Vel > Vol` |
| `Global_ResetOscillatorPhase` | bool | `false` | `false` / `true` | `Osc Retrig On` |
| `Global_Envelope2Mode` | enum | `Env` (0) | 0 Env, 1 Cyc | `Env 2 Cyc On` |
| `Global_VoiceMode` | enum | `Stereo` (2) | 0 Poly, 1 Mono, 2 Stereo, 3 Unison | — |
| `Global_PolyVoiceDepth` | number | `0.8015873` | 0 .. 1 | `Poly Voice Depth` |
| `Global_StereoVoiceDepth` | number | `0.7` | 0 .. 1 | `Spread` |
| `Global_UnisonVoiceDepth` | number | `0.8015873` | 0 .. 1 | `Strength` |
| `Global_MonoVoiceDepth` | number | `0.8015873` | 0 .. 1 | `Thickness` |
| `Global_PitchBendRange` | number (int) | `7` | 0 .. 12 | — |
| `Global_SerialNumber` | number (int) | `0` | 0 .. 8388607 | — |
| `Global_DriftDepth` | number | `0.0725` | 0 .. 1 | `Drift` |
| `Global_VoiceCount` | enum | `8` (1) | 0 4, 1 8 | — |
| `Global_Legato` | bool | `false` | `false` / `true` | `Legato On` |
| `Global_NotePitchBend` | bool | `true` | `false` / `true` | `Note Pitch Bend On` |
| `Global_Glide` | number | `0` | 0 .. 2 | `Glide Time` |
| `Global_Volume` | number | `1` | 0 .. 1 | `Volume` |
| `Global_Transpose` | number (int) | `0` | -48 .. 48 | `Transpose` |
| `Global_HiQuality` | bool | `false` | `false` / `true` | — |

---

## 9. Strict ABL rules (Move/Note/Cloud)

Live's executable contains a second set of validation messages belonging to the Move/Note/Cloud
bundle validator. They are **not** applied when Live opens a local `.ablbundle`: all of the
violations below load fine. Treat them as compatibility rules for Move/Note.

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

The same validator has parameter/macro-mapping messages (`duplicate modulation target ids`,
`unexpected rangeMax on enum macro mapping`, `unexpected macro mapped parameter`). The strict
rules summarised:

* a MIDI track holds exactly one device, which must be an `instrumentRack`; its single chain
  holds the instrument plus at most a limited number of audio effects;
* a rack has exactly one chain; a rack chain has exactly one device; a chain contains an
  instrument;
* Drum Rack: at most one return chain, exactly one device in each return chain, exactly one
  device per pad chain and that device must be `drumCell`, no duplicate MIDI-In notes, pad notes
  within the Move pad range;
* master: no excess audio effects; an `audioEffectRack` has exactly one chain with exactly two
  devices, `channelEq` followed by `compressor`.

The unpack-stage messages in sections 1.1-1.3 (`No document found in bundle`,
`Invalid JSON in BundleInfo.json.`, `Property "originalSampleUris" needs to be an object.`,
`Invalid entry in "originalSampleUris" object.`, `Failed to parse URI: {}`,
`Couldn't replace URI reference in '{}': {}`) *are* produced by the local loader.

---

## 10. Error catalogue (Live 12.4.17)

| Message | Cause |
|---|---|
| `Exception: Failed to unpack <path>  (No document found in bundle)` | no `Song.abl` entry |
| `... (Invalid JSON in BundleInfo.json.)` / `... (Missing a name for object member.)` | malformed `BundleInfo.json` or not a JSON object |
| `... (Property "originalSampleUris" needs to be an object.)` | `originalSampleUris` not an object |
| `... (Invalid entry in "originalSampleUris" object.)` | entry value not a string |
| `... (Failed to parse URI: Unable to parse URI string.)` | invalid URI in `originalSampleUris` key/value |
| `Exception: Couldn't replace URI reference in '...Song.abl': <json error or "Invalid value.">` | malformed `Song.abl` or UTF-8 BOM |
| `Error loading document: Unknown document type <...>` | `$schema` not matching `.../song/<x.y.z>/song.json` or `.../devicePreset.json` |
| `Error loading document: Invalid URI '<uri>'` | raw space/backslash in a `sampleUri`, or a `file:///` URI |
| `Error loading document: Unknown id` | dangling `grooveId`, `grooveId: null` with empty `grooves`, or unknown envelope `parameterId` |
| `Error loading document: Object has wrong type` | envelope `parameterId` names a groove |
| `Error loading document: Duplicate object id` | duplicate parameter `id`, or parameter `id` equal to a groove `id` |
| `Error loading document: More than one clip playing in the same track` | two clips with `isPlaying: true` on one track |
| `Error loading document: too many sends: N, expected M` | `mixer.sends` longer than the number of return tracks / Drum Rack return chains |
| `Error loading document: invalid track kind X` | track `kind` not midi/audio |
| `Error loading document: missing member 'X'` | required key absent (`kind`, `value`, `parameterId`, `breakpoints`, `time`, `value`, `seconds`, `beats`, note `noteNumber`/`startTime`/`duration`) |
| `Error loading document: expected an array/object: X` | wrong JSON type for a container (`envelopes`, `region`, `automations`, `automation`, `midiInputMode`, `modulations`, `modulation`, `notes`, `tracks`/`track`, `clipSlots`/`slot`, `clip`, `devices`/`device`, `scenes`/`scene`, `timeSignature`, `metadata`, …) |
| `Error loading document: cannot convert to double/int/bool/string: X` | wrong scalar type (`tempo`, `rootNote`, `noteNumber`, `receivingNote`, `midiOutputEndpoint`, `grooveId`, `Gain`, `HighpassOn`, `Filter_Type`, `id`, `parameterId`, `endpoint index`, `modulation value`, `time`, `value`, …) |
| `Error loading document: Invalid MIDI input mode: <v>` | `midiInputMode` is a string other than `"auto"` |
| `Error loading document: Invalid MIDI input endpoint: <n>` | element of the `midiInputMode` array outside 0..127 |
| `Error loading document: Invalid MIDI output endpoint` | `midiOutputEndpoint` int outside 0..127 (inside int32) |
| `Unknown device '<kind>'` (no `Error loading document:` prefix) | internal kind: `outputMixer`, `masterMixer`, `returnMixer`, `trackMixer`, `fakeAudioEffect`, `fakeReverb`, `fakeInstrument`, `testSampler` |
| `Error loading document: Only one of clip region start and end given` | region has `end` but no `start` (also used for envelope regions) |
| `Error loading document: Only one of clip loop start and end given` | loop missing `start` or `end` |
| `Error loading document: Only one of groove loop start and end given` | groove loop missing `start` or `end` |
| `Error loading document: Invalid macro index (N)` | `macroMapping.macroIndex` outside 0..7 |
| `Error loading document: Document invariant violation` | model assertion: out-of-range colour/`rootNote`/`timeSignature`/note values, `region end <= start`, unsorted warp markers or envelope breakpoints, duplicate clip envelope for one parameter, integer parameter given a fraction, two instruments in one slot/chain, instrument on audio/return/master track, device-order violations, `midiEffectRack` misplacement / non-empty chain, instrument in an `audioEffectRack` chain, and the other invariant cases noted in sections 3-8 |
| `Exception: The file "<name>" could not be opened.` | non-fatal: sample file missing/offline |
| edition-limit dialog, then fallback to `DefaultLiveSet.als` (no Exception) | Live Lite limits: more than 8 tracks, 16 scenes or 2 return tracks |
| dialog *This Set contains features that are limited or unavailable…* | Wavetable or Echo present in Live Lite; `Continue` loads with the device present |
| dialog *"Changes will be lost. Proceed?"* | shown when switching Sets in some states; OK proceeds |
| **crash** (no exception; Live exits with `EXCEPTION_ACCESS_VIOLATION`) | `tempo <= 0`; envelope with missing or empty `breakpoints`; envelope `parameterId` naming a parameter on a **different track** |

{% endraw %}
