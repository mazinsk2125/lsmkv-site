# lsmkv — showcase site

The landing page for **lsmkv**, an LSM-tree key–value storage engine written
from scratch in C++20. Engine repo: https://github.com/mazinsk2125/lsmkv

Plain HTML and CSS in a single file — no framework, no build step, no
dependencies. Deployed on Netlify, connected to this repo, so a `git push`
publishes automatically.

## Files

```
index.html    the entire site (styles and script are inline)
assets/       screenshots + the CLI demo GIF
netlify.toml  deploy settings (publish the root, no build command)
```

## Updating it

1. Edit `index.html`, or drop a replacement screenshot into `assets/`
   (keep the same filename and nothing else needs to change).
2. Commit and push:

   ```bash
   git add -A
   git commit -m "update benchmark numbers"
   git push
   ```

3. Netlify rebuilds automatically. The new version is live in ~30 seconds.

Watch progress under **Deploys** in the Netlify dashboard.

### Rolling back

If a change breaks something: Netlify → **Deploys** → pick the last good deploy
→ **Publish deploy**. It goes live immediately; no git revert needed.

### Screenshots

Take terminal screenshots with a bare prompt so no username, hostname, or file
path is visible:

```bash
PS1='$ '
clear
```

Then rename each file to the name the page expects — `build-1.png`,
`build-2.png`, `test-results.png`, `benchmarks.png`, `cli.png` — and drop it
into `assets/`. Files still carrying placeholder numeric names (`1111.png`) are
ignored by git on purpose.

## Running it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000     # http://localhost:8000
```
