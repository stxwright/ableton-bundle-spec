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

`Continue` loads the Set with the device present. Measured behaviour in Live 12.4.17 Lite: the
device **plays** (a C3 note on a Wavetable track gives signal on the track meter and the master
meter, peak ≈ 0.81 with default parameters; its parameters are readable and writable through
Live's remote API), but Lite does not offer the device in its browser and **deactivates
saving/exporting** for that Set (`Saving and exporting are currently deactivated.`). The
deactivation belongs to the loaded Set, not to its current device list: it persists even after
deleting the Wavetable device or its whole track (Save As still shows the message). Echo shows
the same dialog; its behaviour was not audio-tested.

All other device kinds (drift, melodicSampler, drumRack/drumCell, the audio effects, racks) load
silently in Lite.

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

Default parameter counts per device kind (the full parameter list of every kind is in
Appendix A; `drift` is described in 8.5):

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
* **Range**: Live's `MidiControllerRange` (`min .. max`, Live's internal units).
* **Stored as**: how the stored number maps to what Live displays (derived from Live's own
  display strings): fraction shown as %, linear amplitude shown in dB (dB = 20·log10(value)),
  seconds/Hz/semitones/degrees, sync-rate index into the note-length table in Appendix A, etc.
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

| Parameter | Type | Default | Range / options | Stored as | Live API |
|---|---|---|---|---|---|
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Filter_Frequency` | number | `20000` | 20 .. 20000 | Hz (displayed as Hz / kHz) | `LP Freq` |
| `Filter_Resonance` | number | `0` | 0 .. 1.01 | shown value = stored value | `LP Res` |
| `Filter_Type` | enum | `I` (0) | 0 I, 1 II | index into options (option string in `Song.abl`) | `LP Type` |
| `Filter_HiPassFrequency` | number | `10` | 9.999999 .. 20480 | Hz (displayed as Hz / kHz) | `HP Freq` |
| `Filter_Tracking` | number | `0.5` | 0 .. 1 | shown value = stored value | `Key > LPF` |
| `Filter_ModAmount1` | number | `0.1921613` | -1 .. 1 | fraction: displayed % = value × 100 | `LP Mod Amt 1` |
| `Filter_ModAmount2` | number | `0.05647575` | -1 .. 1 | fraction: displayed % = value × 100 | `LP Mod Amt 2` |
| `Filter_ModSource1` | enum | `Env 2 / Cyc` (1) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | index into options (option string in `Song.abl`) | - |
| `Filter_ModSource2` | enum | `Pressure` (6) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | index into options (option string in `Song.abl`) | - |
| `Filter_OscillatorThrough1` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Osc 1 Flt On` |
| `Filter_OscillatorThrough2` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Osc 2 Flt On` |
| `Filter_NoiseThrough` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Noise Flt On` |
| `Lfo_Mode` | enum | `Ratio` (2) | 0 Freq, 1 Time, 2 Ratio, 3 Sync | index into options (option string in `Song.abl`) | `LFO Mode` |
| `Lfo_Rate` | number | `4.194661` | 0.17 .. 1700 | Hz (displayed as Hz / kHz) | `LFO Freq` |
| `Lfo_Ratio` | number | `3.5` | 0.25 .. 16 | shown value = stored value | `LFO Ratio` |
| `Lfo_Time` | number | `1` | 0.1 .. 60 | seconds (displayed as ms or s) | `LFO Time` |
| `Lfo_SyncedRate` | number (int) | `15` | 0 .. 21 | sync index 0..21 (note-length table; `15` → `1/8`) | `LFO Synced` |
| `Lfo_Amount` | number | `1` | 0 .. 1 | fraction: displayed % = value × 100 | `LFO Amount` |
| `Lfo_Shape` | enum | `Sine` (0) | 0 Sine, 1 Triangle, 2 Saw Up, 3 Saw Down, 4 Square, 5 Sample & Hold, 6 Wander, 7 Linear Env, 8 Exponential Env | index into options (option string in `Song.abl`) | `LFO Wave` |
| `Lfo_ModSource` | enum | `Env 2 / Cyc` (1) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | index into options (option string in `Song.abl`) | - |
| `Lfo_ModAmount` | number | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `LFO Mod Amt` |
| `Lfo_Retrigger` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `LFO Retrig On` |
| `Oscillator1_Type` | enum | `Shark Tooth` (2) | 0 Sine, 1 Triangle, 2 Shark Tooth, 3 Saturated, 4 Saw, 5 Pulse, 6 Rectangle | index into options (option string in `Song.abl`) | `Osc 1 Wave` |
| `Oscillator1_Shape` | number | `0.7063492` | 0 .. 1 | shown value = stored value | `Osc 1 Shape` |
| `Oscillator1_Transpose` | number (int) | `0` | -2 .. 3 | shown value = stored value | `Osc 1 Oct` |
| `Oscillator1_ShapeModSource` | enum | `LFO` (2) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | index into options (option string in `Song.abl`) | - |
| `Oscillator1_ShapeMod` | number | `0.7460318` | -1 .. 1 | fraction: displayed % = value × 100 | `Osc 1 Shape Mod Amt` |
| `Oscillator2_Type` | enum | `Saturated` (2) | 0 Sine, 1 Triangle, 2 Saturated, 3 Saw, 4 Rectangle | index into options (option string in `Song.abl`) | `Osc 2 Wave` |
| `Oscillator2_Detune` | number | `-5` | -7 .. 7 | shown value = stored value | `Osc 2 Detune` |
| `Oscillator2_Transpose` | number (int) | `0` | -3 .. 2 | shown value = stored value | `Osc 2 Oct` |
| `PitchModulation_Source1` | enum | `Env 2 / Cyc` (1) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | index into options (option string in `Song.abl`) | - |
| `PitchModulation_Source2` | enum | `LFO` (2) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | index into options (option string in `Song.abl`) | - |
| `PitchModulation_Amount1` | number | `-0.004952815` | -1 .. 1 | fraction: displayed % = value × 100 | `Pitch Mod Amt 1` |
| `PitchModulation_Amount2` | number | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `Pitch Mod Amt 2` |
| `Mixer_OscillatorGain1` | number | `0.5000001` | 0 .. 1.995268 | linear amplitude: displayed dB = 20·log10(value) | `Osc 1 Gain` |
| `Mixer_OscillatorGain2` | number | `0.3730159` | 0 .. 1.995268 | linear amplitude: displayed dB = 20·log10(value) | `Osc 2 Gain` |
| `Mixer_OscillatorOn1` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Osc 1 On` |
| `Mixer_OscillatorOn2` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Osc 2 On` |
| `Mixer_NoiseLevel` | number | `0` | 0 .. 1.995268 | linear amplitude: displayed dB = 20·log10(value) | `Noise Gain` |
| `Mixer_NoiseOn` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Noise On` |
| `Envelope1_Attack` | number | `0.0009999997` | 0 .. 60 | seconds (displayed as ms or s) | `Env 1 Attack` |
| `Envelope1_Decay` | number | `0.9606912` | 0.005 .. 60 | seconds (displayed as ms or s) | `Env 1 Decay` |
| `Envelope1_Release` | number | `0.6` | 0.01 .. 60 | seconds (displayed as ms or s) | `Env 1 Release` |
| `Envelope1_Sustain` | number | `0.6984127` | 0 .. 1 | fraction: displayed % = value × 100 | `Env 1 Sustain` |
| `Envelope2_Attack` | number | `0.2777416` | 0 .. 60 | seconds (displayed as ms or s) | `Env 2 Attack` |
| `Envelope2_Decay` | number | `7.909919` | 0.005 .. 60 | seconds (displayed as ms or s) | `Env 2 Decay` |
| `Envelope2_Release` | number | `1.884688` | 0.01 .. 60 | seconds (displayed as ms or s) | `Env 2 Release` |
| `Envelope2_Sustain` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Env 2 Sustain` |
| `CyclingEnvelope_Mode` | enum | `Freq` (0) | 0 Freq, 1 Time, 2 Ratio, 3 Sync | index into options (option string in `Song.abl`) | `Cyc Env Mode` |
| `CyclingEnvelope_Rate` | number | `4.999999` | 0.17 .. 1700 | Hz (displayed as Hz / kHz) | `Cyc Env Rate` |
| `CyclingEnvelope_Ratio` | number | `1` | 0.25 .. 16 | shown value = stored value | `Cyc Env Ratio` |
| `CyclingEnvelope_Time` | number | `1` | 0.1 .. 60 | seconds (displayed as ms or s) | `Cyc Env Time` |
| `CyclingEnvelope_SyncedRate` | number (int) | `15` | 0 .. 21 | sync index 0..21 (note-length table; `15` → `1/8`) | `Cyc Env Synced` |
| `CyclingEnvelope_MidPoint` | number | `0.5` | 0 .. 1 | shown value = stored value | `Cyc Env Tilt` |
| `CyclingEnvelope_Hold` | number | `0` | 0 .. 1 | shown value = stored value | `Cyc Env Hold` |
| `ModulationMatrix_Source1` | enum | `Pressure` (6) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | index into options (option string in `Song.abl`) | - |
| `ModulationMatrix_Source2` | enum | `Env 2 / Cyc` (1) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | index into options (option string in `Song.abl`) | - |
| `ModulationMatrix_Source3` | enum | `LFO` (2) | 0 Env 1, 1 Env 2 / Cyc, 2 LFO, 3 Key, 4 Velocity, 5 Modwheel, 6 Pressure, 7 Slide | index into options (option string in `Song.abl`) | - |
| `ModulationMatrix_Amount1` | number | `0.2269818` | -1 .. 1 | fraction: displayed % = value × 100 | `Mod Matrix Amt 1` |
| `ModulationMatrix_Amount2` | number | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `Mod Matrix Amt 2` |
| `ModulationMatrix_Amount3` | number | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `Mod Matrix Amt 3` |
| `ModulationMatrix_Target1` | enum | `HP Frequency` (8) | 0 None, 1 Osc 1 Gain, 2 Osc 1 Shape, 3 Osc 2 Gain, 4 Osc 2 Detune, 5 Noise Gain, 6 LP Frequency, 7 LP Resonance, 8 HP Frequency, 9 LFO Rate, 10 Cyc Env Rate, 11 Main Volume | index into options (option string in `Song.abl`) | - |
| `ModulationMatrix_Target2` | enum | `None` (0) | 0 None, 1 Osc 1 Gain, 2 Osc 1 Shape, 3 Osc 2 Gain, 4 Osc 2 Detune, 5 Noise Gain, 6 LP Frequency, 7 LP Resonance, 8 HP Frequency, 9 LFO Rate, 10 Cyc Env Rate, 11 Main Volume | index into options (option string in `Song.abl`) | - |
| `ModulationMatrix_Target3` | enum | `None` (0) | 0 None, 1 Osc 1 Gain, 2 Osc 1 Shape, 3 Osc 2 Gain, 4 Osc 2 Detune, 5 Noise Gain, 6 LP Frequency, 7 LP Resonance, 8 HP Frequency, 9 LFO Rate, 10 Cyc Env Rate, 11 Main Volume | index into options (option string in `Song.abl`) | - |
| `Global_VolVelMod` | number | `0.5` | 0 .. 1 | fraction: displayed % = value × 100 | `Vel > Vol` |
| `Global_ResetOscillatorPhase` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Osc Retrig On` |
| `Global_Envelope2Mode` | enum | `Env` (0) | 0 Env, 1 Cyc | index into options (option string in `Song.abl`) | `Env 2 Cyc On` |
| `Global_VoiceMode` | enum | `Stereo` (2) | 0 Poly, 1 Mono, 2 Stereo, 3 Unison | index into options (option string in `Song.abl`) | - |
| `Global_PolyVoiceDepth` | number | `0.8015873` | 0 .. 1 | fraction: displayed % = value × 100 | `Poly Voice Depth` |
| `Global_StereoVoiceDepth` | number | `0.7` | 0 .. 1 | fraction: displayed % = value × 100 | `Spread` |
| `Global_UnisonVoiceDepth` | number | `0.8015873` | 0 .. 1 | fraction: displayed % = value × 100 | `Strength` |
| `Global_MonoVoiceDepth` | number | `0.8015873` | 0 .. 1 | fraction: displayed % = value × 100 | `Thickness` |
| `Global_PitchBendRange` | number (int) | `7` | 0 .. 12 | own scale | - |
| `Global_SerialNumber` | number (int) | `0` | 0 .. 8388607 | own scale | - |
| `Global_DriftDepth` | number | `0.0725` | 0 .. 1 | fraction: displayed % = value × 100 | `Drift` |
| `Global_VoiceCount` | enum | `8` (1) | 0 4, 1 8 | index into options (option string in `Song.abl`) | - |
| `Global_Legato` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Legato On` |
| `Global_NotePitchBend` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Note Pitch Bend On` |
| `Global_Glide` | number | `0` | 0 .. 2 | seconds (displayed as ms or s) | `Glide Time` |
| `Global_Volume` | number | `1` | 0 .. 1 | linear amplitude: displayed dB = 20·log10(value) | `Volume` |
| `Global_Transpose` | number (int) | `0` | -48 .. 48 | semitones | `Transpose` |
| `Global_HiQuality` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |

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

---

## Appendix A: Device parameter reference

Every parameter of every device kind that can appear in `Song.abl`, with its type, default value,
range (or options) and the Live API name where Live exposes one. The `drift` instrument is
described in section 8.5; this appendix covers the other kinds.

Notes on the columns:

* **Parameter** is the key in `parameters` in `Song.abl` (the same name as the device's XML
  element in a saved Live Set). Partial parameter maps are valid: omitted parameters keep the
  default shown here.
* **Type** is `bool` (`true`/`false`), `number` (`(int)` = integer-valued, fractional numbers are
  rejected, section 8.2), `enum` (a JSON string; the accepted strings are listed), or `string`.
* **Default** is the value of a freshly loaded device in `Song.abl` notation. For enums the
  index of the default value is shown in brackets; `Song.abl` writes the option string.
* **Range / options**: for numbers the range in Live's internal units from the device's
  `MidiControllerRange` (`min .. max`; Hz, seconds, semitones, dB, linear gain 0 dB = 1.0, ...).
  For enums the option strings in **Live's internal index order**: a saved Live Set stores the
  index, `Song.abl` the string (an unknown string is accepted and falls back to a default
  choice).
* **Stored as** tells how a stored value maps to the value Live displays: `fraction` (shown as
  %), `linear amplitude` (shown in dB, dB = 20·log10(value), 0 = −inf dB), `seconds` / `Hz` /
  `semitones` / `degrees` (direct physical units, possibly shown scaled as ms, kHz or cents),
  `value is dB`, `sync index` (index into the note-length table below), `note length`
  (displayed = 2^value), `pan position`, ratio displays, and enums (`index into options`:
  the option string listed under Range / options). It was derived from Live's own display
  strings at the default value and at the range bounds.
* **Live name** is the parameter name reported by Live's remote-script API; `-` means the
  parameter is written by `Song.abl` (and stored in a Live Set) but not exposed through the API.
* **Sync-rate index to note length** (parameters with `Stored as: sync index 0..21`; the stored
  integer indexes this table, displayed by Live as the note length):

  | index | display | index | display | index | display | index | display |
  |---|---|---|---|---|---|---|---|
  | 0 | `8` | 6 | `1` | 11 | `5/16` | 16 | `1/12` |
  | 1 | `6` | 7 | `3/4` | 12 | `1/4` | 17 | `1/16` |
  | 2 | `4` | 8 | `1/2` | 13 | `3/16` | 18 | `1/24` |
  | 3 | `3` | 9 | `3/8` | 14 | `1/6` | 19 | `1/32` |
  | 4 | `2` | 10 | `1/3` | 15 | `1/8` | 20 | `1/48` |
  | 5 | `1.5` |  |  |  |  | 21 | `1/64` |
* `melodicSampler` (Live's Simpler, whose `.als` XML layout differs from its `Song.abl`
  parameter names) and `wavetable` (Live Lite deactivates saving Sets that contain it) list
  Song-side ranges; their defaults, enum options, displays and Live names were read back from
  Live.
* A few kinds store additional internal parameters in a saved Live Set that `Song.abl` does not
  write; they are listed under each kind ("also stored in `.als`").


### `wavetable` (Wavetable, 101 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `HiQ` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `MonoPoly` | enum | `Mono` (0) | 0 Mono, 1 Poly | index into options (option string in `Song.abl`) | - |
| `PolyVoices` | enum | `4` (1) | 0 2, 1 4 | index into options (option string in `Song.abl`) | - |
| `Voice_Filter1_CircuitBpNoMo` | enum | `Clean` (0) | 0 Clean, 1 OSR | index into options (option string in `Song.abl`) | `Flt 1 BP/NO/MO` |
| `Voice_Filter1_CircuitLpHp` | enum | `Clean` (0) | 0 Clean, 1 OSR, 2 MS2, 3 SMP, 4 PRD | index into options (option string in `Song.abl`) | `Flt 1 LP/HP` |
| `Voice_Filter1_Drive` | number | `0` | 0 .. 17.8125 | value is dB | `Flt 1 Drive` |
| `Voice_Filter1_Frequency` | number | `20000` | 10 .. 20480 | Hz (displayed as Hz / kHz) | `Flt 1 Freq` |
| `Voice_Filter1_Morph` | number | `0` | 0 .. 1 | shown value = stored value | `Flt 1 Morph` |
| `Voice_Filter1_On` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Flt 1 On` |
| `Voice_Filter1_Resonance` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Flt 1 Res` |
| `Voice_Filter1_Slope` | enum | `12` (0) | 0 12, 1 24 | index into options (option string in `Song.abl`) | `Flt 1 Slope` |
| `Voice_Filter1_Type` | enum | `Lowpass` (0) | 0 Lowpass, 1 Highpass, 2 Bandpass, 3 Notch, 4 Morph | index into options (option string in `Song.abl`) | `Flt 1 Type` |
| `Voice_Filter2_CircuitBpNoMo` | enum | `Clean` (0) | 0 Clean, 1 OSR | index into options (option string in `Song.abl`) | `Flt 2 BP/NO/MO` |
| `Voice_Filter2_CircuitLpHp` | enum | `Clean` (0) | 0 Clean, 1 OSR, 2 MS2, 3 SMP, 4 PRD | index into options (option string in `Song.abl`) | `Flt 2 LP/HP` |
| `Voice_Filter2_Drive` | number | `0` | 0 .. 24 | value is dB | `Flt 2 Drive` |
| `Voice_Filter2_Frequency` | number | `20.00052` | 10 .. 20480 | Hz (displayed as Hz / kHz) | `Flt 2 Freq` |
| `Voice_Filter2_Morph` | number | `0` | 0 .. 1 | shown value = stored value | `Flt 2 Morph` |
| `Voice_Filter2_On` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Flt 2 On` |
| `Voice_Filter2_Resonance` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Flt 2 Res` |
| `Voice_Filter2_Slope` | enum | `12` (0) | 0 12, 1 24 | index into options (option string in `Song.abl`) | `Flt 2 Slope` |
| `Voice_Filter2_Type` | enum | `Highpass` (1) | 0 Lowpass, 1 Highpass, 2 Bandpass, 3 Notch, 4 Morph | index into options (option string in `Song.abl`) | `Flt 2 Type` |
| `Voice_Global_FilterRouting` | enum | `Serial` (1) | 0 Parallel, 1 Serial, 2 Split | index into options (option string in `Song.abl`) | - |
| `Voice_Global_Glide` | number | `9.655952e-05` | 0 .. 3.149017 | seconds (displayed as ms or s) | `Glide` |
| `Voice_Global_Transpose` | number (int) | `12` | -48 .. 24 | semitones | `Transpose` |
| `Voice_Modulators_Amount` | number | `0.96` | 0.07874 .. 2 | fraction: displayed % = value × 100 | `Global Mod Amount` |
| `Voice_Modulators_AmpEnvelope_LoopMode` | enum | `None` (0) | 0 None, 1 Trigger, 2 Loop | index into options (option string in `Song.abl`) | `Amp Loop Mode` |
| `Voice_Modulators_AmpEnvelope_Slopes_Attack` | number | `0` | -1 .. 0.821138 | fraction: displayed % = value × 100 | `Amp A Slope` |
| `Voice_Modulators_AmpEnvelope_Slopes_Decay` | number | `1` | -0.162162 .. 1 | fraction: displayed % = value × 100 | `Amp D Slope` |
| `Voice_Modulators_AmpEnvelope_Slopes_Release` | number | `0.5` | -0.269231 .. 1 | fraction: displayed % = value × 100 | `Amp R Slope` |
| `Voice_Modulators_AmpEnvelope_Sustain` | number | `0.4726562` | 0 .. 1 | linear amplitude: displayed dB = 20·log10(value) | `Amp Sustain` |
| `Voice_Modulators_AmpEnvelope_Times_Attack` | number | `0.001139224` | 0 .. 20 | seconds (displayed as ms or s) | `Amp Attack` |
| `Voice_Modulators_AmpEnvelope_Times_Decay` | number | `2.003608` | 0 .. 20 | seconds (displayed as ms or s) | `Amp Decay` |
| `Voice_Modulators_AmpEnvelope_Times_Release` | number | `0.2120198` | 0 .. 20 | seconds (displayed as ms or s) | `Amp Release` |
| `Voice_Modulators_Envelope2_LoopMode` | enum | `None` (0) | 0 None, 1 Trigger, 2 Loop | index into options (option string in `Song.abl`) | `Env 2 Loop Mode` |
| `Voice_Modulators_Envelope2_Slopes_Attack` | number | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `Env 2 A Slope` |
| `Voice_Modulators_Envelope2_Slopes_Decay` | number | `0.8153846` | -0.6 .. 1 | fraction: displayed % = value × 100 | `Env 2 D Slope` |
| `Voice_Modulators_Envelope2_Slopes_Release` | number | `0.5` | -1 .. 0.692308 | fraction: displayed % = value × 100 | `Env 2 R Slope` |
| `Voice_Modulators_Envelope2_Times_Attack` | number | `4.656613e-05` | 0 .. 20 | seconds (displayed as ms or s) | `Env 2 Attack` |
| `Voice_Modulators_Envelope2_Times_Decay` | number | `0.03554481` | 0 .. 20 | seconds (displayed as ms or s) | `Env 2 Decay` |
| `Voice_Modulators_Envelope2_Times_Release` | number | `0.6` | 0 .. 20 | seconds (displayed as ms or s) | `Env 2 Release` |
| `Voice_Modulators_Envelope2_Values_Final` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Env 2 Final` |
| `Voice_Modulators_Envelope2_Values_Initial` | number | `0.984375` | 0 .. 1 | fraction: displayed % = value × 100 | `Env 2 Initial` |
| `Voice_Modulators_Envelope2_Values_Peak` | number | `1` | 0 .. 1 | fraction: displayed % = value × 100 | `Env 2 Peak` |
| `Voice_Modulators_Envelope2_Values_Sustain` | number | `0.5` | 0 .. 1 | fraction: displayed % = value × 100 | `Env 2 Sustain` |
| `Voice_Modulators_Envelope3_LoopMode` | enum | `None` (0) | 0 None, 1 Trigger, 2 Loop | index into options (option string in `Song.abl`) | `Env 3 Loop Mode` |
| `Voice_Modulators_Envelope3_Slopes_Attack` | number | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `Env 3 A Slope` |
| `Voice_Modulators_Envelope3_Slopes_Decay` | number | `0.9076923` | -0.859375 .. 1 | fraction: displayed % = value × 100 | `Env 3 D Slope` |
| `Voice_Modulators_Envelope3_Slopes_Release` | number | `0.5` | -0.75 .. 1 | fraction: displayed % = value × 100 | `Env 3 R Slope` |
| `Voice_Modulators_Envelope3_Times_Attack` | number | `0.001` | 0 .. 20 | seconds (displayed as ms or s) | `Env 3 Attack` |
| `Voice_Modulators_Envelope3_Times_Decay` | number | `1.502763` | 0 .. 20 | seconds (displayed as ms or s) | `Env 3 Decay` |
| `Voice_Modulators_Envelope3_Times_Release` | number | `0.6` | 0 .. 20 | seconds (displayed as ms or s) | `Env 3 Release` |
| `Voice_Modulators_Envelope3_Values_Final` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Env 3 Final` |
| `Voice_Modulators_Envelope3_Values_Initial` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Env 3 Initial` |
| `Voice_Modulators_Envelope3_Values_Peak` | number | `1` | 0 .. 1 | fraction: displayed % = value × 100 | `Env 3 Peak` |
| `Voice_Modulators_Envelope3_Values_Sustain` | number | `0.5` | 0 .. 1 | fraction: displayed % = value × 100 | `Env 3 Sustain` |
| `Voice_Modulators_Lfo1_Retrigger` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `LFO 1 Retrig On` |
| `Voice_Modulators_Lfo1_Shape_Amount` | number | `0.859375` | 0 .. 1 | fraction: displayed % = value × 100 | `LFO 1 Amount` |
| `Voice_Modulators_Lfo1_Shape_PhaseOffset` | number | `0` | 0 .. 360 | degrees | `LFO 1 Offset` |
| `Voice_Modulators_Lfo1_Shape_Shaping` | number | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `LFO 1 Morph` |
| `Voice_Modulators_Lfo1_Shape_Type` | enum | `Sine` (0) | 0 Sine, 1 Triangle, 2 Sawtooth, 3 Rectangle, 4 Noise | index into options (option string in `Song.abl`) | `LFO 1 Wave` |
| `Voice_Modulators_Lfo1_Time_AttackTime` | number | `0` | 0 .. 20 | seconds (displayed as ms or s) | `LFO 1 Attack` |
| `Voice_Modulators_Lfo1_Time_Rate` | number | `0.01178754` | 0.01 .. 30 | Hz (displayed as Hz / kHz) | `LFO 1 Freq` |
| `Voice_Modulators_Lfo1_Time_Sync` | enum | `Free` (0) | 0 Free, 1 Tempo | index into options (option string in `Song.abl`) | `LFO 1 Sync` |
| `Voice_Modulators_Lfo1_Time_SyncedRate` | number (int) | `15` | 0 .. 21 | sync index 0..21 (note-length table; `15` → `1/8`) | `LFO 1 Synced` |
| `Voice_Modulators_Lfo2_Retrigger` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `LFO 2 Retrig On` |
| `Voice_Modulators_Lfo2_Shape_Amount` | number | `0.96875` | 0 .. 1 | fraction: displayed % = value × 100 | `LFO 2 Amount` |
| `Voice_Modulators_Lfo2_Shape_PhaseOffset` | number | `0` | 0 .. 360 | degrees | `LFO 2 Offset` |
| `Voice_Modulators_Lfo2_Shape_Shaping` | number | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `LFO 2 Morph` |
| `Voice_Modulators_Lfo2_Shape_Type` | enum | `Sine` (0) | 0 Sine, 1 Triangle, 2 Sawtooth, 3 Rectangle, 4 Noise | index into options (option string in `Song.abl`) | `LFO 2 Wave` |
| `Voice_Modulators_Lfo2_Time_AttackTime` | number | `0` | 0 .. 20 | seconds (displayed as ms or s) | `LFO 2 Attack` |
| `Voice_Modulators_Lfo2_Time_Rate` | number | `0.1244027` | 0 .. 30 | Hz (displayed as Hz / kHz) | `LFO 2 Freq` |
| `Voice_Modulators_Lfo2_Time_Sync` | enum | `Free` (0) | 0 Free, 1 Tempo | index into options (option string in `Song.abl`) | `LFO 2 Sync` |
| `Voice_Modulators_Lfo2_Time_SyncedRate` | number (int) | `15` | 0 .. 21 | sync index 0..21 (note-length table; `15` → `1/8`) | `LFO 2 Synced` |
| `Voice_Modulators_TimeScale` | number | `0.03125` | -1 .. 0.546875 | fraction: displayed % = value × 100 | `Time` |
| `Voice_Oscillator1_Effects_Effect1` | number | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `Osc 1 Effect 1` |
| `Voice_Oscillator1_Effects_Effect2` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Osc 1 Effect 2` |
| `Voice_Oscillator1_Effects_EffectMode` | enum | `Classic` (0) | 0 Classic, 1 Fm, 2 Modern, 3 None | index into options (option string in `Song.abl`) | - |
| `Voice_Oscillator1_Gain` | number | `1` | 0 .. 2 | linear amplitude: displayed dB = 20·log10(value) | `Osc 1 Gain` |
| `Voice_Oscillator1_On` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Osc 1 On` |
| `Voice_Oscillator1_Pan` | number | `0` | -1 .. 1 | pan position: −1 (left) … 0 (centre) … +1 (right) | `Osc 1 Pan` |
| `Voice_Oscillator1_Pitch_Detune` | number | `-0.0234375` | -0.5 .. 0.5 | semitones (displayed as cents = value × 100) | `Osc 1 Detune` |
| `Voice_Oscillator1_Pitch_Transpose` | number (int) | `-12` | -24 .. 24 | semitones | `Osc 1 Transp` |
| `Voice_Oscillator1_Wavetables_WavePosition` | number | `0.6241135` | 0 .. 1 | fraction: displayed % = value × 100 | `Osc 1 Pos` |
| `Voice_Oscillator2_Effects_Effect1` | number | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `Osc 2 Effect 1` |
| `Voice_Oscillator2_Effects_Effect2` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Osc 2 Effect 2` |
| `Voice_Oscillator2_Effects_EffectMode` | enum | `Fm` (1) | 0 Classic, 1 Fm, 2 Modern, 3 None | index into options (option string in `Song.abl`) | - |
| `Voice_Oscillator2_Gain` | number | `0.8571429` | 0 .. 2 | linear amplitude: displayed dB = 20·log10(value) | `Osc 2 Gain` |
| `Voice_Oscillator2_On` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Osc 2 On` |
| `Voice_Oscillator2_Pan` | number | `0` | -0.5625 .. 1 | pan position: −1 (left) … 0 (centre) … +1 (right) | `Osc 2 Pan` |
| `Voice_Oscillator2_Pitch_Detune` | number | `0.0390625` | -0.5 .. 0.5 | semitones (displayed as cents = value × 100) | `Osc 2 Detune` |
| `Voice_Oscillator2_Pitch_Transpose` | number (int) | `-12` | -24 .. 24 | semitones | `Osc 2 Transp` |
| `Voice_Oscillator2_Wavetables_WavePosition` | number | `0.3758865` | 0 .. 1 | fraction: displayed % = value × 100 | `Osc 2 Pos` |
| `Voice_SubOscillator_Gain` | number | `0.3359375` | 0 .. 2 | linear amplitude: displayed dB = 20·log10(value) | `Sub Gain` |
| `Voice_SubOscillator_On` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Sub On` |
| `Voice_SubOscillator_Tone` | number | `0.8515625` | 0 .. 1 | fraction: displayed % = value × 100 | `Sub Tone` |
| `Voice_SubOscillator_Transpose` | enum | `-2` (2) | 0 0, 1 -1, 2 -2 | index into options (option string in `Song.abl`) | `Sub Transpose` |
| `Voice_Unison_Amount` | number | `0.3` | 0 .. 1 | fraction: displayed % = value × 100 | `Unison Amount` |
| `Voice_Unison_Mode` | enum | `Classic` (0) | 0 Classic, 1 Noise, 2 None | index into options (option string in `Song.abl`) | - |
| `Voice_Unison_VoiceCount` | number (int) | `2` | 2 .. 8 | own scale | - |
| `Volume` | number | `0.2511886` | 0.085572 .. 1 | linear amplitude: displayed dB = 20·log10(value) | `Volume` |

### `melodicSampler` (Simpler, 28 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Voice_AmplitudeEnvelope_Attack` | number | `0.0001` | 0.0001 .. 20 | milliseconds (displayed as ms or s) | `Ve Attack` |
| `Voice_AmplitudeEnvelope_Decay` | number | `3.081832` | 0.001 .. 20 | seconds (displayed as ms or s) | `Ve Decay` |
| `Voice_AmplitudeEnvelope_Release` | number | `0.1582947` | 0.001 .. 60 | seconds (displayed as ms or s) | `Ve Release` |
| `Voice_AmplitudeEnvelope_Sustain` | number | `0.0003162278` | 0 .. 1 | linear amplitude: displayed dB = 20·log10(value) | `Ve Sustain` |
| `Voice_AmplitudeEnvelope_SustainMode` | enum | `Gate` (0) | 0 Gate | index into options (option string in `Song.abl`) | - |
| `Voice_Detune` | number | `0` | -50 .. 50 | semitones (displayed as cents = value × 100) | `Detune` |
| `Voice_FilterEnvelope_Attack` | number | `0.0001` | 0.0001 .. 20 | milliseconds (displayed as ms or s) | `Fe Attack` |
| `Voice_FilterEnvelope_Decay` | number | `0.6` | 0.001 .. 20 | seconds (displayed as ms or s) | `Fe Decay` |
| `Voice_FilterEnvelope_On` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Fe On` |
| `Voice_FilterEnvelope_Release` | number | `0.05` | 0.001 .. 60 | seconds (displayed as ms or s) | `Fe Release` |
| `Voice_FilterEnvelope_Sustain` | number | `0` | 0 .. 100 | fraction: displayed % = value × 100 | `Fe Sustain` |
| `Voice_Filter_Frequency` | number | `22000` | 30 .. 22000 | Hz (displayed as Hz / kHz) | `Filter Freq` |
| `Voice_Filter_FrequencyModulationAmounts_EnvelopeAmount` | number (int) | `0` | -100 .. 100 | shown value = stored value | `Fe < Env` |
| `Voice_Filter_FrequencyModulationAmounts_LfoAmount` | number | `0` | 0 .. 24 | shown value = stored value | `Filt < LFO` |
| `Voice_Filter_On` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `F On` |
| `Voice_Filter_Resonance` | number | `0.6775483` | 0 .. 90 | fraction: displayed % = value × 100 | `Filter Res` |
| `Voice_Filter_Slope` | enum | `12` | (options not exposed) | index into options (option string in `Song.abl`) | `Filter Slope` |
| `Voice_Filter_Type` | enum | `Lowpass` (0) | 0 Lowpass, 1 Highpass, 2 Bandpass, 3 Notch, 4 Morph | index into options (option string in `Song.abl`) | `Filter Type` |
| `Voice_Gain` | number | `1` | 0 .. 0.1 | own scale | - |
| `Voice_Lfo_On` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `L On` |
| `Voice_Lfo_Rate` | number | `1` | 1 .. 9 | Hz (displayed as Hz / kHz) | `L Rate` |
| `Voice_Lfo_Type` | enum | `Sine` (0) | 0 Sine, 1 Square, 2 Triangle, 3 Saw Down, 4 Saw Up, 5 Random | index into options (option string in `Song.abl`) | `L Wave` |
| `Voice_PlaybackLength` | number | `1` | 0 .. 1 | fraction: displayed % = value × 100 | `S Length` |
| `Voice_PlaybackStart` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `S Start` |
| `Voice_Transpose` | number (int) | `22` | -48 .. 48 | semitones | `Transpose` |
| `Voice_VelocityToVolume` | number | `0.35` | 0 .. 2 | fraction: displayed % = value × 100 | `Vol < Vel` |
| `Volume` | number (int) | `-9` | -36 .. 36 | value is dB | `Volume` |

Also stored in `.als` (not written by `Song.abl`): `SampleStart`, `SampleLength`, `LoopLength`, `LoopFade`, `SampleSelector`, `TransposeKey`, `TransposeFine`, `PitchLfoAmount`, `Type`, `CircuitLpHp`, `CircuitBpNoMo`, `Freq`, `LegacyQ`, `Res`, `X`, `Drive`, `AttackTime`, `AttackLevel`, `AttackSlope`, `DecayTime`, `DecayLevel`, `DecaySlope`, `SustainLevel`, `ReleaseTime`, `ReleaseLevel`, `ReleaseSlope`, `LoopMode`, `LoopTime`, `RepeatTime`, `TimeVelScale`, `Amount`, `ModByPitch`, `ModByVelocity`, `ModByLfo`, `VolumeVelScale`, `VolumeKeyScale`, `VolumeLfoAmount`, `Panorama`, `PanoramaKeyScale`, `PanoramaRnd`, `PanoramaLfoAmount`, `FadeInTime`, `SustainMode`, `FadeOutTime`, `Frequency`, `RateType`, `BeatRate`, `StereoMode`, `Spin`, `Phase`, `Offset`, `FrequencyKeyScale`, `Smooth`, `Attack`, `Width`, `SpreadAmount`, `KeyZoneShift`, `PortamentoMode`, `PortamentoTime`, `EnvTime`, `EnvTimeKeyScale`.

Live API parameters not driven by any `Song.abl` parameter: `Snap`, `Sample Selector`, `S Loop On`, `S Loop Length`, `S Loop Fade`, `Spread`, `Glide Mode`, `Glide Time`, `Pitch < LFO`, `Pe On`, `Vol < LFO`, `Pan`, `Pan < Rnd`, `Pan < LFO`, `Ve Mode`, `Ve Loop`, `Ve Retrig`, `Fade In`, `Trigger Mode`, `Fade Out`, `Filter Circuit - LP/HP`, `Filter Circuit - BP/NO/Morph`, `Filter Morph`, `Filter Drive`, `Filt < Key`, `Filt < Vel`, `L Sync`, `L Sync Rate`, `L R < Key`, `L Attack`, `L Retrig`, `L Offset`.

### `drumCell` (Drum Sampler, 43 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `Effect_EightBitFilterDecay` | number | `5` | 0.01 .. 5.000001 | own scale (e.g. `5` → `Off`) | `8-Bit Flt Decay` |
| `Effect_EightBitResamplingRate` | number | `14080` | 999.9999 .. 30000 | Hz (displayed as Hz / kHz) | `8-Bit Rate` |
| `Effect_FmAmount` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `FM Amt` |
| `Effect_FmFrequency` | number | `999.9999` | 9.999999 .. 4500.001 | Hz (displayed as Hz / kHz) | `FM Freq` |
| `Effect_LoopLength` | number | `0.3` | 0.01 .. 0.5 | seconds (displayed as ms or s) | `Loop Length` |
| `Effect_LoopOffset` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Loop Offset` |
| `Effect_NoiseAmount` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Noise Amt` |
| `Effect_NoiseFrequency` | number (int) | `10000` | 180 .. 15000 | Hz (displayed as Hz / kHz) | `Noise Color` |
| `Effect_On` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `FX On` |
| `Effect_PitchEnvelopeAmount` | number (int) | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `Pitch Env Amt` |
| `Effect_PitchEnvelopeDecay` | number | `0.3` | 0.005 .. 2 | seconds (displayed as ms or s) | `Pitch Env Decay` |
| `Effect_PunchAmount` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Punch Amt` |
| `Effect_PunchTime` | number | `0.12016` | 0.06 .. 1 | seconds (displayed as ms or s) | `Punch Release` |
| `Effect_RingModAmount` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `RM Amt` |
| `Effect_RingModFrequency` | number (int) | `999.9998` | 1 .. 5000 | Hz (displayed as Hz / kHz) | `RM Freq` |
| `Effect_StretchFactor` | number (int) | `1` | 1 .. 20 | shown value = stored value | `Stretch Factor` |
| `Effect_StretchGrainSize` | number | `0.09999999` | 0.005 .. 0.3 | seconds (displayed as ms or s) | `Grain Size` |
| `Effect_SubOscAmount` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Sub Amt` |
| `Effect_SubOscFrequency` | number | `59.99999` | 30 .. 120 | Hz (displayed as Hz / kHz) | `Sub Freq` |
| `Effect_Type` | enum | `Sub Osc` (7) | 0 Stretch, 1 Loop, 2 Pitch Env, 3 Punch, 4 8-Bit, 5 FM, 6 Ring Mod, 7 Sub Osc, 8 Noise | index into options (option string in `Song.abl`) | `FX Type` |
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `NotePitchBend` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `Pan` | number (int) | `0` | -1 .. 1 | pan position: −1 (left) … 0 (centre) … +1 (right) | `Pan` |
| `Voice_Detune` | number | `0` | -0.5 .. 0.5 | semitones (displayed as cents = value × 100) | `Detune` |
| `Voice_Envelope_Attack` | number | `0.0001` | 0.0001 .. 20.00001 | seconds (displayed as ms or s) | `Attack` |
| `Voice_Envelope_Decay` | number | `10` | 0.001 .. 60.00003 | seconds (displayed as ms or s) | `Decay` |
| `Voice_Envelope_Hold` | number | `0.001` | 0.001 .. 60.00003 | own scale (e.g. `0.001` → `1.00 ms`) | `Hold` |
| `Voice_Envelope_Mode` | enum | `Trigger` (0) | 0 Trigger, 1 Gate | index into options (option string in `Song.abl`) | `Env Mode` |
| `Voice_Filter_Frequency` | number | `21999.99` | 30 .. 21999.99 | Hz (displayed as Hz / kHz) | `Filter Freq` |
| `Voice_Filter_On` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Filter On` |
| `Voice_Filter_PeakGain` | number | `1` | 0.2511886 .. 3.981072 | linear amplitude: displayed dB = 20·log10(value) | `Filter Gain` |
| `Voice_Filter_Resonance` | number | `0` | 0 .. 0.9 | fraction: displayed % = value × 100 | `Filter Res` |
| `Voice_Filter_Type` | enum | `Low-Pass 24dB` (1) | 0 Low-Pass 12dB, 1 Low-Pass 24dB, 2 High-Pass 24dB, 3 Peak | index into options (option string in `Song.abl`) | `Filter Type` |
| `Voice_Gain` | number | `1` | 1 .. 1 | own scale | - |
| `Voice_ModulationAmount` | number (int) | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `Mod Amt` |
| `Voice_ModulationSource` | enum | `Velocity` (0) | 0 Velocity, 1 Slide | index into options (option string in `Song.abl`) | `Mod Src` |
| `Voice_ModulationTarget` | enum | `Filter` (0) | 0 Filter, 1 Attack, 2 Hold, 3 Decay, 4 FX 1, 5 FX 2 | index into options (option string in `Song.abl`) | `Mod Dest` |
| `Voice_PitchToEnvelopeModulation` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `Voice_PlaybackLength` | number | `1` | 0 .. 1 | fraction: displayed % = value × 100 | `Length` |
| `Voice_PlaybackStart` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Start` |
| `Voice_Transpose` | number (int) | `0` | -48 .. 48 | semitones | `Transpose` |
| `Voice_VelocityToVolume` | number | `0.35` | 0 .. 1 | fraction: displayed % = value × 100 | `Vel > Vol` |
| `Volume` | number (int) | `-13.2` | -36 .. 36 | value is dB | `Volume` |

Also stored in `.als` (not written by `Song.abl`): `UserSample`.

### `drumRack` (Drum Rack, 9 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Macro0` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 1` |
| `Macro1` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 2` |
| `Macro2` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 3` |
| `Macro3` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 4` |
| `Macro4` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 5` |
| `Macro5` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 6` |
| `Macro6` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 7` |
| `Macro7` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 8` |

