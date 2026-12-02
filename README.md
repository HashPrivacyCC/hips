# Murk Improvement Proposals (MIPs)

Design proposals for Murk Privacy, the privacy layer of Elysium, the Kinetiq L2 for the Hyperliquid ecosystem: a protocol where accounts, payments, swaps, assets and apps are private by default, connected to HyperEVM, Hyperliquid and Monero.

> **STATUS: pre-launch, spec stage.** Every MIP here is a proposal. Nothing described is deployed or audited. A Draft MIP is not a decision. The [protocol spec](https://github.com/MurkPrivacy/protocol-spec) describes the current design, and MIPs are how changes to it are proposed, argued and recorded.

## What a MIP is

A MIP, short for Murk Improvement Proposal, is a short design document that describes one change, explains why, and records the objections. It is modelled on Ethereum Improvement Proposals and Bitcoin Improvement Proposals. Anyone can write one. The full rules are in [MIP-1](mips/mip-0001.md).

## Numbering

Editors assign MIP numbers when a pull request is merged as Draft. Until then, use a placeholder such as `mip-9999.md`. A number is never reused, even if the MIP is withdrawn. The file name is the number padded to four digits, so MIP-7 lives in `mips/mip-0007.md`.

## Front matter

Every MIP starts with this front matter. `scripts/check-frontmatter.sh` enforces it.

| Field | Required | Value |
| --- | --- | --- |
| `mip` | Yes | The MIP number. Must match the file name, so `mip: 2` lives in `mips/mip-0002.md`. |
| `title` | Yes | A short plain title. |
| `author` | Yes | Who wrote it. |
| `status` | Yes | One of the statuses below. |
| `category` | Yes | One of the categories below. |
| `created` | Yes | Date in `YYYY-MM-DD` format. |
| `requires` | No | Comma separated MIP numbers this one depends on, for example `1, 2`. Each must exist. |

## Status lifecycle

| Status | Meaning |
| --- | --- |
| Idea | Discussed informally in an issue. |
| Draft | A pull request is open and the author is working on the text. |
| Review | The author asks for wider review. |
| Last Call | A final review window of at least fourteen days. |
| Final | Accepted. Only corrections and clarifications from here. |
| Withdrawn | The author has withdrawn the proposal. |
| Stagnant | No activity for six months. Can be revived. |

## Categories

| Category | Scope |
| --- | --- |
| Core | Settlement, contracts, bonds, accounts, proofs, privacy mechanisms |
| Networking | Peer to peer communication and data propagation |
| Interface | APIs, SDKs, wallet behaviour, app and token standards |
| Connection | Links to HyperEVM, Hyperliquid and Monero |
| Meta | The MIP process itself |
| Informational | Background and guidelines with no required adoption |

## Index

| MIP | Title | Category | Status |
| --- | --- | --- | --- |
| [1](mips/mip-0001.md) | MIP Purpose and Process | Meta | Final |
| [2](mips/mip-0002.md) | Scoped view keys | Core | Draft |
| [3](mips/mip-0003.md) | Monero swap timelock parameters | Connection | Draft |
| [4](mips/mip-0004.md) | Shielded fee payment | Core | Draft |
| [5](mips/mip-0005.md) | Direct swap corridors for HYPE and Monero | Connection | Draft |
| [6](mips/mip-0006.md) | Optional association sets for shielded withdrawals | Core | Draft |

## Where to discuss

Float an idea in an idea issue first. Once a pull request exists, keep the discussion in that pull request so the history stays in one place. Security problems go through [SECURITY.md](SECURITY.md), never a public thread.

## Checks

Run all five before opening a pull request. CI runs the same scripts.

| Script | What it checks |
| --- | --- |
| `scripts/check-frontmatter.sh` | Required fields, allowed values, number matches file name |
| `scripts/check-sections.sh` | Required sections are present and in order |
| `scripts/check-index.sh` | The index above lists every MIP once, matching its front matter |
| `scripts/check-links.sh` | Relative links resolve |
| `scripts/check-dashes.sh` | No em dashes in Markdown, YAML or shell files |

## How to submit

1. Open an issue with the "MIP idea" template and discuss the idea in public.
2. Copy [mip-template.md](mip-template.md) and fill it in. Keep to plain language and mark undecided points as "to be specified".
3. Run `scripts/check-frontmatter.sh`, `scripts/check-sections.sh`, `scripts/check-index.sh`, `scripts/check-links.sh` and `scripts/check-dashes.sh`.
4. Open a pull request with one MIP. An editor assigns the number.
5. Respond to feedback in the open. The MIP moves through Review and Last Call to Final.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the style guide.

## Related repositories

- [protocol-spec](https://github.com/MurkPrivacy/protocol-spec): the written design of Murk Privacy.
- [xmr-swap-model](https://github.com/MurkPrivacy/xmr-swap-model): a research model of the Monero swap, used by MIP-3.
- [shielded-pool-model](https://github.com/MurkPrivacy/shielded-pool-model): a research model of the shielded pool, used by MIP-6.
- [protocol-spec research notes](https://github.com/MurkPrivacy/protocol-spec/tree/main/research): background for several MIPs, such as MIP-4.

## Security

Security reports go through [SECURITY.md](SECURITY.md). Participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).

## Links

- Website: https://murkprivacy.xyz
- X: https://x.com/MurkPrivacyHL
- GitHub: https://github.com/MurkPrivacy

## License

Proposal text is released under [CC0 1.0](LICENSE). The Murk Privacy name and logo are covered separately in the brand kit.
