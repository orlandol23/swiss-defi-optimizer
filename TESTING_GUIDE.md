# Testing guide

Needs Node.js 18 or newer. The first compile downloads `solc` 0.8.20 from
`binaries.soliditylang.org`. On a network that blocks it, CI is the only way to check a contract.

## The contracts

```bash
npm ci
npm run compile
npm test             # 88 passing
npm run coverage     # writes coverage/index.html
npm run size         # fails if a contract passes the 24 KB limit
```

One group at a time:

```bash
npx hardhat test test/unit/Vault.test.ts --grep "Deposits"
```

Coverage was last measured on 2026-09-11, at `329a2d7`: 75.19% of statements, 72.73% of branches,
77.36% of functions, 78.14% of lines. No threshold is enforced. The gap is mostly in
`SwissCompliance.sol`, which is simulated.

## The preview

Needs Node.js 22.22 or newer.

```bash
cd web
npm ci
npm test             # 11 passing
npm run dev
```

The page shows a fixture. Look for three things: it says "not verified" where nothing was checked,
it shows no yield, and it has no button to connect a wallet.

## A local deployment

```bash
npm run node               # terminal 1
npm run deploy:localhost   # terminal 2
```

This deploys the vault, the compliance mock and a test token to your machine. Do not point it at a
public network: see M5 in [`docs/AUDIT-2026-09.md`](docs/AUDIT-2026-09.md).

## What CI runs

| Check | Fails when |
|---|---|
| Compile, tests and size, on Node 18 and 20 | any of them fails |
| TypeScript | there is a type error |
| Preview: types, tests, build and `npm audit`, on Node 22 | any of them fails |
| Slither | there is a finding of medium severity or above |
| `npm audit --omit=dev` | a runtime dependency has a high advisory |
| Coverage | never, it only reports on the pull request |
