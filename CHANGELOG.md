# Changelog

All notable changes to the SynapsVault contracts are documented here.

This file tracks **public-interface changes** (new / removed / renamed
entrypoints, changed argument types or return types), **storage-layout
changes** (new or removed `DataKey` variants, changed struct fields), and
**error-code changes** (new codes, renumbered codes, codes that change
meaning).  Internal refactors that do not affect the on-chain interface are
omitted.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versions follow [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`):
- **MAJOR** — breaking change (storage layout, removed entrypoint, renumbered
  error code, changed event shape).
- **MINOR** — backwards-compatible addition (new entrypoint, new event, new
  error code with a previously-unused discriminant).
- **PATCH** — bug fix or internal refactor with no observable interface change.

> **Note for maintainers:** every pull request that changes a contract's public
> interface, storage layout, events, or error codes **must** add an entry here
> and update `docs/CONTRACTS.md` in the same PR.  The CI `check-events` job
> enforces that `docs/CONTRACTS.md` event tables stay in sync with the source.

---

## [Unreleased]

### vault-registry

#### Added
- `retire(id)` — admin-only entrypoint that permanently marks a resource as
  retired (`Resource.retired = true`).  Retired resources are excluded from
  `list` and can no longer be mutated by their creator.  Emits
  `("retire", id)`.
- `("retire", id)` event added to the Events table in `docs/CONTRACTS.md`.

## [0.1.0] — 2025-01-01

### vault-registry — 0.1.0

#### Added
- `init(admin)` — one-time initialiser; sets the upgrade admin.
- `register(creator, id, price, metadata, tags)` — register a new resource.
- `set_price(id, new_price)` — update the resource price.
- `update_metadata(id, metadata)` — update the off-chain content pointer.
- `set_tags(id, tags)` — replace the discovery tag list.
- `set_listed(id, listed)` / `delist(id)` — toggle discoverability.
- `propose_transfer(id, new_creator)` / `accept_transfer(id, new_creator)` /
  `cancel_transfer(id)` — two-step ownership transfer.
- `get(id)` / `exists(id)` / `get_owner(id)` / `count()` — read-only views.
- `list(start, limit, only_listed, tag)` — paginated resource listing with
  optional `only_listed` and `tag` filters; limit capped at 20.
- `upgrade(new_wasm_hash)` / `migrate()` — admin-gated WASM upgrade flow.
- `version()` / `get_version()` / `is_compatible(version)` — versioning.
- `admin()` — read current admin address.

**Storage keys:** `Resource(id)`, `Index(i)`, `PendingOwner(id)`, `Count`,
`Admin`, `Version`.

**Events:** `init`, `register`, `setprice`, `updmeta`, `settags`, `proptrans`,
`transfer`, `canceltrans`, `setlisted`, `delist`, `upgrade`.

**Errors:**

| Code | Name |
|---|---|
| 1 | `AlreadyRegistered` |
| 2 | `NotFound` |
| 3 | `InvalidPrice` |
| 4 | `MetadataTooLong` |
| 5 | `InvalidTag` |
| 6 | `NotAdmin` (reserved) |
| 7 | `NotInitialised` |
| 8 | `AlreadyInitialised` |
| 9 | `MetadataEmpty` |
| 10 | `InvalidResourceId` |
| 11 | `NoPendingTransfer` |
| 12 | `NotPendingOwner` |

---

