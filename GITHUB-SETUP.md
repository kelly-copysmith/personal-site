# Deploy Your Site to GitHub Pages

Follow these steps in order. You'll need about 10–15 minutes.

---

## Step 0: Install Git (if you don't have it)

On Mac, open **Terminal** and run:

```bash
xcode-select --install
```

Click **Install** when the dialog appears. Wait for it to finish (a few minutes).

---

## Step 1: Create Your GitHub Account

1. Go to **https://github.com**
2. Click **Sign up**
3. Enter your email: **kelly@copysmith.ai**
4. Create a password (save it somewhere safe!)
5. Choose a username (e.g. `kellymunich` or `kelly-munich` — you’ll use this in your site URL)
6. Verify you're not a robot
7. Check your email and verify your address
8. Complete any onboarding steps GitHub suggests (you can skip most of them)

**Write down your username** — you’ll need it for the URL and commands below.

---

## Step 2: Create a New Repository on GitHub

1. After signing in, click the **+** in the top-right → **New repository**
2. **Repository name:** `personal-site` (or `kelly-munich` if you prefer)
3. **Description:** optional, e.g. "My Cursor learning site"
4. Choose **Public**
5. **Do NOT** check "Add a README" — your project already has files
6. Click **Create repository**

---

## Step 3: Push Your Site from Your Mac

Open **Terminal** (search for "Terminal" in Spotlight) and run these commands one at a time. Replace `YOUR_USERNAME` with your actual GitHub username from Step 1.

```bash
cd /Users/kelly/personal-site
git init
git add .
git commit -m "Initial commit: Kelly's Cursor learning site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/personal-site.git
git push -u origin main
```

When prompted:
- **Username:** your GitHub username
- **Password:** use a **Personal Access Token** (GitHub no longer accepts account passwords for git)

---

## Step 4: Create a Personal Access Token (for the password prompt)

1. On GitHub, click your profile picture (top-right) → **Settings**
2. Scroll down the left sidebar → **Developer settings**
3. Click **Personal access tokens** → **Tokens (classic)**
4. Click **Generate new token** → **Generate new token (classic)**
5. Name it something like "Cursor site deploy"
6. Expiration: 90 days (or "No expiration" if you prefer)
7. Check the **repo** scope
8. Click **Generate token**
9. **Copy the token immediately** — you won’t see it again
10. When Terminal asks for a password, paste this token (not your GitHub password)

---

## Step 5: Turn On GitHub Pages

1. In your repo on GitHub, go to **Settings** → **Pages** (left sidebar)
2. Under **Source**, choose **Deploy from a branch**
3. Under **Branch**, select **main** and **/ (root)**
4. Click **Save**

---

## Step 6: Get Your Live URL

After a minute or two, your site will be live at:

**https://YOUR_USERNAME.github.io/personal-site/**

(If you named the repo something else, use that instead of `personal-site`.)

---

## Updating Your Site Later

After you make changes in Cursor, run:

```bash
cd /Users/kelly/personal-site
git add .
git commit -m "Describe your changes"
git push
```

GitHub Pages will update within a couple of minutes.

---

## Need Help?

If anything fails, copy the error message and ask in Cursor — we can fix it step by step.
