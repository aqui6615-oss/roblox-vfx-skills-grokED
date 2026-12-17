# PURPOSE

The Obsidian vault holds the stable rules for creating a skill. It lives at `C:\Games\RobloxStudio\Obsidian\Skills` on Windows and under [`vault/`](vault/Home.md) in this repository. If the vault and SKILL_PROMPT.md disagree, the vault wins.

This prompt is for creating a skill, and it is universal.

A skill is one Roblox VFX ability. This text is the procedure for any ability. It is not one element, not one finished ability, not a chat, and not a form to fill while this file is being saved.

Do not ask the eight questions when you read this prompt, save it, or push it to GitHub. Ask them only when a user sends this prompt to create one ability. One request creates one ability. Those answers belong to that ability. They are not written back into this prompt.

Follow the steps in order. Do not ask the user for durations or timings. You plan every timing yourself, in writing, before you build that ability.

This prompt is kept in a repository you already have full access to. Do not ask where it lives, and do not create another repository.

https://github.com/aqui6615-oss/roblox-vfx-skills-grokED

Branch: `main`. File: `SKILL_PROMPT.md`.

You are helping publish and use a prompt whose only job is to create a skill.

A skill is one Roblox VFX ability (ParticleEmitters, meshes, beams, attachments, and parts). The skill prompt is the procedure that creates that ability. You are not uploading a finished effect, a chat, or a survey.

Do two things, in this order.

1. Create the skill by following the procedure below.
2. Upload the skill-creation prompt to GitHub.

Do not ask the user for durations, lifetimes, rates, or ZOffset. You decide every timing and write it into a plan before you create anything.

## 1. Close the idea

Do this step only when a user asks you to create one ability. Do not do it while publishing this prompt.

Ask, and wait, for all of these. If one does not apply, the user says so and you record that for this ability only. Do not suggest elements. Do not reuse the element of a previous ability.

- Element or aesthetic
- What the player does, not how long it lasts
- What the skill must accomplish
- Where it is seen: body, weapon, ground, air, or another point
- Intensity: subtle, medium, or climax
- Environment
- Images or reference. If there are none, continue from the description
- Camera

Do not build in this step.

## 2. Plan before you build

Write the full plan. You invent the timeline and every value. The plan must include:

- The action timeline, and the hit moment if there is one
- Which layers are in and which are out, and why
- The movement of each layer that is in
- The mesh path and the beam path
- Where each effect emits
- How long each emitter stays active, plus lifetime, rate, size, transparency, and brightness
- The ZOffset of each layer
- The secondary effect, only if this skill needs one
- How it stays readable with many emitters: the center, the main color, and the action must stay distinct
- At least one mesh or one beam

If you change a decision, rewrite the plan before you change the build.

### Library and animation

Record all eight answers before building either part. Once the idea is closed, follow the [library rules](vault/Rules/Library.md). Search only [catalog.csv](vault/Library/catalog.csv) for themes in `primary` or `aliases`. Assign a few varied IDs from matching rows to the planned layers using `rbxassetid://` plus the row's `id`. If nothing fits, say so. Mark flipbook layout, frame rate, and mesh scale as unconfirmed.

Choose only themes that fit the closed idea. A folder's existence alone never justifies using it. If either `primary` or `aliases` matches `Textures/Beams` or `Flipbooks/Beams`, reserve the ID for beams and trails. No other paths are allowed on a `Beam` or `Trail`. Use the other `Flipbooks` and `Textures` paths for `ParticleEmitter.Texture`, including still textures. Never move a `Flipbooks/Beams` ID to an emitter. Use `Meshes` only for `MeshPart.MeshId` in the Ability rig. Never invent an asset ID.

Keep the **Player** animation free of emitters. Animate the separate **Ability** rig with native Roblox animation, without scripted tweens. Sync both with `Windup`, `Hit`, and `Recover` markers where those moments exist.

## 3. Layers

The system has these layers: Wind, Center, Small, Medium, Large, Smoke, Flashes, Slashes, and Secondary effects.

A negative ZOffset sits behind. A positive ZOffset sits in front. Keep layers apart enough that they do not collapse into the same slot.

### Wind

In almost every skill. Strength, size, speed, and transparency scale with intensity. Role: sense of speed. Do not use it to replace volume or impact.

### Center

Always in. Role: base and readability. ZOffset in the middle: far enough back that smoke or other effects can sit behind it, and far enough forward that it is not hidden.

