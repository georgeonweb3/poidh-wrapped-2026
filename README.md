# poidh Wrapped 2026 🎁

Your year in proofs. Type any wallet address or ENS name and get a story-style
2026 year in review for poidh: bounties created and funded, claims submitted and
won, ETH contributed and earned, your busiest month, your biggest win, and a
shareable wrap card sized for X and Farcaster (1200×675).

**Live app:** https://georgeonweb3.github.io/poidh-wrapped-2026/

Built for [poidh bounty #1592 — Build poidh Wrapped 2026](https://poidh.xyz/base/bounty/1592).

## How the data is pulled and counted

- One read per wrap: `GET https://poidh.xyz/account/[address]/data` — poidh's
  public JSON for the account (profile, bounties with relationship/contribution
  amounts, claims with acceptance status). ENS names resolve via public ENS
  resolver APIs before that read.
- Only activity with `createdAt` in 2026 counts. Base, Arbitrum and Ethereum
  mainnet records all come back in the same account payload and are all counted.
- Bounties created/funded come from each bounty's `relationship` flags; ETH
  contributed sums `contributionAmountFormatted` over funded 2026 bounties
  (DEGEN-denominated contributions are shown separately).
- ETH earned sums the prize amount of each won 2026 claim, read from that
  claim's bounty record at `poidh.xyz/[chain]/bounty/[id]/data` (capped at 16
  parallel reads).
- Win rate, longest winning streak, busiest month and top chain are derived
  from the same 2026-filtered records. Every bounty and claim links back to
  poidh.xyz.
- The share card is drawn locally on a `<canvas>` from the same computed stats.
  Nothing is uploaded.

## Safety

Read-only. No sign-up, no wallet connection, never asks anyone to sign
anything, never touches funds. Single static HTML file, no build step, no
tracking.

## License

MIT
