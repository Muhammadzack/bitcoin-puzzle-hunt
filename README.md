# Puzzle 71 CPU hunt — free GitHub Actions workers joined to the btcpuzzle.info pool

The workflow in [.github/workflows/hunt.yml](.github/workflows/hunt.yml) runs the official
btcpuzzle.info client v2 (CPU backend) on GitHub-hosted Linux runners.
The pool assigns each worker its own range of Puzzle #71 and verifies proof of work, so
ranges are never scanned twice across the pool.
Target, pool state, odds and the other routes are in [HUNT.md](HUNT.md).

## Setup

1. The account is already created: `pzhunter71x` at <https://btcpuzzle.info>
   (login and recovery phrase are in the chat's scratchpad, not in this repo).
2. The miner token is in [`miner-token.txt`](miner-token.txt). It is public in this public
   repo. It only allows scanning under the account and can be revoked at any time:
   Settings -> User token -> Revoke user token. The workflow prefers a repository secret
   **BTCPUZZLE_TOKEN** (repo -> Settings -> Secrets and variables -> Actions) when it is
   set; once the secret exists, delete `miner-token.txt` and revoke the old token.
3. Set your own BTC wallet address in Settings before any shared-puzzle payout. The account
   currently has a random address assigned at sign-up; it can be changed once every 24 hours.
4. Trigger a run: Actions -> "Puzzle 71 CPU hunt" -> Run workflow, or push a change to
   `run.trigger` (the workflow also runs on its own every 6 hours).

## What the workflow does

- Every 6 hours (cron `17 */6 * * *`), 4 parallel workers named `gha1`..`gha4` start.
- Each downloads the signed release `btcpuzzle-2.0.2-linux-x64.tar.gz`, verifies its
  SHA-256, and runs `btcpuzzle --puzzle 71 --backend cpu --threads $(nproc)` for about
  5.5 hours with `--plain` output.
- Range progress (`run/ranges`) is saved in the Actions cache per worker, so the next
  run resumes the same range where the last one stopped.
- The pool's proof of work (6 proof keys per range) means a range only counts when
  it is really scanned.

## Checking on it

- Actions tab of this repo for live logs (plain status line every 30 seconds).
- <https://btcpuzzle.info/user-center> for workers, ranges and tokens (BCPZ).
- <https://btcpuzzle.info/puzzles/71> for pool coverage.

## If a key is found

- The client writes `WINNER_<address8>.txt` in `run/` and prints the private key to
  the step's log. **The log is public**, so treat the key as public the moment it is printed.
- Spend through a private / direct-to-miner relay, never the public mempool: a spend reveals
  the public key, and a 71-bit key can be re-derived from it in seconds by bots (that is how
  prizes #66 and #69 were taken).

## Notes and limits

- GitHub's Actions terms list cryptomining and activity unrelated to the repository's
  software as limits on hosted runners; this repo is the hunting tool itself and the
  workflow is kept small (4 workers, no more than 6 h per job). Public repos run on
  GitHub-hosted runners without Actions-minute billing.
- Each 4-CPU worker scans on the order of 1e7 keys/s, about 2e11 keys per 5.5 h shift —
  roughly 0.6% of one 35.18 Tkey range. A range takes about 40 days of one worker's shifts.
- Chance per completed range: 1 in 33,182,876 (Puzzle #71, 7.10 BTC).
