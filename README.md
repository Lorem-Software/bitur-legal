# Bi' Tur legal and support pages

Static pages for the Bi' Tur iOS app, to be published with GitHub Pages from the public repository
`Lorem-Software/bitur-legal` at https://lorem-software.github.io/bitur-legal/

> **Needs legal review before launch.** The texts were drafted from the app's code and docs
> (`docs/privacy/`, `docs/contracts/`, the Turkish UI copy) and are not legal advice. A lawyer should
> read the KVKK notice (in particular the legal bases in §4 and the cross-border transfer wording in
> §5, KVKK art. 9 as amended in 2024), the retention of moderation records, and the terms (consumer
> law, liability, governing law) before the pages go live.

| Page | Türkçe (default) | English |
| --- | --- | --- |
| Home | `index.html` | `en/index.html` |
| Privacy / KVKK notice | `privacy.html` | `en/privacy.html` |
| Terms of use | `terms.html` | `en/terms.html` |
| Support | `support.html` | `en/support.html` |
| Account deletion | `account-deletion.html` | `en/account-deletion.html` |

Turkish is the default and lives at the root, so the URLs given to App Store Connect and to the app
(`EXPO_PUBLIC_PRIVACY_URL`, `EXPO_PUBLIC_TERMS_URL`) never change:

- Privacy: https://lorem-software.github.io/bitur-legal/privacy.html
- Terms: https://lorem-software.github.io/bitur-legal/terms.html
- Support: https://lorem-software.github.io/bitur-legal/support.html
- Marketing: https://lorem-software.github.io/bitur-legal/

## Before publishing

1. Replace the address placeholder (`[ADRES — …]` / `[ADDRESS — …]`, red on the page) in both
   `_content/*.html` files, then rebuild. `grep -rn 'class="todo"' --include=*.html .` must print nothing.
2. Have the texts reviewed (see above).
3. Re-check the facts that depend on remote config or the build (below).

## Editing

The text lives in `_content/<lang>.html`, one file per language with a marker line before each
page. The generated `.html` files are committed so Pages serves them as is.

```sh
python3 -I _build/build.py
```

Then commit the changed content and the regenerated pages. Update `UPDATED_ISO` in
`_build/build.py` and the visible "Son güncelleme / Last updated" dates in each content file when a
policy changes.

No JavaScript, web fonts, analytics or third-party requests. Colours follow
`apps/mobile/src/design/tokens.ts` in the app repository (light and dark).

## Facts these pages state, and where they come from

Re-check them whenever the app changes; the pages must describe what the shipped build does.

| Statement | Source |
| --- | --- |
| Ads since 1.1: Google AdMob rewarded and interstitial ads, non-personalised only, no ATT prompt, none for Premium; no third-party analytics or crash reporting | 1.1 decision (2026-12-04): the store build sets `EXPO_PUBLIC_ADS_ENABLED=1` and real AdMob ids; `NON_PERSONALIZED_ADS_ONLY` and no ATT module (`apps/mobile/src/services/ads/config.ts`, `app.config.ts`); premium gets no ads (`services/ads/index.ts`). Production env sets no `EXPO_PUBLIC_POSTHOG_KEY` / `EXPO_PUBLIC_SENTRY_DSN` (`services/analytics`, `services/crash.ts`). Personalised ads, analytics or crash reporting require a policy update first. What Google's SDK collects: `docs/privacy/app-privacy-answers.md`. |
| Ad measurement since 1.2: Meta SDK and TikTok Business SDK only after "İzin ver"; install, app open, level 5, purchases (product, price) with the IDFV; no IDFA | `docs/AD_ATTRIBUTION.md`, `apps/mobile/src/services/adAttribution` |
| Rewarded ads give coins or a life | placements `coins` (`coins.ad_reward`, default 25) and `life` (`docs/contracts/levels.md` §8.4) |
| Supabase project in Tokyo; RevenueCat and Expo in the US | `docs/MANUAL_STEPS.md` (Voxxo project, Tokyo); `supabase/functions/bitur-push-dispatch` (Expo push) |
| Data categories, deletion and export | `docs/privacy/account-deletion-and-export.md`, `supabase/migrations/*` (`delete_account`, `export_my_data`) |
| Anonymous accounts that never played are removed after 30 days | `abuse.anon_cleanup_days` (default 30) |
| Up to 5 lives, one every 20 minutes | `lives.max`, `lives.regen_minutes` (defaults 5 / 20) |
| Continue: 50, then 100, 200; at most 3 per level; Premium free | `levels.continue_cost` = 50, `levels.continue_max` = 3 (docs/contracts/levels-3.md) |
| "Tahmin" / "Tahmini" results are estimates prepared with AI | docs/contracts/crowd-game.md "Estimates per question", docs/contracts/estimates.md |
| Settings paths (Ayarlar → Hesap ve veriler → …, Ayarlar → Premium → Satın alımları geri yükle) | `apps/mobile/src/features/settings/SettingsScreen.tsx`, `features/account/AccountSection.tsx`, `features/paywall/PurchaseSettings.tsx` |

These pages are not legal advice.
