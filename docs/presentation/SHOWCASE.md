<p align="center"><img src="images/banner-en.png" alt="apnic-skills: APNIC data for Go"></p>

# apnic-skills: APNIC data for Go: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Go SDK and command line for APNIC's public registry, routing and RPKI data.

Download: [PowerPoint](apnic-skills-en.pptx) · [PDF](apnic-skills-en.pdf)

## One client for many data formats

| Before | With this project |
| --- | --- |
| Each APNIC service has its own format and address | One Go client and one CLI return structured results |
| An IRR dump over one slow connection takes a long time | Large files download in 2 MiB ranges with four workers |
| Only today's registration record is easy to see | RDAP lookups accept a date for past records |

## Data you can read

<img src="images/features-en.png" alt="Allocation statistics; RDAP, whois, reverse DNS; Transfers and changes; Routing data; RPKI repository; Filters">

## How a request runs

<img src="images/flow-en.png" alt="Command or call → Cache → Request → Download → Result">

## What is in the repository

| Part | What it does |
| --- | --- |
| Root package | The apnic Go package: client, options, fetchers and filters |
| cmd/apnic | The command line, built with cobra |
| internal/ | Transport, parsers, models and history |
| docs/ | Full reference in English; workflows and command guide in Chinese |
| website/ | MkDocs source of the project site |

## Start with the CLI

1. Build the CLI with Go 1.25 or newer
2. Run apnic delegated to download today's allocation file
3. Add --json and pipe the result to jq
4. Import the package when you need the data in Go

```bash
go get github.com/hitechcloudvn/apnic-skills
go build -o bin/apnic ./cmd/apnic

apnic filter --source delegated --country VN --type ipv4
apnic rdap ip 1.1.1.1 --date 2020-06-01T00:00:00Z
apnic bgp summary --bgp-source au
apnic irr serial
apnic verify integrity --type delegated
```

## Good to know

- **Not an APNIC product.** It reads public services and depends on their formats and availability
- **Browser-like headers by default.** Turn them off with --stealth=false, and keep the request rate modest
- **PGP is fetched, not checked.** verify integrity compares MD5; checking the signature is done with your own GPG
- **One prebuilt binary.** Releases carry linux-amd64; build from source elsewhere

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](apnic-skills-en.pdf)
