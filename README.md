# agent-motion

An agent skill for choosing, designing, implementing and reviewing animation and motion: UI and React, JS tweening and springs, canvas/SVG, 3D on the web or in Blender, programmatic video (Remotion, HyperFrames, Motion Canvas, Manim), product promos, explainers, Lottie and GIF export.

The skill is a single file, [`SKILL.md`](SKILL.md) (written in pt-BR, with standard English technical terms). It contains:

- a **decision matrix** that maps each deliverable to a first-choice tool and its alternatives;
- an **8-step workflow**, from defining the deliverable and intent to deterministic verification;
- **craft rules**: timing table, easing and springs, motion personality, motion layers, choreography and stagger budgets, scene-to-scene continuity in video, performance, determinism and a quick troubleshooting table;
- a **catalog** of the libraries and agent skills it draws on, with links and install notes.

## Usage

The skill follows the [`SKILL.md`](https://agentskills.io) format, so any agent that reads skills can load it.

**Any supported agent (skills CLI)**
```bash
npx skills add prof-ramos/agent-motion
```

**Claude Code**
```bash
git clone https://github.com/prof-ramos/agent-motion.git ~/.claude/skills/agent-motion
```
For a single project, clone into `.claude/skills/agent-motion` instead.

**Codex**
```bash
git clone https://github.com/prof-ramos/agent-motion.git ~/.codex/skills/agent-motion
```

**Cursor**

Copy or clone the folder into `.cursor/skills/agent-motion` in the project (or the skills folder your Cursor version uses), then reference it when asking for animation work.

**Grok Bot**

Save `SKILL.md` as a skill (name `agent-motion`, with its `description`), or point the bot at this repository.

You can also paste the contents of `SKILL.md` into the conversation.

## Sources

The catalog combines open-source animation libraries and agent skills for motion, video and 3D. Each one keeps its own license; see the linked repositories.

## License

[MIT](LICENSE)
