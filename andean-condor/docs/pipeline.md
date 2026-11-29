# Pipeline

A sequence reads the `Condor` and its own config/data slots, and writes results
back into `Scene::sequence_data` (and sometimes files on disk). Sequences are
independent; the ordering below is the caller's choice, and each entry documents
what it consumes and produces.

## Order

| # | Sequence | Requires | Produces | Page |
|---|---|---|---|---|
| 1 | Scene Detector | input | `scenes` | [sequences/scene-detection.md](sequences/scene-detection.md) |
| 2 | Noise Detector | scenes, input | `noise_detection` | [sequences/noise.md](sequences/noise.md) |
| 3 | Noise Scaler | no. 2 | `noise_scaling`, Photon Noise ISO | [sequences/noise.md](sequences/noise.md) |
| 4 | Benchmarker | scenes, input | worker count | [sequences/parallel-encoder.md](sequences/parallel-encoder.md) |
| 5 | Target Quality | scenes, input | probe history, per-scene quantizer | [sequences/target-quality.md](sequences/target-quality.md) |
| 6 | Bitrate Optimizer | no. 5 | lowered quantizers | [sequences/target-quality.md](sequences/target-quality.md) |
| 7 | Speed Scaler | no. 5 | per-scene encoder speed | [sequences/target-quality.md](sequences/target-quality.md) |
| 8 | Parallel Encoder | scenes, encoder | scene artifacts | [sequences/parallel-encoder.md](sequences/parallel-encoder.md) |
| 9 | Scene Concatenator | artifacts | output file | [sequences/concatenation.md](sequences/concatenation.md) |
| 10 | Quality Check | output file | `quality_check` | [sequences/quality-check.md](sequences/quality-check.md) |

## When a stage is skipped

Each stage decides from its own config or data, so a full run can include all of
them and let the inapplicable ones return early:

- Benchmarker warns and does nothing when `parallel_encoder.workers` is set.
- Noise Scaler has no work without `NoiseDetector` results.
- Bitrate Optimizer does nothing without `bitrate_sigma_threshold`.
- Speed Scaler does nothing with fewer than 2 speed/quantizer knots.

## Dependencies, not just order

| Dependency | Why it matters |
|---|---|
| Scenes precede everything | every per-scene record is keyed by frame range |
| Target Quality precedes encoding | it sets `scene.encoder` quantizers |
| Encoder settings are copied per scene | probe, bitrate and speed edits must not leak |
| Concatenation precedes Quality Check | QC scores the muxed file, not the artifacts |
| Scene or zone edits withdraw results | `ParallelEncoderData::invalidated` blocks reuse |

## Stage contract checklist

When adding a stage, do all of these (see [extending.md](extending.md)):

1. Define `XConfig` / `XData` in `models/sequence/` plus `XConfigHandler` /
   `XDataHandler` accessors, and add them to `DefaultSequenceConfig` /
   `DefaultSequenceData`.
2. Implement `Sequence` in `core/sequence/x.rs` with `DETAILS`.
3. Validate cheaply; do expensive opening in `initialize`.
4. Report progress with the completion type that matches the work.
5. Write results into `Scene::sequence_data` through the handler trait.
6. Call the save callback if a later stage may resume from your output.
7. Admit anything you intend to reuse — do not trust it because it exists.

## Failure and warning policy

- `Err` from `validate`/`initialize` stops the job.
- Items in the returned `Vec<Error>` are warnings: the caller logs them and
  continues.
- A missing external tool that the configuration needs is an error at
  `validate` time, not at first use.
- Cancellation is not an error path to swallow: sequences return
  `Cancelled::Forced` after cleaning up.
