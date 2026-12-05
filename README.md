# The Rehearsal Room

*A Play Written Around You* · Interactive digital theatre by Yuetong Liu (Amber), ENGL7507A.

[Play on GitHub Pages](https://amberliu0310-del.github.io/the-rehearsal-room/)

## Run locally

Open `dist/standalone.html` in a browser to play offline. For the source version, run `python3 -m http.server 8000` from the source directory and open `http://localhost:8000/`. No accounts or runtime packages are required.

With Node.js 18 or later, run `node scripts/build.mjs` and then `node scripts/test.mjs`. Publish `dist/standalone.html` as `index.html` at the root of GitHub Pages with `.nojekyll`.

- `src/content.js` and `src/additions.js` hold the dialogue, choices and personalised script text.
- `src/engine.js` holds narrative state, performances, counterfactuals and script generation.
- `src/render.js` handles interactions, progress and export.
- `src/styles.css` and `assets/` hold the visual design and illustrations.
- `docs/FINAL_ACCEPTANCE.md` and `docs/FINAL_CHANGELOG.md` document the final revision.

## Progress and export

Save Progress stores a snapshot in this browser. After refreshing, choose Resume to restore it. Without a saved snapshot, a refresh starts at the invitation screen. Act II's Perform Again adds a rehearsal to the current script. The epilogue's Rehearse Again starts a new run after confirmation. Edit casting rebuilds the downstream narrative while preserving writing you entered and fragments you explicitly kept.

Save My Script downloads a text file. Print opens the browser's print dialog. Copy writes the script to the clipboard when the browser permits it. Your entries stay in the browser or a file you choose to save.

## Creative authorship and AI assistance

Yuetong Liu developed the concept, Casting Session, narrative structure, creative direction, Creative Companion and Selected Script. Her final Word script is the authority for the selected passages on the site.

The website was built through iterative AI-assisted coding with Codex under the author's direction. AI also assisted with illustrations, website-only branch dialogue and editorial revisions. The author guided the script revisions, interaction design and artistic decisions.
