# App Privacy (ASC) — answer guide

Use when the app uses **RevenueCat** for subscriptions. Answers must match your [privacy policy]({{PRIVACY_URL}}).

## Data types to declare

| Type | Declare? |
|------|----------|
| **User ID** | Yes (RevenueCat anonymous/app user ID) |
| **Purchase History** | Yes (subscription verification) |

Do **not** declare types you don't collect. Align with `PrivacyInfo.xcprivacy` (Apple API reasons only ≠ "collected" in ASC).

## Per-type setup (ASC → App Privacy → Set Up)

For **User ID** and **Purchase History**, use the same pattern:

| Question | Answer |
|----------|--------|
| How used? | **App Functionality** only |
| Linked to identity? | **Yes** (RevenueCat ties purchases to user ID) |
| Used for tracking? | **No** |

Then **Publish** on App Privacy. Confirm product page preview shows **Data Linked to You** (Identifiers + Purchases).

## Browser automation notes

- ASC modal radio buttons may block normal clicks — use CDP `Runtime.evaluate` to click radios if needed.
- Flow: purposes → linked to identity → tracking definitions (Next through info screens) → tracking No → Save → Publish → confirm dialog.

## Local-only apps (no RevenueCat)

If v1 is fully on-device with no analytics/IAP: declare **Data Not Collected** only if accurate. See Tend-style local-first apps.
