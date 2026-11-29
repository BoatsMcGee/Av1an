# Encoder Dispatch (Parallel, Zone, Serial)

Three ways to turn scenes into scene artifacts. `ParallelEncoder` is the normal
one; `ZoneEncoder` is a faster single-process alternative used for probe passes;
`SerialEncoder` is a reference/linear implementation.

## Parallel Encoder

One worker per scene, up to `workers`.

```
scene i ──▶ frame source ──▶ [FFmpeg filter] ──▶ encoder ──▶ temp file ──▶ rename
                                                                    │
                                              validation + identity ┘
```

### Config

| Field | Meaning |
|---|---|
| `workers` | concurrent encodes; `None` lets the Benchmarker decide |
| `max_tries` | total attempts per scene (default 3), not extra retries |
| `validate_frame_count` | require decoded frame count to match the scene (default true) |
| `scenes_directory` | where artifacts live: `{dir}/{scene_id}.{ext}` |
| `input` | alternative source (defaults to `Condor::input`) |

`scene_id` is the zero-padded scene index (`{:>05}`), so artifacts sort.

### Per-scene attempt

1. Build a `Task` (`original_index`, `index`, `frame_indices`, `sub_scenes`,
   `encoder`, `output`).
2. Stream frames in a window of `STREAM_WINDOW` (8); the encoder consumes Y4M.
3. If the scene has an FFmpeg filtergraph, insert it between producer and
   encoder; it regenerates the Y4M header so the encoder sees filtered geometry.
4. Encode every pass; write to a temp path; validate status, non-empty file, and
   (optionally) frame count.
5. Publish by rename, then hash the file and record the identity.

Failure discards the temp file, keeps the scene queued, and retries until
`max_tries`. Progress is credited tentatively per attempt and committed only on
publish, so a failed attempt never leaves the bar ahead.

### Resume

`execute` admits each candidate first:

| Saved state | Action |
|---|---|
| `EncodeArtifact::Current(identity)` | verify hash/size/frame count, skip the scene |
| unusable or missing | re-encode |
| `ParallelEncoderData::invalidated` | refuse; scene/zone edits withdrew the results |

Results are saved incrementally (one callback per finished batch), so a killed
run resumes with the scenes already published.

## Zone Encoder

One encoder process for the whole pass, with a per-zone quantizer, then split
back into scene files. Worth it when scenes are only a few frames long and
process startup dominates.

Eligibility (`ZonePlan::try_build`) — any failure means "use ParallelEncoder":

- Base is x264, x265 or SVT-AV1, single pass.
- No reserved options (`zones`, `zonefile`, `qpfile`, `force-key-frames`,
  `config`, `webm`) — a zone plan would not reproduce them.
- All scenes share identical encoder settings except the quantizer.
- Encoder reports zoning support and a splittable container.

## Serial Encoder

Encodes scenes one at a time with no worker pool. Used as a simple reference
implementation and for debugging dispatch behaviour; it publishes complete
scenes, not cross-call manual-pass statistics.

## Benchmarker

Runs when `parallel_encoder.workers` is unset. Encodes a fixed batch (16 scenes
× 24 frames), increases workers until throughput stops improving, and reports
the chosen count. It never overwrites an explicitly configured worker count.

## Files

| Path | Responsibility |
|---|---|
| `core/sequence/parallel_encoder/mod.rs` | `Sequence` impl, admission, dispatch loop |
| `core/sequence/parallel_encoder/encode.rs` | worker body, filter stage, publish |
| `core/sequence/parallel_encoder/streaming.rs` | bounded frame streaming |
| `core/sequence/parallel_encoder/progress.rs` | tentative/committed progress |
| `core/sequence/parallel_encoder/artifact.rs` | validation and preservation |
| `core/sequence/parallel_encoder/lifecycle.rs` | admission shutdown, temp outputs |
| `core/sequence/parallel_encoder/task.rs` | `Task`, `ParallelEncoderResult` |
| `core/sequence/zone_encoder.rs` | zoning plan, encode, stream splitting |
| `core/sequence/serial_encoder.rs` | linear encoder |
| `core/sequence/benchmarker.rs` | worker-count benchmark |
| `models/sequence/parallel_encoder.rs` | config, data, invalidation barrier |
