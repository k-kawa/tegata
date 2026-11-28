# Changelog

All notable changes to tegata and the providers in this repository, which share one version. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/): before 1.0, a minor version (0.2 → 0.3) may change the configuration or the provider protocol, and says how to move.

## [Unreleased]

## [0.5.0] - 2026-11-28

0.5.0 records how old each secret is and adds a provider type for AWS access keys. Configurations written for 0.4 work unchanged.

### Added

- **Rotation age** (#7): each generation records when it was made, and `max_age` on a resource (or `defaults.max_age`) says how old it may get. `tegata status` shows each generation's age and marks it `DUE`, `ROTATE NOW` or `EXPIRED`. `tegata check --stale` exits 1 when a resource is older than its `max_age` or past its provider's expiry, and warns about those due within `defaults.warn_before` (default 14 days); `--json` prints them for notifications. It reads only metadata, so it can run in a scheduled CI job with read-only access ([Rotating on a schedule](docs/guides/rotating-secrets.md#rotating-on-a-schedule)). Generations made before this release are as old as their versions in the store.
- `aws/access_key` (#37): creates an access key for an IAM user and stores both its ID (`access_key_id`) and its secret (`secret_access_key`), for programs that sign AWS API requests themselves. Rotation works like `ses_smtp_credentials`: the old and the new key both work until `prune` deletes the older one, and an IAM user holds at most two keys.
- Providers can report when a value expires: `create` may return `expires` (RFC 3339), and tegata records it with the generation. The provider protocol stays at version 1. `tailscale/auth_key` reports the key's expiry (7 days by default), and `cloudflare/api_token` has a new `expiry_seconds`.

### Changed

- `tegata_plugin::Created` has a new field, `expires`. Rust providers that build it with a struct literal add `expires: None` (or `..Default::default()`).

### Moving from 0.4

Nothing is required for configurations. The provider protocol stays at version 1, so providers locked at 0.4 keep working. To use `aws/access_key` or the reported expiry, set the providers' `version: "^0.5"` and run `tegata init --upgrade`. Rust providers built on `tegata-plugin` add `expires` where they build `Created` (above).

## [0.4.0] - 2026-10-20

0.4.0 adds a provider type for Turnstile. Configurations written for 0.3 work unchanged.

### Added

- `cloudflare/turnstile_widget` (#29): creates a Turnstile widget and returns its site key and secret key. Each generation is a new widget; `prune` deletes the older ones.

### Moving from 0.3

Nothing is required. The provider protocol has not changed, so providers locked at 0.3 keep working. To use `turnstile_widget`, set the cloudflare provider's `version: "^0.4"` and run `tegata init --upgrade`.

## [0.3.1] - 2026-10-19

### Fixed

- `apply` no longer removes GitHub secrets delivered by another configuration that uses the same store, or by another environment in the same store (#24). It removes only the deliveries of secrets the configuration declares. A secret whose resource was removed from the YAML is now left delivered: take its secrets out of `destinations` and run `apply` before removing the resource ([how](docs/reference/configuration.md#removing-a-resource-and-sharing-a-store)). `status` shows where such secrets are still delivered.
- `apply` no longer delivers another environment's value to this environment's destinations when both use the same store; it ends with an error naming the secret (#24).

## [0.3.0] - 2026-10-19

0.3.0 adds environments, credential sources, and a `render` for timers. Configurations written for 0.2 work unchanged.

### Added

- **Environments** (#6): staging, production, and others share one configuration and differ only in the store, the members of each identity, provider settings and credentials, resource settings, and destinations. Each environment's overrides are in a file of their own (`environments: { production: envs/production.yaml }`) or inline. Choose one with `-e <name>` or `TEGATA_ENV`; `tegata env <name>` prints its merged configuration.
- `confirm: true` in an environment makes commands that change the store say what they will do there and ask for the environment's name. `--yes` skips the question, and is now accepted by `settle`, `prune`, `set` and `import` too.
- Secrets of an environment are labeled `tegata-env=<name>`, and tegata refuses to touch another environment's secrets. `tegata check` without `-e` checks every environment, and reports environments that share a Google Cloud project or an IAM member.
- **`render` for timers** (#8): files whose content did not change are not written again. `--on-change <command>` runs once after writing when any file changed, with the names in `TEGATA_CHANGED`; `--exit-code` exits with 3 when something changed; `--fail-on-missing` writes nothing when a name is missing or unreadable. The guide [Running on servers](docs/guides/running-on-servers.md) has a systemd timer, and what it costs in Secret Manager reads.
- **Credential sources** (#9): providers' admin credentials can come from `credential_sources`, apart from the store: Secret Manager in another project (`gcp`), or any command (`command`, for 1Password, Vault, AWS Secrets Manager and others). A credential names one with `from`; `env` still wins when set. Environments can point at other sources. The guide [Admin credentials and CI](docs/guides/admin-credentials.md) shows where to keep them and how to run tegata in CI without long-lived keys.

### Moving from 0.2

Nothing is required. The provider protocol has not changed, so providers locked at 0.2 keep working; to move them to 0.3, set `version: "^0.3"` and run `tegata init --upgrade`.

## [0.2.0] - 2026-10-19

0.2.0 changes the shape of `tegata.yaml`. Files written for 0.1 still work, with a warning, and `tegata migrate` prints them in the new shape.

### Changed

- **The configuration names its store, its identities, and the readers of each secret** (#13, #14). `store` becomes `stores` (a name → a store; one store for now), `roles` becomes `identities` (a name → a list of IAM members), and each resource lists its secrets under `stores.<store>` as `{ output, name, readers }`. Read access on each secret is exactly the members of its `readers`; templates no longer grant access. `previous` is written `{ name: ... }` and is read by the readers of the value it copies. `output` defaults to `value`.
- `tegata check` checks the configuration and the providers. `tegata check <identity> <templates>` also checks that the identity can read every name in the templates, and lists the secrets it can read but the templates do not use as warnings.
- `tegata import <templates> <dir>` takes the template directory the files were filled from, instead of a role.
- The documentation is organized into guides and reference, with a command reference (#10).

### Added

- `tegata migrate` prints the configuration in the new shape, with `readers` taken from the templates, so that `apply` afterwards changes nothing in the store. On standard error, it lists the `tegata check` commands that compare the old roles' templates.
- `tegata --help` lists the documentation, each command's help links to its section of the command reference, and an error is followed by a `see:` line naming the page that helps (#11).

### Moving from 0.1

```sh
tegata migrate > tegata.new.yaml   # also lists the tegata check commands for your templates
diff tegata.yaml tegata.new.yaml   # comments are not kept
mv tegata.new.yaml tegata.yaml
tegata apply --dry-run             # nothing to make
```

The provider protocol has not changed, so providers locked at 0.1 keep working. To move them to 0.2, set `version: "^0.2"` and run `tegata init --upgrade`.

## [0.1.1] - 2026-10-18

### Fixed

- `tegata init` stays under GitHub's limit for requests without a token: without `GITHUB_TOKEN`, it downloads release files from the public download URLs and uses the API only for the list of releases. With a token, each release is fetched once instead of once per file. A 403 or 429 without a token says how to set one (#3).

## [0.1.0] - 2026-10-18

The first release.

### Added

- The commands `init`, `check`, `status`, `apply`, `rotate`, `settle`, `prune`, `set`, `import`, and `render`.
- Stores: Google Cloud Secret Manager, and a local directory for trying tegata.
- The built-in providers `random`, `manual`, and `value`, and the providers `cloudflare` (`api_token`, `tunnel_token`), `tailscale` (`auth_key`), `aws` (`ses_smtp_credentials`), `gcp` (`sql_user`), and `terraform` (`outputs`).
- The provider protocol (version 1), and the `tegata-plugin` crate for writing providers in Rust.
- `tegata init` installs providers from GitHub releases: it checks the minisign signature of `SHA256SUMS` and records the SHA-256 of every platform's file in `tegata.lock`.
- Destinations: copies of secrets in the GitHub Actions secrets of a repository or an environment.
- Releases are built on GitHub-hosted runners with artifact attestations, and `SHA256SUMS` is signed by the maintainer.

[Unreleased]: https://github.com/k-kawa/tegata/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/k-kawa/tegata/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/k-kawa/tegata/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/k-kawa/tegata/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/k-kawa/tegata/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/k-kawa/tegata/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/k-kawa/tegata/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/k-kawa/tegata/releases/tag/v0.1.0
