# Glossary

| Term | Meaning |
|---|---|
| **Condor** | One job: input, output, default encoder, scenes, sequence config |
| **Andean Condor** | The library (this crate); also the `AndeanCondor` pipeline trait |
| **Sequence** | One pipeline stage implementing `Sequence` (detector, encoder, muxer, …) |
| **Stage / phase** | `validate`, `initialize`, `execute` — the three calls each sequence gets |
| **Scene** | Half-open frame range `[start, end)` with its own encoder and stage data |
| **Sub-scene** | A nested range inside a scene (used by zone/segmented inputs) |
| **Zone** | A frame range plus encoder settings, encoded in one process |
| **Model** | The serializable form of something (`models::Input`) |
| **Runtime** | The live form of something (`core::input::Input`), owning decoders/threads |
| **Handler trait** | `XDataHandler` / `XConfigHandler`: typed access to one stage's slots |
| **SequenceData** | Per-scene results, saved with the job |
| **SequenceConfig** | Per-job settings, saved with the job |
| **Artifact / chunk** | One encoded scene file, `{scene_id}.{ext}` in the scenes directory |
| **Scenes directory** | Work directory holding artifacts, probe passes, benchmark and grain tables |
| **Probe** | Encoding sampled frames at a candidate quantizer to measure quality |
| **QualityPass** | One recorded measurement: quantizer, scores, bitrate, timestamps, provenance |
| **Admission** | Deciding that saved work may be reused, by re-checking identity |
| **Provenance** | The recorded description of what produced a result |
| **Backend / engine** | Which implementation produced a score (vship, fmetrics, plugin, vmaf) |
| **Frame feed** | Raw-plane, in-order frame source with no per-frame copies |
| **Frame source** | A per-worker handle that opens its own reader |
| **Y4M** | The frame wire format between input, filters and encoders |
| **PlaneSet** | Metric-agnostic view of one frame pair handed to a scorer |
| **Effective output** | The mux destination: `scene_concatenator.output`, else `Condor::output` |
| **Overwrite consent** | Explicit permission (`output.overwrite`) to replace an existing file |
| **Graceful cancellation** | Stop admitting work; admitted scenes finish |
| **Forced cancellation** | Kill owned process trees, stop feeds, wake waiters |
| **Invalidated** | Barrier set when scene/zone edits withdraw derived results |
| **Benchmarker** | Stage that measures how many workers are worth running |