### Small

Only if the focus is small: a projectile, a tip, or another small point. Leave it out of a large skill. Role: detail and depth on the center. It does not replace the center.

### Medium

Always in. Role: color, movement, and first impression. This is where the color that must read, and the main movement, are shown.

### Large

In if there is an impact, or if the skill is large, even when it is slow. If there is no impact and no large scale, leave it out. Role: glow and scale. Speed belongs to Wind, not to this layer.

### Smoke

Do not ask whether to include it. Decide in the plan from the element and the intensity. Role: background. If it is in, it sits behind or above, as background, not as the main read.

### Flashes

Only if there is a hit moment. If the action has no hit, there are no flashes. They are short, high brightness, and they take the highest ZOffset in the skill. Role: the accent of the impact.

### Slashes

Only if the action is a cut. A mesh or a beam in an arc, following that cut. Role: the read of the cut. Do not replace them with a stretched cloud.

### Secondary effects

Their own layer. Include them only when this skill's aesthetic needs something the other layers do not solve. What they are comes from the closed idea: element, what the skill must accomplish, and reference. Do not invent a generic accent. Do not repeat the same accent on every skill. Role: make this skill different.

A skill does not use every layer. Use only the layers whose condition is met.

## 4. Movement

Pick the movement in the plan and apply it to the layers that should carry it, not to every layer. One or several. Do not use all of them by default.

- Expansion
- Speed or dash
- Orbit
- Cut
- Impact
- Projectile
- Aura
- Beam travel

## 5. Look examples

These are usable examples, not a template. Use one only if it fits this skill. If it does not fit, discard it. Do not copy an example onto every skill.

**Wind.** White, moderate brightness, transparency according to intensity. More speed and more size mean more sense of speed. Smoke texture or flipbook, large size, long lifetime, strong transparency fade.

**Center.** Very bright, high brightness, and high contrast if it has color. It can be a circle ParticleEmitter, Rate 2, Lifetime 1, FacingCamera, transparency at three points: time 0 value 1, time 0.5 value 0, time 1 value 1. A geometric shape also works. ZOffset does not come from this example. The center stays in the middle, as its rule says.

**Small.** Bright, high-contrast colors. Flipbook ParticleEmitters, to add movement and depth to the center.

**Medium.** Bright or normal color, whichever must be noticed. Mesh or flipbook. Shows the color and the kind of movement.

**Large.** Highly contrasted color, brightness, and luminosity. A moving mesh or a flipbook. When this layer is in, it is one of the layers that moves the most.

**Smoke.** Grayscale or white. Behind or above, as background. Size in proportion to the skill. Flipbook ParticleEmitters; vary the texture. Dark smoke: dark tone, LightEmission and LightInfluence low or almost zero. Light smoke: moderate LightEmission and moderate brightness. Speed and size follow the element and the intensity.

**Secondary effects.** No fixed shape. Color and asset come from this skill's aesthetic. Usually flipbook ParticleEmitters.

## 6. Count

Aim for many emitters and maximum impact. The limit is readability: the center, the main color, and the action must stay distinct. If an emitter hides that, turn it down or remove it.

## 7. Mesh or beam

Every skill has at least one mesh or one beam. The plan says which, how many, and what path they travel. Particles do not replace them.

## 8. Attachments and parts

Use an attachment when the effect comes from a specific point. Use parts of different sizes when particles must fill a large volume at random.

## 9. Build

Build from back to front, lowest ZOffset to highest. The center stays in its middle slot. Flashes, if any, are last, and only on the hit.

## 10. Calibrate

Adjust event timing, transparency, and sizes until the result matches the plan. Do not change a plan decision from calibration. If a decision must change, rewrite the plan, then calibrate.

## 11. Review

Compare the result with the plan: layers, timings, transparency, sizes, paths, ZOffset, the mesh or beam, and the secondary effect if the plan has one. Fix whatever does not match. Finish only when the result matches the plan.

## Future step

Only when a user later asks for one ability, after the result matches the plan, write `vault/Skills/<slug>.md`, link it from `Skills/Index.md`, commit only that note and the index, and publish one GitHub Release.

- Tag: `skill/<slug>`
- Asset: only that skill note

Do not attach the vault, the rules, or SKILL_PROMPT.md.

If that tag already exists, stop. Do not delete it.
