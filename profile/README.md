# PWNER

A power tool for web security testing: proxy, scanner, intruder, repeater and AI
agent in one Rust binary. Local-first.

---

<img src="https://raw.githubusercontent.com/pwnerio/PWNER/main/assets/social/pwner-social-card.png" alt="PWNER, a power tool for web security testing" width="100%">

<img src="https://raw.githubusercontent.com/pwnerio/PWNER/main/assets/http-history.webp" alt="PWNER's HTTP History view: captured flows with status, host, method, path, response size and timing" width="100%">

## What PWNER does

PWNER sits between your browser and a target. It captures the traffic, lets you
change it in flight, scans it for vulnerabilities, and replays or fuzzes anything
you captured. It runs on your machine from one binary.

- **Proxy**: HTTP/1.1, HTTP/2, HTTP/3 and WebSocket, plus WebTransport session
  capture, with TLS fingerprint passthrough and live tampering
- **Scanner**: 64 active checks that confirm a bug before filing it, and 47
  passive checks that read the traffic without sending anything
- **Intruder**: 21 payload generators, 33 processors, sniper through cluster bomb
- **Repeater**: replay and modify a request over HTTP/1.1, HTTP/2 or HTTP/3
- **AI agent**: 144 MCP tools, so opencode, Codex, Cursor or any MCP client can
  drive the proxy, scanner and findings
- **Race conditions**: single-packet and last-byte sync
- **Oastify**: blind callbacks over 8 protocols, with no external collaborator
- **Crawler** and **Mirage**: headless browsing, plus browser TLS and H2
  fingerprints
- **JS bundles**, **Nerve**, **content discovery**, **mobile analysis**, **Lua
  extensions** and **Synaps** WebAssembly modules

### Pricing

- **Community**: free for personal and educational use, no account
- **Pro**: 10 EUR per month, prepaid, for paid client work. Adds the offensive
  toolkit, collaboration, multi-project isolation and the full 144-tool MCP
  surface
- **Students**: 12 months of Pro with the GitHub Student Developer Pack

### Privacy

No telemetry or crash reports, and your traffic stays on your machine.
Accounts are anonymous IDs with no email or password. Card payments go through
Stripe, crypto through BTCPay Server (Bitcoin and Monero), with no KYC.

## Repositories

| Repo | Description |
|------|-------------|
| [PWNER](https://github.com/pwnerio/PWNER) | Community hub: bug reports, feature requests, discussions, releases |
| [synaps-community](https://github.com/pwnerio/synaps-community) | WASM vulnerability-detection modules for the PWNER scanner |
| [homebrew-tap](https://github.com/pwnerio/homebrew-tap) | Homebrew cask: `brew install --cask pwnerio/tap/pwner-cyber` |

## Links

- **Website:** [pwner.io](https://pwner.io)
- **Documentation:** [docs.pwner.io](https://docs.pwner.io/)
- **Download:** [pwner.io/download](https://pwner.io/download)
- **X / Twitter:** [@pwnerio](https://x.com/pwnerio)
- **LinkedIn:** [PWNER Cyber](https://www.linkedin.com/company/pwner-cyber)
- **Built by:** [Dodu Security](https://dodu.se), the studio behind PWNER, for
  fixed-fee smart contract and web application audits

## License

PWNER is proprietary software. Community is free for personal and educational
use; paid work needs a Pro licence. See
[pwner.io/pricing](https://pwner.io/pricing).
