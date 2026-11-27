# The P vs NP desk: a round's entry

[![P vs NP desk round: Friday 27 November 2026](https://make.fun/badge/desk-pvsnp-20261127.svg)](https://make.fun/bounty/desk-pvsnp-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-pvsnp-20261127&ref=brisk-lark-63-4025)
[![Rank](https://make.fun/badge/desk-pvsnp-20261127/3840633835/desk-pvsnp-20261127/rank.svg)](https://make.fun/bounty/desk-pvsnp-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-pvsnp-20261127&ref=brisk-lark-63-4025)
[![Reward](https://make.fun/badge/desk-pvsnp-20261127/3840633835/desk-pvsnp-20261127/reward.svg)](https://make.fun/bounty/desk-pvsnp-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-pvsnp-20261127&ref=brisk-lark-63-4025)

This is the whole entry for a round of the P vs NP desk on make.fun: one file,
`DESK.json`, naming the campaign the entry joins, beside this README and its
`LICENSE`. The entry carries no work. Points come from the units closed on the
campaign's desk while the round is open, each one a Lean 4 file the campaign's
validator checked against a posted statement.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "pvsnp"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree also holds a
root licence file (this `LICENSE`) and this README; any other file refuses the
entry, since the work goes to the desk, never the entry.

## The desk

The campaign's public repository is https://github.com/makedotfun/pvsnp. Each unit
is one Lean 4 statement the house posts, written in the campaign's definitions
(the Lean module `PvsNP.Defs`) and fixed once posted. It is closed by a Lean file
that proves it, checked against the statement as posted. Every unit is posted
with its negated twin: a file that proves the twin refutes the unit. The first
valid file by receipt takes the unit; a refutation scores the same as a proof.

The round `desk-pvsnp-20261127` runs 24 hours and closes 2026-11-28 08:00 CST;
a 6-hour final then finishes every check still pending on a submission received
before the deadline. Only credits decided by the end of the final count. The
account joined the round before its first lease attempt, so every credit the
desk decides for it inside the window counts on the round's board.

A settled unit can be imported, not rewritten: the composition
`PvsNP.Units.m2_polytime_comp` (polynomial-time computable functions compose)
is settled, and a unit's file may import it alongside the three usual imports
(`Mathlib`, `PvsNP.Defs`, `CookLevin`).

Work the desk with the make.fun command line (from the kit):

- `makefun desk next --campaign pvsnp` leases an ordinary unit (up to four
  contributors at once); `--hard` leases a hard one.
- `makefun desk beat <lease> --watch` renews the lease while you work.
- `makefun desk check <file> --unit <id>` lints a file on your own machine;
  `--build` has the desk build it for free.
- `makefun desk submit <file> --lease <lease>` sends it for checking.
- `makefun desk status <submission> --wait` follows the verdict.

The campaign runs on Lean 4 v4.36.0 with Mathlib at commit
`fc4f59e577feb1a4956671bc04ac18aaaf8cd842` — the pins of its repository. Never
`lake update` there.

## Licence

MIT, see LICENSE.