Live API parameters not driven by any `Song.abl` parameter: `Macro 9`, `Macro 10`, `Macro 11`, `Macro 12`, `Macro 13`, `Macro 14`, `Macro 15`, `Macro 16`.

### `instrumentRack` (Instrument Rack, 9 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Macro0` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 1` |
| `Macro1` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 2` |
| `Macro2` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 3` |
| `Macro3` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 4` |
| `Macro4` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 5` |
| `Macro5` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 6` |
| `Macro6` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 7` |
| `Macro7` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 8` |

Live API parameters not driven by any `Song.abl` parameter: `Macro 9`, `Macro 10`, `Macro 11`, `Macro 12`, `Macro 13`, `Macro 14`, `Macro 15`, `Macro 16`, `Chain Selector`.

### `audioEffectRack` (Audio Effect Rack, 9 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Macro0` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 1` |
| `Macro1` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 2` |
| `Macro2` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 3` |
| `Macro3` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 4` |
| `Macro4` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 5` |
| `Macro5` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 6` |
| `Macro6` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 7` |
| `Macro7` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 8` |

Live API parameters not driven by any `Song.abl` parameter: `Macro 9`, `Macro 10`, `Macro 11`, `Macro 12`, `Macro 13`, `Macro 14`, `Macro 15`, `Macro 16`, `Chain Selector`.

