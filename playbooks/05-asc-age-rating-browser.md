# Playbook 05 — ASC Age Rating (Browser)

**Goal:** Complete questionnaire; record rating in readiness doc.

**Tools:** Browser (+ CDP batch for NONE/false on each step).

## URL

```
https://appstoreconnect.apple.com/apps/{ASC_APP_ID}/distribution/info
```

Scroll to **Age Ratings** → **Set Up Age Ratings**.

## Answer guide (typical utility / pet / productivity app)

| Step | Answer |
|------|--------|
| **Step 1 Features** | **No** to all (no parental controls, web, UGC, social, chat, ads) |
| **Mature themes** | **None** |
| **Medical** | **None** / Health topics **No** |
| **Sexuality** | **None** |
| **Violence** | **None** |
| **Chance-based** | **No** gambling / loot boxes |

Utility apps with IAP only → usually **4+**.

## Browser batch helper

On each step, before **Next**:

```javascript
(() => {
  const m = document.querySelector('[role=dialog]') || document.body;
  m.querySelectorAll('input[value="NONE"], input[value="false"]').forEach(r => {
    r.click();
    r.dispatchEvent(new Event('change', { bubbles: true }));
  });
})();
```

Final step → **Save**. Modal closes; page shows rating (e.g. **4+**, regions count).

## Verification

- [ ] "Set Up Age Ratings" replaced by **Edit** / rating badge
- [ ] Rating recorded in `APP_STORE_READINESS.md`
- [ ] Matches app content (re-do if you add UGC, ads, etc.)

## Official docs

- [Age ratings values](https://developer.apple.com/help/app-store-connect/reference/age-ratings-values/)
- [Set an app age rating](https://developer.apple.com/help/app-store-connect/manage-app-information/set-an-app-age-rating/)
