# AGENTS.md — kjrunia.online

Personal website of KJ Runia, built with Quarto. Local root: `/Users/kj/Developer/kjrunia.info`. **Note:** the local folder name is legacy — the site's domain is **kjrunia.online** (CNAME, `site-url`, GitHub repo `kjrunia/kjrunia.online`). The folder was deliberately not renamed because the VS Code chat session is attached to it; if it is ever renamed (between sessions), update this line.

KJ works on this project from two places: **VE** (the Vibe extension in VS Code) and **VD** (Vibe Desktop). This file is read by both, so keep it as the shared source of truth for project conventions.

## Project structure

- `index.qmd` — the landing page; it doubles as the About page. KJ edits this content directly and often, so verify against the file before relying on this description. Current section order: `# About me` (opens with a standalone "Hi," line; the graduation photo sits inline at the start of the first bio paragraph) → `# Current projects` (bullet list: OpenCurve, M820 module) → `# Chartered bodies/learned societies` (bullet list: IOP and IMA memberships with links) → `# Contact` (bullet list: BlueSky, Mastodon, LinkedIn).
- `nl/index.qmd` — Dutch mirror of the landing page with the same section order: `# Over mij` → `# Huidige projecten` → `# Beroepsorganisaties/wetenschappelijke genootschappen` → `# Contact`. `nl/_metadata.yml` sets `lang: nl` for the whole `nl/` directory. Organization names (Institute of Physics, Institute of Mathematics and its Applications, OpenCurve) stay untranslated in the Dutch text; section headings are translated.
- `flags/` — flag SVGs for the language switcher (`netherlands.svg`, `united-kingdom.svg`), copied from `/Users/kj/Documents/Vibe`. Listed under `project.resources` so Quarto copies them to `_site/`.
  **Browser/tab title (December 2026):** `website.title` in `_quarto.yml` is "KJ Runia · Mathematics & Physics"; Quarto appends it to every page's `pagetitle` (EN and NL landing pages both use `pagetitle: "Home"`, so the tab reads "Home – KJ Runia · Mathematics & Physics"). Do NOT put the full name in `pagetitle` — that duplicates the site title suffix. Post-nominals on the pages are "KJ Runia MInstP AMIMA" (BSc omitted there by design; the degree is stated in the bio text itself).

  **Favicon (December 2026):** `images/favicon.svg` — white square with a hand-drawn wobbly border (Sketchy style) and italic serif "KJ" in #343a40; registered via `website.favicon` in `_quarto.yml`. KJ approved this design. No `apple-touch-icon` PNG yet (may be added later for iOS home screens).

