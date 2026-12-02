# phantomyard.ai

The Phantomyard website: a single static page promoting PhantomOps, PhantomChat
and Phantombot. Deployed to GitHub Pages by the `Deploy to GitHub Pages` Actions workflow
(`.github/workflows/deploy-pages.yml`) on every push to `main`, served at https://phantomyard.ai.

## Structure

- `index.html` — the whole page
- `styles.css` — design language shared with phantombot.bot (black grid, JetBrains Mono, green accent)
- `assets/img/` — product screenshots (`phantomops.png`, `phantomchat.png`, `phantombot.png`, 16:9, dark theme)
- `CNAME` — custom domain (the workflow also writes it into the deployed artifact)
- `.github/workflows/deploy-pages.yml` — the only deploy path; it publishes just the site files above

No build step. Edit the files and merge to `main`; the workflow deploys.

## Local preview

```bash
python3 -m http.server 60802
```
