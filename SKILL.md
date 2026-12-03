---
name: wp-theme
description: Creates a WordPress theme based on Underscores (_s) with Vite + Tailwind CSS v4 (+ Alpine.js, Swiper and whatever else the source uses), using a static HTML/Vite project as design reference. Detects the source layout (src/ or resources/), the package manager and every HTML page. Use when building a new WP theme from a static HTML/Vite project.
argument-hint: [source-folder-path]
disable-model-invocation: true
allowed-tools: Bash Read Write Edit Glob Grep Agent AskUserQuestion
---

# WordPress Theme Generator (Underscores + Vite/Tailwind)

You are creating a WordPress theme based on the Underscores (_s) starter theme, integrating a Vite + Tailwind CSS v4 build system from an existing source folder.

## Input

The user provides a **source folder path** as `$ARGUMENTS`. If the source folder contains a handoff document (for example `docs/HANDOFF-*.md`), read it first: it records decisions and pending items that override the defaults below.

### Detect the source layout

Do not assume a fixed structure. Detect it and record these variables, then use them in every later step:

| Variable | How to detect | Common values |
|---|---|---|
| `{html-pages}` | Every `*.html` listed in `vite.config.js` `rollupOptions.input`; otherwise `src/*.html` or `*.html` in the root | `src/index.html` · `index.html`, `community.html` |
| `{js-dir}` | Folder of the JS entry referenced by the main HTML (`<script type="module" src="...">`) | `src/js` · `resources/js` |
| `{entry-js}` | That entry file | `src/js/app.js` · `resources/js/app.js` |
| `{css-dir}` | Folder of the main CSS (linked in HTML or imported from `{entry-js}`) | `src/css` · `resources/css` |
| `{data-dir}` | Optional folder of JSON/data files imported by the JS | `resources/data` |
| `{public-dir}` | `publicDir` in `vite.config.js`, default `public` | `public` |
| `{img-root}` | Where images live inside `{public-dir}`, keeping any subfolder | `public/img` · `public/img/hcr` |
| `{pm}` | Lockfile: `pnpm-lock.yaml` → pnpm, `package-lock.json` → npm, `yarn.lock` → yarn | npm |
| `{fonts}` | The Google Fonts `<link>` in the main HTML `<head>` | Cormorant Garamond + Inter |

Say the detected values back to the user in one short table before Step 2.

## Step 0: Gather Information

Before starting, you MUST ask the user these questions using AskUserQuestion:

### Question 1: Theme Name
Ask: "What should the theme name be? (used for the folder name, function prefixes, and text domain)"
- This will be used as: folder name, function prefix (e.g., `mytheme_setup`), text domain, and version constant (e.g., `MYTHEME_VERSION`)

### Question 2: Theme Metadata
Ask: "What are the theme details?"
- Theme URI (website URL)
- Author name
- Author URI

### Question 3: WooCommerce Support
Ask: "Do you want to include WooCommerce support from Underscores?"
- Options: "Yes — Include WooCommerce integration (inc/woocommerce.php, WooCommerce CSS)" or "No — Skip WooCommerce support"
- If YES: Keep `inc/woocommerce.php`, copy WooCommerce CSS files from source (`woocommerce.css`, `custom-woocommerce.css`, `custom-booking.css`) when they exist, uncomment WooCommerce imports in `app.css`, and keep the conditional require in `functions.php`
- If NO: Delete `inc/woocommerce.php`, `woocommerce.css` from theme root, and remove the WooCommerce conditional require from `functions.php`

### Question 4: Contact Form 7 Support
Ask: "Do you want to include Contact Form 7 CSS support?"
- If YES: Copy `contactForm7.css` when it exists in `{css-dir}` (create a minimal one otherwise) and import it in `app.css`
- If NO: Skip it

### Question 5: Extra pages (only if `{html-pages}` has more than one page)
Ask which of the extra pages should become what:
- "Page template" → `page-templates/template-{name}.php` with the static markup
- "Custom post type single" → note it for the dynamic phase (do not build the CPT now)
- "Skip for now"

## Step 1: Read the Source

Read and analyze the source folder:
1. Every file in `{html-pages}` — identify the shared parts (header, footer, contact blocks) and each page's own sections
2. `{entry-js}` and every module it imports in `{js-dir}` — Alpine data/stores, Swiper instances, maps, scroll handlers, animations
3. Every CSS file in `{css-dir}` — theme tokens, custom utilities, components, imports
4. Files in `{data-dir}` — what the JS renders from data (these are candidates for CPTs/fields later)
5. `vite.config.js` and `package.json`
6. List `{img-root}` — available images

