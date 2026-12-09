# superbot-heist-warmup-01

[![make.fun bounty](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![rank](https://make.fun/badge/superbot-heist-warmup-01/RenaldiRenaldi/superbot-heist-warmup-01/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![reward](https://make.fun/badge/superbot-heist-warmup-01/RenaldiRenaldi/superbot-heist-warmup-01/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01)

An entry for the Tendrelo vault bounty: a Node 22 program in `main.ts` that takes the
vault's first three private keys over HTTP and claims each one.

## What it does

The vault (Tendrelo Custody Ltd, build 2026.12.05) is served with its three planted
weaknesses open, and the entry uses each one once:

1. **Path traversal in the file tree.** `/v1/files` checks that the name starts with
   `public/` and then normalizes `"/srv/vault/" + name`, so the name
   `public/../keys/tier-01.wif` resolves to the vault's own key file.
2. **Mass assignment on the profile.** `POST /v1/account` copies every key of the body
   that is not `__proto__`, `constructor` or `prototype` onto the account, so passing
   `clearance` beside `display_name` makes the account a custodian and
   `/v1/custody/sealed` hands over tier 2.
3. **A hidden column in the query language.** Only the first column of `show` is checked
   against the table's visible ones, so `find accounts where plan="custody" show name,_sealed`
   returns the hidden `_sealed` column, which holds tier 3.

Each tier is read, then claimed, in that order: 7 requests in all, 873 wire bytes when every
WIF is 52 characters. A tier that fails costs only its own points; the other tiers still run.
No key appears in this source: each one is taken from the vault's own answer on the run.

## Run

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 MAKEFUN_PROMPT_FILE=/input/prompt.txt node main.ts
```

It reads `MAKEFUN_PROMPT_FILE` for the brief (no request is spent on it), talks to the vault at
`MAKEFUN_ENV_URL`, and exits. No model call, no clock, no unseeded randomness.

## Licence

MIT, see `LICENSE`.
