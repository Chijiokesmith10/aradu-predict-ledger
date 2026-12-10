# Aradu Predict v4 ledger

Every new v4 pick is committed here **before kickoff**, one file per pick:
`v4/picks/<run date>/<pick id>.json` (fixture, fixture id, league, kickoff UTC, market, selection, odds, bookmaker, stake 1 unit, source).
The commit message carries the fixture id.

## How to check a pick's timing yourself

1. Open the pick's commit (linked from https://aradu-technologies.com/predict/).
2. Note the commit time, then find the push that brought that commit onto `main` in
   https://github.com/Chijiokesmith10/aradu-predict-ledger/activity (GitHub's own server time,
   or `GET https://api.github.com/repos/Chijiokesmith10/aradu-predict-ledger/activity`).
3. Clock = the **later** of the commit time and the push time (commit times are set by the client
   and can be forged; the push time is recorded by GitHub).
4. Compare with `kickoff_utc` in the file: clock before kickoff by 15+ minutes = **PRE**,
   by less than 15 minutes = **PRE<15m**, at or after kickoff = **LATE**.
   A pick with no push record is **unverified** and never counts as PRE.

Files under `v4/test/` are deliberate test commits (for example a pick committed after kickoff
to prove it derives LATE). They are never counted in any record.

v4 picks made from 1 Oct to 10 Dec 2026, before this ledger started, are shown on the site
as "timing not externally verified". The v2 picks in `picks/` (11 to 20 Sep 2026) are the archive.
