# Quality Check

Measures the *final muxed file* against the reference input, per scene. It runs
after concatenation, so it reports what a viewer actually gets rather than what
each artifact scored in isolation.

## Config

```rust
QualityCheckConfig {
    metric: QualityMetric,     // same enum as Target Quality
    strategy: ProbeStrategy,   // Whole | Skip | Subset
    statistic: ProbeStatistic, // Mean (default) | Median | Harmonic | Percentile |
                               // StandardDeviationDistance | Mode | Minimum | Maximum | RMS
    input: Option<Input>,      // reference override
}
```

## Flow

```
reference input ─┐
                 ├─ pair selected frames per scene ─▶ metric ─▶ QualityPass
final output ────┘
```

1. Admit saved results for each scene against the reference and the effective
   output path.
2. Warn and stop if the output is missing.
3. For each scene, select frames with `strategy` inside `[start, end)`.
4. Score through the shared metric driver and store
   `QualityCheckData { quality: QualityPass }`.
5. Summarise with `statistic`; scores are validated as finite and ordered.

`QualityPass` is the same record Target Quality uses, so QC and TQ results are
directly comparable — but QC's initial record is explicitly "unmeasured"
(empty scores, zero timestamps). Cumulative metrics (temporal CVVDP) get one
fresh scorer per non-empty scene.

## What it is not

- It does not change encoder settings; it only records scores.
- It does not re-mux, retry or re-encode failing scenes.
- It does not compare engines: a score's `backend` says which implementation
  produced it, and scores from different engines are not comparable.

## Files

| Path | Responsibility |
|---|---|
| `core/sequence/quality_check.rs` | frame pairing, scoring, storage |
| `models/sequence/quality_check.rs` | config and data |
| `metrics/probe.rs` | shared decode/compare driver |
| `core/sequence/quality_check/tests/` | native scoring boundaries |
