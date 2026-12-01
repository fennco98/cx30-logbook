# CX-30 Logbook

An offline maintenance logbook for a 2026 Mazda CX-30 2.5 Turbo, built to live
on an iPhone home screen.

**Open:** <https://fennco98.github.io/cx30-logbook/>

- Mazda's US maintenance schedule for the 2.5 Turbo (from the 2026 owner's
  manual), plus a few suggested extras, with what's due by time or miles.
- A next-visit list to copy to the shop, a service and mileage log, warranty
  dates, tire age, upgrade ideas, specs and contacts.
- Works with no signal once installed. Records are stored only on the device;
  nothing is sent anywhere.

## Install on iPhone

1. Open the link above in **Safari**.
2. Tap **Share**, then **Add to Home Screen**.
3. Open it from the home screen and use **Backup → Import backup** to load
   your data.

A home-screen app keeps its own storage, separate from Safari, so import the
backup inside the installed app, not in a Safari tab.

## Backups

Everything lives on the phone. Use **Export backup** now and then and save the
file to Files or iCloud Drive; **Import backup** replaces everything on the
phone with a backup file.

## Files

| File | What |
|---|---|
| `index.html` | the whole app: markup, styles and script |
| `sw.js` | service worker that keeps the app available offline |
| `manifest.webmanifest`, `icons/` | home-screen name and icons |

New versions reach the phone on the next launch after it has been online.
To force a clean copy, bump `CACHE` in `sw.js`.

## License

GPL-3.0. The styling is [less-is-more-ui](https://www.npmjs.com/package/@mendiak/less-is-more-ui)
by Mendiak (GPL-3.0), inlined into `index.html`.
