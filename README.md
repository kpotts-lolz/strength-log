# Strength Log

A small phone app for Katrina's home strength sessions (A, B, C). It works offline after the first load, installs to your home screen, and remembers your weights and reps for next time.

## What it does

- Start Session A, B or C. Every exercise shows its target sets and reps and **what you did last time**.
- Your **weights from last time come pre-filled** for each set. Change one set's weight and the sets after it update to match.
- Tap ✓ to finish a set. If you haven't typed reps yet, it fills in last time's number (or the top of the range), and you can change it.
- When you hit the top of the rep range on every set, you'll see a **progress tip**: add reps, slow the lowering, add a pause, or go up a dumbbell.
- A session in progress is saved as you go, so you can close the app between sets.
- **History** shows your past sessions. **Backup** downloads your log as JSON (to restore later) or CSV (for Google Sheets).

Your data stays on your phone, in the browser's storage. Download a backup now and then.

## Put it on your phone (GitHub Pages, about 5 minutes)

1. On GitHub, create a new repository, for example `strength-log`. Private repos need a paid plan for Pages, so make it public. There's no personal data in the code; your log stays on your phone.
2. Upload the four files: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`.
3. Go to **Settings → Pages**. Set **Source** to "Deploy from a branch", pick `main` and `/ (root)`, and save.
4. After a minute, open `https://<your-username>.github.io/strength-log/` on your phone.
5. **iPhone:** in Safari, tap Share, then **Add to Home Screen**. **Android:** in Chrome, open the menu, then **Install app**.

Or, from Claude Code in a folder with these files:
```
Create a new public GitHub repo called strength-log, push these files, and turn on GitHub Pages from the main branch root.
```

## Changing exercises

Everything is defined in the `PROGRAM` block at the top of the script in `index.html`. Change names, sets, rep ranges or notes there.
`load` is `"db"` (dumbbell lb), `"band"` or `"bw"` (bodyweight). `unit` can be `"sec"` or `"m"`. `each: true` means per side.
If you change an exercise's `id`, its history won't carry over.
After you change files, bump `CACHE` in `sw.js` (for example `strength-v2`) so phones get the new version.

## Later: add it to your training site

Prompt for Claude Code, run in your training-site repo:
```
Add a Strength section to this site, based on the attached strength-log app (index.html).
Keep its features: sessions A/B/C from a PROGRAM config, last-time weights and reps
pre-filled per set, done toggles, progress tips when every set hits the top of the
range, an in-progress draft, history, and JSON/CSV backup. Match this site's visual
style and offline/PWA setup. Store data locally for now; later, append finished
sessions to a "Strength" tab in my Training visualizations Google Sheet.
```
