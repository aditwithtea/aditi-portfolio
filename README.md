# Aditi Sharma — Personal Portfolio

A responsive, dark-modern personal portfolio built with plain HTML, CSS, and JavaScript.

## Project structure

```text
aditi-portfolio/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── README.md
```

## Run locally

1. Download and extract the project ZIP.
2. Open the `aditi-portfolio` folder in VS Code.
3. Open `index.html` in your browser.

Recommended: install the **Live Server** extension in VS Code, right-click `index.html`, and choose **Open with Live Server**. This gives you automatic browser refresh while editing.

No npm install, build step, or framework is required. Google Fonts are loaded online; the site still works with fallback fonts if you are offline.

## Customize

- Edit text, project details, and links in `index.html`.
- Change colors, spacing, and responsive styles in `css/style.css`.
- Change menu behavior and reveal animations in `js/script.js`.
- Replace the sample decorative project mockups with screenshots of your real projects when available.

## Deploy on Vercel

### Option A: GitHub + Vercel
1. Create a new GitHub repository, for example `aditi-portfolio`.
2. Upload the contents of this folder (keep `index.html`, `css`, and `js` at the repository root).
3. Sign in to Vercel and choose **Add New → Project**.
4. Import your GitHub repository.
5. Keep the framework preset as **Other**. No build command or output directory is needed.
6. Click **Deploy**. Vercel will provide a public URL.

### Option B: Vercel CLI
If you have Node.js and Vercel CLI installed, run this inside the project folder:

```bash
vercel
```

Follow the prompts, then use `vercel --prod` when you are ready to publish the production version.

## Before publishing

- Confirm that you want your phone number and email publicly visible.
- Add a profile photo if you want one; the current design intentionally uses a code-inspired visual instead.
- Check each project link and add missing live demos where available.
- Consider adding a downloadable PDF resume link after placing your resume PDF in this folder and linking it from the hero section.
