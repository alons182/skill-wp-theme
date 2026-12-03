# wp-theme — Claude Code Skill

A [Claude Code](https://claude.ai/code) skill that creates WordPress themes based on [Underscores (_s)](https://underscores.me/) with a modern front-end stack.

## Stack

- **Vite 8** — Build tool with manifest-based asset loading
- **Tailwind CSS v4** — Utility-first CSS with `@tailwindcss/forms` and `@tailwindcss/typography`
- **Alpine.js** — Lightweight reactive UI
- **Swiper** — Touch carousels/sliders
- Whatever else the source uses (AOS, Leaflet, GSAP…) — copied as-is
- **npm, pnpm or yarn** — detected from the source lockfile

## Installation

### Personal (all projects)

Copy `SKILL.md` to:

```
~/.claude/skills/wp-theme/SKILL.md
```

### Project-scoped

Copy `SKILL.md` to:

```
.claude/skills/wp-theme/SKILL.md
```

## Usage

In Claude Code, run:

```
/wp-theme path/to/source-folder
```

The skill will:

1. Detect the source layout (`src/` or `resources/`), the package manager, every HTML page and the fonts, and show you what it found
2. Ask you for the theme name, metadata, optional features (WooCommerce, Contact Form 7) and what to do with extra pages
3. Clone Underscores (_s) as the base theme and rename all `_s` references to your theme name
4. Replace the SASS build system with Vite + Tailwind CSS v4
5. Copy your source files (all JS modules, CSS, data files, images)
6. Convert the main page into WordPress PHP templates (`header.php`, `footer.php`, `front-page.php`); mega menus are kept as static template parts instead of being flattened into `wp_nav_menu()`
7. Turn extra pages into page templates if you choose so
8. Fix absolute image paths inside JS/JSON with an `asset()` helper (`window.THEME.assets`)
9. Set up Vite asset loading in `functions.php` (dev + production modes)
10. Install and build with the detected package manager, then list what is still static (candidates for CPTs, fields, forms)

If the source folder has a handoff document (`docs/HANDOFF-*.md`), the skill reads it first.

## Source Folder Structure

Any Vite + Tailwind v4 static project works. The two layouts below are detected automatically:

```
source-folder/                    source-folder/
  src/                              index.html, other.html
    index.html                      resources/
    js/app.js                         js/app.js (+ modules)
    css/app.css, *.css                css/app.css
  public/img/                         data/*.json (optional)
  package.json                      public/img/
  vite.config.js                    package.json
  pnpm-lock.yaml                    vite.config.js
                                    package-lock.json
```

## Output

The generated theme in `wp-content/themes/{theme-name}/`:

```
{theme-name}/
  style.css              # WP theme metadata (no CSS rules)
  functions.php          # Vite asset loader + menus + theme support
  header.php             # Header with wp_nav_menu()
  footer.php             # Footer with wp_footer()
  front-page.php         # Home page from the source main page
  page-templates/        # Extra source pages (optional)
  index.php              # Post loop fallback
  page.php, single.php   # Standard WP templates
  archive.php, search.php, 404.php, comments.php, sidebar.php
  template-parts/        # Content partials from _s
  inc/                   # Template tags, customizer, etc.
  src/                   # Vite source (JS + CSS + data)
  public/                # Static images
  dist/                  # Build output (gitignored)
  vite.config.js
  package.json
  <lockfile>             # same package manager as the source
```

## Development Workflow

```bash
# Add to wp-config.php for dev mode:
define('VITE_DEV', true);

# Start Vite dev server with HMR:
cd wp-content/themes/{theme-name}
npm run dev        # or pnpm dev / yarn dev

# Production build:
npm run build      # or pnpm build / yarn build
```

## License

GPL-2.0-or-later
