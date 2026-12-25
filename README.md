# IM Consultancy — Premium static website starter

This is a static HTML/CSS/JavaScript site intended for your existing Cloudflare Pages + GitHub setup.

## Before publishing
1. Open `index.html`.
2. Replace `REPLACE_WITH_YOUR_EMAIL` with your real business email in the contact section and in `CONTACT_EMAIL` near the bottom.
3. Replace `REPLACE_WITH_COUNTRY_CODE_AND_NUMBER` in `WHATSAPP_NUMBER` with your WhatsApp number in international digits-only format (example format: 937XXXXXXXX).
4. Replace `Add your office location here` with your real office location, or remove that contact row.
5. Review all service and destination descriptions. Only claim services, countries, university partnerships, scholarships, or outcomes that your consultancy actually offers or can verify.
6. Test all links and the contact flow before announcing the site.

## Deploy to your existing Cloudflare Pages project
This project has no build step:
- Build command: leave blank
- Build output directory: `/` (repository root, if the Pages project expects a directory; otherwise use the root directory setting/default)
- Root directory: `/` or blank

If your current Cloudflare Pages project is already connected to this GitHub repository and deploys the root `index.html`, simply replace the repository's existing `index.html` with this one and commit to the production branch (likely `main`). Cloudflare Pages should build a new deployment automatically.

Do not change Namecheap nameservers, Cloudflare DNS records, or the custom domain configuration for this static-site update.

## Important about the enquiry form
The starter form opens the visitor's email application using `mailto:`. It does not save submissions on a server. Before collecting real student applications, connect a form backend/provider and publish an appropriate privacy notice. Do not ask visitors to submit passport scans or sensitive documents through this starter form.

## Images and fonts
The template uses externally hosted Unsplash image URLs and Google Fonts. Replace with licensed/owned images if preferred. The site remains static.
