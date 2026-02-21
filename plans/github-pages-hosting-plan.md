# GitHub Pages Hosting Plan for YogaHub

## Overview
This plan outlines the steps to host the YogaHub landing page on GitHub Pages.

## Current Project Structure
```
digitalclay/
├── index.html          # Main HTML file
├── styles.css          # Stylesheet
├── images/
│   └── yogahub-logo.jpg
├── plans/              # Documentation (not needed for hosting)
└── .kilocode/          # IDE settings (not needed for hosting)
```

## Prerequisites
- [x] GitHub repository exists: `https://github.com/ckashby/digitalclay`
- [x] Code is already pushed to `main` branch
- [x] Project has `index.html` in root directory (required for GitHub Pages)

## Hosting Options

### Option A: Root Directory Hosting (Recommended)
Serve from the root of the `main` branch.

**Pros:**
- Simplest setup
- No file restructuring needed
- URL will be: `https://ckashby.github.io/digitalclay/`

**Cons:**
- Documentation files (`plans/`, `MEMORY.md`, `progress.md`) will be publicly accessible

### Option B: Docs Directory Hosting
Move website files to a `docs/` directory.

**Pros:**
- Cleaner separation of website and project files
- Documentation stays private/not published

**Cons:**
- Requires restructuring files
- Need to update CSS image paths

---

## Implementation Plan: Option A (Recommended)

### Step 1: Enable GitHub Pages
1. Navigate to repository Settings on GitHub
2. Click "Pages" in the left sidebar
3. Under "Source", select:
   - Branch: `main`
   - Folder: `/ (root)`
4. Click "Save"

### Step 2: Verify Deployment
1. Wait 1-2 minutes for deployment
2. Visit `https://ckashby.github.io/digitalclay/`
3. Verify all assets load correctly:
   - [ ] HTML renders
   - [ ] CSS styles applied
   - [ ] Logo image displays
   - [ ] SVG icons display

### Step 3: Update Repository Description (Optional)
Add the live URL to the repository description and website field.

---

## Implementation Plan: Option B (Alternative)

### Step 1: Restructure Files
Move website files to `docs/` directory:
```
digitalclay/
├── docs/
│   ├── index.html
│   ├── styles.css
│   └── images/
│       └── yogahub-logo.jpg
├── plans/
└── .kilocode/
```

### Step 2: Update File Paths
In `docs/index.html`, update CSS link:
```html
<link rel="stylesheet" href="styles.css">
```

In `docs/styles.css`, update image path:
```css
.hero-logo {
    ...
    background-image: url('images/yogahub-logo.jpg');
}
```

### Step 3: Enable GitHub Pages
1. Navigate to Settings > Pages
2. Select:
   - Branch: `main`
   - Folder: `/docs`
3. Click "Save"

---

## Custom Domain (Optional Future Step)

To use a custom domain like `yogahub.com`:

1. Purchase domain from registrar (Namecheap, Google Domains, etc.)
2. Add CNAME file to repository root:
   ```
   yogahub.com
   ```
3. Configure DNS:
   - Add CNAME record pointing to `ckashby.github.io`
   - Or use A records for apex domain
4. Enable "Enforce HTTPS" in GitHub Pages settings

---

## Deployment Checklist

- [ ] Enable GitHub Pages in repository settings
- [ ] Select correct branch and folder
- [ ] Wait for deployment to complete
- [ ] Test live URL
- [ ] Verify all images load
- [ ] Verify CSS styles apply
- [ ] Test responsive design on mobile
- [ ] Test all navigation links
- [ ] Add live URL to repository description

---

## Notes

- GitHub Pages deployments typically take 1-2 minutes
- Changes pushed to `main` branch automatically deploy
- GitHub Pages supports custom 404 pages (add `404.html`)
- No build process needed for static HTML/CSS sites
