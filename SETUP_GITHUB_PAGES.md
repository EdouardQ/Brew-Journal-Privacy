# Deploy the Privacy Policy to GitHub Pages

This gives you a public URL like `https://edouardq.github.io/brew-journal-site/`
that you paste into the Play Console. Takes about 5 minutes.

---

## Step 1 — Create a new GitHub repository

1. Go to **github.com → "+" → New repository**
2. Name it: `brew-journal-site` (or anything you like)
3. Set visibility to **Public** *(GitHub Pages works on public repos for free; with GitHub Pro it also works on private — but Play Console needs a public URL, so keep it public)*
4. Do **not** initialize with a README (you'll push the file yourself)
5. Click **Create repository**

---

## Step 2 — Push the privacy policy file

Open a terminal in the `store_assets/github_pages/` folder:

```bash
cd /home/edouard/Documents/dev/AndroidStudioProjects/BrewJournal/store_assets/github_pages

git init
git add index.html
git commit -m "Add privacy policy page"
git branch -M main
git remote add origin https://github.com/edouardq/brew-journal-site.git
git push -u origin main
```

> Replace `edouardq` with your actual GitHub username if different.

---

## Step 3 — Enable GitHub Pages

1. In your new repo, go to **Settings → Pages** (left sidebar)
2. Under **Source**, select **Deploy from a branch**
3. Branch: `main` / Folder: `/ (root)`
4. Click **Save**

GitHub will show a banner:
> *"Your site is live at https://edouardq.github.io/brew-journal-site/"*

It usually goes live within **1–2 minutes**.

---

## Step 4 — Verify the page

Open the URL in your browser:
```
https://edouardq.github.io/brew-journal-site/
```

You should see the branded Brew Journal privacy policy page.

---

## Step 5 — Paste the URL into Play Console

1. Go to [Google Play Console](https://play.google.com/console)
2. Select your app → **Policy → App content**
3. Find **Privacy policy**
4. Paste: `https://edouardq.github.io/brew-journal-site/`
5. Save

---

## Customisation

Before pushing, open `index.html` and update:

| Placeholder | What to change |
|-------------|----------------|
| `contact@brewjournal.app` | Your real contact email |
| `https://github.com/edouardq/brew-journal` | Your actual app repo URL (or remove the line) |
| Effective date | Update if you change the policy later |

---

## Updating the policy later

Just edit `index.html`, commit, and push:

```bash
git add index.html
git commit -m "Update privacy policy"
git push
```

GitHub Pages redeploys automatically within ~1 minute.
