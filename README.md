# theempanda-site

Public site for **theempanda** — geopolitics video editing with animated
maps (Blender + QGIS).

Live: **https://theempanda.com/** (GitHub Pages, custom domain bought 2026-12-16;
gh-pages branch; Vercel deploy remains optional for when a custom domain
arrives — relative paths work on both).

## What this is

A single-page portfolio and services site (warm empanada-themed redesign:
drifting empanada background, auto-scrolling video reel that pauses on hover,
arrows, package cards deep-linking into the payment portal with amount and
reference prefilled; booking uses calendly.com/ksohos — swap for a dedicated
account in one edit if one is created) plus a payment portal, in plain
HTML and CSS with no build step. No cookies, no analytics, no third-party
scripts of our own. Video embeds use YouTube's no-cookie domain, so nothing
loads from Google until a visitor presses play.

## Structure

```text
index.html      # landing: positioning, portfolio, packages, contact
payment.html    # payment portal: SEPA EPC QR + IBAN, card option staged
styles.css      # shared stylesheet
js/qrcode.js    # vendored QR generator (qrcode-generator 1.4.4,
                # Kazuhiko Arase, MIT) — self-hosted, no CDN
```

## Payment portal

Bank transfer (Eurobank) is live: amount picker (€15/€30/€50/custom) plus a
reference, rendering a SEPA EPC QR the payer's banking app can scan —
generated entirely in the visitor's browser. Card option is staged in a
comment; enable by replacing `REPLACE_STRIPE_PAYMENT_LINK` with a Stripe
Payment Link URL and uncommenting.

The card button and booking section (`REPLACE_CALENDLY_LINK`, for a second
Calendly on konstantinos.sohos@gmail.com) are hidden until their links exist.

## Deploying

Push to GitHub; Vercel deploys. The repository carries no secrets.
