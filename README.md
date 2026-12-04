# Speed of Light / EchoZero homepage

Dependency-free static replacement for the public EchoZero closed-alpha homepage, based on the live page checked December 4, 2026. No JavaScript, framework, package installation, Webflow assets, external fonts, database, or secrets are required. The existing Render member portal retains all authentication, support, and downloads.

## Render setup

- Service type: Static Site, independent of `echozero-members`.
- Build command: `echo "Static files ready"` (no build required).
- Publish directory: `public`.
- Deploy and test on the generated `.onrender.com` address first.
- Do not add custom domains or change DNS during staging.
- Do not configure an SPA fallback: Render should use `public/404.html` for missing pages.
- Add Render 301 redirects for legacy `/bugs` and `/contact` to `https://members.speedoflight.dev/support`.

Use the existing Render workspace where practical. Static-site bandwidth and build usage share workspace allowances; confirm current account limits before deployment. This source folder is not the older ChatGPT Sites prototype.

## Staging and eventual cutover

The homepage has a `noindex, nofollow` meta tag so the temporary deployment is not indexed. `robots.txt` permits crawling so crawlers can read that tag. This is indexing guidance, not access control; the page is intentionally public.

Before an approved production cutover, remove the staging robots meta tag from `public/index.html`, add the chosen production canonical URL, and verify the deployment. Keep the 404 page unindexed. Capture the complete DNS configuration from the actual authoritative provider first, then propose only exact web-record changes for separate approval. Preserve all email, verification, nameserver, and member-portal records. Do not treat a dashboard-configured domain as proof of live DNS routing.

## Verification

Check desktop and mobile layout, keyboard focus, the homepage, favicon, stylesheet, and missing-page handling. Confirm portal, support, and password-reset links still point to `https://members.speedoflight.dev/`, `/support`, and `/forgot`. Do not create accounts, send password resets, or modify member services as part of this static deployment.

To preview locally, run `python3 -m http.server 8765 --bind 127.0.0.1 --directory public` from this folder, then open `http://127.0.0.1:8765/`.

## Verified deployment — December 4, 2026

- Temporary homepage: https://speed-of-light-homepage.onrender.com/
- Source: https://github.com/gdennen0/speed-of-light-homepage
- Render service: https://dashboard.render.com/static/srv-dc9fidivcj2c739ps9g0
- Workspace: My Workspace; project: Speed Of Light Labs.
- The public Git repository was connected without expanding private-repository permissions.
- Render redirect rules: `/bugs` and `/contact` each return 301 to `https://members.speedoflight.dev/support`. These rules live in the Render dashboard.
- No custom domains were added and no DNS records were changed.
- Desktop and 390px mobile rendering, TLS, deployed file equality, real 404 status, and support redirects were verified.
- Authentication and downloads remain owned by the unchanged member portal; authenticated transactions were not exercised.

For updates, edit `public/`, review locally, commit and push `main`, then verify the new deployment in Render. The public-repository creation flow warned that automatic deploys require a Blueprint, although the resulting settings display On Commit. Until that integration behavior is verified, use Render's Manual Deploy > Deploy latest commit and verify the served files.
