# Playbook 06 — Xcode Archive & Submit

**Goal:** Build on App Store Connect → TestFlight → Submit for Review.

**Tools:** Xcode (human). Agent can prep metadata only.

## Prerequisites

- [ ] All playbooks 01–05 complete (or consciously deferred items documented)
- [ ] App Review notes drafted ([`APP_REVIEW_NOTES.md`](../templates/APP_REVIEW_NOTES.md))
- [ ] Version 1.0 metadata filled in ASC
- [ ] Sandbox IAP tested on **physical device**

## Archive

1. Open `.xcworkspace` / `.xcodeproj`
2. Scheme: **Any iOS Device (arm64)** — not simulator-only
3. Version / build match config YAML
4. **Product → Archive**
5. **Distribute App** → App Store Connect → Upload

### Common failures

- Missing App Group entitlement on widget target
- RevenueCat / SPM arch issues on **simulator** — use device
- Signing: match Team ID + bundle IDs to portal

## TestFlight

1. ASC → TestFlight → wait for processing
2. Internal testing → install → smoke test IAP + core flow

## Submit

1. ASC → version **1.0 Prepare for Submission**
2. Select build
3. Paste App Review notes
4. Export compliance: standard encryption exemption if `ITSAppUsesNonExemptEncryption = false`
5. **Submit for Review**

## Post-submit

- Watch App Review messages
- If rejected for IAP: verify sandbox steps in notes match actual UI paths

## Official docs

- [Upload builds](https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds/)
- [Submit for review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/)
- [TestFlight overview](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/)
