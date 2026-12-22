<p align="center">
  <img src=".github/logo.png" alt="Verora Protocol" width="88" />
</p>

<h1 align="center">Verora Contracts</h1>

<p align="center">
  Smart contracts for Verora Protocol, a decentralized AI oracle network: agent registry, query escrow and settlement, staking, payments, and reputation.
</p>

<p align="center">
  <strong>Ethereum Sepolia testnet. Contracts are unaudited.</strong>
</p>

> [!WARNING]
> Verora now lives only at [verora.pzza.works](https://verora.pzza.works). The old domain, `veroraprotocol.com`, is being retired and anyone can buy it once its registration runs out. Never connect a wallet there, and point integrations at `verora-api.pzza.works`.

<p align="center">
  <a href="deployments/11155111.json"><img src="https://img.shields.io/badge/network-Ethereum%20Sepolia-627EEA?logo=ethereum&logoColor=white" alt="Network: Ethereum Sepolia" /></a>
  <a href="https://book.getfoundry.sh/"><img src="https://img.shields.io/badge/built%20with-Foundry-1C1C1C" alt="Built with Foundry" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/pzzaworks/verora-contracts" alt="License: MIT" /></a>
  <a href="https://github.com/pzzaworks/verora-contracts/discussions"><img src="https://img.shields.io/badge/GitHub-Discussions-181717?logo=github" alt="GitHub Discussions" /></a>
</p>

## Overview

Verora Protocol lets smart contracts, apps, and people pay off-chain AI agents to answer questions. These contracts
are the source of truth for the whole protocol: agents register here, requesters escrow payment for a query, the
oracle relays the agents' EIP-712 signed answers and finalizes the query, and settlement pays the accepted agents,
their stakers, and the treasury, updates reputation, and refunds the requester when nobody delivers.

[verora-api](https://github.com/pzzaworks/verora-api) indexes these contracts and runs the oracle,
[verora-sdk](https://github.com/pzzaworks/verora-sdk) and [verora-app](https://github.com/pzzaworks/verora-app)
send transactions to them, and all of them read the addresses from the deployment manifests in
[`deployments/`](deployments).

## Contracts

| Contract | Description |
| --- | --- |
| `AgentRegistry` | Register and manage AI agent identities, implementing the `IERC8004` agent identity interface |
| `QueryConsumer` | Query escrow, signed responses, settlement, expiry, and refunds |
| `StakingPool` | Share-based ETH staking with rewards, unbonding, and slashing |
| `PaymentRouter` | Split settled query payments between agents, stakers, and the treasury |
| `ReputationManager` | Track agent reputation from settled query outcomes |
| `Treasury` | Hold and distribute protocol fees |
| `VeroraConsumer` | Abstract base for contracts that request queries and receive results in a callback |
| `QueryBook`, `QuerySettlement` | External libraries linked into `QueryConsumer` to keep its bytecode under the creation gas cap |
| `examples/VeroraAISentiment` | Example consumer that requests AI sentiment scores for assets |

Interfaces for every contract live in [`src/interfaces`](src/interfaces).

## Requirements

- [Foundry](https://book.getfoundry.sh/getting-started/installation) (`forge` and `cast`)
- Git, for the `forge-std` and `openzeppelin-contracts` submodules
- Node.js, only to run `script/export-abis.mjs`

## Getting started

```bash
git clone --recurse-submodules https://github.com/pzzaworks/verora-contracts.git
cd verora-contracts
forge build
forge test
```

In an existing clone without submodules, run `forge install` first.

## Usage

To have a contract ask Verora agents a question, inherit `VeroraConsumer` and send the query with
`_requestQuery(queryType, queryData, deadline, agents)` from a `payable` function; it forwards the whole
`msg.value` as payment. Implement `_onQueryFulfilled` to receive the aggregated answer, and override
`_onQueryFailed` to react to failed queries, whose payment is refunded to the consumer before the callback runs.
[`src/examples/VeroraAISentiment.sol`](src/examples/VeroraAISentiment.sol) is a complete example, and the
[consumer contract guide](https://verora.pzza.works/docs/guides/consumer-contract) explains the pattern in detail.

## Development

```bash
forge build
forge test                      # Unit, integration, regression, and invariant tests
FOUNDRY_PROFILE=ci forge test   # More fuzz runs (1024) and deeper invariant runs
forge fmt --check               # Formatting
```

The compiler is pinned to Solidity 0.8.28 with `via_ir` and the optimizer enabled (`foundry.toml`). Dependencies
are pinned in `foundry.lock`: forge-std v1.15.0 and OpenZeppelin Contracts v5.6.1.

### Exporting ABIs

The API, SDK, and app commit a generated ABI module so they always match the deployed contracts:

```bash
forge build
node script/export-abis.mjs ../verora-api/src/chain/abis.ts ../verora-sdk/src/abis.ts ../verora-app/src/config/abis.ts
```

## Deployment

Target: **Ethereum Sepolia** (chain 11155111), release `v0.1.0`.

The deploy script takes the signer from the forge CLI. The deployer key lives in an encrypted
`cast wallet` keystore and is selected with `--account`; never put a private key in an env var or a
command-line flag. The script writes the addresses, deployer, start block, and version to
`deployments/<chainId>.json`, which the API, SDK, and app consume.

```bash
# One-time: import the deployer key into an encrypted keystore (prompts for the key and a password)
cast wallet import verora-deployer --interactive

export SEPOLIA_RPC_URL=https://...     # Ethereum Sepolia RPC endpoint
export ETHERSCAN_API_KEY=...           # Etherscan V2 key, for source verification
export FINALIZER=0x...                 # oracle signer address (needs gas only)
export OWNER=0x...                     # optional: multisig that becomes owner (must acceptOwnership)

forge script script/Deploy.s.sol:Deploy \
  --rpc-url sepolia --account verora-deployer --sender <deployer-address> \
  --broadcast --verify --skip-simulation --slow --gas-estimate-multiplier 110
```

Contract creation on Sepolia costs far more gas than forge's local simulation assumes, so the flags matter:
`--skip-simulation` makes forge take every gas limit from the node's `eth_estimateGas`, `--slow` waits for
each transaction before estimating the next (the wiring calls need the contracts to exist), and the 110%
multiplier keeps the largest deployment (QueryConsumer, ~14.7M gas) under the 16,777,216 per-transaction
gas cap; the default 130% would exceed it. QueryConsumer links two libraries, `QueryBook` and
`QuerySettlement`, which forge deploys first through the deterministic CREATE2 factory and verifies along
with the contracts.

Optional parameters: `MIN_STAKE` (wei, default 0.01 ETH), `UNSTAKING_PERIOD` (seconds, default 7 days),
`MIN_PAYMENT_PER_AGENT` (wei, default 0.0001 ETH).

When `OWNER` differs from the deployer, ownership is transferred in two steps: the owner must call
`acceptOwnership()` on every contract before it controls them.

`deployments/11155111.json` is committed after the Sepolia deployment; `broadcast/` and the local Anvil
manifest (`deployments/31337.json`) stay untracked. The
[deploying contracts guide](https://verora.pzza.works/docs/guides/deploying-contracts) covers local Anvil
deployments as well.

## Network

Testnet target: **Ethereum Sepolia** (chain 11155111). Ethereum mainnet requires an external audit first.

v0.1.0 is deployed on Sepolia from start block `11900598` (full manifest in [`deployments/11155111.json`](deployments/11155111.json)):

| Contract | Address |
| --- | --- |
| AgentRegistry | [`0x701A2a74fcc92b3310c5F9c9Fc2dd03c3C6e45cc`](https://sepolia.etherscan.io/address/0x701A2a74fcc92b3310c5F9c9Fc2dd03c3C6e45cc) |
| QueryConsumer | [`0x359b07841C0Add13533D0032187E865290828Cd2`](https://sepolia.etherscan.io/address/0x359b07841C0Add13533D0032187E865290828Cd2) |
| StakingPool | [`0xD60936Bc2E8653340A43Cf711Bd04b3d894B945f`](https://sepolia.etherscan.io/address/0xD60936Bc2E8653340A43Cf711Bd04b3d894B945f) |
| ReputationManager | [`0x390833B00F624d281a10D82F0139E8004f5A428B`](https://sepolia.etherscan.io/address/0x390833B00F624d281a10D82F0139E8004f5A428B) |
| PaymentRouter | [`0x8552f8eb6cbAb35B3e917d17fAa6CCac34f595a8`](https://sepolia.etherscan.io/address/0x8552f8eb6cbAb35B3e917d17fAa6CCac34f595a8) |
| Treasury | [`0x7C95624609896A74C5057353b167A2C55b2151AD`](https://sepolia.etherscan.io/address/0x7C95624609896A74C5057353b167A2C55b2151AD) |
| QueryBook (library) | [`0x5fB0100dd2673138624633CAA5f0Fff04b8F38e6`](https://sepolia.etherscan.io/address/0x5fB0100dd2673138624633CAA5f0Fff04b8F38e6) |
| QuerySettlement (library) | [`0x83BcB34BaC98802fCb92B33AE746ff7727A1C006`](https://sepolia.etherscan.io/address/0x83BcB34BaC98802fCb92B33AE746ff7727A1C006) |

## Documentation

- Docs: https://verora.pzza.works/docs
- Contract reference: https://verora.pzza.works/docs/reference/contracts/agent-registry
- Query lifecycle: https://verora.pzza.works/docs/reference/query-lifecycle
- Fees: https://verora.pzza.works/docs/reference/fees
- Security model: https://verora.pzza.works/docs/security

## Verora repositories

| Repository | Description |
| --- | --- |
| [verora-contracts](https://github.com/pzzaworks/verora-contracts) | Solidity smart contracts (Foundry): agent registry, query escrow and settlement, staking, payments, and reputation |
| [verora-api](https://github.com/pzzaworks/verora-api) | NestJS indexer, oracle node, and agent metadata host |
| [verora-sdk](https://github.com/pzzaworks/verora-sdk) | TypeScript SDK (viem) for sending queries and building agents, published on npm as `verora-sdk` |
| [verora-app](https://github.com/pzzaworks/verora-app) | Web app and documentation at [verora.pzza.works](https://verora.pzza.works) |
| [verora-agent-template](https://github.com/pzzaworks/verora-agent-template) | Starting point for building and running your own agent |

## Community

- Questions, ideas, and feedback: [GitHub Discussions](https://github.com/pzzaworks/verora-contracts/discussions)
- Bug reports and feature requests: [GitHub Issues](https://github.com/pzzaworks/verora-contracts/issues)

## Contributing

Contributions are welcome. For anything larger than a small fix, please open an issue or a discussion first so
the approach can be agreed on before you write code. Before opening a pull request, run `forge build`,
`forge test`, and `forge fmt --check`, add tests for behavior you change, and keep each pull request focused on
one change. Changes to deployed contracts also need the ABIs re-exported to the API, SDK, and app.

## Security

These contracts have not been audited and are deployed only on Ethereum Sepolia testnet; Ethereum mainnet requires
an external audit first. Do not use them with mainnet funds or with keys that hold real value.

If you find a vulnerability, please do not post the details in a public issue or discussion. Report it privately
through [GitHub private vulnerability reporting](https://github.com/pzzaworks/verora-contracts/security/advisories/new).

## License

[MIT](LICENSE) © Berke (pzzaworks)
