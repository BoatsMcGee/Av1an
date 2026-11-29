# Encoding

How one encoder executable is driven. Scheduling of many scenes lives in
[sequences/parallel-encoder.md](sequences/parallel-encoder.md).

## Model

```rust
Encoder::SVTAV1 {
    executable: Option<PathBuf>,      // None = stock name on PATH
    pass: EncoderPasses,              // All(n) or Specific(current, total)
    options: HashMap<String, CLIParameter>,
    photon_noise: Option<PhotonNoise>,
    ffmpeg_filter: Option<String>,    // filtergraph applied before the encoder
    append_color_data: bool,          // append clip colour/HDR flags (default true)
}
```

Bases: `AOM`, `RAV1E`, `VPX`, `SVTAV1`, `AVM`, `X264`, `X265`, `VVenC`, `FFmpeg`.
Variants differ only in which optional fields exist (`FFmpeg` has no passes).
Use `EncoderBase` for per-tool knowledge instead of matching on variants:

| `EncoderBase` | Provides |
|---|---|
| `default_parameters()` | stock option set (threads, crf/cq, keyint, scene-cut off…) |
| `pass_parameters(pass, stats_base)` | native two-pass stats flags; no files created |
| `default_passes()` | AOM/VPX 2, everything else 1 |
| `output_extension()` | `ivf`, `264`, `hevc`, `266`, `mkv` |
| `supports_photon_noise()` | AOM, RAV1E, SVTAV1 |

## Building argv

`Encoder::parameters_with_output(pass, output, clip_info, stats_base)` returns
`Vec<String>` and creates nothing. Order: pass flags → colour/HDR flags →
user `options` → output flag. Rules worth knowing:

- User options are applied last and win over generated colour data.
- Intermediate passes write to `NUL`/`/dev/null`; only the final pass writes
  `output`.
- Statistics base defaults to the output path without extension; a caller may
  pass an explicit base (used for probe passes).
- VPX always appends `--ivf` because chunk consumers split IVF.
- FFmpeg's colour flags are emitted as *input* options: FFmpeg re-derives output
  colour from frames, so output-side flags would be no-ops.
- `CLIParameter` renders `--key=value`, `--key value`, `-key`, or a bare flag.

## Running

| Call | Behaviour |
|---|---|
| `encode_with_input` | honours `pass`, owns statistics for multipass |
| `encode_pass_with_input` / `encode_pass_with_stream` | one pass; caller owns `PassStatistics` |
| `validate` | settings checks + `which` resolution; never substitutes a stock binary |

`PassStatistics` owns a private, uniquely named statistics directory under the
output's parent (mode 0700), or wraps a caller-owned base. Clones keep the
directory alive; the last drop removes it.

### Process plumbing

```
frames ──▶ encoder stdin ──▶ child process
                                ├─ stdout ──▶ progress parser / result capture
                                └─ stderr ──▶ error diagnostics
```

- `pipes.rs` spawns reader workers, joins them in a fixed order, and coalesces
  per-pipe failures into `EncoderProcessError` (with `failures: Vec<Error>`).
- `parse/` turns encoder stdout into `EncodeProgress` (frames, passes, fps).
- A nonzero exit is reported only after the pipe workers join, so the captured
  stdout/stderr survives.
- `spool.rs` owns a reusable job-local Y4M file so a pass can be re-fed without
  holding the frames in memory.

## Capabilities and containers

`capability.rs` probes an encoder once per (base, executable) and caches the
answer:

| Query | Question |
|---|---|
| `supports_capability` | does this build support zoning, 0.25-step CRF, …? |
| `container` | what container is the bitstream, and can it be split per scene? |

A missing executable or forced cancellation is an error, not `false`/`None`.

## Colour metadata

`color_data.rs` maps `ClipInfo` to each encoder's native spelling. Unspecified
source values are omitted rather than written as `unknown`, so nothing is
signalled that the source did not signal.

## Photon Noise

`photon_noise.rs` builds `av1-grain` parameters; the hash of the table names the
`.tbl` file written once per job under `{scenes_directory}/Parallel Encoder/`.
`ParallelEncoder::initialize` writes tables and rewrites the encoder options to
reference them.

## Files

| Path | Responsibility |
|---|---|
| `core/encoder/mod.rs` | argv, passes, `PassStatistics`, running a pass |
| `core/encoder/pipes.rs` | stdout/stderr workers, joined error reporting |
| `core/encoder/parse/` | encoder progress parsing |
| `core/encoder/capability.rs` | cached feature/container probes |
| `core/encoder/color_data.rs` | colour and HDR flag translation |
| `core/encoder/spool.rs` | reusable Y4M scratch file |
| `models/encoder/mod.rs` | `Encoder`, `EncoderBase`, `EncoderPasses` |
| `models/encoder/cli_parameter.rs` | parameter rendering |
| `models/encoder/photon_noise.rs` | film-grain settings |
| `models/encoder/settings.rs` | pure settings validation |
