# Pixel Buddy — App Store readiness

Last updated: August 2026

## Checklist

| Item | Status |
|------|--------|
| App icon 1024×1024 | Done |
| `PrivacyInfo.xcprivacy` | Done |
| Privacy / Support URLs | Live on `pixel-buddy-nine.vercel.app` |
| In-app Privacy + Support | Done |
| `ITSAppUsesNonExemptEncryption` = false | Done |
| RevenueCat project + entitlement + packages | Done (`projcb665806`) |
| ASC app record | **Pixel Buddy: Pet Island** · `6797045371` |
| ASC weekly + yearly products | Created (pricing / trial via ASC UI — see below) |
| SDK paywall gate on Send to Island | Done |
| Paywall | **Pixel Buddy Default** — published on `default` offering (web `wf2c668092e0944444`, API `pw45079a5399824997`) |
| Widget App ID + App Group on portal | **Done** — `com.innerplay.PixelBuddy.Widget` + `group.com.innerplay.PixelBuddy` on main + widget |
| ASC prices $2.99 / $29.99 + yearly 7-day trial | **Done** (ASC UI) |
| Subscription review screenshots | **Skip** (per you) |
| Link ASC keys in RevenueCat iOS app | **Done** (`UV283NF33R` + `M4YJXBW22F`) |
| App Privacy nutrition labels | **Done** — User ID + Purchase History published (linked to identity; App Functionality; not tracking) |
| Store screenshots upload | **Skip** (per you) |
| Age rating (ASC) | **Done** — **4+** (172 regions; no mature content) |
| Archive / TestFlight / Submit | **You** |

## Pricing

| Plan | Product ID | Price | Trial |
|------|------------|-------|-------|
| Weekly | `com.innerplay.PixelBuddy.premium.weekly` | **$2.99**/wk | None |
| Yearly | `com.innerplay.PixelBuddy.premium.yearly` | **$29.99**/yr | **7-day free** |

See [`REVENUECAT_SETUP.md`](./REVENUECAT_SETUP.md).

## ASC metadata (draft filled on version 1.0)

| Field | Value |
|-------|-------|
| Store name | Pixel Buddy: Pet Island |
| Subtitle | Pet sprite for Dynamic Island |
| Keywords | pixel,pet,dog,cat,island,sprite,buddy,live activity |
| Support URL | https://pixel-buddy-nine.vercel.app/support |
| Privacy URL | https://pixel-buddy-nine.vercel.app/privacy (App Information) |
| Copyright | 2026 Theramate limited |

## App Review notes (paste)

```
Pixel Buddy needs no login.

Subscriptions (Sandbox):
- Weekly: com.innerplay.PixelBuddy.premium.weekly ($2.99)
- Yearly: com.innerplay.PixelBuddy.premium.yearly ($29.99, 7-day trial)
Use a Sandbox Apple ID. Restore via More → Restore Purchases.

How to review:
1. Open the app. Tap Make a buddy on the intro.
2. Make a buddy from a photo or starter, name it, Save.
3. Tap Send to Island — requires Premium (Sandbox purchase; paywall).
4. Or: More → Unlock Premium / Restore Purchases.
5. If Live Activities are off, the app shows an error and Open Settings.

Privacy: https://pixel-buddy-nine.vercel.app/privacy
Support: https://pixel-buddy-nine.vercel.app/support
```

## App Privacy (ASC) — published

Data types: **User ID** + **Purchase History** (RevenueCat; matches [privacy policy](https://pixel-buddy-nine.vercel.app/privacy)).

| Type | Answers |
|------|---------|
| **User ID** | Third-party (RevenueCat); **linked to identity**; **App Functionality**; not used for tracking |
| **Purchase History** | Third-party (RevenueCat); **linked to identity**; **App Functionality**; not used for tracking |

Product page shows **Data Linked to You**: Identifiers + Purchases.

## Age rating

**4+** — all feature/content questions answered No / None (no violence, mature themes, UGC, ads, gambling, etc.).

## Bundle

- App: `com.innerplay.PixelBuddy`
- Widget: `com.innerplay.PixelBuddy.Widget`
- App Group: `group.com.innerplay.PixelBuddy`
- Team: `X3GU2G68AL`
- Marketing version: 1.0 / build 1
