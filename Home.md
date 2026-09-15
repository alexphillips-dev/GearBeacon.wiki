GearBeacon is a private, single-owner UniFi Store inventory monitor. It checks stock on your server, organizes watches and purchase plans, and sends alerts through the channels you choose. No GearBeacon or Ubiquiti cloud login is required.

This wiki covers **GearBeacon 1.2.0**, including the current repository layout. Start with the installation guide for your platform, then use the task guides as needed. Downloaded release archives keep the layout they shipped with; source-launcher differences are explained in [Source installation](https://github.com/alexphillips-dev/GearBeacon/wiki/Source-Installation).

Current dev additions are labeled in their guides: saved views, compact Watchlist, budget-aware collection alerts, alert explanations, stable Activity pages, background refresh improvements, and verified updates. They are not part of the published v1.2.0 downloads. Dev now uses schema v12/export format v8; review [recovery compatibility](https://github.com/alexphillips-dev/GearBeacon/wiki/Backups-and-Recovery#current-dev-compatibility) before upgrading.

## Start here

For optional purchasing on current dev, use [Auto-buy: address setup and verification](https://github.com/alexphillips-dev/GearBeacon/wiki/Auto-buy). It explains the Home nickname, both terminal confirmation steps, and the Profiles and Verify commands. Auto-buy was added after the v1.3.0 stable release and requires current dev source; it is not included in those stable downloads.

1. [Choose an installation and finish first run](https://github.com/alexphillips-dev/GearBeacon/wiki/Getting-Started).
2. [Find products and build your Watchlist](https://github.com/alexphillips-dev/GearBeacon/wiki/Watchlist-and-Browse).
3. [Set up alerts and test delivery](https://github.com/alexphillips-dev/GearBeacon/wiki/Alerts-and-Notifications).
4. [Create a backup and test recovery](https://github.com/alexphillips-dev/GearBeacon/wiki/Backups-and-Recovery).

## Installation and hosting

| Guide | What it covers |
|---|---|
| [Windows](https://github.com/alexphillips-dev/GearBeacon/wiki/Windows-Installation) | Portable executable, automatic startup, task management, logs |
| [macOS](https://github.com/alexphillips-dev/GearBeacon/wiki/macOS-Installation) | Intel/Apple Silicon packages, LaunchDaemon, permissions |
| [Linux](https://github.com/alexphillips-dev/GearBeacon/wiki/Linux-Installation) | x64/ARM64 packages, systemd, secondary-storage access |
| [Docker and NAS](https://github.com/alexphillips-dev/GearBeacon/wiki/Docker-and-NAS) | Compose, persistent volumes, image pinning, private access |
| [Source installation](https://github.com/alexphillips-dev/GearBeacon/wiki/Source-Installation) | Node requirements, launchers, environment files, offline demo |
| [Configuration reference](https://github.com/alexphillips-dev/GearBeacon/wiki/Configuration-Reference) | Environment defaults, saved-setting precedence, ranges |
| [Security and access](https://github.com/alexphillips-dev/GearBeacon/wiki/Security-and-Access) | Access modes, owner login, password recovery, privacy |
| [Reverse proxy](https://github.com/alexphillips-dev/GearBeacon/wiki/Reverse-Proxy) | Same-host HTTPS, Caddy/Nginx examples, container limitations |

## Using GearBeacon

| Guide | What it covers |
|---|---|
| [Watchlist and Browse](https://github.com/alexphillips-dev/GearBeacon/wiki/Watchlist-and-Browse) | Filters, exact variants, imports, overview counts, purchases |
| [Collections and purchase planning](https://github.com/alexphillips-dev/GearBeacon/wiki/Collections-and-Purchase-Planning) | Grouping, quantities, actual spending, budgets, archive/undo |
| [Auto-buy (dev)](https://github.com/alexphillips-dev/GearBeacon/wiki/Auto-buy) | Companion setup, address nicknames, saved-profile checks, browser verification, recovery |
| [Alerts and notifications](https://github.com/alexphillips-dev/GearBeacon/wiki/Alerts-and-Notifications) | Item conditions, collection overrides, scheduling, retries |
| [Email and webhooks](https://github.com/alexphillips-dev/GearBeacon/wiki/Email-and-Webhooks) | SMTP/TLS, email previews, ntfy/Discord/Gotify, signed webhooks |
| [Stock insights and monitoring](https://github.com/alexphillips-dev/GearBeacon/wiki/Stock-Insights-and-Monitoring) | Confirmation rules, timelines, price windows, coverage gaps |
| [Activity and Operations](https://github.com/alexphillips-dev/GearBeacon/wiki/Activity-and-Operations) | Pagination, evidence, health, delivery failures, diagnostics |

## Maintenance and development

| Guide | What it covers |
|---|---|
| [Backups and recovery](https://github.com/alexphillips-dev/GearBeacon/wiki/Backups-and-Recovery) | Data paths, encryption, secondary copies, restore procedures |
| [Updates and rollback](https://github.com/alexphillips-dev/GearBeacon/wiki/Updates-and-Rollback) | Backup preparation, platform helpers, version compatibility |
| [Troubleshooting](https://github.com/alexphillips-dev/GearBeacon/wiki/Troubleshooting) | Startup, access, alerts, collections, storage, useful evidence |
| [API reference](https://github.com/alexphillips-dev/GearBeacon/wiki/API-Reference) | Authentication, regional identities, route map, request examples |
| [Development and releases](https://github.com/alexphillips-dev/GearBeacon/wiki/Development-and-Releases) | Architecture, test commands, CI, packaging, release policy |

For version history, read the [release notes](https://github.com/alexphillips-dev/GearBeacon/blob/main/docs/RELEASE_NOTES.md), [changelog](https://github.com/alexphillips-dev/GearBeacon/blob/main/docs/CHANGELOG.md), and [published releases](https://github.com/alexphillips-dev/GearBeacon/releases). Report vulnerabilities through the [private security process](https://github.com/alexphillips-dev/GearBeacon/blob/main/.github/SECURITY.md).

GearBeacon is independent and is not affiliated with or endorsed by Ubiquiti Inc. Ubiquiti and UniFi are trademarks of their respective owner. GearBeacon uses the [Apache License 2.0](https://github.com/alexphillips-dev/GearBeacon/blob/main/LICENSE); see [NOTICE](https://github.com/alexphillips-dev/GearBeacon/blob/main/NOTICE).
