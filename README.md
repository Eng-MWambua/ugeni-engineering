# Ugeni Engineering — website

Marketing and lead-generation site for Ugeni Engineering, Nairobi.

Static HTML, CSS and vanilla JS. No build step, no framework, no bundler.
It works when opened from disk and when served by any static host.

## Run locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Structure

```
index.html                 single page (all sections)
privacy.html               privacy notice (Data Protection Act, 2019)
404.html                   not-found page (Cloudflare Pages; root-relative paths)
blog/index.html            Insights (blog) listing
blog/<post>.html           one file per post
blog/_template.html        copy this to start a new post
blog/build-post.py         scaffolds a post from the template (authoring aid)
assets/css/main.css        design tokens + styles
assets/css/blog.css        blog listing + article typography
assets/js/site.config.js   ← EDIT THIS for contact details, socials,
                             accreditations + licence numbers, analytics
                             token, and the energy-audit threshold figures
assets/js/main.js          nav, theme, form, compliance check, reveal,
                             social, analytics loader
assets/js/accreditations.js renders the accreditations section
assets/img/favicon.svg
assets/img/apple-touch-icon.png   180x180 iOS home-screen icon
assets/og/card.html        source for the share image
assets/og/og-image.png     rendered 1200x630 og:image — see below
_headers                   Cloudflare Pages security headers (CSP etc.)
_redirects                 Cloudflare Pages path redirects
robots.txt / sitemap.xml / feed.xml
```

## The theme

**Deep navy + steel + warm gold, with a serif for display type.** The brief
was a company website, not a portfolio page, and most of the theme decisions
follow from that.

| Token | Value | What it does |
|---|---|---|
| `--brand-700/600/500` | navy | masthead, rules, buttons, links |
| `--accent-500/600` | gold | top rules, the wordmark mark, the primary CTA on navy |
| `--accent-300` | light gold | every gold that sits **on** navy as text |
| `--navy-900/800/700` | deep navy | hero, credential band, footer |

Three things are load-bearing, so do not undo them casually:

- **The hero is a dark navy masthead with a gold bottom rule.** A light hero
  with a coloured gradient reads as a landing page; a solid navy block reads
  as a company. This is the single biggest "firm vs freelancer" signal.
- **The primary CTA on the hero is gold, not navy.** `brand-700` on the navy
  hero measures **1.02:1** — an invisible button. Gold is 4.94:1 against the
  hero with navy text at 5.06:1.
- **`h1`/`h2` use `--font-display` (Source Serif 4); body and UI stay on
  Inter.** One sans weight across the whole page is the strongest tell of a
  template. Source Serif must be in the font `<link>` on every page — see
  the font sync note below.

`--accent-300` is the light gold in **both** themes. It is only ever text on
navy. An earlier dark-mode override made it a *dark* gold and every gold label
on navy fell to 3.27:1.

### Adding a page

Copy the full `<link>` for the fonts. Blog pages, `privacy.html` and
`assets/og/card.html` each carry their own copy, and they are the ones that
silently fall back to Georgia when the serif is missing. Also copy the icon
links (`favicon.svg` + `apple-touch-icon.png`), the theme-colour meta, and —
for a page in the blog subfolder — the footer links to `privacy.html` and
`../#…` anchors:

```
https://fonts.googleapis.com/css2?family=Inter:wght@400..700&family=IBM+Plex+Mono:wght@400;500;600&family=Source+Serif+4:opsz,wght@8..60,400;8..60,600;8..60,700&display=swap
```

## The credential band

A navy strip directly under the masthead listing the registrations. It is
rendered by `assets/js/accreditations.js` from the **same**
`SITE.accreditations` array that feeds the Accreditations section, so the band
can never claim a registration the section does not.

Adding an entry to `accreditations` updates both. Column count uses CSS
`auto-fit`, so two, three or four registrations fill the row without leaving a
hole — do **not** wrap the cells in a second `.creds__in`, because that nests a
grid inside a grid track and stacks them vertically.

