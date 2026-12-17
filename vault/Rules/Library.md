# Library

The VFX library is [catalog.csv](../Library/catalog.csv). Search only this file.

## Choosing assets

Search after the idea is closed. The columns are `id`, `primary`, and `aliases`. Both `primary` and `aliases` use `Kind/Theme` paths. An asset matches if the theme appears in either column.

Pick the themes that fit the idea, then assign a few varied IDs to the layers in the plan. A folder's existence or size is no reason to use it. Do not use a whole folder in one skill. If nothing fits, say so.

Use `rbxassetid://` followed by the `id` from the matching row. Never type an ID that is absent from the catalog.

## Asset placement

| Kind | Use |
| --- | --- |
| Flipbooks | Use only `Flipbooks` rows for `ParticleEmitter.Texture`. Vary the flipbooks across layers that emit particles. |
| Textures | Use `Textures` rows for `Beam.Texture` and `Trail.Texture`. |
| Meshes | Use `Meshes` rows for `MeshPart.MeshId` inside the Ability rig. |

Never put a still texture on a `ParticleEmitter`. The `Beams` folder groups textures for beams and trails. Its entries do not count as flipbooks. The folder's existence does not require adding a `Beam`.

The catalog omits flipbook layout, frame rate, and mesh scale. Mark all three as **unconfirmed**. Do not guess them.

## Player and Ability

Skip the eight questions only during setup. When a user requests an ability, ask all eight questions and write down the answers for that ability before building either part. Keep the two parts separate.

### Player

The character animation defines what the body does. Keep emitters off the Player. Add markers named `Windup`, `Hit`, and `Recover` when those moments exist.

### Ability

Use a separate `Model` rig with `Root` as its `PrimaryPart`. `Root` follows the body point chosen for the idea. An `AnimationController` and an `Animator` play the native Roblox animation. Join moving `MeshPart` instances with `Motor6D` joints. Put emitters and beams on attachments on those parts so they move with the animation.

Use the rig animation for internal motion. Do not tween it with a script. Use the same marker names as the Player animation to keep both parts in sync.
