Deploy this project to GitHub and publish it live on GitHub Pages. Follow every step below in order.

## Prerequisites check

Run these checks before doing anything else:
- Check if `git` is available: `git --version`
- Check if `gh` (GitHub CLI) is available: `gh --version`
- Check if the user is authenticated with GitHub: `gh auth status`

If `gh` is not installed, stop and tell the user to install it from https://cli.github.com and run `gh auth login`. Do not proceed without it.

If the user is not authenticated, run `gh auth login` and wait for them to complete it.

## Step 1 — Gather repo name

Ask the user: "What do you want to name your GitHub repository?" (suggest `treasure-game` as a default). Use their answer as `$REPO_NAME` throughout the rest of this command.

## Step 2 — Initialize git (if needed)

Check whether this directory already has a git repo:
```bash
git rev-parse --is-inside-work-tree 2>/dev/null
```

If it does NOT have a git repo:
```bash
git init
git add .
git commit -m "Initial commit"
```

If it already has a git repo, check for uncommitted changes and commit them:
```bash
git status --short
```
If there are changes, stage and commit them:
```bash
git add .
git commit -m "Pre-deploy commit"
```

## Step 3 — Update vite.config.ts for GitHub Pages

GitHub Pages serves the app from `https://<username>.github.io/$REPO_NAME/`, so Vite needs a `base` path.

Edit `vite.config.ts` and add `base: '/$REPO_NAME/',` inside `defineConfig({ ... })` at the top level (alongside `plugins`, `resolve`, `build`, `server`). 

Example result:
```ts
export default defineConfig({
  base: '/treasure-game/',   // ← add this line
  plugins: [react()],
  ...
})
```

After editing, commit the change:
```bash
git add vite.config.ts
git commit -m "Set base path for GitHub Pages"
```

## Step 4 — Build the project

```bash
npm run build
```

If the build fails, show the error and stop. Do not continue with a broken build.

## Step 5 — Create the GitHub repository

```bash
gh repo create $REPO_NAME --public --source=. --remote=origin --push
```

This creates the repo, sets `origin`, and pushes the main branch in one command.

If the repo already exists (error says "already exists"), instead just add the remote and push:
```bash
git remote add origin https://github.com/$(gh api user --jq .login)/$REPO_NAME.git
git push -u origin main
```

## Step 6 — Deploy build output to GitHub Pages

Install the `gh-pages` package as a dev dependency if it is not already present:
```bash
npm install --save-dev gh-pages
```

Then deploy the `build/` directory to the `gh-pages` branch:
```bash
npx gh-pages -d build
```

## Step 7 — Enable GitHub Pages on the gh-pages branch

```bash
gh api repos/$(gh api user --jq .login)/$REPO_NAME/pages \
  --method POST \
  --field source[branch]=gh-pages \
  --field source[path]=/
```

If it says Pages is already enabled, that is fine — skip this step.

## Step 8 — Report the live URL

Get the GitHub username:
```bash
gh api user --jq .login
```

The live URL will be:
```
https://<username>.github.io/$REPO_NAME/
```

Tell the user:
- The GitHub repository URL: `https://github.com/<username>/$REPO_NAME`
- The live site URL: `https://<username>.github.io/$REPO_NAME/`
- Note that GitHub Pages can take **1–3 minutes** to go live after the first deploy. They can check the Pages status under: Settings → Pages in the repo.