## Making changes

**Contact details, social links, accreditations** all live in
`assets/js/site.config.js`. Change them there and every page updates.
Anything left blank (`""`) is automatically hidden rather than rendered
as a broken or placeholder link.

| Want to… | Do this |
|---|---|
| Change phone / email | edit `contact` in `site.config.js`. `phoneDisplay` is the visible number; `phoneDial` is the international `tel:` value with no spaces. Every tap-to-call link and the contact card update together. |
| Add social profiles | paste URLs into `social` in `site.config.js` |
| Add a registration | push `{label, detail, url}` onto `accreditations` |
| Add a WhatsApp link | set `whatsapp: "2547…"` in `site.config.js` — digits only, no `+`. Drives the floating button on every page. |
| Change colours / spacing | edit the `:root` tokens at the top of `main.css` |
| Add or edit a service | edit a `<details class="group">` block in `index.html`; the count label is plain text |

The floating WhatsApp button sits bottom-right on every page and is
config-driven, so it follows the same rule as the social icons: with
`whatsapp` empty, `main.js` **removes the element**, so the site never shows a
chat button that dead-ends. Its `href` is hardcoded in each HTML file as a
no-JS fallback, so keep it in step with `site.config.js` if the number changes.

Social icons do not appear on the live site until a real URL is supplied —
the site never renders a link that goes nowhere.

## The energy audit threshold check

The homepage has an interactive tool: enter average monthly kWh, get an
indicative position against the statutory threshold.

**It is not a determination and must never read like one.** It reports what
the published threshold implies, then tells the visitor to confirm with EPRA.
Within 10% of the line it refuses to call it either way, because that is
exactly where the arithmetic is least trustworthy. Every branch ends in the
confirm-with-the-regulator instruction.

The figures live in `site.config.js` under `energyAudit`:

```js
energyAudit: {
  thresholdKwhYear: 180000,
  cycleYears: 4,
  asAt: "2026-10-03"      // when this was last checked against EPRA
}
```

**If EPRA moves the threshold or the cycle, that block is the only thing to
edit** — the tool reads it, it is not hardcoded in `main.js`. Update `asAt`
at the same time, and re-check the homepage copy and the blog post, which
quote the same figures in prose.

## Accreditation licence numbers

Each entry in `accreditations` accepts an optional `number`. When present it
renders as a `Reg. no.` chip on the card; when absent, nothing renders. There
is never a placeholder, because a registration number a client checks against
the regulator's register must be a real one.

```js
{ label: "EPRA Energy Audit Firm", detail: "Licensed energy audit firm", number: "", url: "" }
```

Until numbers are published the page says the numbers are available on
request and invites the client to check them against the register. That is
deliberate: it asks the buyer to verify rather than asserting verification.

## The share image (og:image)

`assets/og/og-image.png` is a 1200x630 typographic card. Regenerate it after
copy changes:

```bash
cd assets/og
google-chrome --headless=new --no-sandbox --hide-scrollbars \
  --force-device-scale-factor=1 --window-size=1200,630 \
  --screenshot=og-image.png --virtual-time-budget=9000 card.html
```

It is typographic on purpose. No stock photography: a generic photo of factory
workers would read as "no work to show", which is the credibility problem the
rest of the site avoids. The About section carries an inline schematic of the
KVM paint booth until site photography is available; replace the `<svg>` inside
`.rec__fig` with an `<img>` when the real material is ready, and keep the
`figcaption` so the image stays labelled.

**Do not put the `ugen.engineering` domain on the card** — it does not
resolve, and a share image should not advertise an address that fails.

## Contact form

The form posts to **FormSubmit** through `contact.formEndpoint` in
`site.config.js`. No account or API key is needed:

```js
formEndpoint: "https://formsubmit.co/ajax/you@example.com"
```

