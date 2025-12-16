# Portfolio — Deploy Guide

This repository is a static portfolio site (HTML/CSS/JS). This README explains easy ways to deploy it.

---

## Option A — GitHub Pages (recommended)
1. Create a GitHub repository and push your code:
   ```powershell
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin <YOUR_GITHUB_REPO_URL>
   git push -u origin main
   ```
2. The repository includes a GitHub Actions workflow (`.github/workflows/deploy.yml`) that will automatically deploy the repo root to the `gh-pages` branch whenever you push to `main`.
3. After the first successful run, enable Pages in the repository Settings → Pages (if necessary) and point it to the `gh-pages` branch. Your site will be available at `https://<your-username>.github.io/<repo-name>/`.

---

## Option B — Netlify
1. Sign in to Netlify and choose **New site from Git**.
2. Connect your GitHub repo and pick the repository.
3. Netlify will detect a static site; leave build settings blank and deploy the `main` branch.
4. Netlify provides an automatic deploy on push and a live URL.

## Option C — Vercel
1. Sign in to Vercel and import the repository.
2. Choose the default settings for a static site and deploy.
3. Vercel will give you a production URL and automatic deploys on push.

---

## Local testing
- Quick local server (via npm):
  ```powershell
  npx http-server -c-1 . -p 8080
  # open http://localhost:8080
  ```

## Notes
- The GitHub Actions workflow uses the repository's `GITHUB_TOKEN` so no extra secrets are required.
- If you'd like, I can also add a CNAME file (for a custom domain) or set up a tiny script for manual deploys.

If you want, I can push these files to a new GitHub repository and finish the first deployment for you — do you want to proceed and provide the repo name (or let me create one in your GitHub account)?"# portfolio" 
