# Antigravity Memo Site

This repository contains a static site serving as my personal memo and tips for using the Antigravity AI coding agent.

## How to run locally

This project does not require any build tools. You can run it using any simple static file server.

If you have Node.js installed, use `serve` via `npx`:

```bash
npx serve .
```

Alternatively, with Python 3:

```bash
python -m http.server 8000
```

Then, open your browser and navigate to `http://localhost:3000` (or `http://localhost:8000`).

## Deployment to GitHub Pages

Since this is a static site (HTML/CSS/JS), it can be easily hosted on GitHub Pages:

1. Push this repository to GitHub.
2. Go to your repository settings on GitHub.
3. Navigate to the **Pages** section.
4. Set the source branch to `main`.
5. Save the settings. Your site will be published at `https://[your-username].github.io/how-to-antigravity/` shortly.