The first submission triggers a one-time activation email to that address.
Click the link once; every later enquiry is delivered normally. The form also
has a hidden honeypot field, an optional callback checkbox, and a thank-you
state. If `formEndpoint` is emptied, `main.js` falls back to composing a
`mailto:` with the enquiry pre-filled, so the form never silently does nothing.

When the firm moves to its own domain, replace the endpoint with the address
on that domain (or a form service tied to it). The form's HTML fallback
`action` in each page must be changed at the same time.

## Accreditations

The band and section are generated from `accreditations` in the config. Until
a `number` is supplied, each entry reads **"Reg. no. on request"** rather than
showing a blank or inventing one. When the certificate is issued, add the
number to the entry; the band and the section update together.

**Do not add a registration number before the certificate is in hand.**
Publishing a number EBK, NEMA or EPRA cannot verify is a compliance
offence, not a marketing shortcut.

## Writing a blog post

```bash
python3 blog/build-post.py "Your post title" your-post-slug
```

That creates `blog/<today>-your-post-slug.html` with the site header and
footer already injected, and the remaining `{{TOKENS}}` for you to fill.
It is an authoring aid only — the generated HTML is the artifact and the
site never needs building again.

Then:
1. Fill the tokens: `{{KICKER}}`, `{{TITLE}}`, `{{STANDFIRST}}`,
   `{{BODY}}`, `{{READING TIME}}`, the callout note.
2. Add a `<a class="post-row">` block to `blog/index.html`, newest first.
3. Add the URL to `sitemap.xml` and an `<item>` to `feed.xml`.

**Before publishing anything about regulation:** check the claim against
the current regulator position. Kenya's energy and environment rules move,
and a stale number in a blog post is worse than no post — it is findable,
quotable by competitors, and hard to retract. Anything time-sensitive
belongs behind a callout that tells readers to confirm.

Article bodies use semantic HTML only (`<p>`, `<h2>`, `<ul>`, `<table>`),
styled by `.prose` in `blog.css`. No inline styles. Use `<aside
class="callout">` for asides — markup is in `_template.html`.

## Deploying

Target host is **Cloudflare Pages** (free, no build step). Keep the repo as the
source of truth; every push to `main` deploys.

1. Cloudflare dashboard → Workers & Pages → Create → Pages → connect the GitHub
   repo.
2. Framework preset: **None**. Build command: **empty**. Build output
   directory: **`/`** (the repo root).
3. Custom domain: add the apex (and `www` if you want it) under the Pages
   project → Custom domains. Cloudflare issues the certificate automatically.
4. Decide the primary hostname (apex or `www`) and make the other redirect to
   it with a **Redirect Rule** in the Cloudflare dashboard (`_redirects` cannot
   match hostnames).
5. In the Pages project → Metrics → enable **Web Analytics** (see Analytics
   below).

`_headers` and `_redirects` are read by Cloudflare Pages only; on another host
they are just ignored files. `404.html` uses root-absolute paths, so it is
written for the root domain, not for the GitHub Pages subpath.

GitHub Pages (Settings → Pages → deploy from branch `main`, root) still works
as a fallback while waiting for the domain, but has no custom headers,
redirects or built-in analytics.

## Analytics

Cloudflare Web Analytics is cookieless and collects no personal data, so no
cookie banner is needed. Two ways to enable it — use **one**, not both:

- **Cloudflare Pages (preferred):** Pages project → Metrics → Enable. Pages
  injects the beacon automatically on the next deploy; leave
  `analytics.cloudflareToken` in `site.config.js` empty.
- **Manual (any host):** in Cloudflare dashboard → Web Analytics → Add a site,
  copy the token from the JS snippet, and set `analytics.cloudflareToken` in
  `site.config.js`. `main.js` loads the beacon only when a token is present;
  empty means no analytics request at all.

Web Analytics has no per-click custom events, so form/phone/WhatsApp click
events are not measured by this setup.

## Privacy notice and 404

