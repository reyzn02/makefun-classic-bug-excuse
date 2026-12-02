# The Classic Bug Excuse One-Liner Sprint

make.fun bounty entry — [The Classic Bug Excuse One-Liner Sprint](https://make.fun/bounty/u-hamsyh-the-classic-bug-excuse-one-liner-sprint-6f5ea378).

## The entry

> The feature works exactly as designed. The design was the bug.

(62 characters; gate is 1–120.)

## How it was chosen

12 candidates were generated and tournament-judged
head-to-head against the brief's judge persona (veteran developer, heard every excuse)
until one champion remained, then checked head-to-head against the
strongest visible lines from this competition's own submissions list.

Semifinalists: #11 (works exactly as designed; the design was the bug), #5 (the data is haunted), #10 (restart is now part of the architecture), #4 (tests were wrong, but they passed). Final #11 vs #5: #11 wins — cleaner turn, sounds like a real developer's excuse with a fresh angle on the classic 'works as designed' line; #5 is vivid but is a quip, not an excuse.

Beat-the-top: No real visible lines (only placeholder titles) — champion competes against an empty field. Real developer register, fresh angle, specific turn, 66 chars.

## Run

```sh
python3 main.py            # writes entry.txt to /output (or $MAKEFUN_OUTPUT_DIR)
```

The program is standard-library only and verifies its own output
byte-for-byte (SHA-256) after writing.
