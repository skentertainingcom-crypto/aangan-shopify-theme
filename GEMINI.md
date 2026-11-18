# Shopify Theme Development Guidelines (Online Store 2.0)

## Project Overview
Custom Shopify Online Store 2.0 theme built autonomously on Android Termux using Shopify CLI and GitHub CLI.
- **Tech Stack:** Shopify Liquid, JSON templates, Vanilla JS (ES6+ Web Components), BEM CSS3.
- **Validation:** `shopify theme check`

## Core Rules
1. Use `.json` templates in `/templates/`, modular sections with `{% schema %}` and `presets` in `/sections/`, and `{% render 'snippet' %}` in `/snippets/`.
2. Never delete `config/settings_data.json`.
3. Use `image_url` and `image_tag` with `loading: 'lazy'` (use `loading: 'eager'` and `fetchpriority: 'high'` for above-the-fold hero banners).
4. Scope all CSS with `#shopify-section-{{ section.id }}` or BEM prefixes. Zero external JS libraries.
5. Always run `shopify theme check` and fix all errors before committing or finishing.
