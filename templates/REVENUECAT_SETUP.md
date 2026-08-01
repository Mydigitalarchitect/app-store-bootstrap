# {{APP_NAME}} — RevenueCat setup

Created via RevenueCat MCP + App Store Connect. IDs below are the **source of truth** for this app.

## Pricing (USD)

| Plan | Product ID | Price | Trial |
|------|------------|-------|-------|
| Weekly | | | |
| Yearly | | | |

## RevenueCat

| | |
|---|---|
| **Project** | |
| **iOS app** | · `bundle.id` |
| **Entitlement** | |
| **Offering** | `default` (current) |
| **Packages** | `$rc_annual` → yearly · `$rc_weekly` → weekly |
| **Public SDK key** | `appl_...` (safe in client) |

## App Store Connect

| | |
|---|---|
| **ASC app ID** | |
| **Bundle ID** | |
| **Subscription group** | |
| **Weekly ASC product ID** | |
| **Yearly ASC product ID** | |

### ASC UI (often Browser — pricing may lag after API create)

1. Subscriptions → set **weekly/yearly prices** + equalize territories.
2. Yearly → Introductory Offers → free trial (if applicable).
3. Subscription review screenshots (clears `MISSING_METADATA` when required).
4. Link ASC API key + IAP key in RevenueCat → Apps → iOS app.

Verify in RevenueCat:

- `app_store_connect_api_key_configured: true`
- `subscription_key_configured: true`

### Developer Portal (before Archive if using App Groups / widgets)

- App Group: `group....` — register + attach to main app
- Widget/extension App ID — same App Group

## Client wiring

- [ ] `Purchases.configure` with public SDK key
- [ ] Paywall gate on premium feature (real StoreKit — no mocks)
- [ ] Restore purchases + user-visible result
- [ ] Privacy + Support URLs in app match ASC

## Paywall

| | |
|---|---|
| **Name** | |
| **Offering** | `default` |
| **Status** | Draft / Published |
| **Builder / API id** | |
