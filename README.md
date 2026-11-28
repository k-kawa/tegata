# tegata

**Secrets lifecycle as code for cloud secret stores.** tegata creates secrets (random keys, API tokens for services such as Cloudflare and Tailscale, database passwords), stores them in a cloud secret store, gives each server or application read access to exactly the secrets you list for it, rotates them, cleans up the old ones, and fills in configuration templates on the servers.

Everything is declared in one YAML file. No server to run, no Kubernetes required.

> **Status:** early. Its author uses tegata to manage the secrets of their own hosted service (its staging environment today; production, when it launches, is built with tegata from the start), but the configuration format and the provider protocol may still change before 1.0. The only store today is Google Cloud Secret Manager.

## Why

Cloud secret stores and Vault-style servers are good at *storing* secrets. Rotating secrets that belong to *other services* is usually left to you: write a rotation function per service, or do it by hand in each dashboard. tegata puts the whole lifecycle in one place:

- **Create:** a resource names a provider (`random`, `cloudflare`, `tailscale`, ...) and its settings. `tegata apply` creates what does not exist yet.
- **Store and grant:** values go to Secret Manager. Each secret names its readers (identities: the service accounts of servers, applications, CI workflows), and only they can read it.
- **Rotate and clean up:** `tegata rotate` makes a new generation; after the servers pick it up, `tegata prune` deletes what the provider created for older generations (for example, the old API token) and disables the old versions.
- **Fill in:** on a server, `tegata render` replaces `__NAME__` in templates with the stored values.
- **Deliver:** copies of secrets can also go to GitHub Actions secrets (of a repository or an environment). tegata writes them again whenever the value changes, so CI picks up a rotation on its next run.

Providers are separate executables that speak JSON over stdin and stdout, so you can add one in any language without changing tegata.

How this compares with cloud secret stores, OpenBao and Vault, Infisical, External Secrets Operator, Terraform, and others, and when one of them fits better: [How tegata compares with other tools](docs/concepts/compared-with-other-tools.md).

## Quick look

To try it on your machine without a cloud account, see [examples/minimal](examples/minimal).

```yaml
# tegata.yaml
stores:
  main:
    gcp:
      project: my-project
      location: us-central1        # where secret replicas live (user-managed replication)

identities:                        # who reads secrets: names for IAM members
  app: [serviceAccount:app-vm@my-project.iam.gserviceaccount.com]

providers:                         # external providers (random, manual and value are built in)
  cloudflare:
    source: github.com/k-kawa/tegata # installed by `tegata init`
    version: "^0.5"
    config: { account_id: 0123456789abcdef }
    credentials:                   # never write secrets in the YAML
      api_token: { env: TEGATA_CLOUDFLARE_TOKEN }

resources:
  session_key:
    provider: random
    config: { bytes: 32 }
    stores:
      main:                        # where it is stored, under what name, and who reads it
        - { name: SESSION_KEY, readers: [app] }
    previous: { name: PREVIOUS_SESSION_KEY } # rotate copies the current value here first
  releases_read:
    provider: cloudflare
    type: api_token
    config:
      name: releases read
      policies:
        - permissions: [Workers R2 Storage Bucket Item Read]
          r2_buckets: [releases]
    stores:
      main:                        # one entry per provider output
        - { output: id, name: RELEASES_ACCESS_KEY_ID, readers: [app] }
        - { output: r2_secret_access_key, name: RELEASES_SECRET_ACCESS_KEY, readers: [app] }
```

```text
# templates/app/app.env
SESSION_KEY=__SESSION_KEY__
PREVIOUS_SESSION_KEY=__PREVIOUS_SESSION_KEY__
RELEASES_ACCESS_KEY_ID=__RELEASES_ACCESS_KEY_ID__
RELEASES_SECRET_ACCESS_KEY=__RELEASES_SECRET_ACCESS_KEY__
```

```sh
tegata init                  # install the providers, pinned in tegata.lock
tegata check app templates/app # providers, and app can read every name in templates/app
tegata apply                 # containers, read access, missing values
tegata status                # generations, enabled versions, readers

# on the server (no YAML needed; on GCP VMs the project comes from the metadata server)
tegata render templates/app /etc/app
```

Rotating a key:

```sh
tegata rotate session_key    # new generation; the old value moves to PREVIOUS_SESSION_KEY
# ... re-run `tegata render` on the servers and restart the services ...
tegata settle session_key    # PREVIOUS_SESSION_KEY = SESSION_KEY (the old value is no longer accepted)
tegata prune session_key     # disable the old versions
```

