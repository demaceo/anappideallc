---
title: The Yap App legal pages
type: subsystem
created: 2026-12-25
updated: 2026-12-25
sources:
  - code: src/pages/legal/YapPrivacy.tsx
  - code: src/components/LegalPage/LegalPage.tsx
  - code: src/routes.tsx
  - ext:  https://github.com/demaceo/yap-united/blob/main/PRIVACY_POLICY.md
verified_at: 636f236
---

# The Yap App legal pages

`/legal/yap/privacy` is the policy users of the app are sent to. It is written by
hand in `src/pages/legal/YapPrivacy.tsx`, inside the shared `LegalPage` frame
(`src/components/LegalPage/LegalPage.tsx`), and prerendered like other routes
(see [[prerender-hydration]] before testing it with `vite preview`).

> ⚠️ The policy text exists twice: this page and `PRIVACY_POLICY.md` in the
> `demaceo/yap-united` repository. Changing one does not change the other. Edit both,
> and update the date in each.

> ⚠️ Check data claims against the app's code, not the previous wording. The page used
> to say on-device conversations never left the phone, while the app copied them to the
> cloud. Storage, admin access and deletion (sections 1.6, 3, 7 and 9) depend on what
> `yap-united` does, so they need another pass when its sync or deletion code changes.

> ⚠️ Section 11 of the policy promises notice in the app or by email before a material
> change takes effect. Merging here publishes the change, so the notice goes out first.
