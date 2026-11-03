# Repository Instructions

## Project Structure
- This is a static, multi-page marketing website built with HTML, CSS, and inline JavaScript. There is no package manager, build system, or automated test suite in the repository.
- Pages are served from directory-based routes using `index.html`, such as `/services/google-ads/`. Preserve the existing route structure and root-relative internal links.
- The site has a root `style.css`, but many pages also contain extensive embedded styles and scripts. Inspect the target page before deciding where a change belongs; avoid broad style migrations or duplicated overrides.
- Service detail pages live under `services/<service>/index.html`; site-level pages have their own directories at the repository root.

## Editing Conventions
- Keep changes focused on the relevant page and follow its existing HTML/CSS/JavaScript conventions. Reuse existing page structures where appropriate without replacing page-specific content with generic copy.
- Preserve each page's title, description, canonical URL, Open Graph metadata, semantic landmarks, and existing navigation/footer links when editing its head or shared layout.
- Keep layouts responsive and interactions keyboard-accessible. Preserve visible focus styles and reduced-motion handling when changing interactive or animated elements.
- Enquiry forms are client-side and open a prefilled WhatsApp message; they do not post to a backend. Preserve clear user-facing disclosure of that handoff and validate input before opening WhatsApp.
- Use descriptive image alt text, meaningful link text, and appropriate labels for form controls. Keep external links using the existing safe `target`/`rel` conventions.
- Do not add a framework, dependencies, build configuration, or test infrastructure for a page-level change unless the task calls for it.

## Validation
- No automated test or build command is configured. For HTML/CSS/JavaScript changes, inspect the affected page in a browser at desktop and mobile widths and verify the relevant interaction, navigation, and form behavior.
- For site-wide content or route changes, check corresponding internal links and update `sitemap.xml` or `robots.txt` when the set of public pages or crawling rules changes.