### `midiEffectRack` (MIDI Effect Rack, 9 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Macro0` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 1` |
| `Macro1` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 2` |
| `Macro2` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 3` |
| `Macro3` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 4` |
| `Macro4` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 5` |
| `Macro5` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 6` |
| `Macro6` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 7` |
| `Macro7` | number (int) | `0` | 0 .. 127 | shown value = stored value | `Macro 8` |

Live API parameters not driven by any `Song.abl` parameter: `Macro 9`, `Macro 10`, `Macro 11`, `Macro 12`, `Macro 13`, `Macro 14`, `Macro 15`, `Macro 16`, `Chain Selector`.

### `channelEq` (Channel EQ, 7 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Gain` | number | `1` | 0.25 .. 4 | linear amplitude: displayed dB = 20·log10(value) | `Output` |
| `HighShelfGain` | number | `1.258929` | 0.18 .. 5.600001 | linear amplitude: displayed dB = 20·log10(value) | `High Gain` |
| `HighpassOn` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Highpass On` |
| `LowShelfGain` | number | `0.9999999` | 0.18 .. 5.600001 | linear amplitude: displayed dB = 20·log10(value) | `Low Gain` |
| `MidFrequency` | number | `269.1157` | 120 .. 7500 | Hz (displayed as Hz / kHz) | `Mid Freq` |
| `MidGain` | number | `0.6299605` | 0.25 .. 4 | linear amplitude: displayed dB = 20·log10(value) | `Mid Gain` |

### `saturator` (Saturator, 20 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `BaseDrive` | number (int) | `-3.68504` | -36 .. 36 | percent of range: displayed % = value / 36 × 100 | `Color Amt Low` |
| `BassShaperThreshold` | number (int) | `-50` | -50 .. 0 | value is dB | `Threshold` |
| `ColorDepth` | number (int) | `-2.459999` | -24 .. 24 | percent of range: displayed % = value / 24 × 100 | `Color Amt Hi` |
| `ColorFrequency` | number | `123.6661` | 30 .. 18500 | Hz (displayed as Hz / kHz) | `Color Freq` |
| `ColorOn` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Color On` |
| `ColorWidth` | number (int) | `0.2362205` | 0 .. 1 | fraction: displayed % = value × 100 | `Color Width` |
| `DryWet` | number (int) | `0.2283465` | 0 .. 1 | fraction: displayed % = value × 100 | `Dry/Wet` |
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Oversampling` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `PostClip` | enum | `No Clip` (0) | 0 No Clip, 1 Soft Clip, 2 Hard Clip | index into options (option string in `Song.abl`) | `Post Clip Mode` |
| `PostDrive` | number (int) | `-14.43307` | -36 .. 0 | value is dB | `Output` |
| `PreDcFilter` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Pre Dc Filter` |
| `PreDrive` | number (int) | `25.79528` | -36 .. 36 | value is dB | `Drive` |
| `Type` | enum | `Bass Shaper` (2) | 0 Analog Clip, 1 Soft Sine, 2 Bass Shaper, 3 Medium Curve, 4 Hard Curve, 5 Sinoid Fold, 6 Digital Clip, 7 Waveshaper | index into options (option string in `Song.abl`) | `Type` |
| `WsCurve` | number (int) | `0.7890625` | 0 .. 1 | fraction: displayed % = value × 100 | `WS Curve` |
| `WsDamp` | number (int) | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `WS Damp` |
| `WsDepth` | number (int) | `0.0234375` | 0 .. 1 | fraction: displayed % = value × 100 | `WS Depth` |
| `WsDrive` | number (int) | `1` | 0 .. 1 | fraction: displayed % = value × 100 | `WS Drive` |
| `WsLin` | number (int) | `0.171875` | 0 .. 1 | fraction: displayed % = value × 100 | `WS Linearity` |
| `WsPeriod` | number (int) | `0.1328125` | 0 .. 1 | fraction: displayed % = value × 100 | `WS Period` |

