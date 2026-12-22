# Daily sketch

A phone-friendly web app for a 15-minute daily sketching habit: 3 min warm-up, 10 min drill, 2 min review.

- Each day shows that weekday's drill from the practice plan (Mon gesture, Tue construction, Wed perspective, Thu figure structure, Fri objects from life, Sat value thumbnails, Sun free draw), getting harder each week over a 4-week cycle.
- A timer for each part, reference links, and a daily target and tip.
- Finish the day with a check; a streak calendar shows sketched and missed days.
- Snap a photo of each sketch; your latest photos show faintly behind the screens.

## Where it runs

- **GitHub Pages** (https://owenbaer-wq.github.io/daily-sketch/): add it to your iPhone home screen and it opens full screen like an app. Your streak, notes and sketch photos are saved on the phone itself (browser storage), never in this repository.
- **As a Claude artifact**: progress and photos save to your Claude account instead.

## Sync and references

- **Sync:** sign in (same account as the tracker) and your streak, notes and photos sync through Supabase across phone, iPad and computer. Start the timer on one device and the others follow live. Data is protected by row level security so only the signed-in account can read it; photos are in a private storage bucket. The key in `index.html` is Supabase's publishable key, which is meant to be public.
- **Reference pictures:** free-to-reuse photos from Wikimedia Commons, credited under each picture. `refs.json` has a starter set of pose photos; the rest are fetched on the device.
- `supabase.js` is the supabase-js 2.120.0 browser build (MIT license).

The whole app is `index.html`, with `manifest.webmanifest` and the `icon-*.png` files for the home screen icon.
