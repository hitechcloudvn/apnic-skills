<p align="center"><img src="docs/presentation/images/banner-en.png" alt="apnic-skills: APNIC data for Go: Go SDK and command line for APNIC's public registry, routing and RPKI data"></p>

# apnic-skills: APNIC data for Go

**English** · [Tiếng Việt](README.vi.md)

A Go library and the `apnic` command for the public data of APNIC, the internet registry for Asia-Pacific. They read allocation statistics, RDAP and whois records, transfers, the routing registry, BGP table analysis and the RPKI repository, and return Go structs or JSON.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/apnic-skills-en.pptx), [PDF](docs/presentation/apnic-skills-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="Data you can read: Allocation statistics; RDAP, whois, reverse DNS; Transfers and changes; Routing data; RPKI repository; Filters"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Command or call → Cache → Request → Download → Result"></p>

> [中文版](README.zh-CN.md) · Full method and option reference: [docs/REFERENCE.md](docs/REFERENCE.md)

## Install

The SDK needs Go 1.25 or newer:

```bash
go get github.com/hitechcloudvn/apnic-skills
```

The CLI is built from a clone, or downloaded as `apnic-linux-amd64` from
[Releases](https://github.com/hitechcloudvn/apnic-skills/releases):

```bash
go build -o bin/apnic ./cmd/apnic
```

## Use the SDK

```go
package main

import (
    "context"
    "fmt"
    "log"

    apnic "github.com/hitechcloudvn/apnic-skills"
)

func main() {
    client := apnic.NewClient()
    ctx := context.Background()

    network, err := client.RDAPLookupIP(ctx, "1.1.1.1")
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println(network.Handle, network.Country, network.Type)

    entries, err := client.GetDelegatedEntries(ctx)
    if err != nil {
        log.Fatal(err)
    }
    vn := apnic.NewFilter(entries).ByCountry("VN").ByType("ipv4").Result()
    fmt.Println("IPv4 delegations in VN:", len(vn))
}
```

## Use the CLI

```bash
apnic delegated --json | jq '.Entries | length'
apnic filter --source delegated --country VN --type ipv4
apnic rdap ip 1.1.1.1 --date 2020-06-01T00:00:00Z   # registration at a point in time
apnic whois ip 1.1.1.1
apnic bgp summary --bgp-source au
apnic irr serial
apnic rpki notification
apnic verify integrity --type delegated
```

## Which command reads what

| Data | Commands | Source |
|---|---|---|
| Allocation statistics | `delegated`, `extended`, `assigned`, `ipv6-assigned`, `legacy`, `history`, `years`, `filter` | `ftp.apnic.net` |
| Registration records | `rdap`, `whois`, `reverse-dns` | `rdap.apnic.net`, `whois.apnic.net:43`, DNS |
| Transfers and changes | `transfers`, `transfers-all`, `changes` | `ftp.apnic.net` |
| Routing registry (IRR) | `irr`, 19 RPSL object types and the current serial | `ftp.apnic.net` |
| BGP table analysis | `bgp`, sources `current`, `au`, `hk` | `thyme.apnic.net` |
| RPKI repository | `rpki`, RRDP notification and snapshot | `rrdp.apnic.net` |
| Other registries | `rex`, cross-RIR resources and holders | `api.rex.apnic.net` |
| Service telemetry | `stats-telemetry` | `ftp.apnic.net` |
| Integrity | `verify`: MD5 check of a stats file; download of its PGP signature and the public key | `ftp.apnic.net` |

`apnic <command> --help` lists the flags. `--json` prints raw JSON where the command supports it.

## Request behaviour

1. **Cache**: responses are kept for 30 minutes (`--cache-ttl`, 0 turns it off).
2. **Headers and pacing**: by default requests carry browser-like headers and wait a random 200 to 800 ms.
   `--stealth=false` sends only a user agent and `Accept`. Set `--rate-limit` to cap requests per second.
3. **Large files**: APNIC limits the speed of each FTP connection, so big files are split into 2 MiB ranges with
   four workers. Servers without range support fall back to one connection.

Follow APNIC's terms of use for the data and keep the request rate modest when you run this on a schedule.

## Development

```bash
APNIC_NO_JITTER=1 go test -cover ./...   # skips the random delay
```

More documents: [workflow examples](docs/workflows.md) and [full command guide](docs/SKILLS.md), both in Chinese.

## License

MIT, see [LICENSE](LICENSE). This project reads APNIC's public services; it is not an APNIC product.

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md)
