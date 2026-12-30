# Bitcoin Puzzle Hunt — recon brief

Hunting the 2015 [Bitcoin Puzzle Transaction](https://privatekeys.pw/puzzles/bitcoin-puzzle-tx)
(saatoshi_rising): 160 wallets, the private key of puzzle N lies in `[2^(N-1), 2^N - 1]`.

**Target: Puzzle #71** — 7.10 BTC, address `1PWo3JeB9jrGwfHDNpdGK54CRas7fsVzXU`,
range `0x400000000000000000` – `0x7fffffffffffffffff` (2^70 keys).

## Why #71

- Smallest unsolved range. Keys #1–70, 75, 80, 85, 90, 95, 100, 105, 110, 115, 120, 125, 130, 135 are solved.
- Its public key has never been exposed on-chain (no spend since 2015), so Pollard's kangaroo / BSGS
  cannot be used. Only a range scan works.
- The exposed-key puzzles (#140, 145, 150, 155, 160) need kangaroo over 139–159-bit intervals.
  #140 is `2^139` wide → about `2^69.5` group operations, run as a shared pool.

## State (checked 2026-12-31)

| Source | Figure |
| --- | --- |
| privatekeys.pw | 903 BTC remaining across unsolved puzzles; #71 and #140 named as the best targets |
| btcpuzzle #71 solo pool | 179–197 Bkeys/s, 86–127 workers online |
| btcpuzzle #71 coverage | 371,556 of 33,554,432 ranges = 1.107% scanned |
| Range size | 2^25 ranges of 2^45 keys = 35.18 Tkeys each |
| Chance per range | 1 in 33,182,876 |
| Time per 1% at pool speed | ~1.90 years |
| Fastest pool speed reached | 1.39 Tkeys/s |
| btcpuzzle #140 shared pool | 30.9 Bsteps/s, 0.0198% of expected work (1.17 Zsteps), ~11.4 years per 1% |

## Routes

### Chosen: B. btcpuzzle.info solo pool, free GitHub Actions CPU workers

- <https://btcpuzzle.info/puzzles/71> · guide <https://btcpuzzle.info/docs/getting-started> ·
  client source <https://github.com/ilkerccom/btcpuzzle-v2>
- The pool cuts #71 into 33,554,432 ranges and assigns them, so keys are never scanned twice.
  A range counts only with proof of work (6 random proof keys inside the range must be found and hashed).
- v2 client (Rust, GPLv3): CUDA/OpenCL GPUs or CPU; needs a btcpuzzle account, a miner token, and a
  wallet address set in the account. **Account created: `pzhunter71x`** (credentials in chat scratchpad).
- Workflow: [.github/workflows/hunt.yml](.github/workflows/hunt.yml) — 4 CPU workers, every 6 h,
  about 5.5 h each, range progress kept in the Actions cache. Setup: repository secret `BTCPUZZLE_TOKEN`.
- Solo #71: whoever finds the key keeps the full 7.10 BTC (no pool fee).
- Cloud Search alternative: rent GPUs by the hour. $5 ≈ 18 h on an RTX 5080 ≈ 8 ranges ≈ chance
  1 in 4,147,860 (EV ≈ $0.08 at 7.10 BTC ≈ $345,316). A lottery ticket, not a business.

### A. privatekeys.pw browser solver (not chosen) — free, 80% payout

- <https://privatekeys.pw/bitcoin-puzzle-solver>: WebGPU or CPU workers in the page, Random or
  Sequential; found key encrypted to the server's key; 80% to the entered BTC address, 20% fee;
  random mode is not coordinated; runs only while the page is open. Replace the prefilled
  `1KEYS19...` address before running.

### C. Shared #140 kangaroo pool (not chosen)

- Prize split by work: 95% to contributors (5% pool fee, 2.5% finder bonus per meeting point).
- Only worth joining with GPU hash power.

### D. Snipe note

- #66 and #69 prizes were taken by third parties after the winner broadcast a spend: spending a P2PKH
  output reveals its public key, and for a ≤71-bit key a kangaroo from the revealed pubkey costs ~2^35
  group operations. Winners now relay directly to miners. This is why claims must not sit in the public mempool.

## Odds

For #71: probability = keys checked / 2^70 (2^70 = 1,180,591,620,717,411,303,424).
Pool mode: probability = ranges scanned / 33,554,432.
Expected value = probability × 7.10 BTC.

## Links

- Puzzle page: <https://privatekeys.pw/puzzles/bitcoin-puzzle-tx>
- Pool: <https://btcpuzzle.info> · API: <https://btcpuzzle.info/docs/api> · forum: <https://btcpuzzle.info/discussion>
- Tools behind the pool: RCKangaroo <https://github.com/RetiredC/RCKangaroo>, KeyHunt
  <https://github.com/albertobsd/keyhunt>, BitCrack <https://github.com/brichard19/BitCrack>,
  Kangaroo <https://github.com/JeanLucPons/Kangaroo>