Note anything **rendered by JavaScript from data** (cards built from a JS array, pages built from JSON). Port the JS as-is so the theme keeps working, and list these parts in the final report as candidates for WordPress data (CPT, custom fields, WP_Query).

## Step 2: Clone Underscores

Clone the Underscores starter theme into the WordPress themes directory:

```bash
cd "wp-content/themes" && git clone https://github.com/Automattic/_s.git {theme-name}
```

Then immediately remove the `.git` directory:
```bash
rm -rf "wp-content/themes/{theme-name}/.git"
```

## Step 3: Rename _s to Theme Name

Replace ALL references of `_s` with the theme name. This is a multi-pattern replacement:

```bash
# In all PHP files:
find . -name "*.php" -exec sed -i "s/'_s'/'{theme-name}'/g" {} +
find . -name "*.php" -exec sed -i "s/\"_s\"/\"{theme-name}\"/g" {} +
find . -name "*.php" -exec sed -i "s/_s_/{theme-name}_/g" {} +
find . -name "*.php" -exec sed -i "s/_s-/{theme-name}-/g" {} +
find . -name "*.php" -exec sed -i "s/ _s/ {theme-name}/g" {} +
```

**CRITICAL**: The above sed commands do NOT catch `_S_VERSION` (uppercase). You MUST also:
```bash
find . -name "*.php" -exec sed -i "s/_S_VERSION/{THEME-NAME}_VERSION/g" {} +
```
Where `{THEME-NAME}_VERSION` uses the uppercase version of the theme name (e.g., `MYTHEME_VERSION`).

**VERIFY** with: `grep -r "_S_VERSION" .` and `grep -r "_s" . --include="*.php"` — both should return empty.

## Step 4: Clean Up Underscores Files

Delete files that will be replaced by the Vite build system:

```bash
rm -rf sass/
rm -f style-rtl.css js/customizer.js js/navigation.js
rm -f composer.json phpcs.xml.dist .eslintrc .stylelintrc.json
rm -f README.md LICENSE
rmdir js/ 2>/dev/null
```

If WooCommerce support was declined, also:
```bash
rm -f inc/woocommerce.php woocommerce.css
```

## Step 5: Copy Source Files

The theme always uses `src/js`, `src/css`, `src/data` and `public/img`, whatever the source layout was:

```bash
mkdir -p src/js src/css public
cp -r {js-dir}/. src/js/
cp -r {css-dir}/. src/css/
[ -d "{data-dir}" ] && mkdir -p src/data && cp -r {data-dir}/. src/data/
cp -r {public-dir}/. public/
cp {source}/<lockfile of {pm}> ./
```

Then fix the relative imports that changed with the move (for example `import data from '../data/x.json'` still works if `{data-dir}` was next to `{js-dir}`; `import '../css/app.css'` still works if CSS was next to JS). Grep the copied JS for `from '` and `import '` and check every relative path resolves.

## Step 6: Create Build System Files

### `package.json`
Write the same `package.json` as the source (same dependencies) with only `dev` and `build` scripts (`vite` and `vite build`). Keep `"type": "module"` if the source has it.

### `vite.config.js`
Write the Vite config adapted for WordPress (no HTML input):

**CRITICAL**: Use `rollupOptions.input` as an OBJECT `{ app: 'js/app.js' }`, NOT a string. A string causes the dev server to fail with "failed to resolve rollupOptions.input". If `{entry-js}` had another file name, use it here (`js/<name>.js`).

```js
import { defineConfig } from 'vite';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
    root: './src',
    publicDir: '../public',
    build: {
        manifest: true,
        outDir: '../dist',
        emptyOutDir: true,
        assetsDir: 'assets',
        rollupOptions: {
            input: { app: 'js/app.js' },
            output: {
                assetFileNames: (assetInfo) => {
                    const info = assetInfo.names[0].split('.')
                    let extType = info[info.length - 1]
                    if (/png|jpe?g|svg|gif|tiff|bmp|ico/i.test(extType)) {
                        extType = 'img'
                    } else if (/woff|woff2/.test(extType)) {
                        extType = 'css'
                    }
                    return `assets/${extType}/[name]-[hash][extname]`
                },
                chunkFileNames: 'assets/js/[name]-[hash].js',
                entryFileNames: 'assets/js/[name]-[hash].js',
            },
        },
    },
    server: { strictPort: true, port: 3000, cors: true },
    plugins: [tailwindcss()],
    resolve: { alias: { '@': '/src/js' } },
});
```

