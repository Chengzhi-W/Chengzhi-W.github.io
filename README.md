# Chengzhi Wang — Academic Homepage

Clean, zero-dependency single-page academic homepage styled after [AcademicPages / Feng Chen](https://chenfeng1271.github.io/), featuring:
- Fixed minimal masthead with Light / Dark theme toggle
- Sticky left author sidebar with circular avatar, bio, and quick links
- Signature purple-gradient venue pills for Preprints & Selected Publications
- Responsive desktop & mobile layout

## Deploy to GitHub Pages (`https://chengzhi-w.github.io/`)

1. Create a public repository on GitHub named **`Chengzhi-W.github.io`**.
2. Push all files inside this `homepage/` directory to the `main` branch:
   ```bash
   cd homepage
   git init
   git add .
   git commit -m "Initial academic homepage"
   git branch -M main
   git remote add origin https://github.com/Chengzhi-W/Chengzhi-W.github.io.git
   git push -u origin main
   ```
3. In GitHub repo **Settings → Pages**, set Source to `Deploy from a branch` (`main` / `/ (root)`). Your site will be live within ~1 minute at `https://chengzhi-w.github.io/`.

## Customize Avatar
Replace `assets/avatar.svg` (or place `assets/avatar.jpg` and update `<img src="assets/avatar.jpg">` in `index.html`) with your own portrait or line-art illustration.
