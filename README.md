# Gear Inventory Tracker — GitHub Pages Setup Guide

A standalone web app to track your SanMar gear inventory, log sales, and sync data to GitHub.

---

## File Structure

```
gear-tracker/
├── index.html          ← The entire web app (one file)
└── data/
    └── inventory.json  ← Your inventory data (pre-populated)
```

---

## Step 1 — Create a GitHub Repository

1. Go to [github.com](https://github.com) and sign in (or create a free account)
2. Click the **+** icon in the top-right → **New repository**
3. Name it something like `gear-tracker`
4. Set visibility to **Public** (required for free GitHub Pages)
5. Click **Create repository**

---

## Step 2 — Upload Your Files

### Option A — GitHub Website (easiest)

1. On your new repo page, click **Add file → Upload files**
2. Drag and drop `index.html` into the upload area
3. Click **Commit changes**
4. Click **Add file → Upload files** again
5. Navigate into the `data/` folder by typing `data/` before the filename
   - In the "Name your file..." box at the top, type: `data/inventory.json`
   - Paste the contents of `inventory.json` into the editor
6. Click **Commit changes**

### Option B — GitHub Desktop (recommended for ongoing use)

1. Download [GitHub Desktop](https://desktop.github.com)
2. Clone your new repository to your computer
3. Copy the `gear-tracker/` folder contents into the cloned folder
4. Commit and push via GitHub Desktop

---

## Step 3 — Enable GitHub Pages

1. In your repository, click **Settings** (top tab)
2. Scroll down to **Pages** in the left sidebar
3. Under **Source**, select **Deploy from a branch**
4. Choose branch: **main**, folder: **/ (root)**
5. Click **Save**
6. Wait 1–2 minutes, then your app will be live at:
   ```
   https://YOUR-USERNAME.github.io/gear-tracker/
   ```

---

## Step 4 — Create a Personal Access Token (for saving inventory)

The app reads your inventory from `data/inventory.json` automatically. To **save changes** back to GitHub, you need a token.

1. Go to [github.com/settings/tokens](https://github.com/settings/tokens)
2. Click **Generate new token → Generate new token (classic)**
3. Give it a name like `gear-tracker`
4. Set **Expiration** to **No expiration** (or 1 year)
5. Check the **`repo`** scope (this gives read/write to your repos)
6. Click **Generate token**
7. **Copy the token immediately** — you won't see it again!

### Add the token to the app

1. Open your app in the browser
2. Click the **Settings** tab
3. Fill in:
   - **GitHub Owner**: your GitHub username (e.g., `zigorien`)
   - **GitHub Repo**: `gear-tracker`
   - **GitHub Token**: paste your token here
   - **File Path**: `data/inventory.json`
4. Click **Save Settings**

Now the **Save to GitHub** button in the Settings tab will sync your inventory.

---

## Step 5 — Enable Browser Notifications

1. Open the **Settings** tab in the app
2. Click **Enable Notifications**
3. Allow notifications when your browser asks
4. Set your **Low Stock Threshold** (default: 5 units)

You'll get a notification whenever any item hits zero or falls below the threshold.

---

## Using Squarespace Order Import

When you have online sales through Squarespace:

1. In Squarespace, go to **Orders → Export Orders** (CSV)
2. In the app, click the **Import** tab
3. Drag and drop the exported CSV file
4. The app will match orders to your inventory by SKU

**Important**: For matching to work, the SKU in Squarespace must match the style code in your inventory (e.g., `PC78H`, `J719`). Set your Squarespace product SKUs to match SanMar style codes when you create products.

---

## Day-to-Day Workflow

### When you make a SanMar order
1. Open the app → **Inventory** tab
2. Find each style and click **Edit**
3. Update the quantity and cost per item
4. Click **Save to GitHub** in Settings when done

### When you make an in-person sale
1. Go to the **Sales** tab
2. Fill in style, color, size, quantity, sale price, and channel
3. Click **Log Sale** — inventory updates automatically

### When you get a Squarespace order
1. Export the order CSV from Squarespace
2. Go to **Import** tab → drag in the CSV
3. Review the matches and confirm

---

## Troubleshooting

**App shows old inventory after updating JSON on GitHub**
→ GitHub Pages can cache for a few minutes. Wait 2–3 minutes and hard-refresh (Cmd+Shift+R / Ctrl+Shift+R).

**"Save to GitHub" fails**
→ Check that your token has the `repo` scope and hasn't expired. Re-paste it in Settings.

**Notifications not showing**
→ Make sure you clicked "Allow" when the browser prompted. Check your browser's notification settings if you accidentally clicked "Block".

**Item not found during Squarespace import**
→ Check that the SKU in Squarespace matches the style code exactly (case-sensitive). Extended sizes may need their own SKU entry.