If the CSS is imported from the JS entry (`import '../css/app.css'`), keep that: the manifest entry `js/app.js` will then list the CSS in its `css` array. If the source linked the CSS from HTML instead, add `import '../css/app.css';` at the top of `src/js/app.js`.

### `.gitignore`
```
/node_modules
/dist
.DS_Store
```

## Step 7: Configure Tailwind CSS v4 Source Scanning

**CRITICAL**: Tailwind CSS v4 only scans files inside Vite's `root` (`./src`) by default. PHP templates are OUTSIDE `src/`, so Tailwind won't detect their classes and the CSS output will be incomplete.

In `src/css/app.css`, modify the Tailwind import to include the theme folder:

```css
@import "tailwindcss" source("../../../{theme-name}");
```

The `source()` path is relative to the CSS file and must point to the theme's root directory so Tailwind scans all PHP files. Keep every other line of the source `app.css` (`@theme` tokens, `@plugin`, `@utility`, components) unchanged.

## Step 8: Rewrite `style.css`

Replace ALL content with only the theme metadata header (no CSS rules):

```css
/*
Theme Name: {Theme Display Name}
Theme URI: {theme-uri}
Author: {author}
Author URI: {author-uri}
Description: {description}
Version: 1.0.0
Tested up to: 6.7
Requires PHP: 7.4
License: GNU General Public License v2 or later
License URI: LICENSE
Text Domain: {theme-name}
Tags: custom-menu, featured-images, threaded-comments, translation-ready
*/
```

## Step 9: Rewrite `functions.php`

Replace the `{theme-name}_scripts()` function with a Vite asset loader:

1. **Define version constant**: `define('{THEME_NAME}_VERSION', '1.0.0');`
2. **Keep**: `{theme-name}_setup()`, `register_nav_menus`, theme supports, widget registration, all `require` statements for `inc/` files
3. **Remove**: The old `wp_enqueue_style` for `style.css`, `wp_style_add_data` for RTL, `wp_enqueue_script` for `navigation.js`
4. **Add `{theme-name}_vite_assets()`**:
   - If `VITE_DEV` constant is true: enqueue `@vite/client` and the entry from `http://localhost:3000/`
   - Else: read `dist/.vite/manifest.json`, enqueue hashed CSS/JS from the manifest entry for the JS entry (`js/app.js`)
5. **Add `script_loader_tag` filter**: Add `type="module"` to Vite script tags
6. **Add Google Fonts enqueue**: exactly `{fonts}` from the source `<head>` (same families and weights), with the preconnect links in `header.php`
7. **Expose the asset base URL to JS** (see Step 13): `wp_add_inline_script` (before the app script) with `window.THEME = { assets: '<?php echo esc_url( get_theme_file_uri( 'dist/' ) ); ?>' };`
8. **If NO WooCommerce**: Remove the `if (class_exists('WooCommerce'))` require block

## Step 10: Rewrite `header.php`

Convert the `<header>` section of the main HTML page to WordPress PHP:

- `<!doctype html><html <?php language_attributes(); ?>>`
- `<head>` with `wp_head()`, Google Fonts preconnect links
- `<body <?php body_class('...'); ?>>` keeping the **source** `<body>` classes and Alpine attributes (do not invent new ones)
- `<?php wp_body_open(); ?>`
- Logo: `<img src="<?php echo esc_url(get_theme_file_uri('dist/img/{logo-path}')); ?>">` (keep subfolders, e.g. `dist/img/hcr/logo.png`)
- Navigation:
  - **Simple menu** (plain list of links, optionally one dropdown level): `wp_nav_menu(['theme_location' => 'menu-1', 'container' => false, 'menu_class' => '{desktop-menu-classes}'])` for desktop and a second one for mobile.
  - **Mega menus, menus with images, columns or Alpine state** (`x-data`, `@mouseenter`, panels with several lists): do **not** flatten them into `wp_nav_menu()`. Move the source markup into `template-parts/header/mega-menu.php` as static PHP (links with `esc_url`), keep the Alpine attributes, and add a `// TODO: dynamic menu (walker or fields)` comment. Report it as a dynamic-phase item.
- Keep every Alpine/JS hook of the source header (`x-data`, `@click.outside`, `js-*` classes, drawers) unchanged.

