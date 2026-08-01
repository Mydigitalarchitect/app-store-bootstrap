# App Store Bootstrap

Reusable **App Store Connect + RevenueCat + Apple Developer** readiness kit for InnerPlay apps.

Use this repo as the canonical process: copy templates into each app’s `docs/`, fill IDs once, then run playbooks with **RevenueCat MCP**, **ASC API** (where supported), and **Browser automation** for Apple UI wizards.

**Repository:** https://github.com/Mydigitalarchitect/app-store-bootstrap

## Quick start (new app)

1. Copy templates into your app:
   ```bash
   mkdir -p your-app/docs
   cp templates/APP_STORE_READINESS.md your-app/docs/
   cp templates/REVENUECAT_SETUP.md your-app/docs/
   cp templates/APP_REVIEW_NOTES.md your-app/docs/
   cp templates/PRIVACY_ANSWERS.md your-app/docs/
   cp templates/app-config.example.yaml your-app/docs/app-store-config.yaml
   ```
2. Fill `app-store-config.yaml` (bundle ID, product IDs, prices, URLs).
3. Work playbooks **in order** (`playbooks/01` → `06`).
4. Check off `APP_STORE_READINESS.md` as you go — it is the single source of truth for humans and agents.

## Three control surfaces

| Surface | Use for | Avoid for |
|---------|---------|-----------|
| **RevenueCat MCP** | Project, app, entitlements, offerings, paywalls, link ASC/IAP keys | ASC nutrition labels, age rating, Developer Portal IDs |
| **App Store Connect API** | App record, IAP creation, some metadata | New IAP pricing propagation, multi-step privacy wizard |
| **Browser (@Browser)** | Subscription prices/trials, App Privacy, Age Rating, Developer Portal modals | Requires logged-in session; use CDP if clicks intercept |

**Human-only:** Xcode Archive → Upload → TestFlight → Submit for Review.

## Repo layout

```
templates/          Per-app docs to copy (checklists + ID tables)
playbooks/          Step-by-step agent/human runbooks
references/         Official Apple + RevenueCat doc links
examples/           Real filled example (Pixel Buddy)
.cursor/rules/      Cursor agent guidance when editing this repo
```

## Reference implementation

See [`examples/pixel-buddy/`](examples/pixel-buddy/) — first app bootstrapped with this process (payments, App Privacy, 4+ age rating, widget App Group).

## Official docs

Always prefer current Apple/RevenueCat documentation: [`references/official-links.md`](references/official-links.md).

## License

MIT — InnerPlay / Theramate limited. Use across your apps freely.
