# Hi, I'm Whois9 👋

**Public Whois/RDAP lookup for public suffixes** — free, open, and honest about how it works.

Whois9 answers one question: **who holds this domain?**

Every registrable public suffix is held by a different — and mutually distrusting — party. For that delegation model to work, holders must be publicly discoverable. Whois9 surfaces the holder by querying each registry's **own RDAP service** (RFC 9082/9083) straight from the visitor's browser.

- 🌐 **Service**: [whois9.org](https://whois9.org/) · [About](https://whois9.org/about)
- 📦 **Code & registry list**: [whois9/list](https://github.com/whois9/list)

## How it works

1. Type a domain — IDN names are converted to punycode (RFC 3492) and matched against the **longest suffix**.
2. The browser calls the matching registry's RDAP endpoint directly over HTTPS.
3. No CORS headers? The request falls back to `/api/rdap`, a minimal proxy that only forwards to endpoints from the public list.
4. Results render from the RFC 9083 JSON: statuses, events, nameservers, entities, abuse contacts — plus the raw response for auditing.

## For registry operators

Operate a suffix (eTLD) whose RDAP service is not yet in the IANA bootstrap? Fill in the [suffix submission form](https://github.com/whois9/list/issues/new?template=suffix-submission.yml) — a bot opens the PR for you, then one DNS TXT record proves you control the zone. CI verifies RDAP RFC 9082/9083 compliance and CORS automatically. Details: [CONTRIBUTING.md](https://github.com/whois9/list/blob/main/CONTRIBUTING.md).

Suffixes already in the IANA bootstrap are adopted automatically — no action needed.

## For tool builders & integrators

Point your own whois tool at our dataset to cover **every public suffix**, including those the IANA bootstrap doesn't publish:

- Dataset: `https://whois9.org/data/rdap-suffixes.json` (CORS-enabled, MIT/CC0)
- CORS fallback proxy: `https://whois9.org/api/rdap?q=<domain>`
- Lookup algorithm & integration guide: [README — For integrators](https://github.com/whois9/list#for-integrators--use-the-dataset-in-your-own-tool)

## Principles

- No accounts, no scraping, no opaque database — just public RDAP data.
- RFC-compliant end to end (9224 · 9082 · 9083).
- MIT / CC0. Not affiliated with IANA or ICANN.
