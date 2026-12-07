# Gate Control Center (GCC)

**Self-hosted Gate.io trading, native trading bot monitoring, portfolio analytics, and wallet management.**

[**Explore the GCC Live Demo**](https://zolpho.github.io/gate-bot-dashboard/) · [Developer: zolnode](https://github.com/Zolpho)

Gate Control Center (GCC) brings Gate.io operations into a unified web interface. Originally built to monitor exchange-native trading bots, it has evolved to include supported trading operations, multi-account wallet management, analytics, security, and administrative controls.

> **Project status:** Active development · **Source:** Private / proprietary · **Exchange:** Gate.io

## Screenshots

These captures illustrate the Aurora interface. Some screens use isolated simulated demo data, while native bot metrics may reflect live exchange read-only data. Screenshots are illustrative, not investment results or evidence of live demo trading.

### Overview

[![GCC Overview](screenshots/01-overview.webp)](screenshots/01-overview.webp)

Portfolio performance and native bot status at a glance.

### Native bot performance

[![GCC Bot Performance](screenshots/02-bot-performance.webp)](screenshots/02-bot-performance.webp)

Cumulative performance charts and trading metrics for supported native bots.

### Trading

[![GCC Trading](screenshots/03-trading.webp)](screenshots/03-trading.webp)

Market data, candlestick chart, order book, and simulated Limit and Market order entry in Demo.

### Wallet

[![GCC Wallet](screenshots/04-wallet.webp)](screenshots/04-wallet.webp)

Account-scoped wallet balances and asset reporting using simulated Demo balances.

<details>
<summary>More screenshots — Bot Control and Security</summary>

### Bot Control

[![GCC Bot Control](screenshots/05-bot-control.webp)](screenshots/05-bot-control.webp)

Simulated Spot Grid strategy configuration and review.

### Security

[![GCC Security](screenshots/06-security.webp)](screenshots/06-security.webp)

Isolated Demo-session security presentation.

</details>

[**Open GCC Live Demo →**](https://zolpho.github.io/gate-bot-dashboard/)

## Features

- **Native trading bots:** Monitor and manage supported Gate.io Spot Grid and Infinity Grid bots; review configuration, status and performance.
- **Spot Trading:** Limit and Market Buy/Sell order entry, order previews and confirmations, market data, order history, and supported order management through the Gate.io API. Live execution is subject to account authorization and operational safeguards; Demo trading is simulated.
- **Wallet:** View assets, balances, and supported deposit, withdrawal and transfer workflows.
- **Security:** Authentication, per-account action controls, Administrator policies, and auditing.
- **Interfaces:** Aurora, Classic, and isolated Demo experiences.

## Development Activity

GCC is actively developed in a private source repository. This public activity feed exposes only **commit dates and reviewed commit titles**—not source code, hashes, authors, diffs, private links, credentials, or operational details.

<!-- gcc-development-activity:start -->

**Private `main` history:** **546** published commits from **August 1, 2026** through **December 6, 2026**.

**By month:** **August:** 237 · **September:** 106 · **October:** 124 · **November:** 63 · **December:** 16

### Recent activity

- **2026-12-06** — Merge pull request #23 from Zolpho/security/python-dependencies
- **2026-12-06** — Upgrade GCC Python dependencies for issue 16
- **2026-12-06** — Merge pull request #22 from Zolpho/security/debian-base-image
- **2026-12-06** — Pin the Debian base image and apply targeted security updates
- **2026-12-06** — Merge pull request #21 from Zolpho/security/demo-route-authorization
- **2026-12-06** — Use the router path for Demo authorization
- **2026-12-06** — Merge pull request #20 from Zolpho/security/admin-mfa-reset
- **2026-12-06** — Serialize MFA reset enrollment with password rotation
- **2026-12-06** — Close Administrator MFA reset security review findings
- **2026-12-06** — Complete Administrator MFA reset and recovery (#17)
- **2026-12-06** — Restore portfolio history excluding Martingale
- **2026-12-06** — Merge pull request #19 from Zolpho/security/authenticator-lifecycle [skip ci]

[**View the complete development history →**](DEVELOPMENT.md)

<!-- gcc-development-activity:end -->

### GitHub contribution graph

For broader development activity, [view Zolpho's GitHub profile and contribution graph](https://github.com/Zolpho). When GitHub's **Private contributions** option is enabled, private-repository activity appears there anonymously. The profile graph covers overall GitHub activity, not GCC exclusively.

## Issues, Feedback & Roadmap

The public [GCC Issues tracker](https://github.com/Zolpho/gate-control-center/issues) is the place for:

- reproducible product bugs
- user-facing feature requests
- feedback about GCC behavior or usability
- selected public roadmap and exploration items

GCC development and source remain private. Internal implementation work, deployment/infrastructure details, security investigations, and other operationally sensitive work are intentionally kept out of the public tracker.

**Never post API keys, API secrets, account credentials, recovery material, private account details, or sensitive screenshots in a public issue.**

### Selected roadmap

- [Native Open Orders for Spot Grid and Infinity Grid](https://github.com/Zolpho/gate-control-center/issues/1)
- [Telegram notifications and read-only bot integration](https://github.com/Zolpho/gate-control-center/issues/2)
- [Passkey / WebAuthn login](https://github.com/Zolpho/gate-control-center/issues/3)
- [Show the actual Gate VIP level for each Wallet account](https://github.com/Zolpho/gate-control-center/issues/5)
- [Multi-exchange support (KuCoin and Binance)](https://github.com/Zolpho/gate-control-center/issues/6) — **Exploring / nice to have**

Completed public product milestones may also be retained in Issues for context, such as [Demo mode](https://github.com/Zolpho/gate-control-center/issues/4) and [Limit / Market Trading](https://github.com/Zolpho/gate-control-center/issues/9).

## Availability

**The application source code is private and not published here.** This public repository showcases the product and is not an installable open-source release.

## Disclaimer

Gate Control Center is an independent third-party project, not affiliated with or endorsed by Gate.io. Cryptocurrency trading carries financial risk. Functionality depends on available APIs, exchange permissions, and configured safeguards.

---

Developed and maintained by **zolnode**.
