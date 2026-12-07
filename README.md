# Agent Skills

Reusable [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills) for Claude Code.

## Skills

| Skill | What it does |
|---|---|
| [`mac-migration-assistant`](mac-migration-assistant/SKILL.md) | Scans your Mac, lets you choose what to migrate, captures a verified bundle, and hands over to a new Mac with two coordinating agents. |

## Install

```bash
git clone https://github.com/KaushalDokania/agent-skills.git
cp -R agent-skills/mac-migration-assistant ~/.claude/skills/
```

Then invoke it by name in a session:

```
/mac-migration-assistant
```

## Structure

```
agent-skills/
└── mac-migration-assistant/
    ├── SKILL.md                 # entry point: rules and phases
    └── references/              # loaded on demand
        ├── artifact-spec.md
        ├── message-protocol.md
        ├── prompts.md
        └── sharing.md
```

Each skill keeps `SKILL.md` focused and defers detail to `references/`, so only what the current step
needs is loaded.

## License

MIT — see [LICENSE](LICENSE).
