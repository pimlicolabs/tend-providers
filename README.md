# tend-providers

These [releases](https://github.com/pimlicolabs/tend-providers/releases) add
resource types to [tend](https://tendctl.dev/) for Linux hosts on amd64 and arm64.

| Provider | Manages |
| --- | --- |
| [`docker`](https://tendctl.dev/docs/reference/resources/#docker) | Images, containers, networks, volumes, plugins, registry logins and Compose projects |
| [`postgres`](https://tendctl.dev/docs/reference/resources/#postgresql) | PostgreSQL roles and databases |

## Use a provider

[Install tend](https://tendctl.dev/docs/install/) v0.5.0 or later. Copy the
block you need into an `.hcl` file in your config directory.

```hcl
provider "docker" {
  source  = "github.com/pimlicolabs/tend-providers/docker"
  version = "0.1.0"
  sha256  = "e6e02b7cc1032803a8ead98b1d848a804ca45e066289021ede6fbaeac0297fcb"
}
```

```hcl
provider "postgres" {
  source  = "github.com/pimlicolabs/tend-providers/postgres"
  version = "0.1.0"
  sha256  = "e6e02b7cc1032803a8ead98b1d848a804ca45e066289021ede6fbaeac0297fcb"
}
```

Run `tend validate` in that directory. It downloads the provider schema and
checks the config without connecting to a host. tend copies the provider to
the host when needed. No GitHub token or separate installation is required.

Each [release](https://github.com/pimlicolabs/tend-providers/releases/latest)
includes both providers. They share a `sha256` because it pins the release's
`SHA256SUMS` file. To upgrade either provider, copy its new `version` and
`sha256` together.

See the [provider guide](https://tendctl.dev/docs/guides/providers/) for a
PostgreSQL example or [run a Docker container](https://tendctl.dev/docs/guides/docker/).

## Source and issues

The [source and tests](https://github.com/pimlicolabs/tendctl/tree/main/providers)
live in tendctl. Please [report issues there](https://github.com/pimlicolabs/tendctl/issues).
