# Snacky 🍔

A super-professional "free food" landing page. Every button — Chick-fil-A, Chipotle, Uber Eats, DoorDash — leads to the same surprise video. Pure prank fuel.

## Deploy on Render.com (free, ~2 min)

1. Put `index.html` and `render.yaml` in a GitHub (or GitLab) repo.
2. In Render: **New → Blueprint**, select the repo, click **Apply**.
   - Render reads `render.yaml` and spins up a free static site.
3. You get a live URL like `https://snacky.onrender.com`. Share away.

**No-repo option:** Render → **New → Static Site** → upload, set **Publish Directory** to `.` and leave the build command blank.

## Change the link
Open `index.html`, find this line near the bottom, and swap the URL:
```js
var DESTINATION = "https://www.youtube.com/shorts/R1IrKtP7pDE";
```

> Parody/demo only — not affiliated with any of the brands shown.
