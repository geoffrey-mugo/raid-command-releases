# Raid Command

**Desktop operations software for live marketplace selling.**

Public installers and auto-update feed. Source is private — this page describes what the application does and how it's built.

`Electron` · `React` · `TypeScript` · `Node.js` · `SQLite`

---

## The problem

During a live selling show, a seller moves fast: auctions close, giveaways resolve, buyers hit Buy It Now, offers get accepted. Every one of those events becomes a package that needs a buyer number, a label, and a place in the queue. Done by hand, it's a person with a clipboard trying to keep up with a live audience — and mistakes surface days later as the wrong box going to the wrong customer.

Raid Command turns that into software.

## What it does

**Live event processing** — Captures marketplace events as they happen: auctions, giveaways, Buy It Now purchases, accepted offers, and flash sales.

**Automatic buyer assignment** — Assigns buyer and box numbers as events arrive, handling returning buyers and per-show numbering schemes without manual lookup.

**Automated label printing** — Generates thermal labels for buyers and items, with configurable printer routing, label sizing, print modes, reprints, test printing, and PDF preview.

**Searchable history** — Show history, buyer history, auction history, purchase history, and a full label/print record, all queryable after the fact.

**Operational resilience** — Event deduplication, print queue management, application health monitoring, error handling, and recovery workflows for when something goes wrong mid-show.

---

## Architecture notes

**Pluggable marketplace capture.** Marketplace-specific event collection is deliberately separated from core application logic. Adding a new marketplace means writing a capture adapter, not modifying the engine — the alternative was a codebase where every new platform rewrote the previous one.

**Local-first persistence.** All state lives in SQLite on the machine running the show, with schema migrations and restart-safe application data. A show can't depend on a network round-trip; if the connection drops mid-auction the application keeps working and reconciles after.

**Idempotent event handling.** Marketplace event streams deliver duplicates. Every event is deduplicated before it reaches assignment logic, because a double-assigned buyer number is worse than a missed one.

**Queued printing.** Label printing is a queue, not a call. Printers jam, run out of stock, and go offline mid-show; the queue survives all three and supports reprints without re-deriving state.

---

## Build & release

- Packaged macOS builds with installer and update workflows
- Auto-update feed (`latest.yml` / `latest-mac.yml`) served from this repository
- Releases managed by CI (`release.yml`)
- Automated unit tests, integration tests, boot smoke tests, and release verification

---

## Screenshots

> _TODO — add screenshots of the live show view, label configuration, and history/search._

---

## Downloads

See [Releases](https://github.com/geoffrey-mugo/raid-command-releases/releases) for the latest installers.

---

Built by [Geoffrey Mugo](https://github.com/geoffrey-mugo)
