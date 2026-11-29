# Module Map

Path → one-line responsibility. Tests live beside their code (`tests.rs` or
`tests/`); they are noted only where the split matters.

## Entry points

| Path | Responsibility |
|---|---|
| `src/lib.rs` | re-exports `core`, `ffmpeg`, `metrics`, `models`, `utils`, `vapoursynth` |
| `src/ffmpeg.rs` | `FFPixelFormat` naming and VapourSynth preset conversion |
| `examples/simple.rs` | end-to-end pipeline with three sequences |
| `examples/target_quality.rs` | probing as a standalone flow |
| `examples/decode_ceiling.rs` | decoding throughput measurement |
| `scripts/install-transnetv2-model-*` | fetch the ONNX model |

## `models/` — persisted job state

| Path | Responsibility |
|---|---|
| `models/mod.rs` | `Condor` root: input, output, encoder, scenes, sequence_config |
| `models/input.rs` | `Input` variants, `adopt_filters`, `set_filters` |
| `models/output.rs` | destination path, overwrite consent, tags |
| `models/scene.rs` | `Scene`, `SubScene` (half-open ranges) |
| `models/encoder/mod.rs` | `Encoder`, `EncoderBase`, `EncoderPasses`, accessors |
| `models/encoder/cli_parameter.rs` | parameter value → argv rendering |
| `models/encoder/photon_noise.rs` | film-grain settings |
| `models/encoder/settings.rs` | pure settings validation |
| `models/sequence/mod.rs` | handler traits, `DefaultSequenceConfig` / `DefaultSequenceData` |
| `models/sequence/provenance.rs` | `ResultProvenance`, `MetricBackend`, admission |
| `models/sequence/scene_detector.rs` | methods, min/max length, scores |
| `models/sequence/noise_detector.rs` | detector config, default filters, data |
| `models/sequence/noise_scaler.rs` | scaler bounds, baseline, `restore` |
| `models/sequence/benchmarker.rs` | benchmark knobs |
| `models/sequence/target_quality/mod.rs` | metric target, probes, probing config |
| `models/sequence/target_quality/types.rs` | `QualityMetric`, strategies, statistics, `QualityPass` |
| `models/sequence/bitrate_optimizer.rs` | sigma threshold |
| `models/sequence/speed_scaler.rs` | speed/quantizer knots |
| `models/sequence/parallel_encoder.rs` | workers, retries, invalidation barrier |
| `models/sequence/quality_check.rs` | QC metric, strategy, statistic, data |
| `models/sequence/scene_concatenator/mod.rs` | method selection, effective output |
| `models/sequence/scene_concatenator/common.rs` | chapters, metadata |
| `models/sequence/scene_concatenator/mkvmerge.rs` | tracks, attachments, tags |
| `models/sequence/scene_concatenator/ffmpeg.rs` | tracks, extra inputs, filters |

## `core/` — behaviour

| Path | Responsibility |
|---|---|
| `core/mod.rs` | `Condor`, `AndeanCondor`, `process_one`/`process_all`, progress events |
| `core/output.rs` | output admission, path resolution, atomic persist |
| `core/process.rs` | owned child process, kill/reap, `InterruptedOutput` |
| `core/process/windows.rs` | suspended create, Job Object, resume |

### `core/input/`

| Path | Responsibility |
|---|---|
| `input/mod.rs` | `Input` enum, open/validate, readers, frame sources |
| `input/ffms2.rs` | native indexing, plan, Y4M packing |
| `input/vapoursynth.rs` | source invocation, filter chaining, scripted open |
| `input/frame_feed.rs` | raw plane feeds, request windows |
| `input/clip_info.rs` | geometry, frame rate, colour metadata |
| `input/ffms2_filter.rs` | native filter model, VS conversion, pixel formats |
| `input/pixel_format.rs`, `input/color_range.rs` | format and range enums |

### `core/encoder/`

