# IM Consultancy — Premium Website (Customized)

Customized for:
- Email: info@imeconsultancy.org
- WhatsApp: +93 740 016 987
- Office: Kabul, Afghanistan
- Study destinations: Türkiye, Germany, Finland
- Services: University Admission, Scholarship Guidance, Visa Guidance, International Partnerships, Student Consultation

## Deploy to your existing Cloudflare Pages project

1. Download and extract this ZIP.
2. Upload `index.html` to the root of your existing GitHub repository, replacing the old `index.html`.
3. Commit the change to the production branch (likely `main`).
4. In Cloudflare Dashboard → Workers & Pages → your project → Deployments, wait for the new deployment to finish.
5. Test https://imeconsultancy.org/ and the mobile layout.

This is a static HTML/CSS/JavaScript site with no build command. Keep the Cloudflare Pages output directory set to the repository root (typically `.`). Do not change Namecheap nameservers, DNS records, or the existing custom-domain configuration for this update.

## Enquiry form and privacy

The enquiry form currently opens the visitor's email application and prepares a message to info@imeconsultancy.org. It does not store or transmit student data to a database. Before collecting actual student applications, connect a form backend/provider and publish an appropriate privacy notice. Do not request passport scans or other sensitive documents through this starter form.

## Content and images

Review all wording before launch. Only advertise services, destinations, university partnerships, scholarship opportunities, or outcomes that IM Consultancy actually provides and can verify. The template uses externally hosted Unsplash images and Google Fonts; replace them with properly licensed or owned assets if desired.


## Brand identity update
- The supplied IM Consultancy Services logo is included at `assets/im-consultancy-logo.webp`.
- Website colors now follow the logo: navy blue `#0A1C30`, olive green `#526B3F` (lighter accent `#718A5B`), and white.
- The logo is used in the header and footer. Keep the `assets` folder alongside `index.html` when deploying.
