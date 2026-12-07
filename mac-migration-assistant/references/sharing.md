# Sharing and requirements

## What the user needs

| Requirement | Why |
|---|---|
| Claude Code installed on **both** Macs | the sender agent and the receiver agent |
| Both sessions signed into the **same** Claude.ai account | the artifact and its database are per-account |
| A USB-C / Thunderbolt cable | Migration Assistant carries the bulk of `~` |
| Nothing else | no server, no database, no network link between the two Macs |

## The bootstrap

The new Mac has no Claude Code until someone installs it, and no browser session until someone signs
in. That is why `START-HERE.md` carries the receiver prompt in plaintext — it arrives with the bytes,
over the cable, before any of that exists. The artifact is the shared view that comes online afterwards.

Never make the artifact the only copy of an instruction.

## Migration Assistant is the bulk path

- **Generation-agnostic.** It transfers between Apple silicon Macs in either direction — M1 → M5 and
  M5 → M1 are the same architecture. No Rosetta, no Intel app list. Chip generation is not a variable.
- **Update macOS on both Macs first.** Matching versions are not required, but a source running a
  newer macOS than the destination is the one version edge case. Updating both removes it.
- **It is not a clone.** It migrates accounts, data, apps and settings onto the new Mac's own OS. The
  new Mac keeps its macOS and firmware; system-level installs are not carried. That gap is this
  skill's job.
- **Applications are optional.** Deselecting them and running `brew bundle install` gives a cleaner
  machine; anything outside the Brewfile must be reinstalled by hand.

## Caveats

- Bulk copies can trip data-loss-prevention or endpoint-detection tools. Tell IT before starting, not
  after.
- **The artifact is a shareable link even when it is private.** Treat it as public: rows, ids, generic
  commands, pass/fail. The leak gate is the only thing standing between a "private" page and a
  credential leak — do not skip it and do not override it.
- Never upload `review.html`, `inventory.json`, `CHECKSUMS.txt` or `secrets/MANIFEST.md`. They are
  local artifacts. If the bundle directory sits inside a cloud-synced folder (iCloud, Dropbox,
  OneDrive), move it outside before capture.
- Never hand-copy `/Library`, `/opt/homebrew`, `/usr/local`, or vendor helpers. Under an MDM the
  organisation re-provisions them; on a personal Mac, inventory them and let the user decide.
- The new machine's account short name decides whether path rewriting is a non-issue or half a day.
  Ask before capture, not after.

## Transport

- **Bulk of `~`** → Migration Assistant over a USB-C/Thunderbolt cable. No external drive, no Time
  Machine, and it carries `.git`, `.ssh`, `.env` and Keychain.
- **Everything outside `~`** → the small bundle produced by this skill.
- **The artifact** → the command list and the shared progress view. Never bytes.
