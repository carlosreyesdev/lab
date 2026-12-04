# AGENTS.md — Deploying Experiments to `lab.carlosreyes.me`

This document defines the exact contract for onboarding, updating, or removing an experiment hosted on **`https://lab.carlosreyes.me/<slug>/`** via `carlosreyesdev/lab`.

## Architecture Summary

- **Host repository:** `carlosreyesdev/lab`
- **GitHub Pages source:** branch `gh-pages`, root directory `/`
- **Custom domain:** `lab.carlosreyes.me` (stored in `gh-pages:CNAME`)
- **Root URL behavior:** `https://lab.carlosreyes.me/` redirects to `https://carlosreyes.me/things/#lab`
- **Experiment URL:** `https://lab.carlosreyes.me/<slug>/`
- **Branch separation:**
  - `main` owns docs (`README.md`, `AGENTS.md`) and root files (`root/index.html`, `root/404.html`, `root/.nojekyll`). Pushing changes under `root/**` on `main` triggers `.github/workflows/deploy-root.yml`, which copies only those root files to `gh-pages`.
  - `gh-pages` is the published artifact branch. Each `<slug>/` folder is owned strictly by its source repository.

## Invariants (Never Violate)

1. **Never touch protected root files on `gh-pages`:**
   - `CNAME` (deleting or overwriting this breaks the `lab.carlosreyes.me` custom domain)
   - `.nojekyll`
   - `index.html`
   - `404.html`
2. **Never touch another experiment's directory.** Always scope deletions and staging strictly to your slug:
   - `rm -rf lab-pages/<slug>`
   - `git add -A -- <slug>`
   - Never run `git add .` or `git add -A` without `-- <slug>`.
3. **Never commit source code or `node_modules` to `gh-pages`.** Only static build output goes into `<slug>/`.
4. **Slug naming:** must match `^[a-z0-9]+(?:-[a-z0-9]+)*$` and must not collide with an existing directory on `gh-pages`.
5. **Origin-shared storage:** all experiments on `lab.carlosreyes.me` share the same `localStorage`, `IndexedDB`, and cookie origin. Always prefix keys with `<slug>-` (or `<slug>:`).
6. **Concurrent push safety:** always push to `gh-pages` with a rebase-and-retry loop so simultaneous deploys from different experiment repos do not fail.

## Checklist: Onboarding a New Experiment Repo

Follow these steps in order when configuring a repository `carlosreyesdev/<repo>` to deploy to `https://lab.carlosreyes.me/<slug>/`:

### Step 1 — Verify the slug is unused

```bash
gh api repos/carlosreyesdev/lab/contents?ref=gh-pages --jq '.[].name'
```

Confirm `<slug>` is not already present.

### Step 2 — Configure subpath hosting in the source repo

Verify all of the following in the experiment repository:

1. **Bundler base path** is set to `/<slug>/` for production builds:
   - **Vite:** `base: process.env.VITE_BASE_PATH ?? '/'` and pass `VITE_BASE_PATH: /<slug>/` in CI.
   - **Astro:** `base: process.env.BASE_PATH || '/'` and pass `BASE_PATH: /<slug>/` in CI.
   - **Plain static HTML:** ensure all asset links use relative paths (`./...`) or `/<slug>/...`.
2. **Static asset fetches / links** (JSON snapshots, favicons, manifests, workers) use the configured base path (e.g. `import.meta.env.BASE_URL` / `%BASE_URL%` in Vite), **not** hardcoded root paths like `/data.json`.
3. **Client-side routing:** prefer single-view or hash routing (`#...`). Avoid History API subpaths unless you handle static prerendering, because GitHub Pages only serves one global `404.html` at the domain root.
4. **Metadata & docs:**
   - `<link rel="canonical" href="https://lab.carlosreyes.me/<slug>/" />`
   - `<meta property="og:url" content="https://lab.carlosreyes.me/<slug>/" />`
   - `package.json` `"homepage": "https://lab.carlosreyes.me/<slug>/"`
   - Update `README.md` live URL if present.
5. **Browser storage keys:** verify `localStorage` / `sessionStorage` / `IndexedDB` names are prefixed with `<slug>` so they cannot collide with other experiments on `lab.carlosreyes.me`.
6. **GitHub Pages on the source repo:** if the source repo previously had GitHub Pages enabled with its own custom domain, remove or disable it after migration so there is a single canonical deployment.

