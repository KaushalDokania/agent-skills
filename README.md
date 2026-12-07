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

## How to use

**Requirements:** Claude Code on both Macs, both sessions signed into the same Claude.ai account, and
one USB-C / Thunderbolt cable. Nothing else — no server, no database, no network link between the
machines.

### 1. On the old Mac

1. Install the skill (above) and open Claude Code.
2. Run `/mac-migration-assistant`.
3. The agent scans the machine and opens a local `review.html`. Read it.
4. Answer five grouped questions: scope, large items, secrets, Migration Assistant, new account name.
5. The agent captures `~/migration-bundle/` and publishes one Claude.ai artifact.

### 2. Move the bytes

Connect the two Macs with the cable and run **Migration Assistant** on the new Mac. It carries the bulk
of the home directory — including `.git`, `.ssh`, `.env` and Keychain. The bundle covers what it does
not.

### 3. On the new Mac

1. Install Claude Code and sign in to the **same** Claude.ai account.
2. Open `~/migration-bundle/START-HERE.md`. It carries the receiver prompt in plaintext, so it works
   even if the artifact is unreachable.
3. Paste that prompt into Claude Code. The agent follows `runbook.md`, updates the artifact, and
   acknowledges every task from the sender agent.

### 4. Finish

Both agents write their own report from their own audit records. The migration is complete only when
every row is `done` with evidence, or `skipped` with a reason.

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
