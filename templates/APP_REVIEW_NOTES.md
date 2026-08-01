# {{APP_NAME}} — App Review notes (paste into ASC)

Copy the block below into **App Store Connect → App Review → Notes**.

```
{{APP_NAME}} needs no login.

Subscriptions (Sandbox):
- Weekly: {{WEEKLY_PRODUCT_ID}} ({{WEEKLY_PRICE}})
- Yearly: {{YEARLY_PRODUCT_ID}} ({{YEARLY_PRICE}}{{YEARLY_TRIAL_NOTE}})
Use a Sandbox Apple ID. Restore via {{RESTORE_PATH}}.

How to review:
1. {{STEP_1}}
2. {{STEP_2}}
3. {{PREMIUM_TRIGGER_STEP}} — requires Premium (Sandbox purchase; paywall).
4. Or: {{ALTERNATE_PREMIUM_PATH}}
5. {{EDGE_CASE_STEP — permissions, settings, etc.}}

Privacy: {{PRIVACY_URL}}
Support: {{SUPPORT_URL}}
```

## Tips

- Name exact product IDs and prices (match ASC + paywall).
- Describe the **shortest path** to trigger IAP.
- Mention sandbox + restore explicitly.
- Call out permissions (camera, Live Activities, etc.) if review can fail without them.
