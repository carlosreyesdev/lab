# lab.carlosreyes.me

Static hosting repository for standalone web experiments published under **`https://lab.carlosreyes.me/<slug>/`**.

The root URL (`https://lab.carlosreyes.me/`) redirects to [`carlosreyes.me/things/#lab`](https://carlosreyes.me/things/#lab).

## How It Works

This repository uses two branches with clear responsibilities:

- **`main`**: documentation (`README.md`, `AGENTS.md`), root static files (`root/index.html`, `root/404.html`, `root/.nojekyll`), and the workflow that syncs only those root files into `gh-pages`.
- **`gh-pages`**: published directly by GitHub Pages at `lab.carlosreyes.me`. It contains:
  - Protected root files: `CNAME`, `.nojekyll`, `index.html`, `404.html`.
  - One top-level directory per experiment (`/<slug>/`), owned and updated exclusively by that experiment's own GitHub Actions workflow.

Each experiment lives in its own repository, builds its static bundle with base path `/<slug>/`, and pushes **only** its `<slug>/` directory to the `gh-pages` branch of `carlosreyesdev/lab` using a dedicated per-repo SSH Deploy Key.

## Published Experiments

| Slug | URL | Source Repository |
| --- | --- | --- |
| `islr` | [`lab.carlosreyes.me/islr/`](https://lab.carlosreyes.me/islr/) | [`carlosreyesdev/islr`](https://github.com/carlosreyesdev/islr) |

## Onboarding a New Experiment

> If you are using an AI coding agent to onboard a repository, point it to [`AGENTS.md`](AGENTS.md) for the exact step-by-step contract.

### 1. Choose a slug

Pick a lowercase, URL-safe directory name (regex: `^[a-z0-9]+(?:-[a-z0-9]+)*$`) that does not collide with an existing experiment or protected root filenames.

The experiment will be served at:

```text
https://lab.carlosreyes.me/<slug>/
```

### 2. Configure the experiment app for subpath hosting

- **Base path**: configure your bundler for `/<slug>/` (e.g., Vite `base: process.env.VITE_BASE_PATH ?? '/'` with `VITE_BASE_PATH=/<slug>/`, Astro `base: '/<slug>'`, etc.).
- **Public assets**: load files from `public/` using the base URL (e.g., `import.meta.env.BASE_URL` / `%BASE_URL%` in Vite), never root-relative `/foo.json`.
- **Metadata**: point `<link rel="canonical">`, `og:url`, and `package.json#homepage` to `https://lab.carlosreyes.me/<slug>/`.
- **`localStorage` / cookies**: all experiments under `lab.carlosreyes.me` share the same browser origin. Always namespace storage keys with your slug (e.g. `<slug>-state`).
- **Routing**: prefer single-view or hash routing (`#...`). GitHub Pages only supports a single root `404.html`, so History API subpaths need care.

### 3. Provision a per-repo SSH Deploy Key

Each experiment repository gets its own SSH Deploy Key (no expiration, least-privilege, revocable independently):

```bash
SLUG="<slug>"
SOURCE_REPO="carlosreyesdev/<repo>"
TMP_KEY="/tmp/lab-deploy-${SLUG}"

ssh-keygen -t ed25519 -N "" -C "deploy-${SLUG}-to-lab" -f "${TMP_KEY}"
gh repo deploy-key add "${TMP_KEY}.pub" --repo carlosreyesdev/lab --title "deploy-${SLUG}" --allow-write
gh secret set LAB_DEPLOY_KEY --repo "${SOURCE_REPO}" < "${TMP_KEY}"
rm -f "${TMP_KEY}" "${TMP_KEY}.pub"
```

### 4. Add the deploy job in the experiment repository

In `.github/workflows/deploy.yml` of the experiment repo:

```yaml
name: Deploy to lab.carlosreyes.me

on:
  push:
    branches: ['main']
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: deploy-lab-<slug>
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      # ... install, lint, typecheck, test ...

      - name: Build static site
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
          cp -r dist/. lab-pages/<slug>/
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

### 5. Update the index

- Add the new experiment to the **Published Experiments** table in this `README.md`.
- Optionally add it to [`carlosreyes.me/things/#lab`](https://carlosreyes.me/things/#lab) in `carlosreyesdev/hub`.

## Removing an Experiment

1. Remove or disable the deploy workflow in the source repository.
2. Revoke its Deploy Key in `carlosreyesdev/lab` (**Settings → Deploy keys**) and delete the `LAB_DEPLOY_KEY` secret in the source repository.
3. Delete the `<slug>/` directory from the `gh-pages` branch of `carlosreyesdev/lab`.
4. Remove the row from the **Published Experiments** table in this `README.md`.

## License

[MIT](LICENSE)