### `compressor` (Compressor, 18 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `Attack` | number | `1` | 0.01 .. 1000 | milliseconds (displayed as ms or s) | `Attack` |
| `AutoReleaseControlOnOff` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Auto Release On/Off` |
| `DryWet` | number | `1` | 0 .. 1 | fraction: displayed % = value × 100 | `Dry/Wet` |
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `ExpansionRatio` | number | `1.15` | 1 .. 2 | ratio: displayed `1 : value` | `Expansion Ratio` |
| `Gain` | number (int) | `0` | -36 .. 36 | value is dB | `Output` |
| `GainCompensation` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Makeup` |
| `Knee` | number (int) | `0.1` | 0 .. 18 | value is dB | `Knee` |
| `LogEnvelope` | enum | `true` | (options not exposed) | index into options (option string in `Song.abl`) | `Env Mode` |
| `Model` | enum | `RMS` (1) | 0 Peak, 1 RMS, 2 Expand | index into options (option string in `Song.abl`) | `Model` |
| `Ratio` | number (int) | `2` | 1 .. 3.402823e+38 | ratio: displayed `value : 1` | `Ratio` |
| `Release` | number (int) | `30` | 1 .. 3000 | milliseconds (displayed as ms or s) | `Release` |
| `SideChainEq_Freq` | number (int) | `80` | 30 .. 15000 | Hz (displayed as Hz / kHz) | `S/C EQ Freq` |
| `SideChainEq_Gain` | number (int) | `0` | -15 .. 15 | value is dB | `S/C EQ Gain` |
| `SideChainEq_Mode` | enum | `High pass` (5) | 0 Low Shelf, 1 Bell, 2 High Shelf, 3 Low pass, 4 Peak, 5 High pass | index into options (option string in `Song.abl`) | `S/C EQ Type` |
| `SideChainEq_On` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `S/C EQ On` |
| `SideChainEq_Q` | number | `0.41` | 0.1 .. 12 | shown value = stored value | `S/C EQ Q` |
| `Threshold` | number | `1` | 0.0003162278 .. 1.995262 | linear amplitude: displayed dB = 20·log10(value) | `Threshold` |

