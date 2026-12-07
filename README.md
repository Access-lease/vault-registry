<div align="center">
  <h1>SynapsVault: Vault Registry</h1>
  <p><strong>Soroban smart contract on the Stellar network</strong></p>
  <p>
    <img src="https://img.shields.io/badge/soroban--sdk-v29-7D00FF" alt="soroban-sdk v29">
    <img src="https://img.shields.io/badge/Rust-1.91%2B-orange" alt="Rust">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT">
  </p>
</div>

---

## Overview

`vault-registry` is the on-chain catalogue of SynapsVault resources. A resource
is any payload a creator wants to sell access to: a dataset, a research bundle,
an API response, a report. The registry stores *what exists*, *who owns it* and
*what it costs*. It never stores the payload itself and never moves money.

Each record holds:

- a unique, immutable `id`
- the `creator` address that controls the record
- a `price` in USDC stroops (7 decimals)
- an off-chain `metadata` pointer (IPFS CID, content hash or compact JSON)
- discovery `tags`
- `listed` and `retired` flags

Payments happen off-contract (x402 over the USDC Stellar Asset Contract). The
registry is the transparent, permissionless source of truth that the frontend,
the backend and any third-party indexer read from.

Two properties drive the design:

1. **The creator is the only writer.** Every mutating entrypoint calls
   `require_auth` on the stored creator, so no admin key can silently rewrite
   somebody else's price or content pointer.
2. **Reads are free and unbounded in scope.** `list` / `list_ids` are paginated
   and hard-capped per call so a single invocation can never exceed the
   Soroban per-transaction ledger-entry budget.

## Repository scope

