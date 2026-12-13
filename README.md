# flowstead.co.uk

Static site for Flowstead: AI phone receptionist (Maya) and AI inbox automation for small businesses that miss calls and emails, with holiday lets as the featured case study. Served by GitHub Pages from `main` with the custom domain in `CNAME`. **Merging to `main` publishes to flowstead.co.uk.**

- `index.html`, `styles.css`, `main.js`: the whole site, no build step. Graphite design (matches the Stayfold front door): sharp corners, 1px hairlines, no shadows or gradients.
- `time-leak-calculator.html`: detailed calculator (shares `styles.css` and `main.js`).
- `terms.html` (draft terms, for review) and `privacy.html`.
- `fonts/`: self-hosted Space Grotesk, DM Sans and JetBrains Mono (latin subsets, no Google Fonts requests).
- `audio/maya-demo-lockout.mp3`: the 1:54 Seaview Stays demo call. Live demo line: 07782 243875.
- `checklist.pdf`: direct download, no email form.
- All asset paths are relative, so the site also works from a subfolder (preview: https://analysis-maker.github.io/airclean-preview/flowstead/).
- Earlier design kept on branch `backup-pre-v3-2026-11-21` and in `main` history.