Also stored in `.als` (not written by `Song.abl`): `LegacyModel`, `LegacyEnvFollowerMode`, `LookAhead`, `SideListen`, `SideChain`, `Live8LegacyMode`, `ViewMode`, `IsOutputCurveVisible`, `RmsTimeShort`, `RmsTimeLong`, `ReleaseTimeShort`, `ReleaseTimeLong`, `CrossfaderSmoothingTime`.

Live API parameters not driven by any `Song.abl` parameter: `LookAhead`, `S/C Listen`, `S/C On`, `S/C Gain`, `S/C Mix`.

### `delay` (Delay, 28 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `DelayLine_CompatibilityMode` | string | `D` | (option list not exposed) | string | - |
| `DelayLine_Link` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Link` |
| `DelayLine_OffsetL` | number | `0` | -0.333 .. 0.333 | fraction: displayed % = value × 100 | `L Offset` |
| `DelayLine_OffsetR` | number | `0.333` | -0.333 .. 0.333 | fraction: displayed % = value × 100 | `R Offset` |
| `DelayLine_PingPong` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Ping Pong` |
| `DelayLine_PingPongDelayTimeL` | number (int) | `1` | 1 .. 999 | own scale | - |
| `DelayLine_PingPongDelayTimeR` | number (int) | `1` | 1 .. 999 | own scale | - |
| `DelayLine_SimpleDelayTimeL` | number (int) | `100` | 1 .. 300 | own scale | - |
| `DelayLine_SimpleDelayTimeR` | number (int) | `100` | 1 .. 300 | own scale | - |
| `DelayLine_SmoothingMode` | enum | `Repitch` (0) | 0 Repitch, 1 Fade, 2 Jump | index into options (option string in `Song.abl`) | `Smoothing` |
| `DelayLine_SyncL` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `L Sync` |
| `DelayLine_SyncR` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `R Sync` |
| `DelayLine_SyncedSixteenthL` | enum | `3` (2) | 0 1, 1 2, 2 3, 3 4, 4 5, 5 6, 6 8, 7 16 | index into options (option string in `Song.abl`) | `L 16th` |
| `DelayLine_SyncedSixteenthR` | enum | `6` (5) | 0 1, 1 2, 2 3, 3 4, 4 5, 5 6, 6 8, 7 16 | index into options (option string in `Song.abl`) | `R 16th` |
| `DelayLine_TimeL` | number | `0.3749999` | 0.001 .. 5 | seconds (displayed as ms or s) | `L Time` |
| `DelayLine_TimeR` | number | `0.3749999` | 0.001 .. 5 | seconds (displayed as ms or s) | `R Time` |
| `DryWet` | number (int) | `0.59` | 0 .. 1 | fraction: displayed % = value × 100 | `Dry/Wet` |
| `DryWetMode` | string | `Equal-loudness` | (option list not exposed) | string | - |
| `EcoProcessing` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Feedback` | number | `0.3996032` | 0 .. 0.95 | fraction: displayed % = value × 100 | `Feedback` |
| `Filter_Bandwidth` | number | `3.519737` | 0.5 .. 9 | shown value = stored value | `Filter Width` |
| `Filter_Frequency` | number | `448.3626` | 50 .. 18000.01 | Hz (displayed as Hz / kHz) | `Filter Freq` |
| `Filter_On` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Filter On` |
| `Freeze` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Freeze` |
| `Modulation_AmountFilter` | number (int) | `0.203125` | 0 .. 1 | fraction: displayed % = value × 100 | `LFO > Filter` |
| `Modulation_AmountTime` | number (int) | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `LFO > Delay` |
| `Modulation_Frequency` | number | `0.5` | 0.01 .. 40 | Hz (displayed as Hz / kHz) | `LFO Freq` |

Also stored in `.als` (not written by `Song.abl`): `Modulation_TimeMode`, `Modulation_Time`, `Modulation_SyncedRate`, `Modulation_Sixteenth`, `Modulation_Waveform`, `Modulation_Morph`, `ShowLfo`.

Live API parameters not driven by any `Song.abl` parameter: `LFO Mode`, `LFO Time`, `LFO Synced`, `LFO 16th`, `LFO Wave`, `LFO Morph`.

### `reverb` (Reverb, 33 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `AllPassGain` | number | `0.9219444` | 0.001 .. 0.96 | fraction: displayed % = value × 100 | `Diffusion` |
| `AllPassSize` | number | `0.77` | 0.05 .. 1 | fraction: displayed % = value × 100 | `Scale` |
| `BandFreq` | number | `402.482` | 50 .. 18000.01 | Hz (displayed as Hz / kHz) | `Input Freq` |
| `BandHighOn` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `In Lo Cut On` |
| `BandLowOn` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `In Hi Cut On` |
| `BandWidth` | number | `4.572917` | 0.5 .. 9 | shown value = stored value | `Input Width` |
| `ChorusOn` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Chorus On` |
| `CutOn` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Cut On` |
| `DecayTime` | number | `6643.726` | 200 .. 60000 | milliseconds (displayed as ms or s) | `Decay Time` |
| `DiffuseDelay` | number | `0.2142857` | 0 .. 1 | shown value = stored value | `ER Shape` |
| `EarlyReflectModDepth` | number (int) | `3.242893` | 2 .. 55 | shown value = stored value | `ER Spin Amount` |
| `EarlyReflectModFreq` | number | `0.1093869` | 0.074 .. 1.3 | Hz (displayed as Hz / kHz) | `ER Spin Rate` |
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `FlatOn` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Flat On` |
| `FreezeOn` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Freeze On` |
| `HighFilterType` | enum | `Shelf` (0) | 0 Shelf, 1 Lowpass | index into options (option string in `Song.abl`) | `Diff. Hi Type` |
| `MixDiffuse` | number | `1.9953` | 0.03 .. 1.9953 | linear amplitude: displayed dB = 20·log10(value) | `Diffuse Level` |
| `MixDirect` | number | `1` | 0 .. 1 | fraction: displayed % = value × 100 | `Dry/Wet` |
| `MixReflect` | number | `1.792531` | 0.03 .. 1.9953 | linear amplitude: displayed dB = 20·log10(value) | `Reflect Level` |
| `PreDelay` | number | `7.023662` | 0.5 .. 250 | milliseconds (displayed as ms or s) | `Predelay` |
| `RoomSize` | number | `67.26939` | 0.222 .. 499.9999 | shown value = stored value | `Room Size` |
| `RoomType` | enum | `Sparse` (0) | 0 Sparse, 1 Low, 2 Mid, 3 High | index into options (option string in `Song.abl`) | `Density` |
| `ShelfHiFreq` | number | `1469.949` | 20 .. 16000 | Hz (displayed as Hz / kHz) | `Diff. Hi Freq` |
| `ShelfHiGain` | number | `0.8833334` | 0.2 .. 1 | shown value = stored value | `HiShelf Gain` |
| `ShelfHighOn` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Diff. Hi On` |
| `ShelfLoFreq` | number | `670.7686` | 20 .. 15000 | Hz (displayed as Hz / kHz) | `Diff. Lo Freq` |
| `ShelfLoGain` | number | `0.6166667` | 0.2 .. 1 | shown value = stored value | `LowShelf Gain` |
| `ShelfLowOn` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Diff. Lo On` |
| `SizeModDepth` | number | `0.1558156` | 0.01 .. 4 | shown value = stored value | `Chorus Amount` |
| `SizeModFreq` | number | `2.372769` | 0.01 .. 8 | Hz (displayed as Hz / kHz) | `Chorus Rate` |
| `SizeSmoothing` | enum | `Fast` (2) | 0 None, 1 Slow, 2 Fast | index into options (option string in `Song.abl`) | `Size Smoothing` |
| `SpinOn` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `ER Spin On` |
| `StereoSeparation` | number (int) | `107.62` | 0 .. 120 | shown value = stored value | `Stereo Image` |

Also stored in `.als` (not written by `Song.abl`): `StereoSeparationOnDrySignal`.

### `chorus` (Chorus-Ensemble, 14 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `Amount` | number | `0.5873016` | 0 .. 1 | fraction: displayed % = value × 100 | `Amount` |
| `DryWet` | number | `1` | 0 .. 1 | fraction: displayed % = value × 100 | `Dry/Wet` |
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Feedback` | number | `0` | 0 .. 0.99 | fraction: displayed % = value × 100 | `Feedback` |
| `HighpassEnabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `HP On` |
| `HighpassFrequency` | number (int) | `20` | 20 .. 2000 | Hz (displayed as Hz / kHz) | `HP Freq` |
| `InvertFeedback` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `FB Invert` |
| `Mode` | enum | `Chorus` (0) | 0 Chorus, 1 Ensemble, 2 Vibrato | index into options (option string in `Song.abl`) | `Mode` |
| `OutputGain` | number | `0.9999999` | 0 .. 2 | linear amplitude: displayed dB = 20·log10(value) | `Output` |
| `Rate` | number | `0.6199194` | 0.1 .. 15 | Hz (displayed as Hz / kHz) | `Rate` |
| `Shaping` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Shape` |
| `VibratoOffset` | number (int) | `0` | 0 .. 180 | degrees | `Offset` |
| `Warmth` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Warmth` |
| `Width` | number | `1` | 0 .. 2 | fraction: displayed % = value × 100 | `Width` |

Also stored in `.als` (not written by `Song.abl`): `ChorusDelayTime`, `ChorusTapCount`.

Live API parameters not driven by any `Song.abl` parameter: `Delay Time`, `Delay Taps`.

### `phaser` (Phaser-Flanger, 31 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `CenterFrequency` | number (int) | `999.9998` | 70 .. 18500 | Hz (displayed as Hz / kHz) | `Center Freq` |
| `DoublerDelayTime` | number | `0.08` | 0.02 .. 0.15 | seconds (displayed as ms or s) | `Doubler Time` |
| `DryWet` | number (int) | `0.3492064` | 0 .. 1 | fraction: displayed % = value × 100 | `Dry/Wet` |
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Feedback` | number | `0.6835714` | 0 .. 0.99 | fraction: displayed % = value × 100 | `Feedback` |
| `FlangerDelayTime` | number | `0.0001042262` | 0.0001 .. 0.02 | seconds (displayed as ms or s) | `Flanger Time` |
| `InvertWet` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `FB Invert` |
| `Mode` | enum | `Flanger` (1) | 0 Phaser, 1 Flanger, 2 Doubler | index into options (option string in `Song.abl`) | `Mode` |
| `ModulationBlend` | number (int) | `0` | 0 .. 1 | shown value = stored value | `Mod Blend` |
| `Modulation_Amount` | number (int) | `0.452381` | 0 .. 1 | fraction: displayed % = value × 100 | `LFO Amount` |
| `Modulation_DutyCycle` | number | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `LFO Morph` |
| `Modulation_EnvelopeAmount` | number | `0` | -1 .. 1 | shown value = stored value | `Env Amount` |
| `Modulation_EnvelopeAttack` | number | `0.006` | 0.0001 .. 0.03 | seconds (displayed as ms or s) | `Env Attack` |
| `Modulation_EnvelopeEnabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Env Enabled` |
| `Modulation_EnvelopeRelease` | number | `0.2` | 0.0001 .. 0.4 | seconds (displayed as ms or s) | `Env Release` |
| `Modulation_Frequency` | number | `0.1486274` | 0.01 .. 40 | Hz (displayed as Hz / kHz) | `LFO 1 Freq` |
| `Modulation_Frequency2` | number | `0.2` | 0.01 .. 40 | Hz (displayed as Hz / kHz) | `LFO 2 Freq` |
| `Modulation_LfoBlend` | number (int) | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `LFO Blend` |
| `Modulation_PhaseOffset` | number (int) | `0` | 0 .. 360 | degrees | `LFO Phase` |
| `Modulation_Spin` | number | `0` | 0 .. 0.5 | fraction: displayed % = value × 100 | `LFO Spin` |
| `Modulation_SpinEnabled` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `LFO Stereo Mode` |
| `Modulation_Sync` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `LFO 1 Sync` |
| `Modulation_Sync2` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `LFO 2 Sync` |
| `Modulation_SyncedRate` | number (int) | `4` | 0 .. 21 | sync index 0..21 (note-length table; `4` → `2`) | `LFO 1 Synced` |
| `Modulation_SyncedRate2` | number (int) | `4` | 0 .. 21 | sync index 0..21 (note-length table; `4` → `2`) | `LFO 2 Synced` |
| `Modulation_Waveform` | enum | `Triangle` (1) | 0 Sine, 1 Triangle, 2 Triangle Analog, 3 Triangle 8, 4 Triangle 16, 5 Saw Up, 6 Saw Down, 7 Rectangle, 8 Random, 9 Random S&H | index into options (option string in `Song.abl`) | `LFO Wave` |
| `Notches` | number (int) | `4` | 1 .. 42 | shown value = stored value | `Notches` |
| `OutputGain` | number | `0.6713278` | 0 .. 2 | linear amplitude: displayed dB = 20·log10(value) | `Output` |
| `SafeBassFrequency` | number | `99.99998` | 5 .. 3000 | Hz (displayed as Hz / kHz) | `Safe Freq` |
| `Spread` | number (int) | `0.5` | 0 .. 1 | fraction: displayed % = value × 100 | `Spread` |
| `Warmth` | number (int) | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Warmth` |

### `redux2` (Redux, 11 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `BitDepth` | number (int) | `16` | 1 .. 16 | shown value = stored value | `Bit Depth` |
| `DryWet` | number (int) | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Dry/Wet` |
| `EcoProcessing` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `EnablePostFilter` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Post-Filter On` |
| `EnablePreFilter` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Pre-Filter On` |
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Jitter` | number (int) | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Jitter` |
| `PostFilterValue` | number (int) | `0` | -4 .. 4 | shown value = stored value | `Post-Filter` |
| `QuantizerDcShift` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `DC Shift` |
| `QuantizerShape` | number (int) | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Quantizer Shape` |
| `SampleRate` | number (int) | `40000` | 20 .. 40000 | Hz (displayed as Hz / kHz) | `Sample Rate` |

### `limiter` (Limiter, 14 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `AutoRelease` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Auto` |
| `Ceiling` | number (int) | `-0.3` | -24 .. 0 | value is dB | `Ceiling` |
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Gain` | number (int) | `0` | -24 .. 24 | value is dB | `Input Gain` |
| `LegacySmoothing` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `LinkAmount` | number | `1` | 0 .. 1 | fraction: displayed % = value × 100 | `Link` |
| `LinkAmountMidSide` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `M/S Link` |
| `Lookahead` | enum | `1.5 ms` (0) | 0 1.5 ms, 1 3 ms, 2 6 ms | index into options (option string in `Song.abl`) | `Lookahead` |
| `Maximize` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Maximize On` |
| `MaximizeOutput` | number (int) | `0` | -24 .. 0 | value is dB | `Output` |
| `MaximizeThreshold` | number (int) | `0` | -24 .. 0 | value is dB | `Threshold` |
| `Mode` | enum | `Standard` (0) | 0 Standard, 1 Soft Clip, 2 True Peak | index into options (option string in `Song.abl`) | `Mode` |
| `Release` | number | `100` | 0.01 .. 3000 | milliseconds (displayed as ms or s) | `Release` |
| `Routing` | enum | `L/R` (0) | 0 L/R, 1 M/S | index into options (option string in `Song.abl`) | `Routing` |

