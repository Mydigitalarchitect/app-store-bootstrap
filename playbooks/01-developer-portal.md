# Playbook 01 — Apple Developer Portal

**Goal:** Bundle IDs, capabilities, App Groups (widgets/extensions) ready before Archive.

**Tools:** [Developer Portal](https://developer.apple.com/account/resources/identifiers/list) + Browser automation.

## Prerequisites

- Filled `app-store-config.yaml`: `bundle_id`, optional `widget_bundle_id`, `app_group`, `team_id`.

## Steps

### 1. Register App Group (if widget/extension/shared data)

1. Identifiers → **App Groups** → `+`
2. Description + identifier: `group.com.yourcompany.app`
3. Save

### 2. Main app App ID

1. Identifiers → **App IDs** → `+` → App
2. Bundle ID: explicit (`com.yourcompany.app`)
3. Enable capabilities: **In-App Purchase**, **App Groups** (if needed), Push, etc.
4. **Configure App Groups** → select group → Continue → **Save**

Verify: **Enabled App Groups: 1** (or N).

### 3. Widget / extension App ID (if applicable)

1. Register `com.yourcompany.app.widget` (or `.Widget` per convention)
2. Enable **App Groups** → same group → Save

### 4. Certificates & profiles

Xcode automatic signing usually handles this. If manual:

- Development + Distribution profiles must include App Group entitlement.

## Verification

- [ ] Main bundle ID exists with IAP enabled
- [ ] App Group registered and attached to all targets that need it
- [ ] Widget/extension ID attached to same group
- [ ] Xcode signing succeeds for device build

## Browser tips

- App Groups **Configure** modal blocks background clicks — complete modal → Continue → Save.
- Do not leave modal open while clicking elsewhere.

## Official docs

- [Register an App ID](https://developer.apple.com/help/account/manage-identifiers/register-an-app-id/)
- [Configure App Groups](https://developer.apple.com/documentation/xcode/configuring-app-groups)
