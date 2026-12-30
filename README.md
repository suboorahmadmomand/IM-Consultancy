# IM Consultancy Education Portal — Türkiye-first starter

This is the first implementation package for `imeconsultancy.org`, based on the existing IM Consultancy brand package.

## Included
- Responsive trilingual (English / Pashto / Dari) public directory interface.
- Türkiye-first university directory prototype with search and city/type filters.
- Official university links for six initial sample records.
- Official national resources: Study in Türkiye, YÖK Atlas and Türkiye Scholarships.
- Student enquiry form demonstration that prepares an email to `info@imeconsultancy.org`.
- `schema.sql`: initial Cloudflare D1 relational schema for countries, universities, programmes, scholarships, enquiries, admin users and media.
- `data/universities-tr.json`: seed records for the initial six universities.
- Existing IM Consultancy logo asset.

## Important implementation status
This package is a **frontend prototype plus database schema/seed starter**, not a live production backend. The enquiry form currently opens the visitor's email application; it does not save enquiries. No `/admin` login is enabled yet. Do not collect real student applications or sensitive documents until the Worker API, D1 database, R2 storage, secure administrator authentication, spam protection and privacy controls have been configured and tested.

The six universities are a small starter sample, not a complete Turkish university catalogue. The directory should be expanded using the official Council of Higher Education / Study in Türkiye resources and each institution's own website. Programme names, fees, deadlines and admission criteria must be verified individually and stored with source URLs and verification dates. `partner_status` remains `unconfirmed` and `admissions_support` remains `not_assessed` until IM Consultancy confirms these details.

## Local preview
Open `index.html` in a modern browser. Internet access is required for the remote fonts and hero image. The logo is stored locally at `assets/im-consultancy-logo.webp`.

## Cloudflare deployment outline
1. Upload the contents of this folder to the existing GitHub repository's production branch.
2. Confirm Cloudflare Pages is connected to that repository and deploys the intended branch.
3. Create a Cloudflare D1 database and apply `schema.sql` using Wrangler or the Cloudflare dashboard.
4. Create a Worker/Pages Functions API for public directory reads and validated enquiry submissions.
5. Configure R2 for media uploads.
6. Implement administrator authentication using a strong password hash, secure session cookies, CSRF protection, rate limiting and audit logging. Store secrets as Cloudflare secrets, never in frontend code.
7. Replace the demonstration mailto form with the API endpoint and test the full submission workflow.

## Planned routes
- `/` public portal
- `/universities` directory (future route)
- `/universities/:slug` profile (future route)
- `/programmes` catalogue (future route)
- `/partners` confirmed partners (future route)
- `/admin` administrator dashboard (not yet enabled)

## Brand and contact
- Email: info@imeconsultancy.org
- WhatsApp: +93 740 016 987
- Office: Kabul, Afghanistan
- Brand palette: navy `#0A1C30`, olive `#526B3F`, olive-light `#718A5B`, white.


## Germany destination (Version 2)

- `germany.html` is the new trilingual Germany destination page.
- `data/universities-de.json` contains the curated starter directory (16 institutions), official institution links, source fields and a last-verified date.
- `index.html` remains the Türkiye page; both destination pages now link to each other.
- Germany resources include DAAD Study Guide Germany, Hochschulkompass and DAAD scholarship information.
- The directory is a curated starter sample, not a complete national catalogue. Use the official resources to search the full range of institutions and programmes.
- The enquiry form remains a mailto demonstration. No admin dashboard, database-connected enquiry storage or live admissions integration is included in this static package.

Upload the contents of this ZIP into the root of the GitHub repository (not the ZIP file itself), preserving the `assets/` and `data/` folders. Cloudflare Pages should deploy from the connected branch after the commit.


## Finland destination (Version 3)

- `finland.html` adds the third destination with the same responsive IM Consultancy design and English / Pashto / Dari interface.
- `data/universities-fi.json` contains a curated starter directory of 17 institutions: research universities and universities of applied sciences, with official institution links and source/verification fields.
- `data/finland-sources.json` records official national information sources.
- The Türkiye and Germany pages now include Finland in the main navigation and destination selector.
- National resources include Study in Finland, Studyinfo.fi, official admissions guidance, scholarship guidance and the Finnish Immigration Service (Migri).
- The directory is not a complete list. Studyinfo.fi is the official national programme and institution search portal; verify each programme, entry requirement, fee and deadline with the institution before applying.
- The enquiry form remains a mailto demonstration; no database-backed submissions or admin dashboard are included.

Upload all extracted files to the repository root, preserving `assets/` and `data/`. Replace the updated `index.html` and `germany.html`, and add `finland.html` plus the new Finland data files.
