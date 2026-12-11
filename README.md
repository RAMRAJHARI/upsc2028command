# Northstar — UPSC 2028 Mobile Command Centre

A responsive, installable Progressive Web App (PWA) for UPSC preparation, daily planning, revision, focus and wellbeing. The newspaper tracker stores short newspaper briefs against the syllabus and builds a separate, tag-based checklist of study topics (for example, Supreme Court and CJI) that can be ticked off independently. No build step, backend, account or paid hosting required.

## Publish on GitHub Pages
1. Create a GitHub repository.
2. Upload all files in this folder to the repository root: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, and `README.md`.
3. Open **Settings → Pages**. Choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Open the published HTTPS URL on your phone.

## Install on your phone
- **Android / Chrome:** open the published URL, tap the browser menu, then **Install app** or **Add to Home screen**.
- **iPhone / Safari:** open the URL, tap **Share**, then **Add to Home Screen**.

## Data and privacy
All tracker data is saved in local browser storage on that device. It is not synced to GitHub or across devices. Export JSON backups regularly using Settings & backup. The mood journal is stored locally too; protect your device and backups.

## Important limitations
This PWA cannot lock the phone, prevent opening Instagram or other apps, or enforce system-wide screen-time limits. Use your phone's built-in Digital Wellbeing / Screen Time app limits and Focus modes for that. The in-app focus tools support intention and tracking only.

The app's mood check-in is not a diagnosis or treatment. If low mood is persistent or affects daily functioning, consider professional support. In India, Tele-MANAS offers free, confidential, 24×7 support at 14416 or 1800-891-4416. If you may harm yourself or cannot stay safe, call emergency services (112 in India) or go to the nearest emergency department and involve someone you trust.

The syllabus checklist is a working tracker, not a definitive official transcription. Verify the latest UPSC notification and configure your optional subject.

## Android notifications
1. Publish the updated files to GitHub Pages and open the HTTPS site in Chrome on Android.
2. Install Northstar using Chrome menu → **Install app** / **Add to Home screen**.
3. Open Northstar → **Settings & backup** → **Enable notifications** → allow the Android/Chrome prompt.
4. Set the morning, evening and wind-down reminder times, then tap **Save reminder times**. Use **Send test** to verify permission.
5. If blocked: Android **Settings → Apps → Chrome (or Northstar) → Notifications → Allow**; then revisit the app and enable again.

**Notification limitation:** this GitHub Pages build uses browser-side reminders. They can fire while the app is open or recently active, but Android may suspend timers when the app is closed or the device is idle. Dependable scheduled notifications at all times require a push-notification backend and subscription service, which is not included in this static build. The service worker is prepared to display incoming push events, but no push server is configured.

## Focus and bad-day modes
The dashboard includes Steady mode and Bad-day mode. Bad-day mode is a permission to reduce expectations, not a failure state. For stronger app blocking on Android, configure **Settings → Digital Wellbeing & parental controls → Focus mode** and add the apps that trigger scrolling (for example Instagram); schedule it during study windows. Also set an app timer if needed. Northstar cannot enforce those Android system controls itself.
