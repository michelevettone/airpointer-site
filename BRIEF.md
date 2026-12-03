# Brief: the Air Pointer product site

`airpointer.michelevettone.com` — a static site on Cloudflare Pages. This file is the starting point
for anyone (human or agent) working on it.

## What it is

Air Pointer turns an iPhone, iPhone Duo or Apple Watch into a pointer for a Mac or PC over Bluetooth:
aim, trackpad, keyboard, present mode. No account, no cloud, no tracking. The site has three pages:
the product landing, the privacy policy, the support page.

## Current release state

The App Store listing (`id 6833520222`, <https://apps.apple.com/app/id6833520222>) is live with 1.2.1:
Air Pointer Pro (one-time in-app purchase) and the Apple Watch app (Aim Pro, Present free). The free
Mac companion is on GitHub Releases and the Windows one on the Microsoft Store. Neither receiver is
distributed through TestFlight.

## Audience

Two kinds, in this order:

1. Someone who just heard about the app and wants to know what it does and install it.
2. Someone who already uses it and needs the Mac/Windows companion, or help.

Not a developer audience. Not a place for feature lists longer than a screen.

## What must not change

| Thing | Why |
|---|---|
| `/privacy` and `/support` paths | They are hardcoded in the iPhone app (`Config.swift`) and in App Store Connect |
| Static HTML/CSS, no JavaScript, no framework, no build step | Push to `main`: Cloudflare Pages deploys automatically |
| No cookies, no tracking, no personal data; only Cloudflare's aggregate, cookieless Web Analytics | The product's whole claim is "no tracking"; aggregate metrics still avoid a cookie banner |
| English only | The app is localized, the site is not |
| Download destinations point to `releases/latest/download/…` (now inside `download-mac.html`) | The asset names are a contract |

## Assets

- App icon: `iPhone/…/AppIcon.png` (1024², no alpha) — in this repo as `icon-512.png`
- Menu bar mark: transparent glyph, `favicon-light.png` / `favicon-dark.png`
- Screenshots: `AppStore/screenshots/iphone/<locale>/` and `AppStore/screenshots/duo/<locale>/`
  in `michelevettone/airpointer`, 1320×2868 (iPhone) and 2007×2853 (Duo), seven/nine per locale
- Site screenshots: `assets/aim.png`, `trackpad.png`, `keyboard.png`, `present.png`, `keys.png` —
  raw app screens from `AppStore/screens-source/iphone/en/`
- Watch screenshots: `assets/watch-present.png`, `watch-aim.png`, `watch-pro.png` — raw watch
  screens from `AppStore/screens-source/watch/en/` (416×496)
- Demo video: `AppStore/demo.mp4` in the same repo (not used on the site yet)

## Copy

The source of truth for the English product text is `AppStore/metadata.md` in
`michelevettone/airpointer` (description, keywords, promotional text, review notes). The watch and
Air Pointer Pro copy is in `AppStore/Pro-release.md`; the 13 localized listings live in
`AppStore/localized/`.

Do not invent claims. Everything the site says must be true of the app: free companion app, Bluetooth
only, no account, no data collected.

- The app keeps the screen awake while it is in the foreground. Never tell users to keep the screen
  on or unlocked; the only requirement is that Air Pointer stays in the foreground.
- The app is live on the App Store: use the official App Store badge and link; the `apple-itunes-app`
  smart banner is enabled on all three pages. The app is free; Pro is a one-time in-app purchase
  bought inside the iPhone app, and the watch app is installed from the Watch app.

## Deploy

```sh
git push origin main
```

Cloudflare Pages is connected to this repository: every push to `main` builds and publishes, other
branches become preview URLs. There is no build step. A manual
`npx wrangler pages deploy . --project-name airpointer` still works as a fallback.

## Maintenance

- **Cache.** Cloudflare serves `style.css` and the screenshots with `max-age=14400`. When the CSS or a
  screenshot changes, bump the `?v=` query on its URL in the HTML. Otherwise a browser can keep the
  old file for up to four hours.
- **iPhone CTA.** The site links the App Store from the hero, the iPhone download card, the footer
  and Support. The official white App Store badge and the `apple-itunes-app` smart banner are in
  place. If the badge is ever regenerated, use the Apple badge API:
  `https://tools.applemediaservices.com/api/badges/download-on-the-app-store/white/en-us`.
- **Clean URLs.** Cloudflare serves `/privacy` and `/support` from `privacy.html` and `support.html`.
  A local `python3 -m http.server` needs `/privacy.html` and `/support.html` directly.
- **One script: the Cloudflare Web Analytics beacon.** The mode switcher is a CSS-only radio group;
  scroll reveals are CSS scroll timelines with a static fallback. Never add other JavaScript or
  third-party scripts. The beacon snippet (token `e6f45c9d…`) is the last line before `</body>` in all
  six pages; automatic injection does not run for this project, so keep the snippet in the files.
- **Download counters.** Every download CTA points at `/download-ios`, `/download-mac` or
  `/download-windows`; those pages wait one second, then redirect. Each hit is an ordinary page view
  in Cloudflare Web Analytics, which is how clicks per destination are counted. Keep the destination
  URLs in those files in sync with the releases. The one-second delay lets the analytics beacon send
  before the redirect; do not set it to 0. The iOS smart banner opens the App Store directly and is
  not counted.

## Current structure

`index.html` (landing), `privacy.html`, `support.html`, `style.css`, the three `download-*.html`
redirect pages, `404.html`, favicons, `assets/` with the five screenshots. No JavaScript apart from
the Cloudflare analytics beacon.
