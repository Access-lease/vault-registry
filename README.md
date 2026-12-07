<div align="center">
  <h1>⬡ SynapsVault: Vault Registry</h1>
  <p><strong>Soroban smart contract on the Stellar network</strong></p>
  <p>
    <img src="https://img.shields.io/badge/soroban--sdk-v29-7D00FF" alt="soroban-sdk v29">
    <img src="https://img.shields.io/badge/Rust-1.91%2B-orange" alt="Rust">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT">
  </p>
</div>

---

The on-chain registry for SynapsVault resources. Stores creator address, price (in USDC stroops), metadata pointer (IPFS CID / content hash), tags, and listing status.

Only the registered creator can mutate their resource (`require_auth`). Ownership can be transferred. Supports paginated listing and metadata updates.

## Functions

| Function | Auth | Description |
|---|---|---|
| `init(admin)` | none (once) | Set upgrade admin |
| `register(creator, id, price, metadata, tags)` | Creator | Register a resource |
| `set_price` / `update_metadata` / `set_tags` | Creator | Mutate a resource |
| `set_listed` / `delist` | Creator | Toggle discoverability |
| `retire_resource` | Creator | Retire a resource |
| `propose_transfer(id, new_creator)` | Creator | Propose ownership transfer (step 1 of 2) |
| `accept_transfer(id, new_creator)` | New creator | Accept proposed transfer (step 2 of 2) |
| `cancel_transfer(id)` | Creator | Cancel a pending transfer |
| `get` / `get_owner` / `exists` / `count` | None | Reads |
| `list(start, limit)` / `list_ids(start, limit)` | None | Paginated, max 20 per page |
| `upgrade(new_wasm_hash)` / `migrate` | Admin | Upgrade WASM / record schema version |

See [`docs/CONTRACTS.md`](docs/CONTRACTS.md) for the full interface reference, storage layout, events and error codes.

## Quick start

```bash
# Prerequisites: Rust 1.91+ (rust-toolchain.toml installs the wasm32v1-none target)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
# Stellar CLI v25.2+ (required to build contracts)
cargo install --locked stellar-cli

cargo test --workspace
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings

# Build WASM
stellar contract build
# Output: target/wasm32v1-none/release/vault_registry.wasm
```

> `soroban-sdk` 29 only builds contract WASM through `stellar contract build`, which targets `wasm32v1-none` and strips unused `contract-spec` entries. Plain `cargo build --target ...` fails on purpose.

## Deploy to Stellar testnet

```bash
stellar network add testnet \
  --rpc-url https://soroban-testnet.stellar.org \
  --network-passphrase "Test SDF Network ; September 2015"

stellar keys generate --global deployer
stellar keys fund deployer --network testnet

ID=$(stellar contract deploy \
  --wasm target/wasm32v1-none/release/vault_registry.wasm \
  --source-account deployer --network testnet)

# init is one-time; run it right after deploy.
stellar contract invoke --id "$ID" --source-account deployer --network testnet \
  -- init --admin <PLATFORM_ADMIN_ADDRESS>
```

## Upgrades

Storage is preserved across upgrades: upload the new WASM, then invoke `upgrade` on the existing contract instead of deploying a new instance. Call `migrate` afterwards so `get_version` reports the new code.

```bash
HASH=$(stellar contract upload \
  --wasm target/wasm32v1-none/release/vault_registry.wasm \
  --source-account mainnet-deployer --network mainnet)

stellar contract invoke --id <C_REGISTRY_ID> \
  --source-account <ADMIN> --network mainnet \
  -- upgrade --new_wasm_hash "$HASH"
```

`fixtures/vault_registry_upgrade_target.wasm` is the prebuilt WASM used by the upgrade unit tests; regenerate it with `make fixture` and verify with `make fixture-verify`.

## Repository layout

| Path | Contents |
|---|---|
| `src/lib.rs` | Contract entrypoints |
| `src/test.rs` | Unit tests |
| `common/` | Vendored `common` crate (state-schema version, TTL policy, shared helpers) |
| `docs/CONTRACTS.md` | Interface reference |
| `fixtures/` | Prebuilt upgrade-target WASM |

`common` is vendored rather than shared via git dependency so the repo builds and can be tagged independently. When changing it, apply the same change to the `access-lease` and `subscription` repos: the three copies must stay identical.

## Related repositories

| Repo | Description |
|---|---|
| `SynapsVault/access-lease` | Time-limited on-chain access grants |
| `SynapsVault/subscription` | Recurring 30-day subscription plans |
| `SynapsVault/frontend` | React UI |
| `SynapsVault/backend` | Express API |

## License

MIT © 2025 Busiii-adetiba
