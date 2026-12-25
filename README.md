<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Zyvor Payments: orchestrate, record and reconcile payments, for Indian businesses. Sandbox status.">

[![CI](https://github.com/zyvorai/vayora/actions/workflows/ci.yml/badge.svg)](https://github.com/zyvorai/vayora/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/zyvorai/vayora?label=release&color=0071e3)](https://github.com/zyvorai/vayora/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/vayora/) &nbsp;·&nbsp; [How it works](docs/zyvor/HOW_IT_WORKS.md) &nbsp;·&nbsp; [Status](docs/zyvor/STATUS.md) &nbsp;·&nbsp; [API](openapi/zyvor.yaml)

</div>

**Your provider moves the money. You keep the ledger that proves where it went.**

Zyvor Payments (this repository, `vayora`) routes payments through your own provider, keeps a double-entry ledger and reconciles settlements. It is for Indian businesses and developers who want to run that themselves; today you can try it as a local sandbox.

> **Honest status.** Payments, ledger, reconciliation, billing, collections, disputes, payouts, GST invoicing, dual money modes (orchestrate / acquire), PhonePe and sponsor_upi adapters, settlement batches and network card tokens are built and tested against **local simulators**; the one live-sandbox exception is **Cashfree UPI intent and QR**. Orchestrate does not custody funds; acquire posts custody ledger accounts under a **licensed sponsor** (counsel + LOI required before live). Zyvor is **not itself a licensed PA**. Does not file GST returns. [STATUS.md](docs/zyvor/STATUS.md) · [ACQUIRE_MODE.md](docs/zyvor/ACQUIRE_MODE.md).

<a id="try-the-sandbox-simulated-providers-no-real-money"></a>

## Quickstart

The sandbox uses simulated providers: no real money moves. You need Rust, a local Postgres with `psql`, an **empty** database, and pnpm.

```sh
git clone https://github.com/zyvorai/vayora.git
cd vayora
OWNER_URL=postgres://you@localhost:5432/zyvor_sandbox ./scripts/zyvor-sandbox.sh
pnpm install
ZYVOR_API_URL=http://localhost:8080 pnpm --filter @zyvor/checkout dev   # then open the printed checkout URL
```

The merchant console: see `apps/zyvor-console/.env.example`, then `pnpm --filter @zyvor/console dev`. Deployment assets are in [deploy/zyvor](deploy/zyvor/).

## What you get

<table>
<tr>
<td width="33%" valign="top">

**No double charges**

Idempotent writes; an uncertain provider outcome becomes `unknown` and blocks new attempts until resolved.

</td>
<td width="33%" valign="top">

**Explained settlements**

Each settlement lists payments, refunds, fees, adjustments and the bank match; anything unexplained becomes a case.

</td>
<td width="33%" valign="top">

**Double-entry ledger**

Append-only and balanced per currency; corrections are reversals.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Routing**

A capability matrix, rules and fees choose a provider, and the decision is recorded.

</td>
<td width="33%" valign="top">

**Your own provider**

Razorpay, Cashfree, PhonePe, `sponsor_upi`, `custom` and a simulator behind one trait. [Providers](docs/zyvor/BRING_YOUR_OWN_PROVIDER.md)

</td>
<td width="33%" valign="top">

**Billing and collections**

Subscriptions, GST invoices, UPI AutoPay mandates, payment links, disputes and payouts.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Tenant isolation and safety**

Row-level security, rate limits, TOTP and roles, SSRF-guarded webhooks and a tamper-evident audit chain. [Threat model](docs/zyvor/THREAT_MODEL.md)

</td>
</tr>
</table>

<a id="how-it-works"></a>

## How it works

**Orchestrate:** your provider collects and settles; Zyvor routes, records and reconciles.<br>
**Acquire:** a licensed sponsor holds escrow; Zyvor posts custody accounts, settlement batches and payout rails ([Acquire mode](docs/zyvor/ACQUIRE_MODE.md)).

```mermaid
flowchart LR
  C([Customer]) --> CK[Checkout<br/>6 languages]
  CK --> API[zyvor-api<br/>Rust, axum]
  M([Merchant<br/>console, API, SDKs]) --> API
  API <--> DB[(PostgreSQL<br/>ledger, row-level security)]
  W[Worker] <--> DB
  API -- create payment --> P[Razorpay, Cashfree,<br/>PhonePe, sponsor_upi<br/>or custom]
  P -- signed webhooks --> API
  W -- ask, never re-send --> P
  W -- signed events --> M
  P -. orchestrate settles .-> B[(Merchant bank)]
  API -. acquire settle / payout .-> Rail[zyvor-settle]
  Rail --> B
```

## Documentation

| Topic | Pages |
|---|---|
| Start | [Overview](docs/OVERVIEW.md) · [All docs](docs/README.md) · [Examples](examples/README.md) |
| Design | [Architecture](docs/zyvor/ARCHITECTURE.md) · [How it works](docs/zyvor/HOW_IT_WORKS.md) |
| Modes | [Acquire](docs/zyvor/ACQUIRE_MODE.md) · [Provider contract](docs/zyvor/PROVIDER_CONTRACT.md) · [Regulatory position](docs/zyvor/REGULATORY.md) |
| Project | [Status](docs/zyvor/STATUS.md) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) |

## Regulatory notice

Publishing code is free; moving money in India is not. Running this in production needs, at minimum, authorisation from RBI as a payment aggregator (or a licensed partner), a bank and provider agreements, and a review of data-localisation and DPDP obligations. See [REGULATORY.md](docs/zyvor/REGULATORY.md).

Security issues: [SECURITY.md](SECURITY.md). Contributing: [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Source-available under the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.
