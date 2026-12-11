# Hi, I'm Whois9 👋

**Public Whois/RDAP lookup for public suffixes** — free, open, and honest about how it works.

Whois9 answers one question: **who holds this domain?**

Every registrable public suffix is held by a different — and mutually distrusting — party. For that delegation model to work, holders must be publicly discoverable. Whois9 surfaces the holder by querying each registry's **own RDAP service** (RFC 9082/9083) straight from the visitor's browser.

- 🌐 **Service**: [whois9.dev](https://whois9.org/) · [About](https://whois9.org/about.html)
- 📦 **Code & registry list**: [whois9/list](https://github.com/whois9/list)

## How it works

1. Type a domain — IDN names are converted to punycode (RFC 3492) and matched against the **longest suffix**.
2. The browser calls the matching registry's RDAP endpoint directly over HTTPS.
3. No CORS headers? The request falls back to `/api/rdap`, a minimal proxy that only forwards to endpoints from the public list.
4. Results render from the RFC 9083 JSON: statuses, events, nameservers, entities, abuse contacts — plus the raw response for auditing.

## The registry list

One JSON file: [`data/rdap-suffixes.json`](https://github.com/whois9/list/blob/main/data/rdap-suffixes.json) — covering all IANA bootstrap TLDs (RFC 9224, auto-synced from the official database) plus ownership-verified community suffixes.

Operate a suffix outside the IANA bootstrap? One JSON entry plus one DNS TXT record is all it takes — see [CONTRIBUTING.md](https://github.com/whois9/list/blob/main/CONTRIBUTING.md).

## Principles

- No accounts, no scraping, no opaque database — just public RDAP data.
- RFC-compliant end to end (9224 · 9082 · 9083).
- MIT / CC0. Not affiliated with IANA or ICANN.