## Commands

| Command | What it does |
| --- | --- |
| `tegata init [--upgrade]` | Installs the providers that have a `source`, and writes `tegata.lock`. See [Installing providers](#installing-providers) |
| `tegata check [<identity> <templates>]` | Checks the configuration and the providers; with an identity and templates, also that every `__NAME__` in them is made by some resource and readable by that identity |
| `tegata status` | Shows each resource and secret: generations, enabled versions, which identities read it. Also lists tegata secrets that are no longer in the YAML |
| `tegata apply [--yes \| --dry-run]` | Creates secret containers, labels and read access; creates values that do not exist yet; re-reads `data` resources; writes [destinations](docs/reference/configuration.md#destinations) |
| `tegata rotate [--yes \| --dry-run] <resource>...` | Creates a new generation (copying the current value to `previous` first, if set) |
| `tegata settle <resource>...` | Makes `previous` equal to the current value (the end of a rotation) |
| `tegata prune [<resource>...]` | Deletes what providers created for older generations and disables those versions. Versions are disabled, not destroyed |
| `tegata set <resource>` | Puts a value by hand (hidden input on a terminal, otherwise stdin). For `manual` resources, or to restore a value |
| `tegata import <templates> <dir>` | Fills secrets that have no value from files you filled in by hand before using tegata |
| `tegata migrate` | Prints a configuration written for tegata 0.1 in the current form |
| `tegata env <name>` | Prints one environment's configuration, with its overrides merged in |
| `tegata render [--project <p>] <templates> <out>` | Fills `__NAME__` (and `__NAME\|sha256__`, the SHA-256 of the value) in each template file. Names that are missing or unreadable stay as they are and are listed |

The configuration file is `tegata.yaml`, or `-f <file>` / `TEGATA_FILE`. Every key is described in the [configuration reference](docs/reference/configuration.md), and every command in the [command reference](docs/reference/commands.md). Staging and production can share one configuration, each with its own file of differences (`environments`, chosen with `-e`; [guide](docs/guides/staging-and-production.md)).

**Values that stop working at once.** Some things can hold only one value: a database user's password, a Cloudflare Tunnel's secret. Creating a new one breaks new connections until the servers are updated. Providers declare these types, and tegata asks before creating them (`--yes` to skip, `--dry-run` to only show).

## Providers

| Provider | Types | What it makes |
| --- | --- | --- |
| `random` (built in) | | Random bytes as hex (`bytes`, default 32) |
| `manual` (built in) | | A value you type in (`tegata set`) |
| `value` (built in) | data | Fixed, non-secret values written in the YAML |
| `tegata-provider-cloudflare` | `api_token`, `tunnel_token`, `turnstile_widget` | Account API tokens (also usable as R2 keys), Tunnel tokens, Turnstile site and secret keys |
| `tegata-provider-tailscale` | `auth_key` | Auth keys for joining a tailnet |
| `tegata-provider-aws` | `access_key`, `ses_smtp_credentials` | IAM access keys, and Amazon SES SMTP credentials (an access key for an IAM user) |
| `tegata-provider-gcp` | `sql_user` | Cloud SQL built-in user passwords |
| `tegata-provider-terraform` | `outputs` (data) | Values read from Terraform outputs |

Settings, outputs, and rotation behavior of each: [providers](docs/reference/providers.md). Writing a provider: [the provider protocol](docs/reference/provider-protocol.md).

### Installing providers

A provider is either a `command` you installed yourself, or a `source` that `tegata init` installs from GitHub releases:

```yaml
providers:
  cloudflare:
    source: github.com/k-kawa/tegata   # a GitHub repository
    version: "^0.5"                    # a version requirement (Cargo syntax: ^1.2, ~1.2, >=1, 1.2.3, *)
  example:
    source: github.com/someone/tegata-provider-example
    version: "1"
    public_key: "RWQ…"                 # the minisign public key its author publishes
  local:
    command: ./bin/my-provider          # relative to this YAML if it has a `/`, otherwise from PATH
```

> The official releases are signed with the key in [SECURITY.md](SECURITY.md#release-signing-key), which tegata has built in.

`tegata init`:

1. picks the newest release that matches `version` (or keeps the one in `tegata.lock`),
2. downloads `SHA256SUMS` and checks its minisign signature with `public_key` (for `github.com/k-kawa/tegata`, the [official key](SECURITY.md#release-signing-key) built into tegata),
3. downloads the executable for this machine and checks it against `SHA256SUMS`,
4. records the version and the SHA-256 for every platform in `tegata.lock`.

Commit `tegata.lock`. Other machines that run `tegata init` then get the same files, checked against the lock, and tegata refuses a release whose files changed after you locked it. `tegata init --upgrade` moves to the newest matching versions. Other commands use only installed providers that match the lock; if anything is missing or changed, they ask you to run `tegata init`. `tegata render` never runs providers, so servers that only render need no `init`.

| Environment variable | Use |
| --- | --- |
| `TEGATA_CACHE_DIR` | Where providers are installed (default: `$XDG_CACHE_HOME/tegata`, or `~/.cache/tegata`) |
| `TEGATA_PROVIDER_MIRROR` | Install from a local directory instead of GitHub, laid out as `<dir>/<source>/<version>/<file>` (for machines without internet access) |
| `GITHUB_TOKEN` | Sent to GitHub (optional). Needed for private repositories. Without it, tegata init uses the API only for the list of releases and downloads files from the public download URLs, which keeps it well under GitHub's limit for unauthenticated requests |
| `TEGATA_GITHUB_API` | The GitHub API URL (default `https://api.github.com`) |
| `TEGATA_GITHUB_DOWNLOAD` | The base of the public download URLs (default `https://github.com`) |

Publishing your own provider: see [publishing providers](docs/guides/publishing-providers.md).

## Install

Prebuilt binaries for Linux (x86_64, aarch64; static, no dependencies) and macOS (x86_64, Apple Silicon) are on the [releases page](https://github.com/k-kawa/tegata/releases), named `tegata_<version>_<os>_<arch>`. Each release has a `SHA256SUMS` signed with the [release signing key](SECURITY.md#release-signing-key), and GitHub [artifact attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations) that show the files were built by this repository's release workflow:

```sh
v=0.5.0 p=linux_x86_64
gh release download v$v -R k-kawa/tegata -p "tegata_${v}_${p}" -p SHA256SUMS -p SHA256SUMS.minisig
minisign -V -P RWS+RgaPKYHijXCDQ/JCehzLyohjXERYxShqSb6lS71/MHaCS3agTxkB -m SHA256SUMS
grep " tegata_${v}_${p}$" SHA256SUMS | shasum -a 256 -c
gh attestation verify "tegata_${v}_${p}" -R k-kawa/tegata    # optional
install -m 0755 "tegata_${v}_${p}" /usr/local/bin/tegata
```

Then let `tegata init` install the providers (see [Installing providers](#installing-providers)).

Or build from source (Rust 1.87 or later): `cargo install --path crates/tegata`, and the same for each provider you use.

## Documentation

All of it, by kind: [docs](docs/README.md). The same documentation is on the website, in English and Japanese: [tegata.dev](https://tegata.dev).

- Guides: [Getting started](docs/guides/getting-started.md), [Rotating secrets](docs/guides/rotating-secrets.md), [Staging and production](docs/guides/staging-and-production.md), [Running on servers](docs/guides/running-on-servers.md), [Admin credentials and CI](docs/guides/admin-credentials.md), [Publishing providers](docs/guides/publishing-providers.md)
- Concepts: [When a secret needs `previous`](docs/concepts/previous-and-settle.md), [How tegata compares with other tools](docs/concepts/compared-with-other-tools.md)
- Reference: [Commands](docs/reference/commands.md), [Configuration](docs/reference/configuration.md) (every key of `tegata.yaml`, templates, environment variables), [Providers](docs/reference/providers.md), [Provider protocol](docs/reference/provider-protocol.md)
- [Changelog](CHANGELOG.md): what changed in each version, and how to move between versions
- [Security policy](SECURITY.md): reporting vulnerabilities, the release signing key

## License

[Functional Source License, Version 1.1, ALv2 Future License](LICENSE.md) (FSL-1.1-ALv2).

In short: you can use, modify, and redistribute tegata for any purpose except offering it to others as a commercial product or service that competes with it. Using tegata inside your company, for your own infrastructure, or in professional services for your clients is fine. Each version becomes available under the Apache License 2.0 two years after it is released.

FSL is a [Fair Source](https://fair.io) license, not an OSI-approved open source license. If your organization only allows OSI-approved licenses, check with them before using tegata.
