# Ilana Golan Website — Editable Project

Real, editable source files — not a single bundled file. Open `index.html`
or `about.html` in any code editor (VS Code, Cursor, Sublime, even a plain
text editor) and edit directly. No build tools, no npm install, nothing to
compile.

## Folder structure
```
index.html      → homepage
about.html      → "Ilana's Story" page with full 17-entry timeline
/images/        → every photo & logo, as real .jpg/.png files
/video/         → hero background video (hero.mp4)
/fonts/         → the 3 typefaces used (Fraunces, JetBrains Mono, Inter), as .woff2 files
```

## To preview locally
Just double-click `index.html` — it opens in your browser and works fully
offline (except the "What Leaders Say" video, which is a live YouTube embed
and needs internet).

## To edit content
All text lives directly in the HTML — search for it and change it in place.
Section styling lives in the `<style>` block at the top of each file.

## To swap a photo
Replace the file in `/images/` with a new one **using the same filename**,
or update the `src="images/filename.jpg"` reference in the HTML to point to
a new filename.

## To go live on ilanagolan.com
This isn't deployed yet — it's still a local prototype. The plan discussed
was to deploy to Netlify (free, drag-and-drop this whole folder) and then
point ilanagolan.com's DNS at Netlify instead of Wix. See the full Claude
conversation (link from Ilana) for the complete reasoning behind every
design decision and the step-by-step DNS migration plan.

## What's real vs. still placeholder
**Real:** all bios, dates, awards, podcast guests, press links, and photos —
pulled from material Ilana provided or verified public sources.

**Still needs work:**
- Speaker enquiry form doesn't submit anywhere yet — no backend wired up
- "As Seen In" press section uses styled text, not actual outlet logos
- Verisity → Cadence acquisition figure (~$350M) is flagged as unverified
