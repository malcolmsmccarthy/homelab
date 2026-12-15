# How changes are made here

AI coding agents, mostly Claude Code, do most of the hands-on work in this lab. These are the rules they work under.
The same rules apply when I make a change myself.

## Before a change

- Read the device's record first (`DEVICE.md`): what it is, what was measured, and when.
- Measure, don't assume. Read the machine's own files and state instead of relying on notes or memory. If something
  can't be verified, say so plainly.
- Prefer an established upstream or community solution to a home-made one, and say so when there isn't one.
- One change at a time. Nothing is changed without my approval.

## Making a config change

1. Back up the file with a timestamp in its name.
2. Check that the text being replaced matches exactly the expected number of times.
3. Show me the diff.
4. Reload only the service that reads that file.

## Limits

- The hypervisor is read-only unless I approve a specific write.
- Nothing is deleted on another machine unless I ask for it.
- Secrets are reported by existence, permissions and non-secret fields only, never by their contents.
- Git history is never rewritten: no force pushes, and no rebasing or amending of pushed commits.

## Records

- Each device has a `DEVICE.md` of measured facts, each with its date. A field nobody has measured says so; it is
  never filled in by guesswork.
- Every change gets one line in that device's `CHANGELOG.md`, written at the time of the change: when (local time and
  UTC), who made it, what changed, and how to undo it.
- Work that spans several devices gets its own project folder.

Blank copies of both files are in [templates/](templates/).