This repository is one of three independent contract repositories split out of
the original `contracts` monorepo. The others are
[`access-lease`](https://github.com/Access-lease/access-lease) and
[`subscription`](https://github.com/Access-lease/subscription).

The contracts are **not** wired together on-chain: `vault-registry` performs no
cross-contract calls and does not know the ids of the other two. They share
conventions (ledger time, USDC stroops, TTL policy, error numbering style) and
a small vendored `common` crate, nothing more. See
[`docs/CONTRACTS.md`](docs/CONTRACTS.md) for the cross-contract trust model.

## Architecture

```
                     +---------------------------------------+
   caller  ------->  |            VaultRegistry              |
                     |  entrypoints: init/register/.../list  |
                     +-------------------+-------------------+
                                         |
                    +--------------------+--------------------+
                    |                                         |
           +--------v---------+                     +---------v--------+
           | Input validation |                     |  Auth (creator)  |
           | length, price,   |                     |  require_auth on |
           | tags, duplicates |                     |  stored creator  |
           +--------+---------+                     +---------+--------+
                    |                                         |
                    +--------------------+--------------------+
                                         |
                     +-------------------v-------------------+
                     |            Storage layer              |
                     |  instance: Admin, Version, Count      |
                     |  persistent: Resource(id), Index(i)   |
                     |  TTL bumped on read and write         |
                     +---------------------------------------+
```

The contract is a single file, `src/lib.rs`, with four logical layers:

1. **Types** (`Resource`, `DataKey`, `Error`, event structs) - the wire and
   storage ABI. Changing any of them changes what is already on chain.
2. **Entrypoints** (`#[contractimpl]`) - thin functions that validate input,
   authorise the caller, then delegate.
3. **Helpers** (`normalise_tags`, `is_valid_tag_byte`, pagination bounds) -
   pure functions, unit tested directly.
4. **Storage policy** - one `DataKey` variant per access pattern, with a TTL
   bump on every write and on every read that needs the entry to survive.

### Storage layout

| Key | Storage | Value | Notes |
|---|---|---|---|
| `DataKey::Admin` | instance | `Address` | Set once by `init`; gates `upgrade` and `migrate` |
| `DataKey::Version` | instance | `String` | Written by `init` and refreshed by `migrate` |
| `DataKey::Count` | instance | `u32` | Monotonic; never decremented, so indexes stay stable |
| `DataKey::Resource(id)` | persistent | `Resource` | One entry per registered resource |
| `DataKey::Index(i)` | persistent | `String` | Insertion-ordered index used by `list` / `list_ids` |
| `DataKey::PendingOwner(id)` | persistent | `Address` | Present only between `propose_transfer` and accept/cancel |

Retiring a resource keeps its `Resource` entry (with `retired = true`) so the id
can never be reused and history stays auditable. Only the discovery flags change.

### TTL policy

| Constant | Value | Purpose |
|---|---|---|
| `REGISTRY_TTL_DAYS` | 30 | Retention window for this contract's persistent entries |
| `LEASE_TTL_DAYS` | 90 | Documented window for `access-lease` records |
| `SUBSCRIPTION_TTL_DAYS` | 365 | Documented window for `subscription` records |
| `DAY_IN_LEDGERS` | 17,280 | ~5 s per ledger |

Persistent entries are extended to `30 days` with a threshold one day below
that, so an entry is only bumped when it is close to archival. Reads that touch
a resource (`get`, `get_owner`, `list`) refresh the TTL as a side effect.

## Data model

```rust
pub struct Resource {
    pub id: String,         // unique and immutable, 1..=64 bytes
    pub creator: Address,   // the only address allowed to mutate this record
    pub price: i128,        // USDC stroops (7 decimals), strictly positive
    pub metadata: String,   // IPFS URI / content hash, 1..=512 bytes
    pub listed: bool,       // discoverable via list(), true on register
    pub retired: bool,      // set by retire_resource(), irreversible
    pub tags: Vec<String>,  // <= 8 tags, each 1..=32 printable-ASCII bytes
}
```

| Constant | Value | Enforced on |
|---|---|---|
| `MAX_RESOURCE_ID_LEN` | 64 | `register` and every id-taking entrypoint |
| `MAX_METADATA_POINTER_LEN` | 512 | `register`, `update_metadata` |
| `MAX_TAGS` | 8 | `register`, `set_tags` |
| `MAX_TAG_LEN` | 32 | `register`, `set_tags` |
| `MAX_PAGE_SIZE` | 20 | `list`, `list_ids` |

Tags accept printable non-space ASCII (`0x21..=0x7E`) only. Uppercase input is
accepted and lowercased before storage, duplicates are collapsed, and any byte
outside the alphabet returns `InvalidTag`. This keeps tags safe to embed in URLs
and log lines.

## Access control

| Entrypoint | Required signer |
|---|---|
| `init(admin)` | none, callable once |
| `register(creator, id, price, metadata, tags)` | `creator` |
| `set_price`, `update_metadata`, `set_tags` | stored creator |
| `set_listed`, `delist` | stored creator |
| `propose_transfer`, `cancel_transfer` | stored creator |
| `accept_transfer` | the proposed new creator |
| `retire_resource` | admin |
| `upgrade`, `migrate` | admin |
| `get`, `get_owner`, `exists`, `count`, `list`, `list_ids`, `version`, `is_compatible` | none |

## API reference

| Function | Returns | Errors |
|---|---|---|
| `init(admin)` | `()` | `AlreadyInitialised` |
| `admin()` | `Address` | `NotInitialised` |
| `register(creator, id, price, metadata, tags)` | `()` | `InvalidResourceId`, `InvalidPrice`, `MetadataEmpty`, `MetadataTooLong`, `InvalidTag`, `AlreadyRegistered` |
| `set_price(id, new_price)` | `()` (no-op when unchanged) | `NotFound`, `InvalidPrice` |
| `update_metadata(id, metadata)` | `()` (no-op when unchanged) | `NotFound`, `MetadataEmpty`, `MetadataTooLong` |
| `set_tags(id, tags)` | `()` (no-op when unchanged) | `NotFound`, `InvalidTag` |
| `propose_transfer(id, new_creator)` | `()` | `NotFound` |
| `accept_transfer(id, new_creator)` | `()` | `NotFound`, `NoPendingTransfer`, `NotPendingOwner` |
| `cancel_transfer(id)` | `()` | `NotFound` |
| `set_listed(id, listed)` | `()` | `NotFound`, `ResourceRetired` |
| `delist(id)` | `()` | `NotFound`, `ResourceRetired` |
| `retire_resource(id)` | `()` | `NotInitialised`, `NotFound`, `ResourceRetired` |
| `get(id)` | `Resource` | `NotFound` |
| `get_owner(id)` | `Address` | `NotFound` |
| `exists(id)` | `bool` | none |
| `count()` | `u32` | none |
| `list(start, limit, only_listed, tag)` | `Vec<Resource>` | none |
| `list_ids(start, limit)` | `Vec<String>` | none |
| `version()` | `String` (compiled version) | none |
| `get_version()` | `String` (version stored at `init`) | none |
| `is_compatible(version)` | `bool` (`major.minor` match) | none |
| `upgrade(new_wasm_hash)` | `()` | `NotInitialised` |
| `migrate()` | `()` | `NotInitialised` |

`list` caps `limit` at `MAX_PAGE_SIZE` (20) and bounds its scan window to
`limit * 2 + 20` index slots, so a filtered scan cannot run unbounded even when
most resources are delisted or do not match the tag.

## Events

| Topic | Emitted by | Data |
|---|---|---|
| `init` | `init` | `admin` |
| `register` | `register` | `id`, `creator`, `price` |
| `setprice` | `set_price` | `id`, `price` |
| `updmeta` | `update_metadata` | `id`, `metadata` |
| `settags` | `set_tags` | `id`, `tags` |
| `proptrans` | `propose_transfer` | `id`, `new_creator` |
| `transfer` | `accept_transfer` | `id`, `new_creator` |
| `canceltrans` | `cancel_transfer` | `id` |
| `setlisted` | `set_listed` | `id`, `listed` |
| `delist` | `delist` | `id` |
| `retire` | `retire_resource` | `id`, `admin` |
| `upgrade` | `upgrade` | `new_wasm_hash` |

Events are declared as `#[contractevent]` types, so they appear in the contract
spec and in generated bindings. Their wire shape is pinned by tests.

## Error codes

| Code | Name | Meaning |
|---|---|---|
| 1 | `AlreadyRegistered` | Id already exists |
| 2 | `NotFound` | No resource with that id |
| 3 | `InvalidPrice` | Price must be strictly positive |
| 4 | `MetadataTooLong` | Pointer exceeds 512 bytes |
| 5 | `InvalidTag` | Tag count, length, alphabet or duplicate violation |
| 6 | `NotAdmin` | Reserved, never returned |
| 7 | `NotInitialised` | `init` has not run |
| 8 | `AlreadyInitialised` | `init` already ran |
| 9 | `MetadataEmpty` | Pointer is empty |
| 10 | `InvalidResourceId` | Id empty or longer than 64 bytes |
| 11 | `NoPendingTransfer` | No transfer proposal for that id |
| 12 | `NotPendingOwner` | Caller is not the proposed owner |
| 13 | `ResourceRetired` | Resource is retired and immutable |

Codes are part of the public interface and are pinned by the
`error_codes_are_stable` test. Numbering is per-contract: `AlreadyInitialised`
is `8` here, `7` in `access-lease` and `9` in `subscription`.

## Usage from Rust

```rust
use soroban_sdk::{Address, Env, String, Vec, vec};

// Bind to an already deployed registry.
let registry = VaultRegistryClient::new(&env, &registry_id);

// Publish a resource. The creator must authorise this call.
let tags = vec![
    &env,
    String::from_str(&env, "dataset"),
    String::from_str(&env, "research"),
];
registry.register(
    &creator,
    &String::from_str(&env, "acme-corp/quarterly-report-2024"),
    &12_500_000i128,                    // 1.25 USDC at 7 decimals
    &String::from_str(&env, "ipfs://bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi"),
    &tags,
);

// Page through the catalogue.
let page = registry.list(&0u32, &20u32, &true, &None);

// Retire a resource. The id stays reserved forever.
registry.retire_resource(&String::from_str(&env, "acme-corp/quarterly-report-2024"));
```

## Usage from the Stellar CLI

```bash
REGISTRY=<C_REGISTRY_ID>

# Register a resource (creator signs).
stellar contract invoke --id "$REGISTRY" --source-account "$CREATOR" --network testnet \
  -- register \
  --creator "$CREATOR_ADDRESS" \
  --id 'acme-corp/quarterly-report-2024' \
  --price 12500000 \
  --metadata 'ipfs://bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi' \
  --tags '["dataset","research"]'

# Read it back. Reads need no signature.
stellar contract invoke --id "$REGISTRY" --network testnet \
  -- get --id 'acme-corp/quarterly-report-2024'

# Paginate the listed catalogue.
stellar contract invoke --id "$REGISTRY" --network testnet \
  -- list --start 0 --limit 20 --only_listed true
```

## Repository layout

```
.
|-- src/
|   |-- lib.rs            contract types, entrypoints, helpers
|   `-- test.rs           unit tests (validation, auth, pagination, events)
|-- common/               vendored shared crate: version + TTL helpers
|-- docs/CONTRACTS.md     interface, storage, events and error reference
|-- fixtures/             prebuilt WASM used by the upgrade unit tests
|-- .github/workflows/    CI: fmt, clippy, tests, MSRV, audit, WASM build
|-- Cargo.toml            package + [workspace] members = ["common"]
|-- Makefile              build, test, fixture regeneration
`-- rust-toolchain.toml   pinned toolchain
```

`common` is vendored rather than pulled from git so this repository builds and
can be tagged on its own. The same crate exists in `access-lease` and
`subscription`; the three copies must stay byte-identical. Any change to it has
to be applied to all three repositories.

## Build and test

```bash
# Rust 1.91+ is required; rust-toolchain.toml pins 1.100.0 and the wasm target.
cargo test --workspace
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings

# Contract WASM. soroban-sdk 29 only builds through the Stellar CLI,
# which targets wasm32v1-none and rewrites the contract spec.
stellar contract build
# -> target/wasm32v1-none/release/vault_registry.wasm
```

CI runs the same commands in separate jobs, plus an MSRV check on 1.91, a
`cargo audit` of the lockfile, and a WASM build that uploads the artifact with a
checksum. Run the checks locally before pushing; CI is the gate, not the first
place to discover a failure.

### Upgrade fixture

`fixtures/vault_registry_upgrade_target.wasm` is a prebuilt copy of this
contract used by the upgrade tests. Regenerate it after changing storage types:

```bash
make fixture          # rebuild the WASM and copy it into fixtures/
make fixture-verify   # confirm the recorded sha256 matches
```

## Deploy and upgrade

```bash
# One-time network and key setup.
stellar network add testnet \
  --rpc-url https://soroban-testnet.stellar.org \
  --network-passphrase "Test SDF Network ; September 2015"
stellar keys generate --global deployer
stellar keys fund deployer --network testnet

# Deploy, then initialise in the same pipeline run.
ID=$(stellar contract deploy \
  --wasm target/wasm32v1-none/release/vault_registry.wasm \
  --source-account deployer --network testnet)
stellar contract invoke --id "$ID" --source-account deployer --network testnet \
  -- init --admin "$PLATFORM_ADMIN"

# Upgrade in place. Storage and the contract id are preserved.
HASH=$(stellar contract upload \
  --wasm target/wasm32v1-none/release/vault_registry.wasm \
  --source-account deployer --network testnet)
stellar contract invoke --id "$ID" --source-account "$PLATFORM_ADMIN" --network testnet \
  -- upgrade --new_wasm_hash "$HASH"
stellar contract invoke --id "$ID" --source-account "$PLATFORM_ADMIN" --network testnet \
  -- migrate
```

`upgrade` replaces the code but leaves the stored version string untouched, so
`get_version()` keeps reporting the old version until `migrate` runs. A stored
type change (adding or reordering fields of `Resource` or `DataKey`) makes
existing entries unreadable by the new code; there is no automatic conversion.

## Related repositories

| Repo | Description |
|---|---|
| [`Access-lease/access-lease`](https://github.com/Access-lease/access-lease) | Time-limited on-chain access grants |
| [`Access-lease/subscription`](https://github.com/Access-lease/subscription) | Recurring 30-day subscription plans |

## License

MIT (c) 2025 Busiii-adetiba