- `images/graduation.webp` — photo of KJ receiving his BSc diploma (599×338, ~57 kB, from `/Users/kj/Documents/Vibe/Graduation.webp`; KJ supplies the correctly sized file himself). Placed as a plain `<img class="grad-photo">` inline at the start of the first bio paragraph (after the standalone "Hi," line) on both `index.qmd` and `nl/index.qmd`, so the top of the floated photo aligns with the top of that paragraph. On wide screens it floats right of the text (220 px wide); below 600 px the media query disables the float and centers it above the text (`width: min(100%, 320px)`) so it does not squeeze the text into a narrow strip on phones. The `.grad-photo` CSS lives in the `include-in-header` style block in `_quarto.yml`: `pointer-events: none` and `user-select: none` so right-clicking and dragging the photo does not work (deters casual copying; determined visitors can still retrieve the file via devtools — KJ knows), plus a straight 2px border (the earlier hand-drawn "sketchy" border-radius looked broken at the edges; KJ preferred it straight).
- `_quarto.yml` — site config. All custom CSS lives in one `include-in-header` style block; all custom JS in one `include-after-body` script. Details:
  - **Layout**: theme `sketchy`, `toc: false`, `grid: body-width: 700px` (reading measure ~45–75 characters per line on wide screens; Quarto's grid collapses responsively on narrow screens, so phones get the full available width). Both landing pages deliberately do NOT set `page-layout: full` (that made text span the entire window width); they use the default article layout. Body font-size is the Bootstrap default 1rem (16 px) — keep it at least 16 px for iOS.
  - **Content lists**: `#quarto-content li { margin-bottom: 0.4em }` (last child 0) for extra breathing room between bullets — deliberately scoped to `#quarto-content` because the navbar also uses `li` elements but sits outside that container. Adjust the 0.4em value if KJ wants more or less space between bullets.
  - **Navbar structure**: "Home" on the left; on the right an "EN" link (to `index.qmd`) and an "NL" link (to `nl/index.qmd`), each preceded by its flag image. The flags are raw HTML `<img>` tags inside the navbar `text` field — Quarto does not escape this and rewrites the `src` to a relative path.
  - **Navbar styling**: white interior with a hand-drawn border (`border-radius: 255px 15px 225px 15px/15px 225px 15px 255px`, 2px solid #333, 0.75rem margin). The Sketchy theme defaults to a dark gray navbar with white text, so the style block overrides the Bootstrap navbar color variables to dark text on white (using the `.navbar[data-bs-theme="dark"]` selector for specificity).
  - **Flag sizing**: `.nav-flag` uses `height: 1cap` (exactly the capital height of the EN/NL letters, with a `0.7em` fallback for older browsers) and `aspect-ratio: 3/2`, the Dutch flag ratio. The UK SVG is intrinsically 5:3 but is deliberately displayed at 3:2 so both flags match (KJ's explicit choice).
  - **Buttons**: the Home nav link and the EN/NL language links are outline buttons in the theme's primary color (#343a40). The script adds the classes `btn btn-outline-primary` to the links labelled "Home", "EN" and "NL"; the style block compensates for the more specific navbar rules (padding, hand-drawn border-radius `255px 25px 225px 25px/25px 225px 25px 255px`, and hover/active colors via the `--bs-btn-*` variables). The base rule must set the full `border` shorthand (not just `border-color`): Bootstrap's `.nav-link { border: 0 }` comes after `.btn` in the theme CSS and otherwise removes the button border entirely. The button of the current page renders filled (navbar `active` class), as it does while hovered or clicked (`:active`); other buttons stay outline. The language buttons always point to the other language, so they never carry `active` and stay outline except on hover/click.
  - **Language switcher script**: hides the link for the language the visitor is currently reading — on EN pages only the NL link is visible, on NL pages only the EN link (label-based matching on the `.menu-text` span; logic verified for `/`, `/index.html`, `/nl/` and `/nl/index.html`). On the NL homepage Quarto marks the (hidden) NL language link as active instead of Home, so the script adds the `active` class and `aria-current="page"` to the Home button itself when the path is exactly `/nl/` (deliberately not on future `/nl/` subpages). On all NL pages the script also rewrites the Home button's href to `/nl/`, so Home always means the home of the language being read (on EN pages it keeps Quarto's default link to the EN homepage). Without JavaScript the Home button on NL pages falls back to the EN homepage.
- `CNAME` — GitHub Pages custom domain (kjrunia.online), listed under `project.resources`.

Deliberately absent (do not recreate unless KJ asks):

- No `about.qmd` — About content belongs on the landing page.
- No `projects.qmd` — projects page is dropped for now; navbar has no Projects link.
- No GitHub references on the site yet — KJ explicitly does not want GitHub links for the time being. BlueSky, Mastodon, and LinkedIn are the contact channels listed.

## Writing conventions

- Site content is in **English**, with a Dutch mirror of the landing page in `nl/`.
- **Always use the Oxford comma** in English lists (e.g. "Galois theory, coding theory, and quantum physics"). Dutch text follows regular Dutch punctuation (no comma before "en").
- Keep the factual bio details accurate to what KJ states. Current facts: KJ Runia, BSc (Hons) Maths Phys (Open), MInstP AMIMA; self-described "mature student"; part-time postgraduate MSc Mathematics student at the School of Mathematics of the Open University (UK); BSc (Hons) Mathematics and Physics obtained in Summer 2026 at that same university (EN: "the same amazing university", NL: "diezelfde prachtige universiteit"); fully employed, so studies evenings and weekends. Interests: Galois theory, coding theory, general relativity, and quantum physics. Memberships: Member of the Institute of Physics (MInstP) and Associate Member of the Institute of Mathematics and its Applications (AMIMA). The bio opens with a standalone "Hi," greeting and keeps the playful tone: "a physicist at heart, disguised as an applied mathematician" (NL: "in hart en nieren een natuurkundige, vermomd als toegepast wiskundige") and the "main course of my appetite" metaphor (NL: "hoofdgerecht van mijn eetlust").

## External links used on the site

- OpenCurve: https://opencurve.info
- M820 module page (Open University): https://www.open.ac.uk/postgraduate/modules/m820/
- Institute of Physics (IOP): https://www.iop.org/
- Institute of Mathematics and its Applications (IMA): https://ima.org.uk/
- BlueSky: https://bsky.app/profile/kjrunia.bsky.social
- Mastodon: https://mathstodon.xyz/@kjrunia
- LinkedIn: https://www.linkedin.com/in/kjrunia/

## Build

Render with `quarto render` or preview with `quarto preview`. Output goes to `_site/` (do not edit files in `_site` by hand; they are generated).

**Preview server lesson (learned the hard way, three times):** do NOT run a manual `quarto render` while `quarto preview` is running — concurrent renders corrupt the preview server's state, after which it serves a "Quarto Render Error" page or 404s. Let the preview do the rendering (it re-renders on every file save) and verify changes by fetching the preview URL. Rapid successive file edits can also trip its watcher. If the preview ends up broken anyway (Error page or 404), restart it: `pkill -f "quarto preview"`, then also kill the `deno` child process holding port 4188 (`lsof -t -nP -iTCP:4188 -sTCP:LISTEN` gives the pid; `kill <pid>`), then start `quarto preview --port 4188` again.