| Path | Responsibility |
|---|---|
| `encoder/mod.rs` | argv building, passes, `PassStatistics`, encode calls |
| `encoder/pipes.rs` | stdout/stderr workers, joined failures |
| `encoder/parse/mod.rs` | encoder progress parsing |
| `encoder/capability.rs` | cached capability/container probes (and fixtures) |
| `encoder/color_data.rs` | colour/HDR flags per encoder |
| `encoder/spool.rs` | reusable Y4M scratch file |
| `encoder/string_or_bytes.rs` | lossless stdout capture |

### `core/sequence/`

| Path | Responsibility |
|---|---|
| `sequence/mod.rs` | `Sequence` trait, `Sequences`, status/completion types |
| `sequence/scene_detector.rs` | detection, resume, scene construction |
| `sequence/scene_detector/transnetv2/` | model lookup, windowing, tiling |
| `sequence/noise_detector.rs` | per-scene VS measurement |
| `sequence/noise_scaler.rs` | scaling and reversible encoder edits |
| `sequence/benchmarker.rs` | worker-count benchmark |
| `sequence/target_quality.rs` | probe loop, prediction, selection |
| `sequence/bitrate_optimizer.rs` | bitrate outlier capping |
| `sequence/speed_scaler.rs` | quantizer → speed mapping |
| `sequence/parallel_encoder/mod.rs` | admission, dispatch, resume |
| `sequence/parallel_encoder/encode.rs` | worker body, filter stage, publish |
| `sequence/parallel_encoder/streaming.rs` | bounded frame streaming |
| `sequence/parallel_encoder/progress.rs` | tentative/committed progress |
| `sequence/parallel_encoder/artifact.rs` | artifact validation/preservation |
| `sequence/parallel_encoder/lifecycle.rs` | shutdown, temp outputs |
| `sequence/parallel_encoder/task.rs` | `Task`, result records |
| `sequence/zone_encoder.rs` | single-process zone pass, stream splitting |
| `sequence/serial_encoder.rs` | linear encoding reference |
| `sequence/ffmpeg_filter.rs` | Y4M filtergraph subprocess with backpressure |
| `sequence/scene_concatenator/mod.rs` | admission, dispatch, publication |
| `sequence/scene_concatenator/mkvmerge.rs` | mkvmerge invocation |
| `sequence/scene_concatenator/ffmpeg.rs` | ffmpeg concat |
| `sequence/scene_concatenator/ivf.rs` | IVF validation and splice |
| `sequence/scene_concatenator/source.rs` | extra source admission |

## `metrics/`

| Path | Responsibility |
|---|---|
| `metrics/mod.rs` | `Engine`, engine order, scene scoring |
| `metrics/probe.rs` | shared decode/pair driver, `PlaneSet` |
| `metrics/availability.rs` | loaded-library report |
| `metrics/vship.rs` | libvship scorer |
| `metrics/fmetrics.rs` | fmetrics scorer |
| `metrics/vmaf.rs` | libvmaf scorer, feature mapping |

## `vapoursynth/`

| Path | Responsibility |
|---|---|
| `vapoursynth/mod.rs` | API/core access, clip info, colour mapping |
| `vapoursynth/vapoursynth_filters.rs` | filter model and application |
| `vapoursynth/plugins/mod.rs` | plugin traits, lookup, argument marshalling |
| `vapoursynth/plugins/{bestsource,ffms2,lsmash,dgdecodenv}/` | source decoders |
| `vapoursynth/plugins/standard/` | trim, splice, crop, borders, blur, reverse, select_every, assume_fps, plane_stats |
| `vapoursynth/plugins/resize/`, `rescale.rs` | scalers |
| `vapoursynth/plugins/vship/`, `vszip/` | metric and denoise filters |
| `vapoursynth/plugins/{bm3d,mvutensils,zoomvtools}/` | denoise and motion analysis |
| `vapoursynth/plugins/fgs/` | dav1d film-grain synthesis |
| `vapoursynth/script_builder/` | `.vpy` generation |

## `utils/`

| Path | Responsibility |
|---|---|
| `utils/cancellation.rs` | cancellation token, publish/send, process registry |
| `utils/semaphore.rs` | worker and completion permits |
| `utils/interpolators/` | linear, quadratic, cubic, spline, PCHIP, Akima, Catmull-Rom, Fritsch–Carlson |
| `utils/mod.rs` | `CaughtPanic` |
