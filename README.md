# Haire website

Static site, no build step. Pages: `/` (index.html), `/about`, `/privacy`, `/terms`. Shared styles in `styles.css` and shared behaviour in `app.js`.

Deploy on Vercel:

1. Push this folder to a Git repo and import it at vercel.com/new (Framework preset: Other), or run `npx vercel --prod` inside this folder.
2. Leave build command and output directory empty.
3. Add your domain in Project Settings, then Domains.

## Before you go live

- Replace the placeholder domain `https://haire.com` with your real one in `index.html`, `about.html`, `privacy.html`, `terms.html`, `robots.txt` and `sitemap.xml`
  (macOS/Linux: `sed -i 's#https://haire.com#https://YOURDOMAIN#g' *.html robots.txt sitemap.xml`).
- Set your WhatsApp number: in `app.js` find `var WA="";` and enter digits only with country code, e.g. `var WA="2348012345678";`.
- Set the app subdomain: in `app.js` find `var APP="";` and enter e.g. `https://app.YOURDOMAIN` (this shows Sign in on desktop).
- Add LinkedIn and YouTube links in the "Connect with us" menu group and the footer once the pages exist.
- Have a lawyer review the Privacy and Terms drafts.
- Have native speakers review the Hausa, Igbo and Yoruba text.
