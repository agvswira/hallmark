<div align="center">

<img src="web/public/favicon.svg" alt="" width="88" height="88">

# Hallmark

**Proof that the contract on QoreChain is the code in your repo.**

Source verification and a post-quantum report for contracts on `qorechain-diana`.

[![Built on QoreChain](https://build.qorechain.io/badge/hallmark.svg)](https://build.qorechain.io/p/hallmark)
[![Hallmark](https://hallmark-jade.vercel.app/api/badge?address=0xa901ee7138266abc456c8d717fa94b043078b8c4)](https://hallmark-jade.vercel.app/c/0xa901ee7138266abc456c8d717fa94b043078b8c4)
[![npm](https://img.shields.io/npm/v/@agvswira/hallmark?label=npx%20%40agvswira%2Fhallmark)](https://www.npmjs.com/package/@agvswira/hallmark)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![CI: tests and ai:verify](https://github.com/agvswira/hallmark/actions/workflows/ci.yml/badge.svg)](https://github.com/agvswira/hallmark/actions/workflows/ci.yml)

[**Live app**](https://hallmark-jade.vercel.app) · [**Demo video**](https://youtu.be/bQ6GsjzvASY) · [**Try it with QoreX**](https://hallmark-jade.vercel.app/try) · [**5-Min Judge Walkthrough**](JUDGES.md) · [CLI](packages/cli/README.md) · [CBOM](docs/cbom.json) · [How the AI was used](AI_USAGE.md)

Built for [Build Before Q-Day](https://build.qorechain.io), Quantum Pass category.

</div>

> [!NOTE]
> The second badge above is Hallmark's own: the registry contract, verified by Hallmark and recorded in itself.

## Why

QoreChain's explorer has no source verification and no Etherscan-compatible API. Nobody can prove
that a contract deployed on diana was built from the code in a GitHub repository, and the Solidity PQC
features (`pqcVerify`, `pqcKeyStatus`) are checked by reading repositories by hand.

Hallmark makes that check automatic, public and reproducible:

- **Match.** Recompiles your build with the official solc release at the exact version and settings,
  and compares it with the bytecode on chain.
- **Record.** Writes the result to `HallmarkRegistry` on diana. The registry reads the contract's code
  hash itself, so a record can only describe code that is really deployed.
- **Report.** Shows whether the deployed code calls `pqcVerify` (0x…0a01) or `pqcKeyStatus` (0x…0a02),
  and from which functions.
- **Claim.** The deployer links the contract to a repository with QoreX. The registry accepts the
  claim only from the recorded deployer's account, and only if that account has a registered ML-DSA-87
  key, checked on chain through `pqcKeyStatus`. Whether the key has a proof of possession is recorded
  with the claim and shown on the page; it is not required (see Trust and security).
- **Recheck.** Anyone can rerun a verification on their own machine with one command, so nobody has to
  trust the Hallmark server.

## How it works

```mermaid
flowchart LR
    A["Your build<br/>(Foundry or Hardhat build-info)"] --> B["Hallmark verifier<br/>solc recompile + bytecode match"]
    C["Deployed code<br/>on qorechain-diana"] --> B
    B -->|"full / partial match<br/>+ PQC flags"| D[("HallmarkRegistry<br/>on chain")]
    D --> E["Public page + README badge"]
    F["Deployer, with QoreX"] -->|"claim (ML-DSA-87 key<br/>checked via pqcKeyStatus)"| D
    G["Anyone"] -->|"npx @agvswira/hallmark check"| D
```

**Full match:** the bytecode and the metadata hash match, which proves the exact sources, settings and
compiler. **Partial match:** the executable code matches but the metadata differs, so the sources,
settings and compiler version are not proven; the page says so. A full record is never replaced by a
partial one, and a record shows when the code at the address changes.

## Quick start

**Try it in a minute, with your QoreX wallet.** Open the [Try it](https://hallmark-jade.vercel.app/try)
page: deploy a small PQ-guarded sample, verify it, and claim it. Every step is a real transaction on diana.

**Verify your own contract.** Build with build-info, deploy, then upload the build-info with the address
and deployment transaction on the [Verify](https://hallmark-jade.vercel.app/verify) page:

```sh
forge build --build-info          # writes out/build-info/*.json
```

Or submit it from the terminal:

```sh
npx @agvswira/hallmark verify --address 0x… --tx 0x… --build-info out/build-info/<file>.json
```

**Check any record yourself.** Node 20 or later, no install:

```sh
npx @agvswira/hallmark check 0xa901ee7138266abc456c8d717fa94b043078b8c4
```

It downloads the matching solc release (checked by SHA-256), recompiles on your machine and compares
six facts with the on-chain record. Exit code 0 means confirmed. See the [CLI README](packages/cli/README.md).

**Add the badge to your README.** Every record page gives you the Markdown:

```md
[![Hallmark](https://hallmark-jade.vercel.app/api/badge?address=0xYOUR_CONTRACT)](https://hallmark-jade.vercel.app/c/0xYOUR_CONTRACT)
```

## Trust and security

- **The verdict is reproducible.** The server compares; the [CLI](packages/cli/README.md) lets anyone
  rerun the comparison locally against the same on-chain record.
- **The registry trusts one verifier account** to record results. That account can only spend through
  EVM windows scoped to `HallmarkRegistry` (`allowedTargets`), so a leaked server key could not move its
  funds through the EVM; a transfer outside the scope was refused on diana.
- **Red-teamed.** An AI red-team run tried 14 attacks: edited sources, missing metadata, another compiler,
  fake PQC verifiers, non-call / jump-target PQC constants, proxies, stored-source poisoning, link and terminal injection, gas drain. The gaps
  it found are fixed with regression tests. See [docs/ai/redteam.md](docs/ai/redteam.md).
- **Proxies are flagged.** An upgradeable proxy's hallmark covers the proxy, not the code it delegates
  to; the page, the badge and the CLI say so and show the live implementation.
- **What a claim proves.** A claim is an EVM transaction from the deployer's account, checked against
  the recorded deployer and `pqcKeyStatus`; it is not an ML-DSA-87 signature over the claim. Sending
  it needs an open EVM window, and opening one needs the account's hybrid (secp256k1 + ML-DSA-87)
  signature, but while a window is open the classical key alone can send the claim. Proof of possession
  is recorded, not required. A claim signed with `pqcVerify` would be stronger; it would need a new
  registry, so it is listed as future work rather than redeployed during the fest.
- **No model in the verification path.** Results are deterministic.

Testnet only. See [Limits](AI_USAGE.md#limits) for what is not covered.

## Live on qorechain-diana

| | |
|---|---|
| `HallmarkRegistry` | [`0xa901ee7138266abc456c8d717fa94b043078b8c4`](https://explore.qore.network/address/0xa901ee7138266abc456c8d717fa94b043078b8c4), deployed in `0x16edaac4…92e7` (block 10446802) |
| First hallmark: the registry itself | Full match, `pqcKeyStatus`; [record page](https://hallmark-jade.vercel.app/c/0xa901ee7138266abc456c8d717fa94b043078b8c4) |
| First claim with a real QoreX wallet | [`QuantumGuestbook` sample](https://hallmark-jade.vercel.app/c/0xf5340e357e16da6b9ded7ad9c86148df2ec5f992): deploy `0xbeed8439…a970`, record `0xd944c3ea…1c6e`, claim `0x2ff0b2be…65aa` |
| Records on chain (11 on 2 Dec) | 2 Hallmark (the registry and the sample); 8 [`Attenua`](https://github.com/agvswira/attenua) (also built by the owner): its current v1.2 contracts, including [`AttenuaVault` v1.2](https://hallmark-jade.vercel.app/c/0x19b54f37b06e0c08aa733542b9d145d0d0446113) (`pqcVerify` + `pqcKeyStatus`), and the 4 earlier v1.1 contracts; 1 from another team: [QorePay](https://hallmark-jade.vercel.app/c/0x3c9d8e79464e83c84abff84666e76acf02b020be) (`0x3C9d8E79…20bE`, full match, `pqcVerify` + `pqcKeyStatus`, recorded 1 Dec, not claimed) |
| Verifier account (server) | `qor1vjvnfsgzyhw768g45k0yxgsmzanmsxkjgw8yjl` (`0x649934C10225DDeD1d15a59e43221b1767b81ad2`) |
| Owner (can replace the verifier) | `0xdd8874f79Ec76375B463FAF4AA49f37474173325`, the project owner's QoreX account. It is a coin-118 account, which cannot send EVM transactions directly, so the owner functions are unreachable from QoreX for now ([Limits](AI_USAGE.md#limits)) |
| Network | `qorechain-diana`, EVM chain id 9800 · RPC `https://evm-testnet.qore.host` · REST `https://api-testnet.qore.host` |

## Proof on chain

Every step below is a transaction on `qorechain-diana`. The explorer opens on mainnet: switch it to
**Testnet** at the top first.

| Step | Transaction | What to check |
|---|---|---|
| ML-DSA-87 key registered, with proof of possession (hybrid-signed) | [`F0D15308…77F7`](https://explore.qore.network/tx/F0D15308B8935AAFC433FE0A8DCA43E741C606D0BA091229E882C3787F2777F7) | `MsgRegisterPQCKeyV2`, code 0, block 10446750 |
| Hybrid-signed EVM window for the deploy (secp256k1 + ML-DSA-87) | [`1524FBA7…D9FB`](https://explore.qore.network/tx/1524FBA71055A7066377E1AAA7BEC82F5648819B057B917E3613389DDE53D9FB) | `MsgOpenEVMWindow` with `PQCHybridSignature`, block 10446779 |
| Registry deployed | [`0x16edaac4…92e7`](https://explore.qore.network/tx/0x16edaac41bf40c264eb2be154034e16312c062c3484cbb1aa44e3fd26bc292e7) | creates `0xa901…b8c4`, block 10446802 |
| Verifier window scoped to the registry only (hybrid-signed) | [`FF1A6BC9…A74D`](https://explore.qore.network/tx/FF1A6BC944AEF365DF2B9245DAA19507E9C60C4446B38C556ADF021390EDA74D) | `allowed_targets = [0xa901…b8c4]`, block 10449356 |
| First record: the registry itself | [`0x4d878671…36b1`](https://explore.qore.network/tx/0x4d8786716bf2d62c9c4dc710f19efd5ff429cbaf4a324d6457e09b8ad16b36b1) | status 1, block 10450946 |
| Sample deployed from QoreX | [`0xbeed8439…a970`](https://explore.qore.network/tx/0xbeed843930cc7d65b62e1abd94bb478cf117172f4c00fa042a3865c29679a970) | creates `0xf534…f992`, block 10498001 |
| Sample recorded | [`0xd944c3ea…1c6e`](https://explore.qore.network/tx/0xd944c3eabf2c1423bf965df40825f3e9c39030389eea06aa387f9590f0ba1c6e) | status 1, block 10498051 |
| Sample claimed (deployer's ML-DSA-87 key checked through `pqcKeyStatus`) | [`0x2ff0b2be…65aa`](https://explore.qore.network/tx/0x2ff0b2befc1a258cf46cb2a1dd1650c582853427ff049938e7f1080f5cdd65aa) | status 1, block 10498099 |

Check any of them without a wallet: `curl -s https://api-testnet.qore.host/cosmos/tx/v1beta1/txs/<HASH>`
for the native ones, or `eth_getTransactionReceipt` on `https://evm-testnet.qore.host` for the EVM ones.

## Hallmark and other verifiers

QoreChain's chain id 9800 is not in Sourcify's chain list, and the explorer has no source verification.
Within the fest, [Assay](https://build.qorechain.io/p/assay) (another team, started 25 Nov; Hallmark
started 20 Nov) also verifies sources, and its publishers sign results with ML-DSA-87 checked by
`pqcVerify`, a stronger claim than Hallmark's (see Trust and security). The two work together: Assay
reads `HallmarkRegistry` and shows Hallmark's record next to its own
([`packages/core/src/hallmark.ts`](https://github.com/AIVirtualDoctor/assay/blob/main/packages/core/src/hallmark.ts)),
and its cross-team check lists the registry as `exact_match`.

What Hallmark adds: the registry reads each contract's code hash itself and reports when the code at the
address changes; a full record is never downgraded; proxies are detected and their live implementation
shown; the PQC report names the functions that call `pqcVerify` or `pqcKeyStatus`; anyone can recheck a
record locally with `npx @agvswira/hallmark check`; and every record has a README badge.

## Repository

| Path | What |
|---|---|
| [`JUDGES.md`](JUDGES.md) | 5-minute keyless judge walkthrough |
| [`contracts/`](contracts) | `HallmarkRegistry` and the `QuantumGuestbook` sample, with Foundry unit, fuzz, and invariant tests |
| [`packages/verifier/`](packages/verifier/README.md) | The verification engine: recompile, match, PQC report, proxy detection, recording |
| [`packages/cli/`](packages/cli/README.md) | `@agvswira/hallmark` on npm: `status`, `check`, `verify` |
| [`web/`](web/README.md) | The web app and API (Vite + React on Vercel): verify, registry, record pages, claim, badge, Try it |
| [`docs/cbom.json`](docs/cbom.json) | CycloneDX 1.6 cryptographic inventory (`npm run cbom` via `@qorechain/qorescan`) |
| [`docs/ai/`](docs/ai) | The log, ledger, red-team report and reviews behind [AI_USAGE.md](AI_USAGE.md) |
| [`scripts/`](scripts) | Repository tooling (`verify-submission.mjs` and the pre-commit secret scan) |

## Development

Each block starts from the repository root.

```sh
# Keyless end-to-end audit (live diana chain, API, CLI recompile, CBOM, AI-Native artifacts)
npm install && npm run verify

# Full contract, verifier, CLI, and web test/build suite
npm run test:all
```

```sh
# Contracts: 43 Foundry tests (6 sample + 32 unit/fuzz + 5 stateful invariants × 8,192 calls).
# forge comes from the @foundry-rs/forge npm package, so no global Foundry install is needed.
cd contracts
npm install && npm run forge-std && npm test
```

```sh
# Verifier: 61 tests across 7 files, including end-to-end and red-team tests on a local anvil chain.
cd packages/verifier
npm install && npm test && npm run build
```

```sh
# Web app with the API routes, on http://localhost:5173 (build the verifier first).
cd web
npm install && npm run dev
```

Recording on chain is off locally unless `HALLMARK_VERIFIER_MNEMONIC` and `HALLMARK_PUBLIC_URL` are set
(see [web/README.md](web/README.md)); verification and the pages work without them.

Working rules for AI agents and contributors are in [CLAUDE.md](CLAUDE.md): commits under the owner's
name, secrets only in gitignored `.env` files, testnet only, and a secret scan on every commit.

## Credits

- Scaffolded with [`create-qorechain-dapp`](https://www.npmjs.com/package/create-qorechain-dapp) 0.14
  (`foundry` and `viem-wagmi` templates, testnet preset) in the first commit,
  [`7fc3108`](https://github.com/agvswira/hallmark/commit/7fc3108): `web/` keeps the viem-wagmi template's
  structure (`src/App.tsx`, `src/main.tsx`, `src/wagmi.ts`) and `contracts/scripts/window.ts` is the
  template's EVM window helper. The template's `Counter` contract was replaced by `HallmarkRegistry`
  before that commit, so it is not in the history.
- [`@qorechain/sdk`](https://www.npmjs.com/package/@qorechain/sdk),
  [`@qorechain/evm`](https://www.npmjs.com/package/@qorechain/evm),
  [`@qorechain/qorex-rainbowkit`](https://www.npmjs.com/package/@qorechain/qorex-rainbowkit),
  [`@qorechain/qorescan`](https://www.npmjs.com/package/@qorechain/qorescan).
- [`@ethereum-sourcify/lib-sourcify`](https://github.com/argotorg/sourcify) (MIT) for bytecode matching, and
  [solc-js](https://github.com/ethereum/solc-js) (MIT) with the official soljson builds.
- [Manrope](https://github.com/sharanda/manrope) (SIL Open Font License) via [Fontsource](https://fontsource.org), self-hosted.
- [forge-std](https://github.com/foundry-rs/forge-std) (MIT/Apache-2.0) and
  [Foundry](https://github.com/foundry-rs/foundry) via `@foundry-rs/forge`.

## AI use

Built with an AI coding agent. The workflow, what the AI generated and what the owner decided are
documented in [AI_USAGE.md](AI_USAGE.md) from the first commit, with a dated [log](docs/ai/log.md), a
per-change [ledger](docs/ai/ledger.jsonl), the [red-team report](docs/ai/redteam.md) and
[review reports](docs/ai/reviews).

## Feedback

Questions, bugs or a contract that does not verify: [open an issue](https://github.com/agvswira/hallmark/issues)
with the contract address and, if you have it, the deployment transaction.

## License

[MIT](LICENSE) © 2026 Komang Agus Wira Adnyana