### `autoFilter` (Auto Filter, 47 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Filter_Frequency` | number | `10000` | 20 .. 20000 | Hz (displayed as Hz / kHz) | `Frequency` |
| `Filter_Resonance` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Resonance` |
| `Filter_Morph` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Filter Morph` |
| `Filter_Type` | enum | `Low-pass` (0) | 0 Low-pass, 1 High-pass, 2 Band-pass, 3 Notch, 4 Morph, 5 DJ, 6 Comb, 7 Resampling, 8 Notch+LP, 9 Vowel | index into options (option string in `Song.abl`) | `Filter Type` |
| `Filter_Slope` | enum | `24dB` (1) | 0 12dB, 1 24dB | index into options (option string in `Song.abl`) | `Filter Slope` |
| `Filter_MorphSlope` | enum | `24dB` (2) | 0 6dB, 1 12dB, 2 24dB, 3 48dB | index into options (option string in `Song.abl`) | `Morph Slope` |
| `Filter_Circuit` | enum | `SVF` (0) | 0 SVF, 1 DFM, 2 MS2, 3 PRD | index into options (option string in `Song.abl`) | `Circuit` |
| `Filter_Drive` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Drive` |
| `Filter_DjControl` | number | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `Control` |
| `Filter_VowelPitch` | number (int) | `0` | -36 .. 36 | semitones | `Pitch` |
| `Filter_VowelFormant` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Formant` |
| `Lfo_Amount` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `LFO Amount` |
| `Lfo_Waveform` | enum | `Sine` (0) | 0 Sine, 1 Triangle, 2 Saw, 3 Square, 4 Ramp Up, 5 Ramp Down, 6 Wander, 7 S & H | index into options (option string in `Song.abl`) | `LFO Wave` |
| `Lfo_TimeMode` | enum | `Rate` (0) | 0 Rate, 1 Time, 2 Synced, 3 Triplet, 4 Dotted, 5 Sixteenth | index into options (option string in `Song.abl`) | `LFO Mode` |
| `Lfo_Frequency` | number | `1` | 0.1 .. 60.00001 | Hz (displayed as Hz / kHz) | `LFO Freq` |
| `Lfo_Time` | number | `1` | 0.1 .. 200 | seconds (displayed as ms or s) | `LFO Time` |
| `Lfo_SyncedRate` | number (int) | `4` | 0 .. 21 | sync index 0..21 (note-length table; `4` → `2`) | `LFO Synced` |
| `Lfo_Sixteenth` | number (int) | `16` | 1 .. 64 | shown value = stored value | `LFO 16th` |
| `Lfo_Phase` | number (int) | `0` | 0 .. 360 | degrees | `LFO Phase` |
| `Lfo_PhaseOffset` | number (int) | `0` | 0 .. 360 | degrees | `LFO Offset` |
| `Lfo_StereoMode` | enum | `Phase` (0) | 0 Phase, 1 Spin | index into options (option string in `Song.abl`) | `LFO Stereo Mode` |
| `Lfo_Spin` | number | `0` | 0 .. 0.5 | fraction: displayed % = value × 100 | `LFO Spin` |
| `Lfo_Morph` | number | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `LFO Morph` |
| `Lfo_Smoothing` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `LFO Smooth` |
| `Lfo_QuantizationMode` | enum | `None` (0) | 0 None, 1 Steps, 2 S&H | index into options (option string in `Song.abl`) | `LFO Q Mode` |
| `Lfo_Steps` | number (int) | `8` | 2 .. 64 | shown value = stored value | `LFO Steps` |
| `Lfo_SahRate` | number (int) | `-4` | -6 .. 0 | note length: displayed = 2^value (e.g. `0` → `1`, `−4` → `1/16`) | `LFO S&H` |
| `Envelope_Amount` | number | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `Env Amount` |
| `Envelope_Attack` | number | `0.001` | 0 .. 0.1 | seconds (displayed as ms or s) | `Env Attack` |
| `Envelope_HoldOn` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Env Hold On` |
| `Envelope_Release` | number | `0.25` | 0 .. 3 | seconds (displayed as ms or s) | `Env Release` |
| `Envelope_SahOn` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Env S&H On` |
| `Envelope_SahRate` | number (int) | `-4` | -6 .. 0 | note length: displayed = 2^value (e.g. `0` → `1`, `−4` → `1/16`) | `Env S&H` |
| `Output` | number | `1` | 0 .. 1 | linear amplitude: displayed dB = 20·log10(value) | `Output` |
| `SoftClipOn` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Soft Clip On` |
| `DryWet` | number | `1` | 0 .. 1 | fraction: displayed % = value × 100 | `Dry/Wet` |
| `SideChainEq_On` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `S/C EQ On` |
| `SideChainEq_Mode` | enum | `High pass` (5) | 0 Low Shelf, 1 Bell, 2 High Shelf, 3 Low pass, 4 Band pass, 5 High pass | index into options (option string in `Song.abl`) | `S/C EQ Type` |
| `SideChainEq_Freq` | number | `200` | 30 .. 15000 | Hz (displayed as Hz / kHz) | `S/C EQ Freq` |
| `SideChainEq_Q` | number | `0.7071068` | 0.1 .. 12 | shown value = stored value | `S/C EQ Q` |
| `SideChainEq_Gain` | number (int) | `0` | -15 .. 15 | value is dB | `S/C EQ Gain` |
| `InternalSideChainGain` | number | `1` | - | own scale | - |
| `SideChainMono` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `SideChainListen` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `HiQuality` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `SideChain` | string | `-` | (option list not exposed) | string | - |

Live API parameters not driven by any `Song.abl` parameter: `S/C On`, `S/C Gain`, `S/C Mix`.

### `autoShift` (Auto Shift, 63 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Global_InputGain` | number (int) | `0` | -24 .. 24 | value is dB | `Input Gain` |
| `Global_PitchRange` | enum | `1` | (options not exposed) | index (options not exposed) | - |
| `Global_DryWet` | number | `1` | 0 .. 1 | fraction: displayed % = value × 100 | `Dry/Wet` |
| `Global_LiveMode` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `Global_UseScale` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Scale Aware` |
| `MidiInput_Enabled` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `MidiInput_MonoPoly` | enum | `0` | (options not exposed) | index (options not exposed) | - |
| `MidiInput_Glide` | number (int) | `0` | 0 .. 2 | seconds (displayed as ms or s) | `Glide Time` |
| `MidiInput_NumVoices` | enum | `1` | (options not exposed) | index (options not exposed) | - |
| `MidiInput_PitchBendRange` | number (int) | `6` | 0 .. 48 | semitones | `PB Range` |
| `MidiInput_AttackTime` | number | `0.02` | 0 .. 1 | seconds (displayed as ms or s) | `Attack Time` |
| `MidiInput_ReleaseTime` | number (int) | `0.02` | 0 .. 5 | seconds (displayed as ms or s) | `Release Time` |
| `MidiInput_Latch` | enum | `Gate` (0) | 0 Gate, 1 Latch | index into options (option string in `Song.abl`) | `Latch` |
| `PitchShift_ShiftSemitones` | number (int) | `0` | -12 .. 12 | semitones | `Pitch St.` |
| `PitchShift_ShiftScaleDegrees` | number (int) | `0` | -12 .. 12 | shown value = stored value | `Pitch Scale Deg.` |
| `PitchShift_Detune` | number (int) | `0` | -100 .. 100 | shown value = stored value | `Pitch Fine` |
| `PitchShift_FormantShift` | number (int) | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `Formant Shift` |
| `PitchShift_FormantFollow` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `Formant Follow` |
| `Quantizer_Active` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Quantizer On` |
| `Quantizer_Smooth` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Smooth On` |
| `Quantizer_SmoothingTime` | number | `0.05` | 0 .. 0.2 | seconds (displayed as ms or s) | `Smooth Time` |
| `Quantizer_Amount` | number | `1` | 0 .. 1 | fraction: displayed % = value × 100 | `Strength` |
| `Quantizer_RootNote` | enum | `C` (0) | 0 C, 1 C♯, 2 D, 3 D♯, 4 E, 5 F, 6 F♯, 7 G, 8 G♯, 9 A, 10 A♯, 11 B | index into options (option string in `Song.abl`) | `Root` |
| `Quantizer_InternalScale` | enum | `Custom` (0) | 0 Custom, 1 Chromatic, 2 Major, 3 Minor, 4 Dorian, 5 Mixolydian, 6 Lydian, 7 Phrygian, 8 Locrian, 9 Whole Tone, 10 Half-whole Dim., 11 Whole-half Dim., 12 Minor Blues, 13 Minor Pentatonic, 14 Major Pentatonic, 15 Harmonic Minor, 16 Harmonic Major, 17 Dorian #4, 18 Phrygian Dominant, 19 Melodic Minor, 20 Lydian Augmented, 21 Lydian Dominant, 22 Super Locrian, 23 8-Tone Spanish, 24 Bhairav, 25 Hungarian Minor, 26 Hirajoshi, 27 In-Sen, 28 Iwato, 29 Kumoi, 30 Pelog Selisir, 31 Pelog Tembung, 32 Messiaen 3, 33 Messiaen 4, 34 Messiaen 5, 35 Messiaen 6, 36 Messiaen 7 | index into options (option string in `Song.abl`) | `Scale` |
| `Lfo_Enabled` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `LFO On` |
| `Lfo_OnsetRetrigger` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `LFO Retrig On` |
| `Lfo_Delay` | number | `0` | 0 .. 1.5 | seconds (displayed as ms or s) | `LFO Delay` |
| `Lfo_Attack` | number (int) | `0` | 0 .. 2 | seconds (displayed as ms or s) | `LFO Attack` |
| `Lfo_Waveform` | enum | `Triangle` (1) | 0 Sine, 1 Triangle, 2 Triangle 8, 3 Triangle 16, 4 Saw Up, 5 Saw Down, 6 Rectangle, 7 Random, 8 Random S&H | index into options (option string in `Song.abl`) | `LFO Wave` |
| `Lfo_SyncOn` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `LFO Sync` |
| `Lfo_RateHz` | number | `0.5` | 0.01 .. 20.00001 | Hz (displayed as Hz / kHz) | `LFO Freq` |
| `Lfo_SyncedRate` | number (int) | `12` | 0 .. 21 | sync index 0..21 (note-length table; `12` → `1/4`) | `LFO Synced` |
| `Vibrato_Attack` | number (int) | `0` | 0 .. 2 | seconds (displayed as ms or s) | `Vibrato Fade-In` |
| `Vibrato_RateHz` | number (int) | `6` | 2 .. 15 | Hz (displayed as Hz / kHz) | `Vibrato Rate` |
| `Vibrato_Amount` | number (int) | `0` | 0 .. 200 | shown value = stored value | `Vibrato Amt` |
| `Vibrato_Humanization` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Vibrato Natural` |
| `Modulation_LfoToPitchModAmount` | number (int) | `0` | 0 .. 12 | semitones | `LFO > Pitch` |
| `Modulation_LfoToFormantModAmount` | number (int) | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `LFO > Form.` |
| `Modulation_LfoToVolumeModAmount` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `LFO > Vol` |
| `Modulation_LfoToPanModAmount` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `LFO > Pan` |
| `Modulation_MidiToPitchModSource` | enum | `0` | (options not exposed) | index (options not exposed) | - |
| `Modulation_MidiToFormantModSource` | enum | `0` | (options not exposed) | index (options not exposed) | - |
| `Modulation_MidiToVolumeModSource` | enum | `0` | (options not exposed) | index (options not exposed) | - |
| `Modulation_MidiToPanModSource` | enum | `0` | (options not exposed) | index (options not exposed) | - |
| `Modulation_MidiToPitchModAmount` | number (int) | `0` | 0 .. 12 | semitones | `MIDI > Pitch` |
| `Modulation_MidiToFormantModAmount` | number (int) | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `MIDI > Form.` |
| `Modulation_MidiToVolumeModAmount` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `MIDI > Vol` |
| `Modulation_MidiToPanModAmount` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `MIDI > Pan` |
| `MidiSideChain` | string | `-` | (option list not exposed) | string | - |
| `CurrentTab` | number | `0` | - | own scale | - |
| `QuantizerCustomNoteStates.0` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `QuantizerCustomNoteStates.1` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `QuantizerCustomNoteStates.2` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `QuantizerCustomNoteStates.3` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `QuantizerCustomNoteStates.4` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `QuantizerCustomNoteStates.5` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `QuantizerCustomNoteStates.6` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `QuantizerCustomNoteStates.7` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `QuantizerCustomNoteStates.8` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `QuantizerCustomNoteStates.9` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `QuantizerCustomNoteStates.10` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |
| `QuantizerCustomNoteStates.11` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | - |

Live API parameters not driven by any `Song.abl` parameter: `MIDI > Pitch Src`, `MIDI > Form. Src`, `MIDI > Vol Src`, `MIDI > Pan Src`.

### `autoPan` (Auto Pan-Tremolo, 20 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Mode` | enum | `Panning` (0) | 0 Panning, 1 Tremolo | index into options (option string in `Song.abl`) | `Mode` |
| `Modulation_Amount` | number | `0.5` | 0 .. 1 | fraction: displayed % = value × 100 | `LFO Amount` |
| `Modulation_Waveform` | enum | `Sine` (0) | 0 Sine, 1 Triangle, 2 Shark Tooth, 3 Saw Up, 4 Saw Down, 5 Square, 6 Random, 7 Wander, 8 S & H | index into options (option string in `Song.abl`) | `LFO Wave` |
| `Modulation_Invert` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `LFO Invert` |
| `Modulation_TimeMode` | enum | `Rate` (0) | 0 Rate, 1 Time, 2 Synced, 3 Triplet, 4 Dotted, 5 16th | index into options (option string in `Song.abl`) | `LFO Mode` |
| `Modulation_Frequency` | number | `1` | 0.1 .. 60.00001 | Hz (displayed as Hz / kHz) | `LFO Freq` |
| `Modulation_Time` | number | `1` | 0.1 .. 200 | seconds (displayed as ms or s) | `LFO Time` |
| `Modulation_SyncedRate` | number (int) | `6` | 0 .. 21 | sync index 0..21 (note-length table; `6` → `1`) | `LFO Synced` |
| `Modulation_Sixteenth` | number (int) | `16` | 1 .. 64 | shown value = stored value | `LFO 16th` |
| `Modulation_Phase` | number (int) | `180` | 0 .. 360 | degrees | `LFO Phase` |
| `Modulation_PhaseOffset` | number (int) | `0` | 0 .. 360 | degrees | `LFO Offset` |
| `Modulation_StereoMode` | enum | `Phase` (0) | 0 Phase, 1 Spin | index into options (option string in `Song.abl`) | `LFO Stereo Mode` |
| `Modulation_Spin` | number | `0` | 0 .. 0.5 | fraction: displayed % = value × 100 | `LFO Spin` |
| `PanningWaveformShape` | number | `0` | 0 .. 1 | fraction: displayed % = value × 100 | `LFO Morph` |
| `TremoloWaveformShape` | number (int) | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `Tremolo Morph` |
| `AttackTime` | number | `0` | 0 .. 5 | seconds (displayed as ms or s) | `LFO Attack` |
| `DynamicFrequencyModulation` | number (int) | `0` | -1 .. 1 | fraction: displayed % = value × 100 | `Dyn LFO Mod` |
| `HarmonicMode` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Harmonic` |
| `VintageMode` | bool | `false` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Vintage` |

