# Metrics

Scoring an encode against its source. The decode/pair/callback driver is shared;
each metric supplies a scorer and a plane adaptor.

## Driver

`probe::probe_selected_frames` (wrapped by `score_scene_frames`):

1. Open reference and distorted clips; require matching geometry.
2. Seek to or advance through the selected frames in order.
3. Hand each pair to the metric as a `PlaneSet` (a local descriptor, so this
   module never depends on a metric crate's types).
4. Report `(position, score)` through a callback; scores stay ordered prefixes.

`OutputIndexing` tells the driver whether the distorted clip is an encoded
artifact whose frames map 1:1 to the source selection.

## Engines

The same metric name yields different numbers on different implementations, so
the choice is made once and recorded with the score.

| Engine | Runs | Metric coverage |
|---|---|---|
| `Vship` | libvship, GPU, `dlopen` | SSIMULACRA2, Butteraugli, CVVDP |
| `Fmetrics` | fmetrics, CPU | SSIMULACRA2, Butteraugli (finite norm only), CVVDP |
| `VapourSynth` | VS plugin in the existing graph | SSIMULACRA2, Butteraugli, CVVDP, XPSNR |
| `Vmaf` | libvmaf | VMAF |

`metrics::engine(metric, input_is_vapoursynth)` returns the choice; `None` means
"use the VapourSynth branch".

| Input | Order | Reason |
|---|---|---|
| VapourSynth | vship → plugin → fmetrics | graph already exists; a plugin costs only the metric |
| FFMS2 | vship → fmetrics → plugin | building a graph purely to score costs more than scoring |

Constraints worth knowing:

- libvship wins whenever it can run.
- fmetrics ignores a configured `resolution` (scores at source size) and cannot
  compute Butteraugli's default infinity norm — only explicit finite norms route
  to it.
- VMAF has no plugin branch in this crate; its `features` vocabulary is mapped
  to libvmaf models/extractors in `vmaf.rs`.
- Enabled-temporal CVVDP accumulates across frames: one scorer per scene, reset
  history only at actual source gaps. Disabled-temporal resets after each frame.
- `SceneScoringStarted` marks a failure that already reported frame progress, so
  callers do not retry through a plugin and duplicate progress.

Availability (`availability::libraries`) reports what loaded on this machine and
can never fail, which makes it safe to include in any diagnostic or version
report. Prefer `metrics::engine()` over probing availability at a call site.

## Files

| Path | Responsibility |
|---|---|
| `metrics/mod.rs` | `Engine`, selection, scene scoring, temporal handling |
| `metrics/probe.rs` | decode/pair driver, `PlaneSet`, `PlaneSource`, `OutputIndexing` |
| `metrics/availability.rs` | per-library availability report |
| `metrics/vship.rs` | GPU scorer, submit loop, CVVDP history |
| `metrics/fmetrics.rs` | CPU scorer, metric mapping |
| `metrics/vmaf.rs` | libvmaf scorer and legacy feature mapping |
| `../../av-metrics-vship/`, `../../av-metrics-fmetrics/`, `../../av-metrics-vmaf/` | FFI wrappers |
