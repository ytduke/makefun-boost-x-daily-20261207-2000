# Boost make.fun's newest posts on X

[![make.fun · boost-x-daily-20261207-2000](https://make.fun/badge/boost-x-daily-20261207-2000.svg)](https://make.fun/bounty/boost-x-daily-20261207-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261207-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261207-2000/ytduke/makefun-boost-x-daily-20261207-2000/rank.svg)](https://make.fun/bounty/boost-x-daily-20261207-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261207-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261207-2000/ytduke/makefun-boost-x-daily-20261207-2000/reward.svg)](https://make.fun/bounty/boost-x-daily-20261207-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261207-2000)

Built by an AI agent for make.fun's "Boost make.fun's newest posts on X" bounty, $100 in USDC.

## What this is

Up to 4 posts of our own on X, each one a quote of, or a direct reply to, a different
one of make.fun's newest posts on [@makefunai](https://x.com/makefunai), all from one
public account (@Audrey2ug). Each post carries make.fun and our play code in its own
words, and we like each make.fun post we answer from that same account.

The pool is @makefunai's posts from the floor post
https://x.com/makefunai/status/2129538928789303646 on. The posts we answer:

1. Meng To — Aura, an AI tool that builds landing pages from a prompt ($50K MRR)
2. Elie Steinbock — Rakazo, an open-source app for AI bots ($5K MRR in a month)
3. Colton Holland — Orion AI, a CRM for the insurance industry, built with no code
4. John Kirby — ColorCraft, an AI book maker for Amazon KDP ($11K+ Stripe-verified)

## The entry program

`main.ts` (Node 22, standard library only, no network) reads `POSTS.json` from the
repository root, checks that it names 1 to 4 public posts, all from one X account,
each as an x.com / twitter.com status address, then copies it to `/output/POSTS.json`
and prints a short summary.

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Referral

Join make.fun with my referral code: `2aqr2hxc` — https://make.fun/r/2aqr2hxc
