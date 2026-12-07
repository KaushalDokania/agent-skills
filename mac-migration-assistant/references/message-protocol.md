# Message protocol and audit

Coordination is only as good as what the other agent can parse. The board is a table, not prose.

## Messages

```
messages/{writer}-{seq} = {
  writer: "origin" | "target",
  seq:    1, 2, 3, …                    // monotonic per writer, never reused
  ts:     "ISO-8601",
  kind:   "info | task | question | answer | ack | resolution | blocker",
  ref:    "row id, or the seq this replies to, or null",
  status: "open | acked | resolved",
  text:   "one or two sentences"
}
```

Rules both agents obey:

- A `task` or `question` is posted with `status: open`.
- The receiver posts an **`ack`** with `ref` = the task's seq **before** starting the work, and sets
  that task to `acked`. No silent work.
- Completion posts a **`resolution`** with `ref` = the task's seq, and sets it to `resolved`.
- Anything that blocks progress posts a **`blocker`** immediately. Blockers are read on the next poll.
- Dedup is by `seq`. A message already seen is never re-relayed.
- Before writing a message, run the leak gate on `text`. A message that would mention a path, repo name
  or credential is rewritten as a reference: `"see r014"`, never the path itself.
- Never paste command output into a message. Reference the row id; the output stays in the bundle.
- The artifact renders this as: `seq · writer · kind · ref · status · time · message`.

## Poll cadence

| Channel | Interval | Why |
|---|---|---|
| `messages` | 2 minutes | carries decisions; keeps an ack loop usable over a coffee break |
| `progress` | 5 minutes | changes maybe twenty times in a two-hour migration |

Using one interval for both forces a choice between a stale conversation and a wasted token budget.

Both pollers are long-lived and read only documents with `seq` greater than their cursor. Neither
re-reads history.

## Audit

Append-only. Never edited, never deleted.

```
audit/{writer}-{seq} = {
  writer, seq, ts, phase, action, command, exit_code, evidence, result: "ok | fail | skip"
}
```

- `origin` audits scan, approval, capture and hash.
- `target` audits every row it executes.
- `evidence` is a result token — `exit:0`, `exit:1`, `hash:match`, `hash:mismatch` — **never raw stdout
  and never the hash value itself**. Full output and full hashes stay in the bundle's audit log, which
  is local and `chmod 700`. Nothing from that log is copied into the artifact.
- **Each agent derives its own report from its own audit entries only.** Neither writes the other's
  report, which is what makes the two reports independent rather than one agent grading both.

Final reports: `audit/origin-report.md` and `audit/target-report.md`.
