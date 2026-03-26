# Architecture Tuition Website Package

This is a simple static website package designed to be easy to upload to GitHub and easy to edit afterwards.

## Files in this folder

- `index.html` — the website content
- `style.css` — all visual styling
- `README.md` — this guide

## What to edit first

Open `index.html` and replace:

- `Your Brand Name`
- `hello@yourbrand.co.uk`
- `+44 (0)000 000 0000`
- the About paragraph
- any service wording you want to tweak

You can also replace the image URLs with your own images.

## Change colours

Open `style.css` and look at the `:root` block near the top.

To change the background colour of the whole site, edit `--page`.

## How to upload this to GitHub

### Option A: easiest browser method

1. Go to GitHub and sign in.
2. Click New repository.
3. Name it something like `architecture-tuition-site`.
4. Create the repository.
5. Click Add file → Upload files.
6. Drag in:
   - `index.html`
   - `style.css`
7. Commit the files.

### Option B: upload from your computer with Git

```bash
cd path/to/architecture_tuition_site_package
git init
git add .
git commit -m "Initial website upload"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

## How to make it live with GitHub Pages

1. Open your repository on GitHub.
2. Go to Settings.
3. Click Pages in the left menu.
4. Under Build and deployment, choose:
   - Source: Deploy from a branch
   - Branch: main
   - Folder: /root
5. Save.

GitHub will publish the site and give you a live URL.
