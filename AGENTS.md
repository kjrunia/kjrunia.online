# AGENTS.md — kjrunia.online

Personal website of KJ Runia (Quarto). Live: **https://kjrunia.online**, public repo `kjrunia/kjrunia.online`, local root `/Users/kj/Developer/kjrunia.online` (renamed from `kjrunia.info` 2026-12-27; name now matches domain). Read by both of KJ's agents: **VE** (Vibe extension in VS Code) and **VD** (Vibe Desktop) — shared source of truth; keep current.

## Status (2026-12-27 ~16:00 UTC, added by VE)

- **Live & deployed:** Talks/Lezingen (Probus Zelhem, Wikipedia links), Blog pages `blog.qmd`/`nl/blog.qmd` (placeholder "Brewing"/"Brouwen") with navbar "Blog" button incl. language-aware href rewriting, obfuscated email link in both Contact sections. `main` = 209ddd6, `gh-pages` = 3879707; worktree clean.
- **HTTPS:** DNS check finally GREEN (~15:55 UTC) after GitHub's stale DNS caches cleared; certificate not yet issued at 15:58 UTC (server still presents default `CN=*.github.io`). Next step once issued: KJ ticks "Enforce HTTPS" in Settings → Pages. VE runs an hourly certificate check in this session and notifies KJ when it is live.
- **Email:** records correct at the authoritative NS but still propagating (see dated note in DNS section); do not troubleshoot deliverability before ~2026-12-28 15:48 UTC.
- **Cache gotcha:** Pages serves `Cache-Control: max-age=600`. After any deploy, hard-refresh (Cmd+Shift+R) before concluding something is broken — a "missing navbar Blog button" report on 2026-12-27 turned out to be a stale cached page, not a bug.

## Pages & content

- `index.qmd` — landing page, doubles as About. KJ edits it often: always verify against the file. Section order: `# About me` (opens with standalone "Hi,"; graduation photo inline at start of first bio paragraph) → `# Current projects` (OpenCurve, M820, Blog) → `# Chartered bodies/learned societies` (IOP, IMA) → `# Talks` (e.g. quantum physics + importance of fundamental research for Probus, Zelhem chapter, 18 Dec 2026) → `# Contact` (E-mail, BlueSky, Mastodon, LinkedIn).
- `nl/index.qmd` — Dutch mirror, same order: `# Over mij` → `# Huidige projecten` → `# Beroepsorganisaties/wetenschappelijke genootschappen` → `# Lezingen` → `# Contact`. `nl/_metadata.yml`: `lang: nl`. Organization names and OpenCurve stay untranslated; headings translated. `# Talks` / `# Lezingen`: 18 Dec 2026 quantum physics talk for Probus Zelhem, with a one-sentence description of Probus; EN links to https://en.wikipedia.org/wiki/Probus_Clubs, NL to https://nl.wikipedia.org/wiki/Probus_%28club%29 (URL-encoded parentheses — plain `()` breaks the Markdown link).
- `blog.qmd` + `nl/blog.qmd` — Blog pages (added 2026-12-27), linked from the Current projects / Huidige projecten bullets ("this Blog" / "dit Blog"); navbar item "Blog" next to Home since 2026-12-27. Placeholder content for now: "Brewing" (EN) / "Brouwen" (NL). Same frontmatter pattern as the index pages, with `pagetitle: "Blog"`.
- `flags/` — `netherlands.svg`, `united-kingdom.svg` (source: `~/Documents/Vibe`); `images/graduation.webp` — 599×338, ~57 kB (source `~/Documents/Vibe/Graduation.webp`; KJ supplies sized file himself). Both dirs under `project.resources`.
- Graduation photo: plain `<img class="grad-photo">` inline at start of first bio paragraph (after "Hi,") on both pages, so floated top aligns with paragraph top. Wide screens: float right, 220 px. ≤600 px: no float, centered above text, `width: min(100%, 320px)` (avoid narrow text strip on phones). CSS in `_quarto.yml` header block: `pointer-events: none`, `user-select: none` (deters casual copying; KJ knows devtools still works), straight 2px border (sketchy border-radius looked broken at edges; KJ chose straight).

## `_quarto.yml` (all custom CSS in one header style block; all custom JS in one after-body script)

