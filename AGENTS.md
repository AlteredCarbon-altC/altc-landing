# AGENTS.md — Alt C landing page

Read this before changing anything. This page is **live** at https://alteredcarbon.in and is shown in
a pitch (ivi Cohort 6). The app it links to lives in the `altc-app` repo (https://app.alteredcarbon.in).

## Deployment

- **Static site, no build step.** Everything is in `index.html` (inline CSS and JS) plus `assets/`.
- **Vercel** deploys `main` on every push: **push to `main` = live**. Work on a branch and check the
  Vercel preview link before merging.
- DNS is at GoDaddy (apex and `www` point to Vercel). `vercel.json` turns on clean URLs and caches `/assets/*` for 7 days.
- This repo is **public**. Commits use the GitHub no-reply email, set locally in this repo
  (`git config user.email` = `137897907+arnnnavvvvv@users.noreply.github.com`). Never commit personal emails, keys or tokens.
- Never add `Co-Authored-By: Claude` (or any AI attribution) to commits or PRs.

## Run locally

Open `index.html` in a browser, or serve the folder: `npx serve .` (or `python -m http.server`).

## Page, top to bottom

1. **Hero:** "Floor plans that keep every team in sync." An animated app mockup plays once and settles
   as you scroll. "Try it now" opens the app.
2. **Problem:** the fragmented-workflow chain (7 nodes), the six-teams version board (V1–V6) and the 52% stat.
3. **How it works:** a pinned screenshot that changes with the card under the cursor (picked by vertical
   position across the whole width), or on click. No scroll-jacking, no extra scroll space: keep it that way.
4. **Product tiles (bento):** each tile deep-links into the app's sample project.
5. **Close + footer:** a canvas grid that inverts colours under the cursor (`mix-blend-mode: difference`)
   over the close section and the footer. It also works under reduced motion (it doesn't animate on its own).
6. **Pilot button:** a `mailto:studio@alteredcarbon.in` link with a prefilled subject and body. Anushka Gupta
   (founder, architect) is named on the page with her permission.

## Depends on the app — do not break

These links must keep working; they rely on the app's sample project id `local-khandelwal`:

```
https://app.alteredcarbon.in
https://app.alteredcarbon.in/p/local-khandelwal/{iterations,fit,sections,presentations,interiors}
```

If the app's routes or sample ids ever change, update the tiles here at the same time.

## Assets

- `assets/shots/*.jpg`: screenshots of the real app (Khandelwal sample), at 2x. `step-*` belong to How it works,
  `tile-*` to the bento, `copilot.jpg` to the co-pilot tile. When the app UI changes, retake them at the
  same size and crop; don't use mock-ups.
- `assets/icons/`: real provider logos (OpenAI, Anthropic, Gemini, Groq); sources in `icons-credits.json`.
- `assets/logo/`: Altered Carbon logo.
- Favicons: `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` (white tile, the logo's 4x4 grid in ink, one
  cell lit in signal blue). The app uses the same set in `client/public`; change both together.

## Style rules the founder asked for

- Snow & Ink palette, signal blue accent; Space Grotesk text, JetBrains Mono for small labels. Same tokens as the old studio site.
- Each section has one small mono label above its heading; nothing more (no subtitles or extra lines under headings). No arrows on buttons, short copy, sentence case.
- No layout that leaves an empty tall scroll area. No horizontal scroll at any width (check 1440, 1024, 768, 390).
- `.taste-skill/` (local design-check output) is git-ignored: keep it out of commits.

## Before pushing

Open the page at desktop and phone widths, click "Try it now", every tile and the pilot button, hover the
How-it-works cards and the footer grid, and check the browser console is clean.
