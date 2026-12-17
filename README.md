# CV

A one-page online CV in plain HTML and CSS that prints as a clean, one-page A4 CV. No framework, no build tools, nothing to update.

![Screenshot](./screenshot.png)

[![Deploy to Cloudzyro](https://cloudzyro.com/deploy-button.svg)](https://console.cloudzyro.com/new?repo=https://github.com/Cloudzyro/template-resume)

## What's included

- One page: name and role, contact details, summary, experience timeline, selected projects, skills, education, extras and a contact note
- Print-friendly CSS: Print (or Save as PDF) gives a clean, single A4 page with no buttons or background
- "Download CV" button linking to `resume.pdf`, saved as `Rosie-Thackeray-CV.pdf` (a sample is included; replace it with yours)
- Light and dark themes that follow the visitor's device; printing is always light
- Self-hosted fonts (Newsreader and Hanken Grotesk, SIL Open Font License), so there are no outside requests
- SEO: title, description, canonical link, Open Graph and Twitter tags, a social image, `sitemap.xml`, `robots.txt` and a favicon
- Responsive down to 360px, semantic HTML, keyboard friendly, respects reduced motion
- The only JavaScript is three lines in `print.js` for the Print button

## Run it locally

This folder is the whole website, with no build step. Open `index.html` in a browser, or:

```bash
pnpm install    # nothing to download; sets up pnpm
pnpm dev        # serve it at http://localhost:3000
```

## Make it yours

- **Your content:** everything is in `index.html`. Change the words between the tags; each section is clearly marked. Add or remove `<li>` items to add jobs, bullet points, projects or skills.
- **Your PDF:** replace `resume.pdf` with your own. The easiest way is to open your finished page, press Print and choose Save as PDF. To change the name people save it as, edit the `download` attribute on the link in the toolbar at the top of `index.html`.
- **Site address:** replace `https://example.com` in `index.html`, `robots.txt` and `sitemap.xml` with your own.
- **Colours:** the variables at the top of `styles.css` (`--accent`, `--paper`, `--ink` and friends); the dark theme has its own set just below.
- **Fonts:** the `@font-face` rules at the top of `styles.css` point to the files in `fonts/`. Swap in other `.woff2` files to change them.
- **Monogram and favicon:** the initials in the header and `favicon.svg`.
- **Social image:** `og.png` (1200 by 630). Replace it with any image of that size.
- **Print layout:** the `@media print` block at the end of `styles.css`. It prints on A4; change `size: A4` to `size: letter` in `@page` for US Letter.

There are no forms and no environment variables needed.

## Deploy

Click the button above, or push your own copy to GitHub and connect it in the Cloudzyro console. The site is static and served exactly as it is, so it never sleeps.

## Stack

- HTML and CSS
- A few lines of JavaScript for the Print button

## License

MIT, see [LICENSE](./LICENSE). The fonts are under the SIL Open Font License; see `fonts/`.
