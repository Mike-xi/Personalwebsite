# Personal Website

Xia Xi's personal portfolio website — a Ship & Ocean Engineering student passionate about Python, Linux, and Applied Math.

## 🚀 Live Site

Deployed via GitHub Pages: `https://mike-xi.github.io/Personalwebsite/`

## 🛠️ Local Development

### Prerequisites

- [Node.js](https://nodejs.org/) (v14 or later) — only needed for the local dev server

### Run Locally

```bash
# Install http-server (one-time)
npm install -g http-server

# Start local server (opens browser automatically on port 8080)
npm start
```

Or without installing anything globally:

```bash
npx http-server . -p 8080 -o
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.

## 📦 Deployment

This site is automatically deployed to **GitHub Pages** on every push to the `main` branch via the GitHub Actions workflow defined in `.github/workflows/deploy.yml`.

To enable GitHub Pages for the first time:
1. Go to **Settings → Pages** in the repository
2. Under **Source**, select **GitHub Actions**
3. Push a commit to `main` — the workflow will deploy the site automatically

## 📁 Project Structure

```
Personalwebsite/
├── index.html          # Main homepage
├── contact.html        # Contact page
├── style.css           # Custom styles
├── assets/
│   ├── css/            # Bootstrap & plugin CSS
│   ├── images/         # All images
│   └── js/             # JavaScript files
└── venobox/            # Lightbox plugin
```
