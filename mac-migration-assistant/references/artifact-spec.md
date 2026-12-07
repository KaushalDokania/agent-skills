# Artifact specification

One HTML artifact is the shared view. It carries the receiver prompt, the plan, the message board, the
progress table and both reports. It never carries bytes and never carries a path, hostname, username,
repository name or credential.

## Section order

1. **Receiver prompt** — verbatim, in a copy-to-clipboard block, at the very top. See
   [prompts.md](prompts.md).
2. **Status** — run alias, phase, per-writer heartbeat, derived counts. No stored percentage.
3. **Plan** — what this is, the two machines and their roles, the transport (Migration Assistant over
   USB-C for the bulk of `~`; this bundle for everything outside it), the phases. Then **3.2 Runbook**:
   the ordered commands, mirrored from `runbook.md`.
4. **Message board** — a table, not prose. See [message-protocol.md](message-protocol.md).
5. **Progress table** — `# | Item | Command | Status | Evidence | Owner`.
6. **Reports** — both agents' audit reports, embedded when they exist.
7. **Sender prompt** — verbatim, at the bottom.

## Ownership

One owner per field. `origin` writes the header and the runbook; `target` writes only rows whose
`owner` is `target`. Progress counts are **derived from rows on read**, never stored — that is what
stops two writers flapping a percentage under last-write-wins.

## Shared state

Use the artifact database capability:

```
progress/{row_id}       = { id, owner, writer, status, evidence, seq, updated_at }
messages/{writer}-{seq} = { writer, seq, ts, kind, ref, status, text }
state/header            = { run_id, phase, plan_version, updated_at }   // origin sole writer
heartbeat/{writer}      = { writer, ts }                                // each writer owns its doc
audit/{writer}-{seq}    = { writer, seq, ts, phase, action, command, exit_code, evidence, result }
```

Status values: `pending | done | skipped | failed | unverified`.

## Leak gate — mandatory, before publishing

Render the page, then scan the complete HTML for every one of these. Any hit is a failure:

- `/Users/`, `/home/`, `/opt/homebrew`, `/usr/local`, `/Library/`
- the literal `$USER`, `$HOME`, `hostname`, or any home-directory name
- `://`, `git@`, `ssh://`, or anything resembling a tap, remote or URL
- `arn:aws:`, `AKIA[0-9A-Z]{16}`, `ghp_`, `github_pat_`, `sk-`, `xox[baprs]-`, `Bearer `
- the words `secret`, `password`, `token`, `passphrase`, `private key` inside a value
- any IPv4 address, email address, or cloud account id
- any basename from `source_repo` in `inventory.json`
- any file content copied from the bundle, and any 40- or 64-character hex hash

Strip every hit and re-render. **If the page still fails, do not publish.** Report what was found and
what was removed. Publishing a leak is not undoable by deleting the page later.

Run the same check on every message's `text` before it is written.

## Template

Single column, max-width 900 px, system font stack, sticky status bar, anchor navigation,
colour-coded status pills, `prefers-color-scheme` light and dark, no external dependencies.

Keep the tables machine-parseable — a subagent reads them. Avoid prose where a row would do.