- **Metadata**: `site-url: https://kjrunia.online`; `title: "KJ Runia · Mathematics & Physics"`; `description` for SEO; `favicon: images/favicon.svg`.
- **Tab title**: Quarto appends `website.title` to each page's `pagetitle`; both pages use `pagetitle: "Home"` → tab "Home – KJ Runia · Mathematics & Physics". Never put the full name in `pagetitle` (duplicates suffix).
- **Favicon**: white square, hand-drawn wobbly border (Sketchy style), italic serif "KJ" in #343a40 — approved by KJ. No `apple-touch-icon` yet (optional later, iOS).
- **Layout**: theme `sketchy`, `toc: false`, `grid: body-width: 700px` (reading measure; grid collapses responsively). Pages deliberately do NOT set `page-layout: full` (spanned whole window). Body font-size: Bootstrap 1rem (16 px) — keep ≥16 px for iOS.
- **Bullets**: `#quarto-content li { margin-bottom: 0.4em }`, last-child 0 — scoped to `#quarto-content` because navbar `li`s sit outside it. Adjust 0.4em on KJ's request.
- **Navbar**: "Home" and "Blog" (`blog.qmd`) left; right "EN" (`index.qmd`) and "NL" (`nl/index.qmd`) links, each with flag as raw HTML `<img>` in navbar `text` (Quarto doesn't escape it; rewrites `src` relative). Styling: white interior, hand-drawn border (`border-radius: 255px 15px 225px 15px/15px 225px 15px 255px`, 2px solid #333, 0.75rem margin); Sketchy defaults dark navbar/white text, so override Bootstrap navbar color vars with `.navbar[data-bs-theme="dark"]` selector for specificity.
- **Flags**: `.nav-flag` `height: 1cap` (fallback `0.7em`), `aspect-ratio: 3/2` (Dutch ratio). UK SVG is intrinsically 5:3 but shown 3:2 so flags match (KJ's choice).
- **Buttons**: script adds `btn btn-outline-primary` to Home/Blog/EN/NL links (primary #343a40). Style block compensates for more specific navbar rules: padding, hand-drawn radius `255px 25px 225px 25px/25px 225px 25px 255px`, hover/active via `--bs-btn-*`. Base rule must use full `border` shorthand — `.nav-link { border: 0 }` comes after `.btn` in theme CSS, so `border-color` alone yields no visible border. Current page's button filled (`active`); language buttons always point at the other language, so never `active`.
- **Language switcher script**: hides the link of the language being read (EN pages show only NL, vice versa); label-matching on `.menu-text`; verified for `/`, `/index.html`, `/nl/`, `/nl/index.html`. On `/nl/` Quarto marks the hidden NL link active, so script adds `active` + `aria-current="page"` to Home (only on `/nl/` exactly, not future subpages). On all NL pages Home href rewritten to `/nl/` (Home = home of current language); without JS, NL Home falls back to EN homepage. Same pattern for Blog: on NL pages href rewritten to `/nl/blog.html`, with `active` + `aria-current="page"` self-added on `/nl/blog.html` exactly (Quarto's static link there points at the EN blog); without JS, NL Blog falls back to EN blog.
- `CNAME` — kjrunia.online, under `project.resources`.

## Deliberately absent (do not recreate unless KJ asks)

- No `about.qmd` (About lives on landing page); no `projects.qmd` (dropped for now, no navbar link).
- No GitHub references — KJ wants none for the time being. Contact = E-mail, BlueSky, Mastodon, LinkedIn.

## Writing conventions

- English site, Dutch mirror in `nl/`.
- **Oxford comma** always in English lists (e.g. "Galois theory, coding theory, and quantum physics"); Dutch punctuation normal (no comma before "en").
- Bio facts (keep accurate to what KJ states): name line "KJ Runia MInstP AMIMA" (BSc post-nominal dropped by design; degree stated in bio text); self-described mature student; part-time postgraduate MSc Mathematics, Open University's School of Mathematics (EN "in the UK", NL "in het Verenigd Koninkrijk"); BSc (Hons) Mathematics and Physics, summer 2026, same university (EN "the same amazing university", NL "aan diezelfde prachtige universiteit"); fully employed → evenings/weekends study. Interests: Galois theory, coding theory, general relativity, and quantum physics. Member IOP (MInstP), Associate Member IMA (AMIMA). Opens with standalone "Hi,"; playful tone: "a physicist at heart, disguised as an applied mathematician" (NL "in hart en nieren een natuurkundige, vermomd als toegepast wiskundige"); "main course of my appetite" metaphor (NL "hoofdgerecht van mijn eetlust") — keep verbatim.

## Links

- **Public email: kj@kjrunia.online** (active since 2026-12-27, iCloud+ Custom Email Domain — see DNS section). Live in both Contact sections since 2026-12-27 as `<a class="obf-email" data-user="kj" data-domain="kjrunia.online">e-mail</a>`; the include-after-body script in `_quarto.yml` assembles href (`mailto:`) and visible text client-side (no `@` in the served HTML). Keep new email links in this same pattern; do not inline the address.
- OpenCurve: https://opencurve.info
- M820: https://www.open.ac.uk/postgraduate/modules/m820/
- IOP: https://www.iop.org/ · IMA: https://ima.org.uk/
- BlueSky: https://bsky.app/profile/kjrunia.bsky.social · Mastodon: https://mathstodon.xyz/@kjrunia · LinkedIn: https://www.linkedin.com/in/kjrunia/

## Build & deploy

- `quarto render` / `quarto preview`; output `_site/` (generated — never hand-edit).
- **Preview warning:** never run `quarto render` while `quarto preview` runs (corrupts preview state → Render Error page/404s; rapid successive edits can also trip the watcher). Preview re-renders on save; verify via preview URL. Recovery: `pkill -f "quarto preview"`, kill the `deno` child on port 4188 (`lsof -t -nP -iTCP:4188 -sTCP:LISTEN` → `kill <pid>`), restart `quarto preview --port 4188`.
- **Deploy:** GitHub Pages, public repo `kjrunia/kjrunia.online`. `main` = source; `gh-pages` = built site (`_site/` contents + empty `.nojekyll`); Pages serves `gh-pages` root with custom domain kjrunia.online (CNAME file + Pages setting). Update: stop preview → `quarto render` → commit/push `main` → rebuild `gh-pages` in a temp clone (checkout `gh-pages`, `git rm -rf .`, copy `_site/.` + fresh `.nojekyll`, commit "Built site for gh-pages", push), keeping main worktree clean.

## DNS & email (registrar Vimexx; ns.zxcs.be/.eu/.nl)

- `@`: 4 A records 185.199.108.153–111.153; 4 AAAA 2606:50c0:8000::153–8003::153. `www`: CNAME → `kjrunia.github.io`. `ftp`/`mail`: A/AAAA → Vimexx host 185.104.28.238. TTL 24h.
- **Email ACTIVE since 2026-12-27 via iCloud+ Custom Email Domain** (Apple custom domain = full hosting, not an alias): `@` MX 10 → mx01.mail.icloud.com + mx02.mail.icloud.com; `@` TXT `apple-domain=YDoyMX3V4beOeOyZ`; SPF replaced with `v=spf1 include:icloud.com ~all` (old `-all` record removed; never two SPF records); `sig1_domainkey` CNAME → `sig1.dkim.kjrunia.online.at.icloudmailadmin.com.`. Public address: **kj@kjrunia.online** (chosen over mail@ — personal brand, memorable; mail@ was deleted, not kept as a signup workhorse). "Allow All Incoming Messages" (catch-all) deliberately OFF. KJ's default sending address remains klaasjanrunia@me.com; kj@kjrunia.online is chosen per-message via the From picker. DMARC `p=reject` kept (iCloud DKIM aligns, so it passes).
- **Propagation note (added 2026-12-27 15:48 UTC):** the email DNS changes above were still propagating at that time (TTL 24h). Google 8.8.8.8 still served only the old `v=spf1 -all`; Cloudflare 1.1.1.1 served both old and new SPF records simultaneously (two SPF records = SPF permerror at receivers); the authoritative ns.zxcs.* already had the correct new records. Do not troubleshoot email deliverability before ~2026-12-28 15:48 UTC; re-check TXT records after that.
- When adding the address to the site's Contact section, use the JS-assembled mailto pattern (data-user/data-domain split) rather than plain-text `@` — see the agreed obfuscation approach; plain `()` in URLs must be %-encoded.
- **HTTPS:** DNS check turned GREEN on 2026-12-27 ~15:55 UTC — the earlier "DNS check unsuccessful / NotServedByPagesError" was a stale-cache artifact on GitHub's side; DNS was correct all along (verified at authoritative ns.zxcs.*, Google 8.8.8.8, Cloudflare 1.1.1.1; no CAA). Certificate not yet issued as of 15:58 UTC (server still presents default `CN=*.github.io`); issuance normally follows within minutes–~1h after the DNS check passes. Once issued: enable "Enforce HTTPS" in Settings → Pages. Do NOT remove/re-add the custom domain again — already tried on 2026-12-27, did not help.
