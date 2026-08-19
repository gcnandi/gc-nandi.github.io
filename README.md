# gcnandi.github.io

Personal academic website for **Prof. Gora Chand Nandi** — Senior-most Professor (HAG) and Head, Center of Intelligent Robotics, IIIT-Allahabad.

This is a plain static site (HTML/CSS, no build step), rebuilt from the content of the retired Google Sites page at `sites.google.com/iiita.ac.in/gcnandi`, so it can be self-hosted for free on GitHub Pages under your own account and edited by you going forward — no institutional login required.

## Pages

| File | Section |
|---|---|
| `index.html` | Home |
| `resume.html` | Resume |
| `research.html` | Research |
| `publications.html` | Publications |
| `study-materials.html` | Study materials |
| `fun-stuff.html` | Fun stuff |
| `contact.html` | Contact |

Shared styling lives in `assets/css/style.css`, and a small script in `assets/js/main.js` just fills in the copyright year.

## Publish it on GitHub Pages (username: `gc-nandi`)

You only need a browser for this — no command line required.

1. **Create the repository.**
   Go to [github.com/new](https://github.com/new) while signed in as `gc-nandi`.
   - Repository name: `gc-nandi.github.io` (using your *exact* username as the repo name is what makes GitHub Pages serve it at the root domain).
   - Set it to **Public**.
   - Do **not** initialize with a README (you already have one here).
   - Click **Create repository**.

2. **Upload the files.**
   On the new repository's page, click **uploading an existing file**, then drag in *everything inside this folder* (`index.html`, all the other `.html` files, `README.md`, and the whole `assets/` folder, keeping its structure). Commit directly to the `main` branch.

   *(If you'd rather use git from a terminal:)*
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/gc-nandi/gc-nandi.github.io.git
   git push -u origin main
   ```

3. **Turn on Pages.**
   In the repository, go to **Settings → Pages**. Under "Build and deployment", set **Source** to **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.

4. **Visit your site.**
   Within a minute or two it will be live at:
   `https://gc-nandi.github.io/`

## Making future edits

Every page is a self-contained HTML file with plain English text in it — open any `.html` file on GitHub (click the pencil "Edit" icon), change the text between the tags, and commit. No Google/IIIT login, and no risk of losing access again: it belongs to your own GitHub account.

## A few notes

- The homepage portrait currently hot-links the original photo from Google's `googleusercontent.com` hosting (the same image used on the old Google Sites page). It will keep working as long as that file stays public, but for long-term reliability it's worth downloading that photo and uploading it into `assets/img/` in this repo, then changing the `src` in `index.html` to `assets/img/your-file-name.jpg`.
- The Study Materials and Fun Stuff pages link out to Google Drive folders and Google Photos albums exactly as the original site did. Those permissions are controlled separately in Google Drive/Photos, not by this website.
- If you'd ever like a custom domain (e.g. `www.gcnandi.com`, which is already referenced on the Contact page), GitHub Pages supports that too, via **Settings → Pages → Custom domain** plus a DNS record with your domain registrar.
