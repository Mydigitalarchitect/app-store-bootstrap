# Playbook 04 — ASC App Privacy (Browser)

**Goal:** Nutrition label **published**; matches privacy policy + RevenueCat usage.

**Tools:** Browser (+ CDP for stubborn radios). Template: [`templates/PRIVACY_ANSWERS.md`](../templates/PRIVACY_ANSWERS.md).

## URL

```
https://appstoreconnect.apple.com/apps/{ASC_APP_ID}/distribution/privacy
```

## RevenueCat subscription apps (typical)

**Data types:** User ID + Purchase History

### User ID — Set Up

1. Purposes: **App Functionality** ✓
2. Linked to identity: **Yes**
3. Tracking: **No** (click through definition screens if shown)
4. Save

### Purchase History — Set Up

Same pattern as User ID.

### Publish

1. **Publish** → confirm dialog → **Publish**
2. Status should show "Published … by …"
3. Product Page Preview: **Data Linked to You** — Identifiers + Purchases

## Browser automation

```javascript
// CDP Runtime.evaluate — select "Yes" for identity linkage
[...document.querySelectorAll('input[type=radio]')].find(r => r.value === 'true' && ...).click()

// Select "No" for tracking
[...document.querySelectorAll('input[type=radio]')].find(r => r.value === 'false' && text includes 'tracking').click()
```

If normal `browser_click` fails with "intercepted", use CDP.

## Verification

- [ ] Both data types show "Used for App Functionality" + "Linked to user's identity"
- [ ] Publish button gone; published timestamp visible
- [ ] Privacy policy URL set under App Information
- [ ] `PrivacyInfo.xcprivacy` consistent (no false "collected" claims)

## Official docs

- [App privacy details](https://developer.apple.com/app-store/app-privacy-details/)
- [User privacy and data use](https://developer.apple.com/app-store/user-privacy-and-data-use/)
