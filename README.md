# roblox-vfx-skills-grokED

This repository contains a [universal prompt for creating a skill](SKILL_PROMPT.md). A **skill** is one Roblox VFX ability.
The agent skill at [`skills/roblox-vfx/SKILL.md`](skills/roblox-vfx/SKILL.md) connects an AI to this repository.

The [Obsidian vault](vault/Home.md) is the stable base for the rules. It lives at `C:\Games\RobloxStudio\Obsidian\Skills` on Windows and under [`vault/`](vault/) in this repository. The vault stays out of Releases. Each finished skill is a GitHub Release tagged `skill/<slug>`.

## Creating an ability

Use [steps 1–11](SKILL_PROMPT.md#1-close-the-idea) for each new ability. The model asks eight questions only when a user requests an ability. It waits for the answers, then plans every timing in writing before building the effect. The answers and plan belong to that ability and stay out of the universal prompt.

## Publishing the prompt

Use [step 12](SKILL_PROMPT.md#12-update-the-repository-you-already-have) to update this repository. Skip the eight questions and the ability build when publishing.

## License

[MIT License](LICENSE)
