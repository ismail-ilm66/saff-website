# Saff website

Landing page, privacy policy and terms of use for **Saff: Namaz Time, Qibla & Azan**
(`app.saff.prayer`), hosted on GitHub Pages. The app's code is in the separate `saff_app` repo.

Plain HTML and one stylesheet. There is no build step, framework, cookies or tracking,
and the site loads nothing from other domains.

## Files

| Path | What |
| --- | --- |
| `index.html` | Landing page |
| `privacy.html` | Privacy policy (link this in Play Console › App content › Privacy policy) |
| `terms.html` | Terms of use |
| `404.html` | Not-found page (uses absolute `{{SITE_URL}}` links, since Pages serves it at any path) |
| `app-ads.txt` | AdMob seller file; empty until ads ship |
| `assets/css/site.css` | All styles. Colours are the app's tokens (brief §7), light and dark |
| `assets/img/` | Icon (from `store/play_icon_512.png`), screens (from `design/png`, cropped by CSS) |
| `assets/fonts/` | Manrope, self-hosted (SIL OFL, `OFL.txt`) |
| `FUTURE_POLICY.md` | Ready-to-paste policy text and checklist for AdMob and Firebase (not published) |
| `_config.yml` | Keeps `README.md` and `FUTURE_POLICY.md` off the published site |

## Placeholders

Replace these once before publishing:

| Token | Example |
| --- | --- |
| `{{DEVELOPER_NAME}}` | The developer name shown on Google Play |
| `{{CONTACT_EMAIL}}` | The support email in Play Console |
| `{{SITE_URL}}` | `https://<user>.github.io/<repo>` or `https://saff.app` (no trailing slash) |

```sh
grep -rl '{{' --include='*.html' . | xargs sed -i '' \
  -e 's#{{DEVELOPER_NAME}}#Your Name#g' \
  -e 's#{{CONTACT_EMAIL}}#you@example.com#g' \
  -e 's#{{SITE_URL}}#https://user.github.io/saff-website#g'
grep -rn '{{' --include='*.html' .   # should print nothing
```

## Preview locally

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

## Publish on GitHub Pages

1. Push this folder to its own GitHub repo (public, for free Pages).
2. Repo › Settings › Pages › Build and deployment: **Deploy from a branch**, `main`, `/ (root)`.
3. The site is at `https://<user>.github.io/<repo>/`. The privacy policy URL for Play is
   `https://<user>.github.io/<repo>/privacy.html`.

## Ads: app-ads.txt

AdMob reads `app-ads.txt` only at the **root of the domain** listed as the developer website on
Google Play (`https://example.com/app-ads.txt`). A project site (`user.github.io/saff-website/`) is
not a root, so before ads ship, do one of these:

- **Custom domain (recommended).** Add a `CNAME` file containing the domain (e.g. `saff.app`), point
  DNS at GitHub Pages, and enable "Enforce HTTPS". All URLs stay the same paths under the new domain.
- **User site.** Name the repo `<user>.github.io`, so the site is served at the root.

Then set that URL as the website in Play Console › Store settings, and fill in `app-ads.txt`.

## Keeping the policy true

The policy states what the app does today: no internet permission and no data collected.
Any change to the app that affects this must update `privacy.html` (and the app's `PRIVACY.md`)
**before** release, including a new permission, an SDK, ads or Firebase. For ads and Firebase,
start from `FUTURE_POLICY.md`. Each change also needs a new "Last updated" date and a line in the
"Changes to this policy" list.
