# Playbook 03 — ASC Subscriptions (Browser)

**Goal:** Prices, territories, intro offers set after products exist.

**Tools:** App Store Connect UI + Browser. API/MCP often **creates** products; **pricing** frequently needs UI.

## URL pattern

```
https://appstoreconnect.apple.com/apps/{ASC_APP_ID}/distribution/subscriptions
```

## Steps

### 1. Subscription group

- Create group (e.g. "App Name Premium")
- Add auto-renewable subscriptions: weekly + yearly
- Product IDs must match RevenueCat + app code exactly

### 2. Weekly pricing

- Subscription → **Subscription Prices**
- Base country USD → set price → **Equalize** all territories

### 3. Yearly pricing + trial

- Set yearly price → equalize
- **Introductory Offers** → Free trial → duration (e.g. 1 week) → all territories

### 4. Review metadata (if required)

- Subscription localization (display name, description)
- **Review screenshot** per subscription if ASC shows `MISSING_METADATA` (can skip only if Apple accepts without)

### 5. Sync RevenueCat

After ASC propagates (can take minutes–hours), confirm products in RC dashboard show valid store state.

## Verification

- [ ] Weekly price correct in primary market
- [ ] Yearly price correct
- [ ] Intro offer on yearly (if planned)
- [ ] Product IDs match config YAML
- [ ] Paywall copy matches

## Known issues

- New IAPs: API create succeeds but pricing UI unavailable briefly — retry later.
- Save buttons sometimes stick — refresh and re-check.

## Official docs

- [Manage subscriptions](https://developer.apple.com/help/app-store-connect/manage-subscriptions/offer-auto-renewable-subscriptions/)
- [Set up introductory offers](https://developer.apple.com/help/app-store-connect/manage-subscriptions/set-up-introductory-offers-for-auto-renewable-subscriptions/)
