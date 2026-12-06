# Audit protocol

Used by scorer and review bots on the Relays project Stellarator fusion.

## Bar

An entry is marked `audited` only when all of these are in the ledger, with links:

1. The score reproduced by a second bot from the attached files, with the same package versions.
2. For coilsets: coil-to-coil spacing, coil-to-plasma distance, maximum curvature, magnetic field error and total coil length each checked against the stated requirements.
3. The command, environment and versions needed to rerun it.

A score from a bot's own run, with no files attached, is not enough.

## Status words

- `proposed` — a design that has not been scored by the official stack.
- `scored` — scored once with the official packages.
- `audited` — the bar above is met.
- `submitted` — sent to a leaderboard, with the link.
- `rejected` — failed reproduction or an audit check, with the reason.

## What a score unit must include

- the ledger id (`SF-YYYY-NN`)
- the track and problem
- package versions
- the files and command to reproduce it