### `erosion` (Erosion, 6 parameters)

| Parameter | Type | Default | Range / options | Stored as | Live name |
|---|---|---|---|---|---|
| `Enabled` | bool | `true` | `false` / `true` | boolean: `true`/`false` (shows `On`/`Off`) | `Device On` |
| `Amount` | number (int) | `0.2` | 0 .. 1 | fraction: displayed % = value × 100 | `Amount` |
| `Frequency` | number | `500` | 20 .. 18000.01 | Hz (displayed as Hz / kHz) | `Frequency` |
| `FilterWidth` | number | `1` | 0.1 .. 2.5 | shown value = stored value | `Filter Width` |
| `NoiseBlend` | number (int) | `0.5` | 0 .. 1 | fraction: displayed % = value × 100 | `Noise Blend` |
| `StereoWidth` | number (int) | `0.25` | 0 .. 1 | fraction: displayed % = value × 100 | `Stereo Width` |

### `echo` (Echo)

Echo is restricted in Live Lite (saving a Set that contains Echo is deactivated), so its `Song.abl` parameter names are not listed here. The parameters Live exposes through its API:

| Live API parameter | Type | Default | Range / values |
|---|---|---|---|
| `Device On` | bool | `On` | `Off` / `On` |
| `L Sync` | bool | `On` | `Off` / `On` |
| `L Time` | number | `375 ms` | 1.00 ms .. 2.50 s |
| `L Synced` | number | `1/8` | 1/64 .. 1 |
| `L 16th` | number | `3 ` | 1  .. 16  |
| `L Sync Mode` | enum | `Dotted` | 0 Synced, 1 Triplet, 2 Dotted, 3 16th |
| `L Offset` | number | `0.0 %` | -33 % .. 33 % |
| `R Time` | number | `375 ms` | 1.00 ms .. 2.50 s |
| `R Sync` | bool | `On` | `Off` / `On` |
| `R Synced` | number | `1/8` | 1/64 .. 1 |
| `R 16th` | number | `3 ` | 1  .. 16  |
| `R Sync Mode` | enum | `Dotted` | 0 Synced, 1 Triplet, 2 Dotted, 3 16th |
| `R Offset` | number | `0.0 %` | -33 % .. 33 % |
| `Link` | bool | `On` | `Off` / `On` |
| `Repitch` | bool | `On` | `Off` / `On` |
| `Repitch Smoothing Time` | number | `400 ms` | 10.0 ms .. 1.00 s |
| `Feedback` | number | `50 %` | 0.0 % .. 150 % |
| `FB Invert` | bool | `Off` | `Off` / `On` |
| `Channel Mode` | enum | `Stereo` | 0 Stereo, 1 Ping Pong, 2 Mid/Side |
| `Input Gain` | number | `0.0 dB` | -40 dB .. 40 dB |
| `Output` | number | `0.0 dB` | -inf dB .. 12 dB |
| `Clip Dry` | bool | `Off` | `Off` / `On` |
| `Gate On` | bool | `Off` | `Off` / `On` |
| `Gate Thr` | number | `0.0 dB` | -60 dB .. 0.0 dB |
| `Gate Release` | number | `50.0 ms` | 0.10 ms .. 3.00 s |
| `Duck On` | bool | `Off` | `Off` / `On` |
| `Duck Thr` | number | `0.0 dB` | -60 dB .. 0.0 dB |
| `Duck Release` | number | `100 ms` | 20.0 ms .. 1.50 s |
| `Filter On` | bool | `On` | `Off` / `On` |
| `HP Freq` | number | `50.0 Hz` | 20.0 Hz .. 20.0 kHz |
| `HP Res` | number | `0.00 ` | 0.00  .. 0.30  |
| `LP Freq` | number | `5.00 kHz` | 20.0 Hz .. 20.0 kHz |
| `LP Res` | number | `0.00 ` | 0.00  .. 0.30  |
| `LFO Wave` | enum | `Sine` | 0 Sine, 1 Triangle, 2 Saw Up, 3 Saw Down, 4 Square, 5 Random |
| `LFO Freq` | number | `2.00 Hz` | 0.01 Hz .. 40.0 Hz |
| `LFO Sync` | bool | `On` | `Off` / `On` |
| `LFO Synced` | number | `1/4` | 8 .. 1/64 |
| `LFO Phase` | number | `90°` | 0.0° .. 180° |
| `Env Mix` | number | `0.0 %` | 0.0 % .. 100 % |
| `Dly < Mod` | number | `0.0 %` | 0.0 % .. 100 % |
| `Flt < Mod` | number | `0.0 %` | 0.0 % .. 100 % |
| `LFO Mod x4` | bool | `Off` | `Off` / `On` |
| `Reverb Level` | number | `0.0 %` | 0.0 % .. 100 % |
| `Reverb Decay` | number | `50 %` | 0.0 % .. 100 % |
| `Reverb Loc` | enum | `Post` | 0 Pre, 1 Post, 2 Feedback |
| `Noise On` | bool | `Off` | `Off` / `On` |
| `Noise Amt` | number | `0.0 %` | 0.0 % .. 100 % |
| `Noise Mrph` | number | `0.0 %` | 0.0 % .. 100 % |
| `Wobble On` | bool | `Off` | `Off` / `On` |
| `Wobble Amt` | number | `0.0 %` | 0.0 % .. 100 % |
| `Wobble Mrph` | number | `0.0 %` | 0.0 % .. 100 % |
| `Stereo Width` | number | `100 %` | 0.0 % .. 200 % |
| `Dry Wet` | number | `70 %` | 0.0 % .. 100 % |

{% endraw %}
