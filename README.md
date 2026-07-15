# TransitOps Portal

A standalone, responsive protocol-library web app. No build tools, framework, database, account, or API key are required.

## Run locally

Open `index.html` directly in a modern browser, or run a tiny local server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish free with GitHub Pages

1. Create a new public GitHub repository.
2. Upload `index.html` to the repository root and commit it.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. GitHub will display the public site address after deployment.

## Other free static hosts

- Netlify: drag the folder containing `index.html` into Netlify Drop.
- Cloudflare Pages: connect the GitHub repository; use no build command and set the output directory to `/`.

## Safety note

The included protocols are general examples. Replace or review them against applicable vehicle manuals, laws, training, and organizational policy before operational use.
