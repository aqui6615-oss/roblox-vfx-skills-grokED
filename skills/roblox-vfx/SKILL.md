---
name: roblox-vfx
description: Connects an AI agent to the Roblox VFX repository. Use when the user asks for a Roblox VFX ability, the asset catalog, beams, trails, or particle textures.
---

# Roblox VFX

Use the [Roblox VFX repository](https://github.com/aqui6615-oss/roblox-vfx-skills-grokED) on `main` as the source of truth. If this skill and the vault disagree, follow the vault. Never treat this connector as a finished VFX ability.

## Requests

Read [SKILL_PROMPT.md](https://github.com/aqui6615-oss/roblox-vfx-skills-grokED/blob/main/SKILL_PROMPT.md) and the notes in [vault/Rules](https://github.com/aqui6615-oss/roblox-vfx-skills-grokED/tree/main/vault/Rules) before planning or building. Only when the user requests one Roblox ability, ask the eight questions in step 1 and wait for all eight answers. Keep the Player animation separate from the Ability rig.

For catalog and texture questions, consult [vault/Rules/Library.md](https://github.com/aqui6615-oss/roblox-vfx-skills-grokED/blob/main/vault/Rules/Library.md) directly. Choose themes for an ability only after its idea is closed. A folder's existence alone never justifies using it.

## Asset selection

Search only [vault/Library/catalog.csv](https://github.com/aqui6615-oss/roblox-vfx-skills-grokED/blob/main/vault/Library/catalog.csv). Check full paths in both `primary` and `aliases`. Use `rbxassetid://` plus the matching row's `id`. Never invent an ID.

- **Beams and trails** use only `Textures/Beams` or `Flipbooks/Beams`. A match in either column reserves the ID for beams and trails.
- **ParticleEmitters** use the other `Flipbooks` and `Textures` paths. Exclude both Beams paths, even for flipbooks.
- **Meshes** go on `MeshPart.MeshId` in the Ability rig. Never use them as textures.
