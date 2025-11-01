# FlexZone Fitness — Sample One-Page Website

This repository contains a single-file, responsive one-page website built as a design sample for "FlexZone Fitness". It's implemented with plain HTML, Tailwind CSS (CDN), and minimal inline JavaScript. The site uses the Poppins font and a small set of design tokens to match a global design system.

This README covers how to preview the site locally, where to customize colors, typography, images, the contact form, and suggested next steps.

---

## Contents

- `index.html` — The entire site in one file (HTML, CSS variables, Tailwind config via CDN, and inline JS).

---

## Quick preview (local)

To preview the site locally, start a simple static server from the project root and open the URL in your browser. On macOS (zsh) run:

```bash
# from the project root
python3 -m http.server 8000
# then open http://localhost:8000 in your browser
```

Alternatively, use any static server (VS Code Live Server extension, `npx serve`, etc.).

---

## What is included

- Responsive one-page layout with semantic sections: Home (Hero), About, Classes, Trainers, Pricing, Gallery, Contact, Footer.
- Navigation with a fixed header and mobile menu.
- Smooth-scrolling anchor links that account for the fixed header so sections don't appear under the header.
- Design tokens embedded via CSS variables and extended Tailwind config (fonts, colors, max width).
- Image placeholders were used to avoid broken external loads. Original Unsplash URLs are preserved in comments near placeholders for easy restoration.
- Contact form wired to Formspree with a placeholder form ID (you must replace it with your Formspree form ID to receive submissions).

---

## Customization guide

These are the most common edits you'll want to make.

1. Replace placeholder images

   - The site currently uses decorative gradients and `<span>` placeholders where external images used to be. Each placeholder includes an HTML comment above it with the original Unsplash URL. To restore a remote image, replace the placeholder `<span>` with an `<img>` tag, for example:

   ```html
   <!-- original: https://images.unsplash.com/photo-... -->
   <img src="https://images.unsplash.com/photo-..." alt="Description" class="w-full h-44 object-cover rounded-2xl" loading="lazy" />
   ```

   - For best performance, consider downloading images to your project (e.g., `assets/`) and referencing the local files. Also add `loading="lazy"` to defer offscreen images.

2. Update the contact form

   - The contact form action is a Formspree placeholder: `https://formspree.io/f/your-form-id`.
   - Create a form at https://formspree.io and replace `your-form-id` with the real ID.
   - Optionally wire the form to your backend or use an email delivery service.

3. Colors, fonts, and tokens

   - Tailwind config is extended inline near the top of `index.html`. Colors are also defined as CSS variables in the `<style>` block:
     - `--primary`: main color (#1E3A8A)
     - `--accent`: accent color (#3B82F6)
     - `--bg`: page background (#F9FAFB)
     - `--text`: default text color (#111827)
   - Change these in `index.html` to adjust the global palette.

4. Header height & anchor offset

   - The header uses a fixed height (`h-16`) to create a stable offset. The smooth-scrolling script reads the header's `offsetHeight` to compute the correct target position. If you change header height or add dynamic content to the header, re-test anchor scrolling.

5. Accessibility

   - The mobile menu includes `aria-expanded` on the toggle and `aria-hidden` on the menu panel. If you change the markup, keep or update these attributes.
   - Add `alt` attributes to any restored images for screen reader support.

---

## Developer notes & troubleshooting

- If images don't appear:
  - Check the `img` `src` URLs; external images may be blocked by network policies or CORS. Prefer local assets for reliability.
  - Use the browser devtools network panel to inspect failed image loads.

- If the mobile menu behaves strangely after editing:
  - Ensure the mobile menu container (`#mobile-menu`) remains `absolute left-0 right-0 top-full` and hidden by default (`hidden` class).
  - The JS toggles visibility and ARIA attributes; if you modify IDs, update the script accordingly.

- Form submission not working:
  - Replace the Formspree ID in the `form` action. Then submit the form and check Formspree dashboard/email for submissions.

---

## Suggested improvements (next steps)

- Replace placeholder images with optimized local assets and add `srcset` for responsive images.
- Add unit/visual tests (Playwright or Cypress) to validate core flows: navigation, mobile menu, and contact form submission.
- Extract CSS and JS into separate files for better caching and maintainability.
- Add a small build step (Vite/Parcel) if you plan to scale the project or add modules.
- Accessibility audit with axe or Lighthouse.

---

## File map

- `index.html` — single-file site (main file to edit)

---

If you'd like, I can:

- Restore the original Unsplash images (I've kept the URLs as comments) and add lazy-loading + fallback placeholders.
- Add an `assets/` folder and copy a few optimized images into it, then update `index.html` to use local images.
- Wire the contact form to an example backend (Netlify Functions / serverless example) or configure a working Formspree ID.

Tell me which of those you'd like next and I'll implement it.
