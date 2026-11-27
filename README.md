# Patil's Technical Services website

A responsive single-page website for a Bengaluru construction equipment rental and technical services business. Built with React, TypeScript, Vite, Tailwind CSS, and Lucide icons. Enquiries use a published Google Form linked to a private Google Sheet; no custom backend is required.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL shown by Vite. The project uses Node.js 20 or newer.

## Production build

```bash
npm run typecheck
npm run lint
npm run build
npm run preview
```

The deployable static files are in `dist/`. For Cloudflare Pages, connect this repository, select the **React (Vite)** preset, use `npm run build` as the build command, and set `dist` as the output directory. No server-side routing rules are needed because the site is a single page with section anchors.

## Company details and services

- Update phone, email, address, WhatsApp number, map link, and navigation in `src/data/company.ts`.
- Update descriptions and form options in `src/data/services.ts`.
- Keep the form service options in sync with any new service entries.

The original supplied logo is preserved at `Company_Logo.png` and copied unchanged to `src/assets/logo/Company_Logo.png`. The smaller `logo-320.png` and `public/favicon.png` are resized variants. The logo's white background is retained to protect its internal negative space. `public/og-image.png` is a padded social preview using the supplied logo.

## Photography

The site currently uses representative Pexels stock photography, not photos of Patil's equipment or projects. Their URLs request compressed, sized images. Replace these with approved company photos when available, ideally as local WebP or AVIF files. Update the image paths in `src/data/services.ts`, `src/components/sections/About.tsx`, and `src/styles/index.css` (hero and CTA). Keep the visible representative imagery labels until any replacement photos are verified as company imagery.

Current sources:

- [Tower crane at a high-rise site, thiago japyassu](https://www.pexels.com/photo/tower-crane-on-construction-site-14341055/)
- [Cranes at dusk, Nur Andi Ravsanjani Gusma](https://www.pexels.com/photo/tower-cranes-at-the-construction-site-9252116/)

The [Pexels license](https://www.pexels.com/license/) permits these representative photos on a commercial website.

## Contact form

The contact section embeds the published Google Form configured in `src/data/forms.ts`. It has seven questions: Full Name, Company Name, Phone Number, Email Address, Service Required, Project Location, and Project Requirements. Name, phone, service, and requirements are required. Phone and optional email have Google Forms response validation. Each submission is recorded in the Form's linked Google Sheet. The response Sheet stays private to the Google account owner; do not put its editor URL in public site code.

The site includes a direct Form link if the iframe cannot load. Click-to-call, email, map directions, and WhatsApp links remain separate contact options. The site itself does not store submissions or send them to WhatsApp.

## SEO and deployment URL

No production domain is assumed. After the Cloudflare Pages URL is confirmed, set both `VITE_SITE_URL` and `SITE_URL` to that URL in **Settings → Variables and Secrets**, then redeploy. `VITE_SITE_URL` adds static canonical and Open Graph URLs to the HTML; `SITE_URL` generates `dist/sitemap.xml` and adds its location to `robots.txt`. Do not set these to a temporary preview URL.

Title, description, Open Graph, and X metadata are in `index.html`. Verified local business structured data is inserted into static HTML from `src/data/company.ts` by `vite.config.ts`.

## Review before launch

- Confirm all business contact details and service descriptions with the company.
- Decide whether to replace representative stock imagery with actual equipment and site photography.
- Confirm the final domain and set the SEO environment variables.
- Test the enquiry journey on a real phone, including WhatsApp handoff.
