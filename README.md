# Swiss DeFi Yield Optimizer 🇨🇭

> An ERC-4626 vault in Solidity, written as a study: the accounting is real and tested, the yield is not. Hardhat + TypeScript, with a static React preview of the vault's state.

[![CI](https://github.com/orlandol23/swiss-defi-optimizer/actions/workflows/ci.yml/badge.svg)](https://github.com/orlandol23/swiss-defi-optimizer/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Solidity](https://img.shields.io/badge/Solidity-^0.8.20-blue)](https://soliditylang.org/)
[![Hardhat](https://img.shields.io/badge/Built%20with-Hardhat-yellow)](https://hardhat.org/)

> **Closed, December 2026.** The name promises more than the code does: nothing here optimises a
> yield, and nothing here is Swiss compliance. It is kept for the vault, its tests and the bugs
> they pinned. No contract is deployed, nothing is audited, and it is not for real funds.

## What is real and what is simulated

| Part | State | What that means |
|---|---|---|
| `Vault.sol` deposits, withdrawals, shares, limits | **Real** | An ERC-4626 vault over a 6-decimal asset, on OpenZeppelin 5.4. The [conformance rules](docs/ERC4626-CONFORMANCE.md) came from two real bugs, and tests hold them |
| Reentrancy protection | **Real** | `ReenteringStrategy` performs the attack, so the test fails without the guard |
| Moving funds to a strategy and back | **Real, trusting** | The vault checks what it receives, but assumes the rest is still there. A strategy that loses money makes every share price too high |
| `harvest()` | **Placeholder** | Records a timestamp and reports zero profit. No yield exists anywhere in this repository |
| `SwissCompliance.sol` | **Simulated** | Example tax bands and an allowlist. The vault never calls it. Not tax advice, not KYC, and no relation to FINMA |
| `PriceConverter.sol` | **Real code, test feeds** | Reads a Chainlink-style CHF/USD feed. Only `SwissCompliance` uses it, only against mocks here |
| [`web/`](https://swiss-defi-optimizer.vercel.app) | **Static preview** | One page, hosted on Vercel, that shows what is known and marks the rest as not verified. No wallet, no RPC, no transaction |
| Strategies, live protocols, contract deployment | **Do not exist** | `IStrategy` is an interface, `deployments/` is empty |

## Contracts

- **`Vault.sol`** — ERC-4626 vault over USDC, with strategy management and *emergency shutdown*.
- **`SwissCompliance.sol`** — *mock* module of Swiss tax rules (demonstration). **Standalone: the vault does not call it.**
- **`PriceConverter.sol`** — CHF/USD conversion through a Chainlink-style feed.
- **`interfaces/IStrategy.sol`**, **`interfaces/AggregatorV3Interface.sol`** — interfaces.
- **`mocks/`** — a test ERC-20, a test price feed, a harness for the library and the strategy that attacks the vault.

## Architecture

Two contracts that do not know about each other:

```
Vault.sol (ERC-4626) ──► IStrategy (interface, no implementation outside mocks)

SwissCompliance.sol (mock) ──► PriceConverter.sol ──► AggregatorV3Interface (a price feed)
```

`web/` reads neither. It renders a fixture committed in `web/src/data/`.

## Compliance (mock)

- **Income tax** on DeFi yield: 0–40%
- **Wealth tax:** 0.1–1%
- **Reporting:** multi-currency CHF/USD conversion via Chainlink
- **KYC/AML:** simulated checks

> ⚠️ This module is a **simplified mock** for demonstration purposes. It is not tax advice, and it is
> not a FINMA approval, licence or endorsement.

> ⚠️ **Not wired into the vault.** `SwissCompliance` is a standalone contract. `Vault.sol` never
> calls it, and no deposit or withdrawal is gated on compliance — the deploy script simply deploys
> the two side by side. Treat it as an isolated study piece, not as a compliance layer the vault
> enforces. `isCompliant()` reads the owner-managed `isAllowlisted` allowlist, which is a stand-in
> for KYC, not KYC.

## Tech Stack

- **Solidity:** ^0.8.20
- **Framework:** Hardhat + TypeScript
- **Libraries:** OpenZeppelin Contracts **v5.4.0** (ERC-4626, Ownable, ReentrancyGuard, SafeERC20) — the last 5.x release that still compiles under Solidity 0.8.20; 5.5.0 onwards requires ^0.8.24. Chainlink price feeds are the oracle design, but the only Chainlink code here is `AggregatorV3Interface`, vendored in `contracts/interfaces/` — the `@chainlink/contracts` package is not a dependency.
- **Tests:** Hardhat Toolbox (Chai + matchers), `solidity-coverage`, `hardhat-gas-reporter`
- **Typings:** TypeChain (contract typings for the tests/scripts)

## Installation

Prerequisites: Node.js >= 18.

```bash
npm install
cp .env.example .env        # edit the keys (optional for running the local tests)
```

## Usage

```bash
npm run compile      # compile the contracts
npm test             # unit tests (Hardhat)
npm run coverage     # coverage report
npm run gas-report   # gas report
```

### Deploy

```bash
npm run deploy:localhost   # local Hardhat network
npm run deploy:sepolia     # Sepolia testnet (requires .env)
```

### Preview

```bash
cd web               # needs Node.js 22.22 or newer
npm ci
npm run dev          # the static page
npm test             # 11 tests: it never invents a number it does not have
```

## Testing

88 Hardhat tests: the vault's lifecycle, ERC-4626 conformance, access control, shutdown and
reentrancy, plus the price library and the compliance mock. How to run them, and the measured
coverage: [`TESTING_GUIDE.md`](TESTING_GUIDE.md).

## Security

Mechanisms actually implemented in the contracts:

- **ReentrancyGuard** on state-changing functions
- **Ownable** for administrative functions
- **SafeERC20** on token transfers
- **Input validation** and **emergency shutdown** (circuit breaker) in the vault

> ⚠️ **Not audited.** Portfolio/demonstration project. Do not use with real funds.

## Project Structure

```
swiss-defi-optimizer/
├── contracts/
│   ├── core/              # Vault.sol (ERC-4626)
│   ├── compliance/        # SwissCompliance.sol (mock)
│   ├── libraries/         # PriceConverter.sol (Chainlink)
│   ├── interfaces/        # IStrategy, AggregatorV3Interface
│   └── mocks/             # test token, test feed, attacking strategy
├── test/
│   └── unit/              # Vault.test.ts, SwissCompliance.test.ts
├── web/                   # static preview (React + Vite), no chain access
├── scripts/
│   ├── deploy.ts          # deployment script
│   └── verify.ts          # Etherscan verification
├── deployments/           # deployment addresses (empty — nothing deployed yet)
└── docs/
    ├── ERC4626-CONFORMANCE.md   # the standard's rules, the two bugs, the tests that pin them
    ├── AUDIT-2026-09.md         # 16 findings from a self-review, with the status of each
    ├── ui/                      # the decision behind the preview, and screenshots
    └── proposals/               # archived product proposals — NOT descriptions of this repo
```

Documentation worth reading, in order: this README for scope,
[`docs/ERC4626-CONFORMANCE.md`](docs/ERC4626-CONFORMANCE.md) for the rules the vault
has to hold to, and [`docs/AUDIT-2026-09.md`](docs/AUDIT-2026-09.md) for what is still wrong.

`docs/proposals/` holds an earlier product vision (a multi-chain dashboard with wallets)
that was never built and is **not** the scope of this repository.
It is kept for history, in a folder named so it cannot be mistaken for
documentation of the code.

## Known limitations

Things the contracts do today that the names alone do not tell you.

- **The owner can take everything.** `setStrategy` and `allocateToStrategy` move 100% of the assets
  to any contract the owner picks, in two transactions, with no delay. `totalAssets()` keeps
  reporting the old value afterwards.
- **A strategy that stops answering cannot be replaced.** `setStrategy` drains the old one first, so
  if that call reverts, so does the switch.
- **`harvest()` is a placeholder.** It enforces the one-hour delay, updates
  `lastHarvest` and emits `Harvest(0, ...)`. It never calls the strategy —
  `IStrategy` declares only `withdraw` — moves no assets and realises no yield.
  The event is a timestamp, not a profit report.
- **`totalAllocated` is never reconciled against the strategy's real balance.**
  The vault tracks what it sent out and assumes it is all still there:
  `totalAssets()` is the vault's own balance plus `totalAllocated`, and nothing
  reads the strategy back. So a strategy that loses funds makes `totalAssets()`
  overstate — every share price derived from it is then too high — and
  `_withdrawFromStrategy` reverts with `InsufficientBalance` once the shortfall
  is reached, which means `maxWithdraw`/`maxRedeem` can advertise more than the
  vault can actually deliver. Loss accounting — reconciling against a
  `strategy.balanceOf()` (which `IStrategy` would have to expose) or a reported
  loss path — is future work.
- **No `_decimalsOffset()` override.** First-depositor inflation protection is
  whatever OpenZeppelin's default virtual offset of 0 gives, which is thin for
  a 6-decimal asset like USDC. Raising the offset is the usual mitigation, but
  it changes share maths for every depositor, so it is left as an open decision
  rather than made quietly.

## If it were ever reopened

None of this is planned. In order, because each step is worthless without the one before:

1. Read the strategy's real balance back and account for a loss.
2. Bound `maxWithdraw` and `maxRedeem` by what the vault can actually deliver.
3. Invariant tests: no random sequence of calls may break the share accounting.
4. Two-step ownership and a way to detach a dead strategy.

Until all four exist, a testnet deployment would prove nothing.

## License

MIT — see [LICENSE](LICENSE).

## Disclaimer

**Project for educational and portfolio purposes.** This is NOT financial, legal or tax advice.
**Not audited** — do not use with real funds.
