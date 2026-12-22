<div align="center">
  <img src="./docs/images/SNOS.png" height="400" width="500">
  
  ### ✨ SNOS ✨
  
  A Rust Library for running the [Starknet OS](https://github.com/starkware-libs/cairo-lang/blob/master/src/starkware/starknet/core/os/os.cairo).

  [Report Bug](https://github.com/keep-starknet-strange/snos/issues/new?assignees=&labels=bug&projects=&template=bug_report.md&title=bug%3A+) · [Request Feature](https://github.com/keep-starknet-strange/snos/issues/new?labels=enhancement&title=feat%3A+)

  [![Check Workflow Status](https://github.com/keep-starknet-strange/snos/actions/workflows/check.yml/badge.svg)](https://github.com/keep-starknet-strange/snos/actions/workflows/check.yml)
[![license](https://img.shields.io/github/license/keep-starknet-strange/snos)](/LICENSE)
[![pr-welcome]](#-contributing)

[pr-welcome]: https://img.shields.io/static/v1?color=blue&label=PRs&style=flat&message=welcome

</div>

## Table of Contents
- [Table of Contents](#table-of-contents)
- [📖 About](#-about)
- [🛠️ Getting Started](#️-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [🧪 Running Tests](#-running-tests)
- [🚀 Usage](#-usage)
  - [Madara 0.14.3](#madara-0143)
- [🤝 Related Projects](#-related-projects)
- [📚 Documentation](#-documentation)
- [📜 License](#-license)


## 📖 About

[Starknet OS](https://github.com/starkware-libs/cairo-lang/blob/master/src/starkware/starknet/core/os/os.cairo) is a [Cairo](https://www.cairo-lang.org/) program designed to prove the integrity of state transitions between blocks on Starknet.

By re-executing transactions from a block and verifying consistency, it produces a [PIE](https://github.com/starkware-libs/cairo-lang/blob/a86e92bfde9c171c0856d7b46580c66e004922f3/src/starkware/cairo/lang/vm/cairo_pie.py#L219-L225) (Program Independent Execution) result. This PIE can be used to generate a STARK proof of integrity, which, if accepted by Starknet L1 verifiers, confirms block validity and updates the Starknet state root in the [StarknetCore contract](https://etherscan.io/address/0xc662c410c0ecf747543f5ba90660f6abebd9c8c4#code).

## 🛠️ Getting Started

### Prerequisites

Ensure you have the following dependencies installed:
- [Rust 1.94.0](https://www.rust-lang.org/tools/install)

### Installation

1. **Clone the Repository**

Clone this repository and its submodules:
   ```bash
   git clone --branch madara-0.14.3-1 https://github.com/madara-alliance/snos.git --recursive
  ```

#### Install project dependencies
In order to compile the Starknet OS Cairo program, you’ll need the Cairo compiler:

- Follow the [Cairo documentation](https://docs.cairo-lang.org/quickstart.html)
- Or simply run:
```bash
./setup-scripts/setup-cairo.sh
```

This will create a virtual environment and download needed dependencies to compile cairo programs. You will need to activate it to compile Cairo programs.

## 🧪 Running Tests

```sh
cargo test --locked -p generate-pie --lib --bins
cargo test --locked -p rpc-client --lib  # SNOS_RPC_URL points to Mainnet
cargo test --locked -p e2e-tests test_pie_generation  # also set SNOS_RPC_URL_SEPOLIA
```

The Sepolia tests need archival storage proofs, including the transition
at block 11,065,301. A pruned endpoint can serve these blocks while failing
to serve the required historical proofs.

## 🚀 Usage

### Madara 0.14.3

The `madara-0.14.3-1` release pairs the Madara Alliance sequencer and SNOS
forks with Cairo VM 3.2.0 and its ZIP fixes. Use the matching Cargo patches
from this workspace in the consuming workspace root.

```toml
generate-pie = { git = "https://github.com/madara-alliance/snos.git", tag = "madara-0.14.3-1" }
```

Supply a chain ID matching the node and a contiguous, ascending list of
closed 0.14.3 blocks. Finish earlier blocks on the 0.14.2 worker before
switching. A single PIE cannot cross the upgrade.

```sh
cargo run --locked --release -p generate-pie -- \
  --chain sepolia --rpc-url "$SNOS_RPC_URL_SEPOLIA" \
  --blocks 11065301,11065302 --output /tmp/sepolia.zip
```

Use the default pricing for standard 0.14.3. For an appchain that retained
the previous storage prices, pass
`--versioned-constants-path builtin:0.14.3-legacy-storage`.
This selects a different OS program. Configure the same profile in the node,
worker and settlement program allowlist before activation. For custom chains
also pass the chain's fee token addresses and L3 setting where applicable.

## 🤝 Related Projects

- [cairo compiler](https://github.com/starkware-libs/cairo): A blazing fast compiler for Cairo, written in Rust
- [cairo vm](https://github.com/lambdaclass/cairo-vm): A faster and safer implementation of the Cairo VM in Rust
- [blockifier](https://github.com/starkware-libs/sequencer/tree/7218aa1f7ca3fe21c0a2bede2570820939ffe069/crates/blockifier): The transaction-executing component in the Starknet sequencer.
- [pathfinder](https://github.com/eqlabs/pathfinder): A Starknet full node written in Rust
- [madara](https://github.com/madara-alliance/madara): A powerful Starknet client written in Rust.

## 📚 Documentation

### Cairo:
- [The Cairo Book](https://book.cairo-lang.org/)
- [How Cairo Works](https://docs.cairo-lang.org/how_cairo_works/index.html)
- [Cairo – a Turing-complete STARK-friendly CPU architecture](https://eprint.iacr.org/2021/1063)
- [A Verified Algebraic Representation of Cairo Program Execution](https://arxiv.org/pdf/2109.14534)

### Starknet
- [Starknet Docs](https://docs.starknet.io/)
  -  [Starknet State](https://docs.starknet.io/architecture-and-concepts/network-architecture/starknet-state/)
- [MoonsongLabs talk in StarknetCC](https://www.youtube.com/watch?v=xHc_pKXN9h8)

### StarknetOS
- [Pragma Article on os.cairo](https://hackmd.io/@pragma/ByP-iux1T)
- [os.cairo code](https://github.com/starkware-libs/cairo-lang/blob/master/src/starkware/starknet/core/os/os.cairo)


## 📜 License

This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.

## Committed Data Reads (appchain extension)

This fork supports `get_value(root, key)` at
`starknet_keccak("committed_data_v1")`. Keys and values are full felts.
The application must obtain the root from its authenticated storage and
control publication and freshness. A leaf binds `CD_MPT_LEAF_V1`, the complete felt key and value. A compressed
binary Patricia branch binds `CD_MPT_BRANCH_V1 + bit` and both child hashes using
Poseidon hash-many. Branch bits increase bottom-up and are below 252. The Cairo OS
independently checks this path and the returned value. Application-specific
semantics are outside the commitment. Zero values are distinct from missing keys.

Supported transaction scope: committed-data reads may only execute within account
transactions. L1-handler transactions must never reach this primitive, either
directly or indirectly through an adapter or another contract. Adapter
contracts, their callers and future upgrades must preserve this restriction. This
is an application-enforced constraint, not a runtime rejection of L1 handlers.
The missing-witness rejection guard covers legacy and current account transactions;
the L1-handler path does not have the equivalent guard and can accept an availability
failure as a reverted transaction. L1-handler support requires that guard and
execution/replay regression coverage before this constraint can be relaxed.

Failure and recovery behavior:

- An ordinary deterministic contract revert is supported: replay must reproduce the
  original execution with the same historical state, configuration and committed
  data. A revert alone does not indicate a committed-data failure.
- If an L1 handler reaches an adapter and its witness is unavailable during
  block production, the current L1-handler path can record an accepted reverted
  transaction. If the witness becomes available for SNOS replay, execution may
  instead succeed, changing receipts, commitments or state. Replay consistency
  checks or Cairo constraints then fail; detecting the mismatch does not repair the
  original block. This can stall proving. L1-handler use remains unsupported even
  when data is available.
- If the original execution was valid and only the proving node lacks data, restore
  the historical witnesses for the exact root and key,
  or restore access to a witness RPC that serves them, then retry the same input.
  Enable `use_committed_data` for replay and proving. Valid witnesses
  resolve the availability failure; all remaining replay and proof checks must
  still pass.
- If the original block recorded an availability-driven L1-handler revert, supplying
  data later is not a guaranteed recovery: it can change the execution outcome.
  Neither withholding data nor forcing a revert is a valid substitute for proving
  the original transition. Stop and investigate the block; recovery may require
  chain-specific rollback/re-execution if permitted by its finality and settlement
  state. Do not change receipts, disable checks or bypass execution permission to
  make it pass.

Prevent this failure by keeping committed-data reads within account transactions,
preserving that boundary through indirect calls and upgrades, and retaining the
authenticated historical data needed by both execution and proving nodes.

`os_hints_config.use_committed_data` defaults to `false`. Set it to `true` to
permit reads during both Blockifier replay and Cairo OS proving. A disabled read
rejects the account transaction/proof; it never falls back to ordinary contract
execution or becomes an accepted account-transaction revert. The special address
is permanently reserved, including for deployment, regardless of this flag.

This flag is an execution permission, not a consensus activation policy. It does
not change the OS configuration hash or the public output format. Activation-height
and reader-list inputs have been removed and are rejected in structured input.
Each calling contract must still validate the root's authorization and freshness.
The aggregator needs no committed-data flag.

The sequencer revision in Cargo.toml supplies the matching Blockifier and compiled OS.
The OS and virtual-OS program hashes change with this verifier; the aggregator output
format is unchanged. Prover/settlement configuration must accept the new programs.
This prototype replaces the custom committed-data commitment with standard 251-bit
Poseidon Patricia commitments. Keys must be below `2^251`; zero values and absent
keys have the same commitment. Existing roots and witnesses are incompatible and
must be regenerated for newly published datasets. Existing historical blocks require
their matching execution/proving stack; roots cannot be retroactively replaced during replay.

`generate_pie(PieGenerationInput)` accepts witnesses directly in
`os_hints_config.committed_data_witnesses`. The binary accepts the complete typed
request as JSON with `generate-pie --input-stdin`; it rejects competing CLI options.
Alternatively, set `committed_data_rpc_url` in the generation input (or
`--committed-data-rpc-url` on the CLI) to an operator-controlled Madara feeder
gateway URL ending in `/feeder_gateway`. Replay fetches only the witnesses actually
read with `GET /get_committed_data_witness?root=<root>&key=<felt-key>` and passes the
collected witnesses to the OS in memory. Set `os_hints_config.use_committed_data` to `true`
(or `--use-committed-data` / `SNOS_USE_COMMITTED_DATA=true`). A path-based witness
file remains a standalone CLI convenience, not a requirement for orchestration. Both
`generate-pie` and `rpc-replay` accept `--use-committed-data`,
`--committed-data-rpc-url` and `--committed-data-witnesses-path`. Witness objects
contain `root`, `key`, `value`, a bottom-up `siblings: [{bit, hash}, ...]` array and
an optional `terminal_key` for authenticated absence. Repeated
reads share one cached witness per `(root, key)`; duplicate tuples in supplied
witness arrays are rejected. The legacy JSON-RPC witness transport is retained only
for compatibility and is selected when the URL does not end in `/feeder_gateway`;
current Madara deployments should use the feeder URL.

The adapter supports up to 524,288 nonzero entries per root and 65,536 distinct
witnesses per block. Inline witness input is also limited to 65,536 entries; remote
retrieval can serve multiple blocks through a bounded cache. Structured JSON is limited to 128 MiB; each
witness response is limited to 32 KiB and a 30-second request timeout. Oversized,
malformed, duplicate or mismatching witnesses fail. Missing datasets or unavailable
witnesses also fail replay; only cryptographically authenticated absence returns zero.
Configure batch sizes and retention accordingly. Every proving node must retain or
be able to retrieve historical datasets for the roots it replays. Committing a root
does not make the dataset available or its underlying real-world values truthful.

This standard-Patricia prototype conservatively charges a complete 251-bit path
for each newly observed `(root, key)` in the block-local read set. It does not use
actual tree depth. Each new path reserves 252,000 steps, 25,200 range checks and
502 Poseidon permutations. Every call also reserves `800 + 80c` steps and
`20 + 4c` range checks for its `c` requested keys, including repeated keys. The
ordinary CallContract allowance is subtracted from the extra syscall charge.
Repeated reads therefore still pay request work but do not pay for another path.

The batch entrypoint is `get_values(root, count, key_0, ..., key_{count-1})`, with
1–1024 keys, returning `[count, value_0, ..., value_{count-1}]` in request order,
including duplicates. Both selectors use the same read set and accounting for
present and absent keys. The OS verifies the collected standard Patricia facts;
authenticated absence returns zero. Missing datasets remain availability errors.

This is a conservative prototype tariff, not the final production price. Its
400-distinct-read charge exceeds the tested transaction gas limit; tightening it
requires measured standard-verifier resource bounds and coordinated Blockifier/OS
validation. Proving builtin weights differ from Sierra weights. Do not infer
production capacity or deploy a changed tariff from these allowances alone.

Adapters must validate both authorized/fresh roots and valid keys before
calling this primitive. They must not expose arbitrary root/key forwarding. Publish
roots only after their complete datasets are durably imported and replicated. Otherwise
an attacker can deliberately trigger an availability failure after expensive execution,
causing an uncharged transaction rejection. Adapter code and upgrade/publication authority
are therefore part of the appchain's operational security boundary. The collected reads
are authenticated by Cairo against their roots; the proof does not trust host-returned values.
