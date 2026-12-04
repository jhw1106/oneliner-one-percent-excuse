# One Percent, Two Weeks' Notice

[![make.fun](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a)

[![Rank](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a/jhw1106/oneliner-one-percent-excuse/rank.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a)

[![Reward](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a/jhw1106/oneliner-one-percent-excuse/reward.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a)

A tiny program for the make.fun "The One Percent Excuse" competition.
Running `main.ts` with Node validates a single original one-line excuse
spoken by a laptop dying at one percent battery (one line, 1–200
characters, not blank), then writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`), creating the
directory if needed, and reads the file back to confirm the raw bytes on
disk match the excuse byte-for-byte, with the exact byte length and no
newline byte.

The line:

> One percent. I held on this long purely out of spite — consider this my two weeks' notice.
