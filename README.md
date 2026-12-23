<div align="center">

# Le Bistro

**An elegant, warm, builder-first restaurant theme for [RJ Nexus](https://rjnexus.org)**

Built for bistros, cafés, restaurants and culinary storytellers.

![Version](https://img.shields.io/badge/version-1.0.0-B05C3A)
![RJ Nexus](https://img.shields.io/badge/RJ%20Nexus-%E2%89%A5%201.8.6-B05C3A)
![PHP](https://img.shields.io/badge/PHP-%E2%89%A5%208.2-777BB4)
![License](https://img.shields.io/badge/license-MIT-2D2418)

</div>

> [!NOTE]
> **Stable release.** Le Bistro is production-ready. On activation it generates starter content (pages, menus, header and footer) and gives you 14+ interactive widgets to build with, from a cinematic video banner to a candle-lit footer under a striped awning.

---

## Contents

- [About](#about)
- [Features](#features)
- [Widgets](#widgets)
- [Requirements](#requirements)
- [Installation](#installation)
- [Getting started](#getting-started)
- [Admin panel](#admin-panel)
- [Custom templates](#custom-templates)
- [Multilingual](#multilingual)
- [Support](#support)
- [License](#license)

## About

Le Bistro is a highly customizable theme inspired by French bistro culture. It integrates deeply with RJBuilder, so you control the layout, colors and content from the admin panel without writing code. Every section is designed to feel like a page from a hand-written menu card: warm, unhurried and a little theatrical.

## Features

### Design

| Feature | Description |
|---------|-------------|
| **Warm palette** | Cream, terracotta, pale gold and burgundy, a palette that feels like candlelight. |
| **Cinematic video banner** | A banner that grows from the center to the edges. The video is requested as soon as the page loads, so it is already playing when the animation ends. |
| **Scroll-driven storytelling** | Pinned sections where words light up one by one and photos appear in sequence as you scroll. |
| **Parisian details** | Striped awning, croissant and steaming coffee cup, a rotating "Bon Appétit" seal and a live "Open now" sign. |
| **Dynamic Customizer** | Live CSS variables for colors, typography and layout. |
| **Custom 404 page** | An animated 404 page that matches the theme. |

### Content and widgets

| Feature | Description |
|---------|-------------|
| **RJBuilder integration** | 14+ interactive widgets made for restaurants and cafés. |
| **Starter content** | Home, About, Menu and Contact pages, menus and Header/Footer templates are created on activation. |
| **Menu system** | Full admin CRUD for menu items, categories and tags with translations and image uploads. |
| **Guests and Countries** | A model-backed testimonial system. Add 120+ guests without bloating the widget. Country selector with emoji or uploaded flag. |
| **Interactive elements** | Letter-by-letter reveals, scroll-triggered sections, hover fills on glass cards and an infinite photo carousel. |
| **Custom templates** | Menu Page, Reservation Page and Full-Width templates. |

### Platform

| Feature | Description |
|---------|-------------|
| **Multilingual** | Compatible with all 38 RJ Nexus languages, with automatic RTL support. |
| **Performance** | Pure CSS animations and minimal JavaScript. |
| **Accessibility** | `prefers-reduced-motion` support on every animated widget. |

## Widgets

| Widget | What it does |
|--------|--------------|
| **Header** | Builder-driven header with a default logo fallback. |
| **Video Banner** | Center-out reveal with an eager-loading video (file, Vimeo or YouTube) and a poster fallback. |
| **Filled Text Hero** | Every letter of the headline is a window to its own photo. Long text shrinks to fit, and letters arrive one by one. |
| **Concept** | A pinned photo with alternating text blocks and a glass of wine that fills as you scroll. |
| **Story** | A pinned quote where words are colored one by one and wide, pill-shaped photos appear in between. |
| **Season** | A script headline, two columns with aligned links, a croissant and a coffee cup with drifting steam. |
| **Hours** | A ghost headline, hand-written opening hours that always stay on one line and a slowly turning seal. |
| **Glasses** | An infinite carousel of coffee cups or wine glasses. On hover the photo pours into the glass. |
| **Footer** | Striped awning, a candle-light glow that follows the cursor, a live open-now sign and map and review links. |

## Requirements

| Requirement | Version |
|-------------|---------|
| RJ Nexus | `>= 1.8.6` |
| PHP | `>= 8.2` |

## Installation

1. Clone or download this repository into the RJ Nexus themes directory:

   ```bash
   cd rj-content/themes
   git clone https://github.com/rj-nexus/le-bistro.git
   ```

2. Go to **Admin Panel > Appearance > Themes**.
3. Find **Le Bistro** and click **Activate**.
4. Migrations run automatically on activation, so no manual setup is needed.

## Getting started

1. Go to **Admin Panel > RJBuilder**.
2. Create a new **Template** or **Page**.
3. Add Le Bistro widgets such as Video Banner, Story and Hours to build your layout visually.
4. Go to **Admin Panel > Le Bistro** to manage your menu items, categories and tags.
5. Go to **Admin Panel > Guests** to manage testimonials and countries.

## Admin panel

Le Bistro adds two sections to the admin sidebar:

| Section | Route | Description |
|---------|-------|-------------|
| **Le Bistro** | `/admin/le-bistro` | Menu dashboard with items, categories and tags. |
| **Guests** | `/admin/le-bistro/guests` | Two-tab interface for guests and countries. |

### Menu management

- Add, edit and delete menu items with translations, images, prices, calories, weight, ingredients, allergens and tags.
- Organize items into categories with icons and sort order.
- Create tags with custom colors and icons for dietary labels (vegan, gluten-free, spicy and so on).

### Guests and Countries

- Add unlimited guest testimonials with name, role, quote, meta and media (image or video from upload, YouTube, Vimeo or a direct URL).
- Manage a separate countries list with emoji or uploaded flag images.
- The widget reads from the model, so there is no widget bloat even with 120+ guests.

## Custom templates

Le Bistro ships with three custom page templates:

| Template | ID | Description |
|----------|----|-------------|
| **Menu Page** | `menu` | Elegant multi-column menu layout with categories and hover overlays. |
| **Reservation Page** | `reservation` | Full-width layout optimized for booking forms. |
| **Full Width** | `full-width` | Edge-to-edge content without container padding. |

To use a template, create a new page and select it from the **Template** dropdown.

## Multilingual

Le Bistro supports all 38 RJ Nexus languages out of the box. Public routes use locale prefixes:

| URL | Language |
|-----|----------|
| `/menu` | Default language |
| `/en/menu` | English |
| `/az/menu` | Azerbaijani |
| `/fr/menu` | French |
| `/ru/menu` | Russian |
| `/ja/menu` | Japanese |
| `/zh/menu` | Chinese |
| `/he/menu` | Hebrew (RTL) |

Menu items, categories, tags and guest testimonials all have per-locale translations stored in separate translation tables.

## Support

Found a bug, have a feature request or need help? [Open an issue](https://github.com/rj-nexus/le-bistro/issues) on GitHub.

## License

Le Bistro is released under the **MIT License**.

| You can | You cannot |
|---------|------------|
| Use the theme on unlimited personal and commercial websites | Hold the author liable |
| Modify the source code | Remove the copyright notice |
| Distribute modified versions | Sublicense the code |

See the [LICENSE](LICENSE) file for details.

<div align="center">

Crafted with love in Paris

</div>