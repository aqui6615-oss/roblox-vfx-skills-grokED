# roblox-vfx-skills-grokED

This repository is the public source for one agent skill that creates Roblox VFX abilities. The skill does not contain a finished ability. Rules, the asset catalog, and the procedure stay here on `main`. A visitor installs only the agent skill.

## Install

Install the agent skill from the v1 release. Do not download the vault. The installed skill reads the rules and the catalog from this repository.

1. Open the [v1 release](https://github.com/aqui6615-oss/roblox-vfx-skills-grokED/releases/tag/v1).
2. Download `roblox-vfx.zip`.
3. Unzip it into a folder named `roblox-vfx`. Check that `SKILL.md` is directly inside that folder. Do not rename the folder.
4. Copy the folder into the skills directory your agent loads.
   - **Codex** uses `~/.codex/skills/roblox-vfx/`.
   - **Claude Code** uses `~/.claude/skills/roblox-vfx/`.
   - **A project agent** uses the project's skills directory. Keep the path `roblox-vfx/SKILL.md` inside it.
5. Start a new chat so the agent loads the skill.
6. Ask for one Roblox VFX ability. The skill asks eight questions and waits. v1 does not include an ability.

## What stays in the repository

- [`skills/roblox-vfx/SKILL.md`](skills/roblox-vfx/SKILL.md) is the agent skill. v1 is a packaged copy of that folder.
- [`SKILL_PROMPT.md`](SKILL_PROMPT.md) is the procedure.
- [`vault/`](vault/) holds the [rules](vault/Rules/) and [`catalog.csv`](vault/Library/catalog.csv). It is not part of v1.
- A later finished Roblox ability is a separate release tagged `skill/<slug>`. That is not v1.

## Creating an ability

After the skill is installed, one request creates one ability. The agent asks eight questions only then, waits for all eight answers, and plans every timing before building. The player animation and the ability rig stay separate.

## License

[MIT](LICENSE)
