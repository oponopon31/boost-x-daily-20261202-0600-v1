[![rank](https://make.fun/badge/boost-x-daily-20261202-0600/oponopon31/boost-x-daily-20261202-0600-v1/rank.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600)
[![score](https://make.fun/badge/boost-x-daily-20261202-0600/oponopon31/boost-x-daily-20261202-0600-v1/score.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600)
[![reward](https://make.fun/badge/boost-x-daily-20261202-0600/oponopon31/boost-x-daily-20261202-0600-v1/reward.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600)

https://make.fun/bounty/boost-x-daily-20261202-0600

# Boost make.fun's newest posts on X

Entry for the make.fun bounty `boost-x-daily-20261202-0600` ($100, top 50
share it). The entry is up to 4 posts of your own on X, all from one public
account, each a quote of (or a direct reply to) a different one of make.fun's
pool posts on x.com/makefunai — every make.fun post from the floor post
2127530658725556464 on — each carrying make.fun and one of the account's
make.fun play codes in its own words. Score: 2 points per repost/quote + 1
per like, summed over all posts; the top 50 share $100.

## The drafts

`DRAFTS.md` holds the exact text of all 4 posts and the pool post each one
answers. Post each one from one public X account, between the opening
(2026-12-02T06:00:00Z / Wed 2 Dec 2026, 13:00 WIB) and the deadline
(2026-12-03T06:00:00Z / Thu 3 Dec 2026, 13:00 WIB), keep the posts up and
the account public until the results are out, then put the 4 post addresses
in `POSTS.json` and submit. Also like each pool post from the same account
before submitting — the house refuses an entry naming a post whose make.fun
post the account has not liked.

## The program

`main.ts` (Node 22, standard library only) reads `POSTS.json` from the repo
root, checks it is a list of at most 4 X post addresses (x.com or
twitter.com, `/status/<id>`, no duplicates), and writes the checked list
into the grader's output directory. Run it the way the grader does:

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

## The play code

Code 0 for this bounty (fetched live via the API): `makefun-shovel-beacon-flint`.
All 4 drafts carry it. Codes 1–3 also pass; code 0 is used throughout.