### Step 3 — Provision a dedicated SSH Deploy Key

Use an ed25519 SSH Deploy Key per experiment repository (never expires, isolated permissions). Run:

```bash
SLUG="<slug>"
SOURCE_REPO="carlosreyesdev/<repo>"
TMP_KEY="$(mktemp -u /tmp/lab-deploy-${SLUG}-XXXXXX)"

ssh-keygen -t ed25519 -N "" -C "deploy-${SLUG}-to-lab" -f "${TMP_KEY}"
gh repo deploy-key add "${TMP_KEY}.pub" \
  --repo carlosreyesdev/lab \
  --title "deploy-${SLUG}" \
  --allow-write
gh secret set LAB_DEPLOY_KEY \
  --repo "${SOURCE_REPO}" < "${TMP_KEY}"
rm -f "${TMP_KEY}" "${TMP_KEY}.pub"
```

Verify the key and secret exist, and confirm neither temporary file remains on disk.

### Step 4 — Create or update `.github/workflows/deploy.yml` in the source repo

Required properties of the deploy workflow:

- `permissions: contents: read` (no `pages: write` or `id-token: write` needed in the source repo)
- `concurrency: { group: deploy-lab-<slug>, cancel-in-progress: false }`
- Build with base path `/<slug>/`
- Checkout `carlosreyesdev/lab` at `ref: gh-pages` using `ssh-key: ${{ secrets.LAB_DEPLOY_KEY }}` into a clean directory (e.g. `path: lab-pages`)
- Replace **only** `lab-pages/<slug>` with the built output directory
- Stage **only** `<slug>` with `git add -A -- <slug>`
- Commit only if `git diff --cached` is non-empty
- Push with rebase retry loop (3 attempts)

Reference job snippet (adapt install/check/build commands and `<dist-dir>` to the source repo):

```yaml
      - name: Build static app
        env:
          VITE_BASE_PATH: /<slug>/
        run: pnpm run build

      - name: Checkout lab gh-pages
        uses: actions/checkout@v7
        with:
          repository: carlosreyesdev/lab
          ref: gh-pages
          ssh-key: ${{ secrets.LAB_DEPLOY_KEY }}
          path: lab-pages

      - name: Publish to lab.carlosreyes.me/<slug>/
        run: |
          rm -rf lab-pages/<slug>
          mkdir -p lab-pages/<slug>
          cp -r <dist-dir>/. lab-pages/<slug>/
          cd lab-pages
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add -A -- <slug>
          if git diff --cached --quiet; then
            echo "No changes to publish."
            exit 0
          fi
          git commit -m "deploy(<slug>): ${GITHUB_SHA::7}"
          for attempt in 1 2 3; do
            if git push origin gh-pages; then
              exit 0
            fi
            git pull --rebase origin gh-pages
          done
          exit 1
```

### Step 5 — Register the experiment & verify

1. Add the new experiment row to the **Published Experiments** table in `carlosreyesdev/lab` (`README.md` on `main`).
2. Push the source repo to `main` and watch the Actions run:
   ```bash
   gh run list --repo carlosreyesdev/<repo> --workflow deploy.yml --limit 3
   gh run watch <run-id> --repo carlosreyesdev/<repo>
   ```
3. Verify `gh-pages` contents on `carlosreyesdev/lab`:
   - `CNAME`, `.nojekyll`, `index.html`, `404.html` are intact.
   - `<slug>/index.html` exists and asset URLs start with `/<slug>/`.
4. Verify live HTTP response:
   - `https://lab.carlosreyes.me/<slug>/` returns HTTP 200 with no broken asset requests (404s).

## Checklist: Removing an Experiment

1. Remove/disable `.github/workflows/deploy.yml` in the source repo.
2. Delete the `LAB_DEPLOY_KEY` secret in the source repo:
   ```bash
   gh secret delete LAB_DEPLOY_KEY --repo carlosreyesdev/<repo>
   ```
3. Delete the corresponding deploy key (`deploy-<slug>`) from `carlosreyesdev/lab`:
   ```bash
   gh repo deploy-key list --repo carlosreyesdev/lab
   gh repo deploy-key delete <key-id> --repo carlosreyesdev/lab
   ```
4. Remove `<slug>/` from `gh-pages` in `carlosreyesdev/lab` (without touching any other path).
5. Remove the row from `README.md` on `main`.
