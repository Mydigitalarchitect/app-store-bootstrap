# {{APP_NAME}} — App Store readiness

Last updated: {{DATE}}

> Copy from [app-store-bootstrap](https://github.com/Mydigitalarchitect/app-store-bootstrap). Fill `docs/app-store-config.yaml` first, then check items off here.

## Checklist

| Item | Status |
|------|--------|
| App icon 1024×1024 | |
| `PrivacyInfo.xcprivacy` | |
| Privacy / Support URLs live | |
| In-app Privacy + Support links | |
| `ITSAppUsesNonExemptEncryption` = false (if no custom crypto) | |
| RevenueCat project + entitlement + packages | |
| ASC app record | |
| ASC subscription products created | |
| ASC prices + yearly intro offer (if any) | |
| RevenueCat paywall published on `default` offering | |
| ASC API + IAP keys linked in RevenueCat | |
| Developer Portal: Bundle ID(s) + capabilities | |
| Developer Portal: App Group (if widget/extension) | |
| App Privacy nutrition labels **published** | |
| Age rating questionnaire complete | |
| Version metadata + App Review notes | |
| Store screenshots | |
| Subscription review screenshots (if required) | |
| Archive / TestFlight / Submit | |

## Pricing contract

Define once; must match ASC, RevenueCat, paywall copy, and App Review notes.

| Plan | Product ID | Price | Trial |
|------|------------|-------|-------|
| Weekly | | | |
| Yearly | | | |

See [`REVENUECAT_SETUP.md`](./REVENUECAT_SETUP.md).

## ASC metadata

| Field | Value |
|-------|-------|
| Store name | |
| Subtitle | |
| Keywords | |
| Support URL | |
| Privacy URL | |
| Copyright | |
| Primary category | |
| Age rating | |

## App Review notes

Paste block: see [`APP_REVIEW_NOTES.md`](./APP_REVIEW_NOTES.md).

## App Privacy

See [`PRIVACY_ANSWERS.md`](./PRIVACY_ANSWERS.md). Must match live privacy policy.

## Bundle IDs

| Target | Bundle ID |
|--------|-----------|
| App | |
| Widget / Extension | |
| App Group | |
| Team ID | |

## Ship (Xcode)

1. Device build (arm64) — simulator may fail on some SDK arch combos.
2. Product → Archive → Distribute → App Store Connect.
3. ASC → TestFlight → attach build to version → Submit for Review.
