# MathSteps: daily maths worksheets for children

A Kumon-style practice app with small steps, daily sheets, mastery before moving on, and self-correction. It is a single-page PWA with no build step and works offline after the first visit. The interface is in English and Turkish.

## What's inside
- **76 levels in 14 groups**, from counting up to the 10–12 age range: 4-digit +/−, 3-digit × 2-digit, long division (also by 2-digit numbers), rounding, powers, GCF/LCM, fractions and mixed numbers, decimals, percentages, ratio, averages, geometry (perimeter, area, angles, volume, with drawn shapes), word problems in English and Turkish, negative numbers, order of operations and equations.
- **Placement test** (about 19 questions) that suggests where your child should start.
- **Worksheets** of 8–20 problems with a target time. Your child answers the whole sheet, then checks it and corrects the red boxes. After 3 wrong tries the answer is shown.
- **Mastery**: a sheet earns ⭐⭐⭐ when 90% or more is right the first time and it is finished within the target time. Three ⭐⭐⭐ sheets master a level and unlock the next one.
- **Mistakes book**: problems missed on the first try are collected for a review sheet.
- **60-second sprint** for +, −, times tables up to 12, square numbers and division facts, with best scores.
- **Stickers, streaks and a daily goal ring.**
- **Parent tab** (optional PIN): sheets per day, accuracy, the problems he finds hard, level progress, recent sheets, settings, backup and restore, and **printable paper worksheets** with an answer key.

## Publish on GitHub Pages
1. Create a **public** repository (for example `mathsteps`) and upload `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` and the `icons` folder.
2. Go to **Settings → Pages**. Set Source to **Deploy from a branch**, branch to `main` and folder to `/ (root)`, then press **Save**.
3. After about a minute, open `https://<username>.github.io/mathsteps/` on the tablet.
4. Add it to the home screen:
   - iPad/Safari: Share → *Add to Home Screen*
   - Android/Chrome: ⋮ → *Install app*

Progress is saved only on that device (browser storage). Use Parent → Export for backups. If you upload a new version and the tablet keeps showing the old one, change `CACHE` in `sw.js`.

*Kumon is a trademark of Kumon Institute of Education. This app is an independent practice tool inspired by small-step daily practice and is not affiliated with Kumon.*
