# Pixel Buddy — RevenueCat setup

Created 2026-08-01 via RevenueCat MCP + App Store Connect.

## Pricing (USD)

| Plan | Product ID | Price | Trial |
|------|------------|-------|-------|
| Weekly | `com.innerplay.PixelBuddy.premium.weekly` | **$2.99**/week | None |
| Yearly | `com.innerplay.PixelBuddy.premium.yearly` | **$29.99**/year | **7-day free trial** |

Matches RevenueCat paywall preview. Yearly is the save (~$0.58/week vs $2.99/week).

## RevenueCat

| | |
|---|---|
| **Project** | Pixel Buddy (`projcb665806`) |
| **iOS app** | `apped8f98129f` · `com.innerplay.PixelBuddy` |
| **Entitlement** | `premium` (`entl33b5f95d15`) |
| **Offering** | `default` (`ofrng87e7bb1a18`, current) |
| **Packages** | `$rc_annual` → yearly · `$rc_weekly` → weekly |
| **Public SDK key** | `appl_XVCRnxvmqibVzQKsjuaetgbVStt` |

## App Store Connect

| | |
|---|---|
| **App name** | Pixel Buddy: Pet Island (display name on device stays **Pixel Buddy**) |
| **ASC app ID** | `6797045371` |
| **Bundle ID** | `com.innerplay.PixelBuddy` (registered; App Groups + Push + IAP) |
| **Subscription group** | Pixel Buddy Premium (`22280171`) |
| **Weekly ASC ID** | `6797045478` |
| **Yearly ASC ID** | `6797045623` |

### ASC UI (completed via Browser)

1. [Subscriptions](https://appstoreconnect.apple.com/apps/6797045371/distribution/subscriptions) → Pixel Buddy Premium.
2. Weekly → **$2.99** USD, equalized. **Done.**
3. Yearly → **$29.99** USD, equalized. **Done.**
4. Yearly → **1 week free trial**, all territories. **Done.**
5. Subscription review screenshots — skipped for v1.
6. ASC API + IAP keys in RevenueCat. **Done** (`UV283NF33R` + `M4YJXBW22F`, issuer `0cdc0b83-23f6-4d92-ac8e-4b86d286b991`).

### Widget + App Group

- App Group: `group.com.innerplay.PixelBuddy` — **Done**
- Widget App ID: `com.innerplay.PixelBuddy.Widget` — **Done** (Enabled App Groups: 1)
- Main App ID App Group — **Done**

## Client

- `PurchaseController` configures Purchases with the public key.
- **Send to Island** requires `premium` entitlement.
- Menu: Unlock Premium / Restore Purchases / Privacy / Support.

## Paywall

**Pixel Buddy Default** — published (`wf2c668092e0944444`, API `pw45079a5399824997`).
