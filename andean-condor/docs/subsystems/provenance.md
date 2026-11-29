# Provenance and Saved-Result Admission

Reusing work from a previous run is the default; trusting it is not. A saved
record is *admitted* against the current configuration before it is used.

> Serialization and integrity checks never certify old work.

## Records

```rust
ResultProvenance { revision: u32, context: Value }   // what produced the result
MetricBackend   { engine, version, plugin }          // which implementation scored it
```

- `revision` is `RESULT_REVISION`: bump it when conversion, math or selection
  semantics change, and every older result stops being admissible.
- `context` is a value snapshot of the inputs that produced the result (scene
  range, encoder settings, metric configuration, inputs).
- `MetricBackend` names what actually ran, distinct from what dispatch
  preferred. Plugin backends additionally record plugin id, function,
  arguments and file identity.

Missing fields deserialize as untrusted, not as "current".

## Admission

`provenance::Admission` compares a saved record with the live job:

| Method | Admits |
|---|---|
| `admit_encode` / `admit_encode_for_recovery` | a scene artifact for reuse |
| `admit_target` | a probe history against current encoder + metric config |
| `admit_quality` | a QC pass against reference and final output |
| `admit_selection` | the final quantizer selection |
| `measurement_inputs` | the identity of inputs a measurement will use |

Identity is content-based: SHA-256 of each declared input file, plus recorded
size and frame count for artifacts. Paths alone never qualify.

## Encode artifacts

```rust
EncodeArtifact::Current(identity)   // usable, identity verified
EncodeArtifact::Pending             // no artifact yet
EncodeArtifact::Missing             // recorded artifact is gone
EncodeArtifact::Changed(identity)   // file no longer matches its record
```

`artifact::ensure_unchanged(path, identity)` re-hashes before reuse;
`artifact::validate(path, frames, …)` checks status, non-empty and frame count;
`artifact::protect_existing` refuses to overwrite a file the run does not own.

## Invalidation barrier

Editing scenes or zones withdraws derived results:
`ParallelEncoderData::invalidated = true`. Every later stage calls
`admit_scene(index)` and refuses to run. Clearing the flag is an explicit,
deliberate reset and does not delete physical chunks — the message says so.

## Why it is strict

- Probe history inherited from another encoder is a silent quality bug.
- A muxed file that was replaced since admission is not the file QC measured.
- Metric backends differ numerically, so a score is only comparable with its
  own engine's scores.
- Rounded Photon Noise ISO cannot be inverted, hence explicit baselines in
  [noise scaling](../sequences/noise.md).

## Files

| Path | Responsibility |
|---|---|
| `models/sequence/provenance.rs` | revision, context, backend, admission rules |
| `core/sequence/parallel_encoder/artifact.rs` | artifact validation and preservation |
| `models/sequence/parallel_encoder.rs` | invalidation flag and verification record |
| `models/sequence/target_quality/types.rs` | `QualityPass`, backend fields |
