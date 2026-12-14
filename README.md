# Guide Tones website

Static site for Guide Tones: Jazz Ear Training, served by GitHub Pages at <https://guidetones.app/> (custom domain, set by the `CNAME` file; `getguidetones.com` forwards to it at the registrar). The repo is `guidetones/guidetones.github.io`, and `guidetones.github.io` redirects to the custom domain.
Its first job is the privacy policy at a permanent URL for the Google Play Console and App Store Connect.

Plain HTML and one CSS file. No build step, no JavaScript, no third-party requests, no cookies, no inline styles (the
CSP `<meta>` tag blocks them, so every style lives in `css/site.css`).

## Pages

| URL | File |
| --- | --- |
| `/` | `index.html` (landing page) |
| `/beta/` | `beta/index.html` (how to join the beta; **hidden and `noindex` until stage 2**, see below) |
| `/support/` | `support/index.html` |
| `/es/` | `es/index.html` (Spanish home) |
| `/es/soporte/` | `es/soporte/index.html` (Spanish support) |
| `/privacy/` | `privacy/index.html` (**permanent URL: never move it once it is in a store form**) |
| `/privacy-policy/` | `privacy-policy/index.html` (redirects to `/privacy/`) |
| not found | `404.html` |

Images are in `img/` (self-hosted WebP screenshots). There is no `og:image` yet: add one, and `og-feature.png` for link previews, once the Play feature graphic is rebuilt with the new name, and switch `twitter:card` back to `summary_large_image`. Icons are in `assets/`.

## Navigation and footer lists

Every page repeats the same header and footer markup (there is no build step), so a change to the links is a find and
replace across the eight HTML files. The lists:

- **Header (desktop nav and phone menu, same links in both):** Home, Beta, Support, Privacy. The current page has
  `aria-current="page"`. Only the Home page also shows the "Coming soon" pill.
  Home and Support also link to their other-language page ("Español" / "English"); the Spanish pages use Inicio, Soporte,
  Privacidad, do not link to Beta, and point at the English privacy policy.
- **Footer links (the current page's own link is left out):** Join the beta, Support, Privacy policy.

### Stage 1 and stage 2 for the Beta page

- **Stage 1 (now):** `/beta/` is built but not linked from the header, the footers or `sitemap.xml`, and carries
  `<meta name="robots" content="noindex">`. Its two link pills still read `[PLAY OPT-IN LINK]` and `[TESTFLIGHT LINK]`.
- **Stage 2 (when both links exist):** replace the two bracketed pills with real `<a class="link-pill" href="...">` links
  (text "Become a tester on Google Play" and "Open the invite in TestFlight"), remove the `noindex` line, add "Beta" to the
  header nav (and the phone menu) and "Join the beta" to the footers, and add `/beta/` to `sitemap.xml`.
  Check: `grep -rnE "\[[A-Z][A-Z ,.-]+\]" --include="*.html" .` must find nothing.

## Two languages

A change to Home or Support needs making in both languages. Each pair carries `hreflang` links to the other, with the
English page as `x-default`.

## After launch

- Swap the "Coming soon" / "Próximamente" blocks for the official store badges, and retire `/beta/`.
- When the Android beta ends, delete the testers' email addresses, as the policy says, and then take the beta sentence
  out of the policy.

## The base URL lives in these places

GitHub Pages has no templating, so if the site moves again, replace `https://guidetones.app` in:

- the `<link rel="canonical">` and `og:url` tags in every page (not the 404, which has none)
- `robots.txt`, `sitemap.xml` and the `CNAME` file
- the app's `PRIVACY_POLICY_URL` / `SUPPORT_URL` constants (`constants/links.ts`; needs an app update)
- the store listings

Search with `grep -rn "guidetones.app" .`. `.app` domains are HTTPS-only, so keep "Enforce HTTPS" ticked in Settings,
Pages. Renaming the GitHub organisation or this repo breaks the `github.io` address (the custom domain keeps working),
and any app build that links to it, so don't once a build is in use.

## Editing the policy

Last updated 6 November 2026. When the policy changes, update the date at the top of `privacy/index.html`, and update the
Google Play Data safety and App Store privacy answers to match. Crash reports are kept 90 days (Sentry's event retention
setting); change the policy if that setting changes. The policy's "beta" paragraph (under Contact) says tester emails are
deleted when the beta ends: keep to that.

## Design

Dark only, system font stack. The tokens (colours, type scale) are the `:root` custom properties at the top of
`css/site.css`. The four accents carry meaning wherever a drill is named: cyan = intervals, amber = chords, pink =
enclosures, periwinkle = progressions.

## Publishing

Pushing to `main` publishes the site (user site, deployed from `main`). Preview locally first:

```bash
python3 -m http.server 8099
```

Then open <http://localhost:8099/>. Do not edit the policy without also updating the stores' Data safety / App Privacy answers.

## Rules the site follows

- No cookies, analytics, embeds, third-party fonts or any request to another domain, so no cookie banner is needed.
- No contact form: contact is by email link only.
- No JavaScript. The phone menu is a `<details>` element.
- Each page sets a strict Content-Security-Policy through a `<meta>` tag, because GitHub Pages cannot set response headers.
