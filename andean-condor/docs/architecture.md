# Architecture

## What the crate is

A library that turns one decoded video input into one encoded output by
splitting it into scenes, encoding scenes independently, and muxing them back
together. Optional stages analyse or measure the video to drive per-scene
encoder settings.

Everything is synchronous and thread-based: no async runtime, no global state
except VapourSynth and the ONNX Runtime. External programs (`ffmpeg`, `mkvmerge`,
encoders) are driven as owned child processes over Y4M stdin.

## Layers

| Layer | Role | Does not |
|---|---|---|
| `models` | Persisted job state: JSON with `JsonSchema`; pure validation | touch media, spawn processes, read files |
| `core` | Runtime behaviour: decoding, encoding, muxing, threads | define the saved format |
| `vapoursynth` | Typed wrappers for the VS plugin API and generated scripts | decide when filters run |
| `metrics` | Native metric libraries and their shared decode/probe driver | choose engines at call sites |
| `utils` | Cancellation, semaphores, interpolators | know about video |
| `ffmpeg` | Pixel-format nomenclature shared by filters and encoders | run ffmpeg |

Conversions are explicit: `Runtime::as_data()` produces the model; model
constructors (`Input::from_data`, `Output::new`, `Condor::new`) produce runtime
objects. See [job-model.md](job-model.md).

## Component map

```
Condor<Data, Config>                  one job (runtime)
├── input:  Input                     decoded frames + filters
├── output: Output                    destination path, overwrite consent, tags
├── encoder: Encoder                  default encoder per scene
├── scenes: Vec<Scene<Data>>          frame ranges + per-scene encoder + per-stage data
└── sequence_config: Config           per-stage configuration

Sequences (Vec<Box<dyn Sequence>>)     the pipeline, run in order
├── SceneDetector                     frame ranges
├── NoiseDetector / NoiseScaler        grain ISO per scene
├── Benchmarker                       worker count
├── TargetQuality                     quantizer per scene
├── BitrateOptimizer / SpeedScaler    post-processing of probe results
├── ParallelEncoder                   scene artifact files
├── SceneConcatenator                 final output file
└── QualityCheck                      score of the final output
```

## Data flow

```
file ──▶ Input::ensure_indexed ──▶ Decoder / Node
                                     │
                    Y4M frames ◀─────┘  (frame_reader, frame_feed, frame_sources)
                        │
        ┌───────────────┼─────────────────┐
        ▼               ▼                 ▼
   FFmpeg filter    encoder          metric probe
   (optional)      (child proc)      (native lib or VS plugin)
                        │                 │
                        ▼                 ▼
                 scene artifact     QualityPass scores
                        │
                        ▼
                 SceneConcatenator ──▶ output file ──▶ QualityCheck
```

Y4M is the only frame wire format: it carries geometry, bit depth and chroma in
its header, so encoders, the FFmpeg filter stage and metric plugins all agree
without extra negotiation.

## Execution shapes

| Shape | Runs | Used by |
|---|---|---|
| Whole pipeline | `DefaultAndeanCondor::process_all` | a full encode |
| One sequence | `process_one(index)` or a hand-built `sequences` vector | step-by-step tools, examples |
| Manual | `Encoder::encode_pass_with_stream` + `metrics::*` directly | embedding only the pieces you need |

Each sequence goes through `validate` → `initialize` → `execute`. Validation is
expected to be fast and offline-ish; anything expensive (indexing, caching) is
deferred to `initialize`.

## Design invariants

1. **The saved job is the source of truth.** Every stage writes its results into
   `Scene::sequence_data` and the caller saves it; a stage skips work only after
   re-admitting what it finds. See [subsystems/provenance.md](subsystems/provenance.md).
2. **Admission before work, force after it.** New work is only started while the
   token is running; already-admitted work finishes every pass. See
   [subsystems/process-control.md](subsystems/process-control.md).
3. **Scene files are immutable once published.** They are written to a temp path
   and renamed; identity (hash, size, frame count) is recorded.
4. **No silent substitution.** A missing encoder binary, unsupported pixel
   format, or absent metric library is an error or an explicit fallback, never a
   quiet swap.
5. **Warnings are values.** Stages return `Vec<anyhow::Error>` for non-fatal
   problems instead of logging and continuing silently.
6. **The destination is never destroyed accidentally.** Output admission rejects
   symlinks, aliases of declared sources, and existing files without explicit
   overwrite consent.

## Crate and workspace facts

- `andean-condor` v1.0.0, GPL-3.0, Rust 1.97, edition 2024.
- Workspace siblings `av-metrics-vmaf`, `av-metrics-vship` and
  `av-metrics-fmetrics` are safe FFI wrappers over the native metric libraries.
- Optional features `cuda`, `webgpu`, `rocm`, `openvino` only affect the ONNX
  Runtime providers for TransNetV2; providers register fail-silently.