## Step 11: Rewrite `footer.php`

Convert the `<footer>` section of the main HTML page to WordPress PHP:

- All static content from the source footer, plus anything the source places after `</footer>` (floating buttons, chat bubbles)
- Images with `get_theme_file_uri('dist/img/...')`
- Dynamic year: `<?php echo esc_html(wp_date('Y')); ?>`
- `<?php wp_footer(); ?>` before `</body>`
- Close `</body></html>`

## Step 12: Create `front-page.php` and the extra pages

### `front-page.php`
Create a new file with all content sections of the main HTML page (everything between header and footer):

```php
<?php get_header(); ?>
<!-- All sections from the main page -->
<?php get_footer(); ?>
```

- Sections that repeat across pages (contact block, newsletter) go to `template-parts/<name>.php` and are included with `get_template_part()`.
- Keep `data-*` hooks and `id`s the JS relies on (`[data-listings]`, `[data-map-search]`, `#advanced-search`, etc.).
- Inline JSON-LD (`<script type="application/ld+json">`) is kept as-is in the template for now.

### Extra pages (from Question 5)
For each page chosen as "Page template", create `page-templates/template-{name}.php` with the header `/* Template Name: {Name} */`, its own sections, and `get_header()`/`get_footer()`. Pages rendered by JS from data keep their mount element (e.g. `<div data-community></div>`) so the ported JS still renders them.

### Asset paths in templates
- `./img/X`, `img/X` or `/img/X` → `<?php echo esc_url(get_theme_file_uri('dist/img/X')); ?>`
- Inline background images: `url('<?php echo esc_url(get_theme_file_uri('dist/img/X')); ?>')`
- Internal links between static pages (`/community.html?c=x`, `/#section`) → `home_url('/...')` with a `// TODO` where the final URL depends on the dynamic phase.

## Step 13: Fix asset paths inside JS and data

Absolute image paths in JS or JSON (`'/img/...'`) break in WordPress, because the site root is not the theme folder. After copying:

1. Grep `src/js` and `src/data` for `'/img/`, `"/img/` and `` `/img/ ``.
2. Add a helper in `src/js/` (e.g. `asset.js`): `export const asset = (p) => (window.THEME?.assets ?? '/') + p.replace(/^\//, '');`
3. Wrap every image path used at runtime with `asset(...)` (in templates built with template strings, and when reading paths from JSON).
4. Remote URLs (`https://...`) are left unchanged.

## Step 14: Build & Verify

```bash
cd "wp-content/themes/{theme-name}"
{pm} install
{pm} run build
```

Verify:
1. `dist/.vite/manifest.json` exists with an entry for the JS entry containing a `css` array
2. `dist/assets/css/` and `dist/assets/js/` contain hashed files
3. `dist/img/` contains all images from `public/img/`, with the same subfolders
4. `grep -r "/img/" src/js src/data` only shows paths wrapped in `asset(...)`

## Step 15: Post-Setup Instructions

Tell the user:
1. Activate the theme in WP Admin > Appearance > Themes
2. Create a page and set it as static front page in Settings > Reading
3. Create a menu in Appearance > Menus and assign to "Primary" (only for the menus converted with `wp_nav_menu()`)
4. For development: add `define('VITE_DEV', true);` to `wp-config.php` and run `{pm} run dev`
5. For production: run `{pm} run build` (remove or set `VITE_DEV` to false)
6. **Dynamic-phase list**: every part still static or rendered by JS from data (mega menus, data-driven cards, JS-rendered pages, forms with `action="#"`), with a one-line suggestion each (CPT, custom fields, `WP_Query`, walker, Contact Form 7). Suggest planning that phase with `/grill-with-docs`.

## Important Rules

- Always use `esc_url()` for image URLs and `esc_html()` for text output in PHP templates
- Keep ALL Underscores template files (index.php, page.php, single.php, archive.php, search.php, 404.php, comments.php, sidebar.php, template-parts/) — only rename prefixes
- The `inc/` directory files (template-tags.php, template-functions.php, customizer.php, custom-header.php) are kept and renamed
- Use `get_theme_file_uri()` for all asset paths (not `get_template_directory_uri()`)
- The Vite manifest path is `dist/.vite/manifest.json` (Vite 5+ places it inside `.vite/` subfolder)
- Port the design exactly: same classes, same markup, same Alpine/JS hooks. This skill converts; it does not redesign.
- Use the detected `{pm}` in every command; never switch package managers.
