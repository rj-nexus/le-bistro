# Changelog

All notable changes to Le Bistro will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

Nothing planned yet — stay tuned.

## [0.3.0] — 2026-12-23

### Added

**Footer**

- Brand buttons for Tripadvisor, Google Maps and Yandex Maps in place of generic icons. Tripadvisor and Google Maps load from Simple Icons, and Yandex Maps uses `public/images/brands/yandex-maps.svg` when present and a neutral map icon otherwise
- Striped French awning along the top edge
- Candle-light glow that follows the cursor
- Slowly rotating dotted ring around the logo
- Dotted menu leaders on hover, like a restaurant carte
- Live "Open now / Closed now" sign based on the opening hours and a configurable time zone

**Scroll storytelling**

- Hero: pinned scroll scene with letters that scatter, vine leaves that sweep across the screen and a photo that closes into an arched window
- Concept: image stays pinned while text blocks change, with a glass of wine that fills as you scroll
- Story: pinned quote where words are colored one by one and wide, pill-shaped photos appear in order

**New decorations and effects**

- Season: croissant and coffee cup decoration with continuously drifting steam, word-by-word headline reveal
- Hours: slowly rotating "Bon Appétit · Paris" seal and softly marching line art
- Glasses: infinite carousel of coffee cups or wine glasses, hover fill effect, bubbles and steam on hover only
- Filled Text Hero: letters arrive one by one when the section scrolls into view

**Content**

- French bistro default copy for the Filled Text Hero, Hours and Story widgets
- Optional punctuation field after each Story phrase (`phrase_N_after`)
- `bg_color` and `text_color` settings for the Story widget

**Documentation**

- README rewritten with a clearer structure, a widget overview table and updated feature descriptions

### Changed

- Video Banner now reveals the whole banner (video, overlay and text) from the center to the edges in one motion
- Video Banner requests the video as soon as the page loads and plays it while the reveal runs, so it is ready when the animation ends
- Video Banner embeds (Vimeo and YouTube) no longer use lazy loading
- Story photos now follow their own phrase instead of preceding it, and the section fits one screen while pinned
- Story default background is `#f0c988` with dark brown text when no colors are set
- Filled Text Hero auto-fit is now on by default and falls back to multiple lines when a single line would be too small
- Filled Text Hero default palette uses warm gold, brown and caramel tones
- Hours keeps the opening hours on a single line and shrinks the font to fit instead of wrapping
- Hours default copy now describes an evening French bistro (18:00 – 23:00)
- Season link buttons are aligned to opposite sides, left and right, with matching arrows and an animated underline
- Glasses cards are enlarged to roughly three per screen with tighter spacing, and the pagination dots are removed

### Fixed

- Concept image not staying pinned because the section used `overflow: hidden`. It now uses `overflow: clip`
- Concept image cut off by the site header. The pinned area now respects `--lbc-top`
- Glasses carousel not moving because it relied on Alpine.js bindings that are not loaded. It now uses plain CSS and JavaScript
- Story image and punctuation order that produced commas in the wrong places

### Removed

- Video Banner shimmer poster, loading bar and the "wait until the video is ready" step
- Story call-to-action button
- Hours typewriter animation and glowing letter effects

## [0.2.0] — 2026-12-23

### Added

**Public Menu System**

- Locale-prefixed public routes (`/menu`, `/en/menu`, `/az/menu`, etc.)
- `publicMenu()` and `publicMenuDetail()` controller methods with eager loading
- Custom `Menu Page` template with ghost title, script subtitle, category sections and hover overlay cards
- Menu page registered in `theme.json` custom_templates

**New Widgets**

- `LeBistroStoryCardWidget` — city-sketch background with SVG fallback generator, centered logo, full-bleed terracotta card, scroll-triggered reveal
- `LeBistroFooterV2Widget` — editorial footer with typewriter sign-off, animated rule, staggered columns, dark bottom bar
- `LeBistroVideoHeroWidget` — rounded video hero with badge, serif title, three-layer video priority (file > link > poster), center-out reveal
- `LeBistroVideoHeroV2Widget` — enhanced V2 with line-by-line title reveal, shimmer poster, loading bar, mobile aspect ratio, privacy-friendly YouTube embed
- `LeBistroGuestsWidget` — ghost heading, typewriter script sign-off, staggered testimonial cards

**Guests & Countries System**

- New models: `LeBistroGuest`, `LeBistroGuestTranslation`, `LeBistroCountry`
- Migrations: `lb_countries`, `lb_guests` (with `country_id` FK), `lb_guests_translations`
- Two-tab admin interface (Guests + Countries) with Tailwind CSS
- Country selector with emoji flag or uploaded image
- Full CRUD for guests and countries from a single page
- Media handling: image upload, video upload, YouTube/Vimeo/direct URL
- Model-backed widget — no widget bloat even with 120+ guests

**Menu Admin CRUD**

- Full admin dashboard for menu items, categories and tags
- Translations, image uploads, prices, calories, weight, ingredients, allergens
- Tag system with custom colors and icons

**Custom Templates**

- `Menu Page` — multi-column menu layout with hover overlays
- `Reservation Page` — full-width layout for booking forms
- `Full Width` — edge-to-edge content

**Infrastructure**

- `LeBistroGuestsController` with Guests and Countries CRUD
- All widget files registered via `require_once` in ServiceProvider
- `maybeRunMigrations()` simplified — Laravel handles pending migrations naturally
- `users` icon SVG added to `iconSvg()` helper
- Guests admin menu entry registered (position 30)

**Documentation**

- Comprehensive `README.md` with features, installation, admin panel docs, custom templates and multilingual support
- Logo updated to `screenshot.webp` via jsDelivr CDN

### Changed

- `theme.json` — removed duplicate `provides.admin_menu` (now handled by ServiceProvider filter)
- StoryCard bottom card uses viewport-bleed technique for true full-width
- VideoHero iframe uses aspect-aware cover sizing for Vimeo/YouTube

### Fixed

- Missing `LeBistroCountry` model causing admin panel crash
- Widget files not being required, preventing registration in builder
- Duplicate admin menu entries from `theme.json` and ServiceProvider

## [0.1.0-beta] — 2026-12-20

### Added

**Theme Foundation**

- Initial Le Bistro theme structure with RJ Nexus compatibility
- `LeBistroServiceProvider` with migration, view, route and widget registration
- `theme.json` with customizer sections (colors, typography, layout, blog, header, footer, social)

**First Widget**

- `LeBistroHeroWidget` — the original cinematic hero that started it all

**Core Models**

- `LeBistroMenuCategory`, `LeBistroMenuCategoryTranslation`
- `LeBistroMenuTag`, `LeBistroMenuTagTranslation`
- `LeBistroMenuItem`, `LeBistroMenuItemTranslation`

**Migrations**

- `lb_menu_categories`, `lb_menu_categories_translations`
- `lb_menu_tags`, `lb_menu_tags_translations`
- `lb_menu_items`, `lb_menu_items_translations`

**Admin Menu**

- "Le Bistro" entry in admin sidebar (position 25)

**Design System**

- Le Bistro palette: cream (`#faf6f0`), dark coffee (`#2d2418`), terracotta (`#b05c3a`), pale gold (`#e8d5c4`), burgundy (`#8b2635`)
- Typography: Playfair Display (headings), Inter (body)
- `prefers-reduced-motion` accessibility support