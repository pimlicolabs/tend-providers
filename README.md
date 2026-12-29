# tend-providers

The releases of tend's own providers. A provider adds resource types to
[tend](https://github.com/pimlicolabs/tendctl), for software that has an API or a server of
its own.

| Provider | Manages |
| --- | --- |
| `docker` | Images, containers, networks, volumes, plugins, registry logins and Compose projects |
| `postgres` | Roles and databases of PostgreSQL |

## Use one

Declare it in a config, and tend downloads it:

```hcl
provider "docker" {
  source  = "github.com/pimlicolabs/tend-providers/docker"
  version = "0.1.0"
}
```

`tend validate` then says which `sha256` to add. The page of each
[release](https://github.com/pimlicolabs/tend-providers/releases) has the whole block to copy.

A release has all the providers, with one version and one hash. A config can use another
version of each. This needs a tend later than v0.4.0.

## Where the code is

In [`providers/`](https://github.com/pimlicolabs/tendctl/tree/main/providers) of tend's
repository, with its tests and documentation. Please report problems there.