- `privacy.html` is the Data Protection Act, 2019 notice linked from under the
  form and from every footer. It has a current/pre-launch provider list
  (FormSubmit, Google/Gmail, GitHub Pages, Google Fonts) and a "From launch"
  paragraph for Zoho Mail, Cloudflare and Cloudflare Web Analytics. **Update it
  at the domain/email cutover** so the active provider list is accurate, and
  if you change what the form collects or the retention period (currently
  24 months). Its contact links use `data-email` / `data-phone-display`, so
  they follow `site.config.js`.
- `404.html` is served by Cloudflare Pages for any missing URL. It links home
  and to the main sections with root-absolute paths.
- `assets/img/apple-touch-icon.png` is a 180x180 PNG (opaque navy plate, gold
  rule, white U) rendered from the favicon design — regenerate it the same way
  as `og-image.png` if the mark changes. Every page head also carries
  `<meta name="theme-color" content="#0b2135">`.

## Domain cutover checklist

The site currently declares the GitHub Pages URL as canonical. **When
`ugeniengineering.com` is registered AND actually serving**, do all of this in
one pass — these values are not in one file:

- `index.html` — canonical, `og:url`, `og:image`, JSON-LD `url`, `logo.url`,
  `image`
- `privacy.html` — canonical, `og:url`; rewrite the provider list so it
  reflects the live setup: replace the Google (Gmail) bullet with Zoho Mail,
  remove the GitHub Pages pre-launch bullet, move Cloudflare hosting and Web
  Analytics out of the "From launch" paragraph and into the active list, and
  adjust the conditional traffic/launch wording accordingly
- `blog/index.html`, `blog/energy-audit-kenya-threshold.html`,
  `blog/_template.html` — canonical, `og:url` (template keeps `{{SLUG}}`, swap
  the host only)
- `sitemap.xml`, `feed.xml`, `robots.txt`
- this README
- Then confirm nothing is left: `grep -rn "eng-mwambua.github.io" --exclude-dir=.git .`
  should return only this checklist/notes.

Email cutover (Zoho Mail, free plan, one domain, up to 5 users):

1. Create the Zoho Mail organisation for `ugeniengineering.com`; create
   `mark@` and `hello@` (or one mailbox plus an alias) and verify the domain.
2. In Cloudflare DNS add the MX, SPF TXT, DKIM and DMARC records Zoho shows in
   its admin console (DMARC can start at `p=none`).
3. Update `assets/js/site.config.js` (`contact.email`, `contact.formEndpoint`
   → `https://formsubmit.co/ajax/mark@ugeniengineering.com`), then update the
   static fallbacks in every page that carries them:
   - `index.html` — JSON-LD `email` and `contactPoint.email`, the contact
     form's HTML `action`, the quick-contact `mailto:` link, and the footer
     `mailto:` text.
   - `privacy.html` — both `data-email` links, the footer `mailto:` link, and
     the provider list per the privacy cutover step above.
   - `404.html` — the footer `mailto:` link and text.
   - `blog/index.html` and `blog/energy-audit-kenya-threshold.html` — the
     footer `mailto:` link and text.
   New posts generated with `blog/build-post.py` inherit the updated header
   and footer from `index.html`. `data-email` links update from config at
   runtime, but the static markup is the no-JS fallback and is also what
   crawlers see.
4. Click the one-time FormSubmit activation email sent to the new address,
   then send a test enquiry and confirm it arrives.

## Notes

- **Structured data (JSON-LD) in `index.html` is static, NOT wired to
  `site.config.js`.** `main.js` touches phone/email text and `tel:` hrefs only.
  When the phone, email, domain or logo changes you must edit the JSON-LD
  `telephone`, `email`, `contactPoint`, `url`, `logo` and `image` in
  `index.html` by hand, or Google keeps serving stale data to search results.
  `sameAs` is an empty array on purpose — add real social profile URLs only
  when those profiles exist.
- Light/dark theme persists in `localStorage` and respects the OS setting.