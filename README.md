# hirsel.ai/anim

Deterministic skeletal animation sampling, blending, root motion, keyframe quantization, model-matrix traversal, and skinning for Hirsel.

## Modules

- `anim`: Keyframe tracks (`track`, `clip`, `Step`, `Linear`, `Clamp`, `Loop`), playback sampling (`sample`, `cursor`, `sample_with_cursor`), pose blending (`crossfade`, `additive`), `root_motion`, and `compress` / `payload_bytes` quantization.
- `skeleton`: Parent-first `Skeleton` (`build`, `all`, `subtree`), four-joint SoA `Pose` (`pose`, `set_joint`, `joint`), allocation-free `local_to_model`, `SkinPalette` (`skin_palette`, `skin_matrices`), `write_affine_rows` (48-byte 3×4 GPU rows), and `SmallestThree` rotation packing (`pack_rotation`, `unpack_rotation`).

## Example

```hirsel
pub fn sample_and_pack() -> Result[Bytes, String] {
    let rig = anim.skeleton.build([anim.skeleton.NO_PARENT, 0]) ?=> |_| "bad rig"
    let q = math3d.quat.identity()
    let one = math3d.vec3.one()
    let k0 = anim.Key(
        time_ns: 0,
        value: math3d.Transform(translation: math3d.vec3.zero(), rotation: q, scale: one),
    )
    let k1 = anim.Key(
        time_ns: 1000,
        value: math3d.Transform(
            translation: math3d.vec3.new(2.0, 0.0, 0.0),
            rotation: q,
            scale: one,
        ),
    )
    let track = anim.track(1, [k0, k1], anim.Linear) ?=> |_| "bad track"
    let clip = anim.clip(2, 1000, [take track]) ?=> |_| "bad clip"
    let rest = anim.skeleton.pose(rig)
    let mut pose = anim.skeleton.pose(rig)
    anim.sample(clip, 500, anim.Clamp, rest, mut pose) ?=> |_| "sample failed"
    let mut models: List[math3d.Mat4] = list.filled(2, math3d.mat4.identity())
    anim.skeleton.local_to_model(rig, pose, None, anim.skeleton.all(rig), mut models, 0)
        ?=> |_| "local_to_model failed"
    let mut rows: Bytes = list.filled(96, 0u8)
    anim.skeleton.write_affine_rows(view models, mut rows, 0) ?=> |_| "pack failed"
    Ok(take rows)
}
```

## Verification Laws

Run `hirsel test . --all --frozen` to verify sampling, blending, root motion, quantization bounds, cursor parity, ozz-animation `TransformationFromTo` model matrices, affine-row packing, parent-first rejection, and smallest-three quaternion precision.

## License

MIT. See [LICENSE](LICENSE) and [NOTICES.md](NOTICES.md).
