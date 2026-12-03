# Prepared policy text: ads and Firebase

Not published (excluded in `_config.yml`). When the app gains AdMob and/or
Firebase, paste the parts you need into `privacy.html` **before** that app
version is released, then work through the checklist at the bottom.

Only include the services you actually ship. Delete the blocks you don't use.

---

## 1. Replace "The short version" bullets (top of `privacy.html`)

```html
<li><svg …check…></svg><span>Prayer times are calculated on your phone, and the core features work offline.</span></li>
<li><svg …check…></svg><span>Your location, prayer log and settings stay on your phone. We never receive them.</span></li>
<li><svg …check…></svg><span>To keep Saff free, it shows ads and uses Google services that collect limited device data (see section 4). You can opt out of personalised ads.</span></li>
```

Keep the existing `<svg>` check icon markup from the current bullets.

## 2. Replace section 3, "What we collect"

```html
<section id="collect">
  <h2>3. What we collect</h2>
  <p>We do not collect your location, your prayer records or anything else you enter in Saff. Those stay on your phone (section 2).</p>
  <p>The third-party services listed in section 4 collect limited device and usage data directly from the app. We do not sell your data, and we do not combine it with other information to identify you.</p>
</section>
```

## 3. Replace the body of section 4, "Ads, analytics and other services"

```html
<section id="third-parties">
  <h2>4. Ads, analytics and other services</h2>
  <p>Saff uses the following services from Google. Each collects data directly from the app under its own privacy policy. Your location from Saff is never passed to them. Google may estimate your country or city from your IP address.</p>

  <!-- AdMob: keep if the app shows ads -->
  <h3>Google AdMob (ads)</h3>
  <p>Shows ads in Saff. AdMob may collect your device's advertising ID, IP address, device model, operating system, app version and how you interact with ads. Ads are never shown on the azan screen, the Qibla screen or the widget.</p>
  <ul>
    <li><strong>Your consent.</strong> In the EEA, the UK and Switzerland, Saff asks for your consent before personalised ads are shown, using Google's consent tool. You can change your choice at any time in Settings › Privacy choices.</li>
    <li><strong>US state privacy laws.</strong> You can opt out of the "sale" or "sharing" of your data for targeted ads in Settings › Privacy choices.</li>
    <li><strong>Advertising ID.</strong> You can reset or delete your advertising ID in Android Settings › Privacy › Ads.</li>
  </ul>
  <p>Learn more: <a href="https://policies.google.com/technologies/partner-sites" rel="noopener">How Google uses information from apps that use its services</a>.</p>

  <!-- Firebase Analytics: keep if used -->
  <h3>Google Analytics for Firebase (usage statistics)</h3>
  <p>Helps us understand which features are used, so we can improve Saff. It collects an app-instance ID, device model, operating system, app version, approximate country and app events (for example "opened Qibla"). It never receives your location, prayer records or names you type. Data is kept for 14 months. You can turn it off in Settings › Privacy choices.</p>

  <!-- Crashlytics: keep if used -->
  <h3>Firebase Crashlytics (crash reports)</h3>
  <p>When the app crashes, it sends a crash report: the error, the device model, operating system, app version and a random installation ID. Reports are kept for 90 days and used only to fix bugs.</p>

  <!-- Cloud Messaging / Remote Config: keep if used -->
  <h3>Firebase Cloud Messaging / Remote Config</h3>
  <p>Used to [send occasional announcements / adjust app settings without an update]. They use a random installation ID; they don't receive your location or prayer data.</p>

  <p>More: <a href="https://firebase.google.com/support/privacy" rel="noopener">Privacy and security in Firebase</a>, <a href="https://policies.google.com/privacy" rel="noopener">Google Privacy Policy</a>.</p>
</section>
```

## 4. Other sections to touch

- **Header meta:** new "Last updated" date and "Applies to app version x.y".
- **7. Permissions** table: add rows
  - `Internet, network state`: Load ads and send crash reports. Prayer times, azan and Qibla still work offline.
  - `Advertising ID` (`com.google.android.gms.permission.AD_ID`): Ads, if you allow it (only if AdMob is used).
- **8. Children:** keep "not directed at children under 13". In AdMob, do **not** tag the app as child-directed, and keep the Play target audience at 13+ (otherwise Families policy rules apply).
- **10. Your choices:** add "Privacy choices in Settings: change ad consent, opt out of analytics."
- **11. This website:** unchanged (the site still has no tracking).
- **12. Changes:** add a dated line, e.g. "<date>: added AdMob and Firebase (app version x.y)."
- `index.html`: "No account, no sign-up" and "Works offline" stay true. Do not claim "no ads".

## 5. Checklist when shipping ads / Firebase

- [ ] Policy above published **before** the release goes live
- [ ] Play Console › App content › Ads: **Yes, contains ads**
- [ ] Play Console › Data safety: update. Typical answers with AdMob + Analytics + Crashlytics:
  - Collected: Device or other IDs; App activity (app interactions); App info and performance (crash logs, diagnostics); Approximate location (inferred from IP by Google)
  - Shared: Device or other IDs (advertising)
  - Encrypted in transit: Yes. Users can request deletion: via "Privacy choices" / Google
- [ ] Play Console › App content › Advertising ID: declare use
- [ ] UMP consent form set up in AdMob › Privacy & messaging (GDPR + US states); "Privacy choices" entry in Settings
- [ ] `app-ads.txt` filled in and reachable at the root of the developer website (see README)
- [ ] Update `PRIVACY.md` in the app repo, and brief §12 release checklist
- [ ] Verify nothing passes location to ad requests or analytics events
