# StreamingFast Changelog

Changelog for the StreamingFast fork of [monad-bft](https://github.com/category-labs/monad-bft).
It tracks only the fork's own releases (the `*-fh*` tags); upstream changes are covered by
the [upstream releases](https://github.com/category-labs/monad-bft/releases).

Kept in `CHANGELOG.sf.md` rather than `CHANGELOG.md` so it never conflicts with an upstream
changelog. The release workflow looks up the section matching the tag being released and
publishes it as the GitHub release notes, so rename `## Unreleased` to the tag name (for
example `## v0.15.3-fh3.0`) before tagging — the release job fails if no section matches.

## v0.17.1-fh3.1-2

> [!NOTE]
> Re-release of v0.17.1-fh3.1 with the `monad-node` / `monad-rpc` image builds fixed, no code change.

* Fix the execution C++ build in both images failing with `fatal error: evmc/evmc.h: No such file or directory`.
* Fix the image jobs failing at `Setup Docker Buildx` with a Docker Hub `unauthorized` error by logging in to Docker Hub first.

## v0.17.1-fh3.1

* Bumped to [v0.17.1](https://github.com/category-labs/monad-bft/releases/tag/v0.17.1), skipping the unreleased `v0.16.6-fh3.1` (included here) and `v0.17.0`.
* `monad-execution` points at the StreamingFast monad fork `v0.17.1-fh3.1`. Execution events now record the EIP-7702 authorization `y_parity` as a full byte instead of a bool, so `monad-exec-events` consumers (the Firehose tracer) must be rebuilt against this version.
* The RPC moved upstream to [monad-services](https://github.com/category-labs/monad-services) in `v0.17.0`. The `monad-rpc` image is now built from `monad-services` `v0.1.1`, with every monad-bft and execution crate resolved to this repository and its `monad-execution` submodule, so it runs the same code as `monad-node`. The image name and tag scheme are unchanged.
* Update the `monad-eth-txpool` tests for unknown and zero-balance senders to the fork's behavior (accepted into the pool, the execution layer validates the balance).
* Fix the `monad-node` image build failing on `release/**` with "The hosted runner lost communication with the server" by adding swap to the build runner.

> [!WARNING]
> Upstream `v0.17.0` consensus changes that need node configuration changes:
> raptorcast v0 is removed (delete `deterministic_raptorcast_rollout` from `node.toml`) and only authenticated UDP remains (`authenticated_bind_address_port`, 8001 by convention).

## v0.16.6-fh3.1

* Bumped to [v0.16.6](https://github.com/category-labs/monad-bft/releases/tag/v0.16.6).
* `monad-execution` points at the StreamingFast monad fork `v0.16.6-fh3.1`.

## v0.16.5-fh3.1

* Bumped to [v0.16.5](https://github.com/category-labs/monad-bft/releases/tag/v0.16.5).

## v0.16.2-fh3.1

* Bumped to [v0.16.2](https://github.com/category-labs/monad-bft/releases/tag/v0.16.2).

## v0.16.1-fh3.1

* Bumped to [v0.16.1](https://github.com/category-labs/monad-bft/releases/tag/v0.16.1).

## v0.16.0-fh3.1

> [!NOTE]
> Same code as v0.16.0-fh3.0, re-tagged to carry the Firehose protocol version the
> Monad integration actually speaks (`FIRE INIT 3.1`, from `firehose-tracer` 5.3.0).

### v0.16.0-fh3.0

* Bumped to [v0.16.0](https://github.com/category-labs/monad-bft/releases/tag/v0.16.0).

## v0.15.2-fh3.0-1

> [!NOTE]
> Re-release of v0.15.2-fh3.0 with CI pipeline fixed to publish images.

* Build and publish `monad-node` / `monad-rpc` images on `release/**` branches and on
  `v*-fh*` tags, and create a GitHub release from this changelog on tag builds.

### v0.15.2-fh3.0

* Bumped to [v0.15.2](https://github.com/category-labs/monad-bft/releases/tag/v0.15.2).

## v0.15.1-fh

* Bumped to [v0.15.1](https://github.com/category-labs/monad-bft/releases/tag/v0.15.1).
