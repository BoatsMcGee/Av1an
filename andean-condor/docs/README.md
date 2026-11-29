# Andean Condor — Architecture Docs

Architecture reference for `andean-condor`: a standalone library that splits a
clip into scenes, encodes them independently, muxes them back into one file, and
can measure the result.

Scope: **how the crate is built and why**. Configuration shapes appear here only
as far as they explain behaviour; a consuming application documents its own
options.

## Start here

| You are… | Read |
|---|---|
| new to the crate | [architecture.md](architecture.md) → [job-model.md](job-model.md) → [pipeline.md](pipeline.md) |
| changing one stage | [pipeline.md](pipeline.md), then that stage's page |
| hunting for a file | [reference/module-map.md](reference/module-map.md) |
| adding an encoder / filter / metric / stage | [extending.md](extending.md) |
| debugging a kill, save or overwrite bug | [subsystems/process-control.md](subsystems/process-control.md), [subsystems/provenance.md](subsystems/provenance.md) |

## How to find a responsibility

| I need to change… | Read |
|---|---|
| Decoding, indexing, pixel formats, frame delivery | [input.md](input.md) |
| Encoder argv, passes, statistics files, colour metadata | [encoding.md](encoding.md) |
| Scene boundaries | [sequences/scene-detection.md](sequences/scene-detection.md) |
| Noise measurement, Photon Noise scaling | [sequences/noise.md](sequences/noise.md) |
| Quantizer search for a quality target | [sequences/target-quality.md](sequences/target-quality.md) |
| Worker count, retries, per-scene artifacts, streaming | [sequences/parallel-encoder.md](sequences/parallel-encoder.md) |
| Muxing the scenes into the output file | [sequences/concatenation.md](sequences/concatenation.md) |
| Final quality report of the muxed output | [sequences/quality-check.md](sequences/quality-check.md) |
| Which metric engine scores a frame | [subsystems/metrics.md](subsystems/metrics.md) |
| VapourSynth filters and plugin wrappers | [subsystems/vapoursynth.md](subsystems/vapoursynth.md) |
| Cancellation, child processes, atomic publishes | [subsystems/process-control.md](subsystems/process-control.md) |
| Reuse of results from a previous run | [subsystems/provenance.md](subsystems/provenance.md) |
| A term ("sequence", "artifact", "probe") | [reference/glossary.md](reference/glossary.md) |

## Contents

```
docs/
├── architecture.md          layers, components, data flow
├── job-model.md             Condor, models vs runtime, Sequence trait, save/resume
├── pipeline.md              stage order, what each stage consumes and produces
├── extending.md             recipes: new stage, encoder, filter, metric
├── input.md                 decoding backends, filters, frames
├── encoding.md              driving encoder executables
├── sequences/
│   ├── scene-detection.md
│   ├── noise.md             detector + scaler
│   ├── target-quality.md    probing (includes Bitrate Optimizer, Speed Scaler)
│   ├── parallel-encoder.md  parallel, zone and serial dispatch
│   ├── concatenation.md
│   └── quality-check.md
├── subsystems/
│   ├── metrics.md
│   ├── vapoursynth.md
│   ├── process-control.md   cancellation, child ownership, output admission
│   └── provenance.md
└── reference/
    ├── module-map.md        every source path → one-line responsibility
    └── glossary.md
```

## Ground rules these docs assume

- `models::*` is data (serialized job state); `core::*` is behaviour (owning
  threads, frames and child processes). See [job-model.md](job-model.md).
- Work is split into independent **sequences**; each declares its own config and
  data slots and is run one at a time.
- Nothing is killed, published or reused without a check: cancellation is
  two-stage, publishes are atomic, and saved results are re-admitted before use.
