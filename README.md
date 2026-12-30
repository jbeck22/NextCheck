# NextCheck

Public marketing site, support page, and privacy policy for **NextCheck**, a
paycheck-cycle budgeting app for iPhone, iPad, and web. Plain static HTML/CSS
(no build step, no Jekyll — `.nojekyll` disables GitHub Pages' default
processing so what's committed is exactly what's served).

- Live at **https://nextcheck.net**. GitHub Pages serves `main`, so every push to `main` updates the live site.
- The old https://jbeck22.github.io/NextCheck/ address still works.
- The actual app lives elsewhere: [nextcheck-ios](https://github.com/jbeck22/nextcheck-ios)
  (private, native app source) and [nextcheck-web](https://github.com/jbeck22/nextcheck-web)
  (private, the companion web app at
  https://my.nextcheck.net).

## ⚠️ These URLs are registered with Apple, live

`index.html` (Support URL) and `privacy-policy.html` (Privacy Policy URL) are
the exact URLs on file in App Store Connect for the app. Don't
remove or break either path, and keep the Support section's contact info and
account-deletion instructions genuinely present on `index.html` even as the
page evolves — a marketing-first homepage with a real support/contact section
is normal and satisfies Apple's requirement, but a homepage with *no* support
info would not.

## Structure

```
index.html            Marketing landing page (hero, features, pricing, support)
faq/, web-faq/         FAQ pages for the app and the web app
es/                    Spanish pages
claude-connector.html  How to connect NextCheck to Claude
privacy-policy.html   Privacy policy (verbatim legal text, same page chrome)
assets/style.css       Shared stylesheet, brand colors match the app's Theme.swift
assets/logo.png         App icon, reused as site favicon/brand mark
assets/screenshots/     Resized copies of the App Store screenshots
CNAME                  nextcheck.net -- GitHub Pages custom domain marker
```

Prices appear in `index.html`, `es/index.html`, `faq/index.html` and `es/faq/index.html`. Change all of them together with the App Store price.

## Updating

Just edit the HTML directly and push to `main` -- GitHub Pages redeploys
automatically. To update the privacy policy, edit the legal text in
`privacy-policy.html` directly (there's no separate Markdown source anymore)
and bump the effective date at the top.
