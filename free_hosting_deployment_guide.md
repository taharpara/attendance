# Deploying Attendance Time Calculator (`index.html`) to Free Hosting

Because your web app is a single self-contained `index.html` file with client-side parsing and export, you can host it for free on Vercel or any static web host in minutes.

---

## Option 1: Vercel via GitHub (Recommended for Free Hosting + Auto-Updates)
1. Save your web app file in a project folder as **`index.html`**.
2. Push that folder to a **GitHub** repository (for example `attendance-time-calculator`).
3. Go to [vercel.com](https://vercel.com) and sign in with your GitHub account.
4. Click **Add New → Project**, select your repository, and click **Deploy** (no build command or framework preset is needed for static `index.html`).
5. Vercel will build and publish your app to a live `https://<project-name>.vercel.app` URL, and automatically redeploy whenever you push changes to GitHub.

---

## Option 2: Vercel CLI (Fastest Terminal Deploy)
1. Put `index.html` inside a new folder (for example `attendance-app`).
2. Open a terminal in that folder and run:
   ```bash
   npx vercel
   ```
3. Follow the prompts to log in and link/create a project.
4. Once finished, run:
   ```bash
   npx vercel --prod
   ```
5. You will get your live production `https://...vercel.app` URL right in the terminal.

---

## Option 3: Netlify Drop (No Account or CLI Needed)
1. Save your web app file on your computer as **`index.html`**.
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop) in your browser.
3. Drag and drop the folder containing `index.html` (or `index.html` itself) into the upload box.
4. Netlify immediately gives you a live `https://...netlify.app` URL you can share or bookmark.

---

## Option 4: Cloudflare Pages (Fast Global CDN + Free Tier)
1. Put `index.html` inside a new folder (for example `attendance-app`).
2. Sign in to the [Cloudflare Dashboard](https://dash.cloudflare.com/) and go to **Compute & AI → Workers & Pages** (or **Pages**).
3. Choose **Create** → **Pages** → **Upload assets**.
4. Name your project (e.g., `attendance-time-calculator`), upload your folder containing `index.html`, and click **Deploy**.
5. You will receive a live `https://attendance-time-calculator.pages.dev` URL.

---

## Quick Checklist Before Uploading
- Make sure the file is named **`index.html`** (lowercase `index.html`) so Vercel serves it automatically at `/`.
- Keep `index.html` as a single file—no build step or backend server is required.
- All uploaded `.xls`, `.xlsx`, and `.csv` files are processed locally inside the user's browser.