# wp-theme — Claude Code Skill

A [Claude Code](https://claude.ai/code) skill that creates WordPress themes based on [Underscores (_s)](https://underscores.me/) with a modern front-end stack.

## Stack

- **Vite 8** — Build tool with manifest-based asset loading
- **Tailwind CSS v4** — Utility-first CSS with `@tailwindcss/forms` and `@tailwindcss/typography`
- **Alpine.js** — Lightweight reactive UI
- **Swiper** — Touch carousels/sliders
- **AOS** — Scroll-triggered animations
- **pnpm** — Package manager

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

1. Ask you for the theme name, metadata, and optional features (WooCommerce, Contact Form 7)
2. Clone Underscores (_s) as the base theme
3. Rename all `_s` references to your theme name
4. Replace the SASS build system with Vite + Tailwind CSS v4
5. Copy your source files (JS, CSS, images)
6. Convert `src/index.html` into WordPress PHP templates (`header.php`, `footer.php`, `front-page.php`)
7. Set up Vite asset loading in `functions.php` (dev + production modes)
8. Run `pnpm install && pnpm build`

## Source Folder Structure

The source folder you provide should have this structure:

```
source-folder/
  src/
    index.html        # Static HTML template (home page)
    js/app.js          # Main JS entry (Alpine, Swiper, AOS)
    css/app.css        # Tailwind v4 config + custom utilities
    css/*.css          # Additional CSS modules
  public/
    img/               # Static images
  package.json
  vite.config.js
  pnpm-lock.yaml
```

## Output

The generated theme in `wp-content/themes/{theme-name}/`:

```
{theme-name}/
  style.css              # WP theme metadata (no CSS rules)
  functions.php          # Vite asset loader + menus + theme support
  header.php             # Header with wp_nav_menu()
  footer.php             # Footer with wp_footer()
  front-page.php         # Home page from source index.html
  index.php              # Post loop fallback
  page.php, single.php   # Standard WP templates
  archive.php, search.php, 404.php, comments.php, sidebar.php
  template-parts/        # Content partials from _s
  inc/                   # Template tags, customizer, etc.
  src/                   # Vite source (JS + CSS)
  public/                # Static images
  dist/                  # Build output (gitignored)
  vite.config.js
  package.json
  pnpm-lock.yaml
```

## Development Workflow

```bash
# Add to wp-config.php for dev mode:
define('VITE_DEV', true);

# Start Vite dev server with HMR:
cd wp-content/themes/{theme-name}
pnpm dev

# Production build:
pnpm build
```

## License

GPL-2.0-or-later
