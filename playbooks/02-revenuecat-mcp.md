# Playbook 02 — RevenueCat (MCP)

**Goal:** RC project wired to ASC products; paywall live; ASC keys linked.

**Tools:** RevenueCat MCP (`user-revenuecat`), `app-store-config.yaml`.

## Prerequisites

- ASC app record exists (create in ASC or API first).
- Subscription product IDs decided (pricing contract table).

## Steps

### 1. Create / verify project + iOS app

- Project name matches app
- iOS app bundle ID = `bundle_id` from config

### 2. Entitlement + products

- Entitlement: e.g. `premium`
- Attach ASC product IDs (weekly + yearly)
- Offering `default` with packages `$rc_weekly`, `$rc_annual`

### 3. Paywall

- Create paywall (copy: prices, trial, Terms → Apple EULA, Privacy URL)
- **Publish** on `default` offering

### 4. Link Apple keys (critical)

In RevenueCat → App → App Store Connect:

| Key | Purpose |
|-----|---------|
| **App Store Connect API** (.p8, Key ID, Issuer ID) | Product sync, metadata |
| **In-App Purchase** key | Subscription status |

Verify via MCP `get-app` or dashboard:

- `app_store_connect_api_key_configured: true`
- `subscription_key_configured: true`

**Never commit `.p8` files** — store in 1Password / CI secrets; only Key IDs in docs.

### 5. Client

- Public SDK key in app (`appl_...`)
- `PurchaseController` / equivalent: configure, check entitlement, restore

## MCP command patterns

```
GetMcpTools → server: user-revenuecat
CallMcpTool → list-apps, get-app, update-app, list-offerings, publish-paywall, ...
```

## Verification

- [ ] Offering `default` is current
- [ ] Paywall published
- [ ] Both ASC keys configured
- [ ] Sandbox purchase works on device

## Official docs

- [RevenueCat Docs](https://www.revenuecat.com/docs)
- [App Store Connect API keys in RC](https://www.revenuecat.com/docs/service-credentials/itunesconnect-app-specific-shared-secret)
