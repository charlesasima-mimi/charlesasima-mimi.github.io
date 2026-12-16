# Charles Asima — Personal Portfolio

A responsive, static personal portfolio built with HTML, CSS and vanilla JavaScript. No build step or framework is required.

## Files

- `index.html` — page content, SEO metadata and structured data
- `styles.css` — responsive layout, typography, colour system and motion
- `script.js` — mobile navigation, work filters, reveal-on-scroll and current year
- `assets/Charles-Asima-CV.docx` — CV download
- `assets/favicon.svg` — browser icon
- `assets/social-card.svg` — social sharing graphic

## Preview locally

1. Extract the project ZIP (if using the ZIP download).
2. Open `index.html` in a modern browser. For a local web server, open a terminal in this folder and run:

   ```bash
   python -m http.server 8000
   ```

3. Visit `http://localhost:8000`.

## Publish free with GitHub Pages

1. Sign in to GitHub and create a new public repository, for example `charles-asima-portfolio`.
2. Upload the contents of this folder (the files inside it, not the ZIP itself) to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. GitHub will provide the public website address after deployment. It may take a few minutes to become available.

You can also publish the folder using Netlify Drop by signing in to Netlify and dragging the extracted project folder into its manual deploy area.

## Updating the site

- Edit text and sections in `index.html`.
- Change colours and layout in `styles.css` (the main palette is defined in `:root` at the top).
- Change interactions in `script.js`.
- Replace `assets/Charles-Asima-CV.docx` with an updated CV using the same filename, or update the download link in `index.html`.
- Add a confirmed professional headshot by placing it in `assets/` and updating the hero illustration markup in `index.html` and styles in `styles.css`.
- Add verified LinkedIn or other professional profile links only after confirming the exact URLs.

## Before launch

- Confirm the CV file is the version you want public.
- Add a professional headshot if desired.
- Add verified LinkedIn/social links if you want them shown.
- Once you have a permanent domain, update the canonical URL and add a `sitemap.xml` if desired. No canonical URL is set now because no domain has been supplied.

## Accessibility and functionality

The site includes semantic landmarks, a skip link, keyboard-operable navigation and filters, visible focus states, reduced-motion support, responsive breakpoints, and descriptive page metadata. The contact links open the visitor's email app or phone dialler. The portfolio is static, so no visitor data is collected or stored.
