---
layout: default
title: "Ableton .ablbundle / Song.abl format"
permalink: /
---

# Ableton `.ablbundle` / `Song.abl` format specification

This site documents the **Ableton Move / Note bundle format**: the `.ablbundle` ZIP container and
the `Song.abl` JSON document it holds.

Every rule in the specification was verified against **Ableton Live 12.4.17 Lite** (Windows,
build `2026-11-19_19ef3b958b`) by generating bundles, loading them into Live and reading the
result back from Live's log and remote-script API (899 test cases).

## Contents

* **[Format specification](spec/)** - the full document:
  * **1. Container** - `.ablbundle` as ZIP, `BundleInfo.json`, sample URI resolution
  * **2. Document model** - type coercion rules and `$schema` handling
  * **3. Top level** - `tempo`, `timeSignature`, `scale`, scenes, grooves, metadata; Live Lite edition limits and Lite-limited devices
  * **4. Tracks** - MIDI and audio tracks, `midiInputMode` / `midiOutputEndpoint`, mixer fields
  * **5. Return tracks, sends, master** - return-track structure and send-count rules
  * **6. Clips** - MIDI clips, note-level automations, audio clips and warping, clip envelopes (`parameterId` = parameter object `id`)
  * **7. Grooves, scenes, colours, metadata**
  * **8. Devices** - JSON shape, registry kinds, parameters (type coercion, clamping, integer parameters), device-graph/ordering rules, per-kind catalogue, complete `drift` parameter sweep
  * **9. Strict ABL validator strings** - the Move/Note/Cloud rules Live does not enforce on local bundles
  * **10. Error catalogue** - observed Live log messages and what triggers them
  * **11. Resolved gaps and open questions**

## Notes

* The specification describes what **Ableton Live 12.4.17 Lite** actually accepts or rejects on
  Windows. Other Live editions and versions may differ.
* Rules are stated with the exact messages Live logs (`Error loading document: ...`), so a
  rejected bundle can be diagnosed against section 10.
* Cross-track clip-envelope ids, a missing/empty envelope `breakpoints` array and `tempo <= 0`
  are known to crash Live 12.4.17 (section 10).

---

*Unofficial documentation, not affiliated with or endorsed by Ableton AG. Ableton, Live, Move and
Note are trademarks of Ableton AG.*
