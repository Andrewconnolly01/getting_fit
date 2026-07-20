# Andrew - Get Beach Fit

A personal, no-App-Store iPhone app for tracking your 28-day chair exercise
program, daily weight, and weekly blood pressure & heart rate. All data
stays on your phone (in Safari's local storage) — nothing is sent
anywhere, and there's no account or server.

It works by hosting a small website on GitHub Pages (free) and then adding
that website to your iPhone Home Screen, where it behaves like a normal
app: its own icon, full-screen (no browser bar), and works offline.

---

## 1. Put this on GitHub

1. Go to https://github.com and log in (or create a free account).
2. Click the **+** in the top right → **New repository**.
3. Name it something like `chair-strong` and make sure it's set to **Public**
   (GitHub Pages needs Public unless you're on a paid plan).
4. Click **Create repository**.
5. On the new repo page, click **uploading an existing file**.
6. Upload these files, keeping the folder structure:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/apple-touch-icon.png`
   - `icons/icon-192.png`
   - `icons/icon-512.png`
7. Click **Commit changes**.

## 2. Turn on GitHub Pages

1. In your repo, go to **Settings** → **Pages** (left sidebar).
2. Under **Source**, choose **Deploy from a branch**.
3. Branch: `main`, Folder: `/ (root)`. Click **Save**.
4. Wait about a minute, then refresh the page — GitHub will show you a
   live URL, something like:

   `https://YOUR-USERNAME.github.io/chair-strong/`

That URL is now your app, live on the web, for free.

## 3. Install it on your iPhone (no App Store)

1. Open the URL from step 2 in **Safari** on your iPhone (must be Safari,
   not Chrome — Add to Home Screen only works fully from Safari).
2. Tap the **Share** icon (square with an arrow pointing up).
3. Scroll down and tap **Add to Home Screen**.
4. Tap **Add** in the top right.

You'll now have a "Beach Fit" icon on your Home Screen. Tapping it opens
the app full-screen, like any other app — no Safari address bar, no App
Store involved.

## 4. Using the app

The app has two tabs at the bottom: **Today** and **Vitals**.

**Today tab:**
- **Today's workout** — shows the exercise for wherever you are in the
  28-day cycle (it loops automatically after day 28), with a simple
  illustration of the movement. Tap **Mark today done** to log it.
- **Weight** — enter today's number and tap Save. A small trend line shows
  your last two weeks.
- **Last 28 days** — a punch-card style grid stamps each day you completed
  your workout, so you can see your streak at a glance.
- **Export as text** — generates a plain `.txt` file with every logged
  date, program day, exercise, completion status, weight, blood pressure,
  and heart rate. On iPhone this opens the Share Sheet so you can save it
  to Files, AirDrop it, email it, etc.
- **Reset** — wipes all locally stored data from this phone. There is no
  undo, so only use this if you really want to start over.

**Vitals tab:**
- Log **systolic**, **diastolic**, and **heart rate** whenever you take a
  reading. The app tells you when it's been 7+ days since your last blood
  pressure reading, as a reminder to do it weekly.
- A **recent readings** list shows your last 10 entries.

## 5. Editing the exercise program

Open `index.html` and find the `ROUTINE` array near the top of the
`<script>` section. Each line is one day:

```js
{day:1, sets:2, reps:5, name:"Seated Knee Raises"},
```

Change the `name`, `sets`, or `reps` for any day, save, and re-upload the
file to GitHub (or edit it directly on github.com — click the file, then
the pencil/edit icon, then **Commit changes**). GitHub Pages updates
automatically within a minute or two.

A note on accuracy: the source image had a promotional banner overlapping
some of the day labels (days 12, 22, 23, 24, 25, and 27), so those entries
are a best-effort guess based on the visible exercise names elsewhere in
the image. Worth double-checking against your original source and editing
if anything looks off.

## 6. Updating the app later

Any time you want to change something (colors, wording, add a feature),
edit the files and push the change to GitHub (either via the website's
edit button, or with `git` from a computer). GitHub Pages redeploys
automatically. Your data on your phone is untouched by app updates, since
it's stored separately in Safari's local storage.

## Notes on how data is stored

- All entries live in your iPhone's local Safari storage for this app,
  scoped to its own URL. It is not synced to iCloud, GitHub, or anywhere
  else.
- If you delete the app from your Home Screen **and** clear Safari
  website data for this site, the data is gone for good — export a text
  backup periodically if you want a copy saved elsewhere (e.g. in Files
  or emailed to yourself).
- Because there's no server, there's no login and no way to view your
  data on a second device unless you manually export/import it.
