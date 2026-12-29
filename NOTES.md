# NOTES.md — PizzaFriday

Read NOTES.md first at start of future jobs; keep current; dev only until Marc explicitly approves main.

Notes written 2026-11-08. No earlier NOTES.md. Pizza dough calculator PWA: baker's percentages, automatic yeast scaling, dough-ball sizing, and a step-by-step method with real clock times and bake timers. Manifest name: "PizzaFriday — Pizza Dough Calculator". `start_url` / scope are `/PizzaFriday/`. Share URL in source: https://darcmuff.github.io/PizzaFriday/ . Files are `index.html`, `sw.js`, `manifest.json`, `privacy.html`, and icons. No README.

Privacy page (11 September 2026): developer DuffApps, Android package `com.duffapps.pizzafriday`, on-device data only, notifications only to say a bake timer finished, no analytics or ads. It names GitHub Pages as the web host.

## Current state (checked in git on 2026-11-08)

- Default branch is `main` at `8f5e106` (2026-09-11): privacy policy names DuffApps, PizzaFriday Dough Calc, and the Play package. This `dev` branch was created from that commit. `main` was not changed.
- Latest product commits before that are 2026-07-25 (knead-flow pill, lock recipe during a live bake, session persistence). No commits after 2026-09-11 in the history inspected.
- Another branch, `add-privacy-policy`, exists at `04de380`. This job did not inspect or merge it.
- The page registers Capacitor plugins when present: `Timer`, `BakeNotification`, `Preferences`. Preferences are described as Android SharedPreferences so session state survives the WebView.
- Timer handoff is intentional. In-app guide: the timer pill opens the phone's native clock with the duration, and that works in the Android app only. On the website the pills are progress indicators and do not launch an external timer. A comment says `TimerPlugin.java` rejects if no clock app handles the intent.
- Guide also documents two ferment modes (room temp, slider capped at 30 hours; cold ferment, slider not below 14 hours). Yeast scaling follows kitchen temperature.
- Service worker cache name is `pizzafriday-v3` (bumped from `pizzafriday-v2` so installed copies pick up the share-card meta tags). Precache paths are under `/PizzaFriday/` (page, manifest, both icons). `privacy.html` and `og-image.png` are not in that list.
- Total dough is ball size × ball count × 1.02 (2% for scraps left on the bowl and bench). Flour, water, salt, oil, and yeast are shares of that total, with yeast in the baker's-percentage denominator. Weights are in 0.1g steps and flour absorbs the rounding remainder, so the ingredient rows add up to the same total shown under the dough-ball summary and on the ingredients table.
- No `TODO` / `FIXME` markers in the html/js scanned.

## Share preview card (2026-11-23)

GitHub Pages is served from `main` (path `/`), live at https://darcmuff.github.io/PizzaFriday/. The site already had a partial Open Graph tag set and a 341KB `og-image.png`. On `dev`, `index.html` now has a complete card: `og:title` PizzaFriday, `og:description` / `twitter:description` "Pizza dough calculator and bake timer.", `og:url`, `og:type` website, `og:image` (absolute https), `og:image:width` 1200, `og:image:height` 630, `twitter:card` summary_large_image, plus `twitter:title` and `twitter:image`. The preview image is a 1200×630 PNG at `og-image.png` (about 128KB), using the app icon on `#faf7f0`, Cormorant Garamond for the name, and Nunito Sans for the tagline. Dough maths and timer logic were not changed.

The card cannot be verified live on X or WhatsApp until `dev` is pushed to `main`. The image path `https://darcmuff.github.io/PizzaFriday/og-image.png` already 200s on Pages (old image) and will update with that push.

The page has no "Get it on Google Play" link. The header is already tight (coffee, shop, share, saved, dark mode, help, unit toggles, settings), so one was not added.

Best link to share after the main push: https://darcmuff.github.io/PizzaFriday/

Pushing `dev` to `main` would also ship two earlier `dev` commits that are not this card: `00dbbbb` NOTES.md handover (8 Nov 2026, 12:59 GMT) and `cfe83b7` "Derive every ingredient from one 2% total dough weight" (11 Nov 2026, 09:03 GMT). That second commit changes dough maths. Do not push to `main` until Marc approves, and flag the dough change first.

## What's next

Nothing in source marks an open task. Do not invent a roadmap. The share card is on `dev` and needs a `main` push before it shows on X or WhatsApp. Leave the Android clock handoff as designed unless Marc asks to change it.

## Working agreement

Land work on `dev`. Do not merge `main` until Marc explicitly approves. No secrets or customer details in this file.

## In-app review (29 Dec 2026)

Google Play in-app review added on dev and in the Android project ~/Projects/pizza-capacitor. The helper recordCompletedBake() counts finished bakes in Capacitor Preferences and asks for a review from the 2nd finished bake, then at most once every 90 days. It only runs in the native Android app. Trigger: completeStep(), when "Finish Bake" is pressed on the final step, 1.5 seconds later. Android version bumped to versionCode 36, versionName 2.4 (not built for release). The Android project is not a git repo. Pushing dev to main is still pending Marc's approval, and the dough maths change cfe83b7 ("Derive every ingredient from one 2% total dough weight") should be flagged before that happens.
