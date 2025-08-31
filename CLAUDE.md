# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Slidev-based pitch deck for "Sticky: Stories That Stick" - a startup focused on transforming narratives into interactive physical products. The presentation follows a standard pitch deck structure with 11 slides covering introduction, problem, solution, market, demo, business model, team, competition, traction, vision, and contact.

## Development Commands

**Development server:**

```bash
npm run dev
# or
pnpm dev
```

This starts the Slidev development server with auto-open at http://localhost:3030

**Build for production:**

```bash
npm run build
# or
pnpm build
```

Generates static files in the `dist/` directory

**Export presentation:**

```bash
npm run export
# or
pnpm export
```

Exports the presentation to PDF or other formats

**Install dependencies:**

```bash
pnpm install
```

The project uses pnpm as the preferred package manager (as indicated in README.md)

## Architecture

**Slidev Framework:** The project uses Slidev, a Vue-based presentation framework that converts Markdown to slides.

**Main Configuration:**

- `slides.md` - Main slide configuration file that imports individual slide pages
- `pages/` - Directory containing individual slide markdown files (01-intro.md through 11-contact.md)
- `style.css` - Custom styling with Unbounded font for headings and Inter for body text
- `package.json` - Uses Slidev CLI v52.1.0 with multiple themes available

**Slide Structure:**
Each slide is a separate markdown file in the `pages/` directory following the naming convention `XX-topic.md`. Slides use frontmatter for layout configuration (e.g., `layout: image-right`).

**Styling:**

- Custom CSS uses Google Fonts (Unbounded for headings, Inter for body)
- Dark theme support with black background
- Brand-consistent typography with Unbounded font family

**Dependencies:**

- Slidev CLI and themes (default, seriph, apple-basic)
- Vue 3.5.18
- Playwright for testing/export functionality

## Deployment

The project is configured for multiple deployment platforms:

**Netlify:** Uses `netlify.toml` with Node.js 20, builds to `dist/`, includes SPA redirects
**Vercel:** Uses `vercel.json` with SPA rewrites, builds to `dist/`

Both platforms use `npm run build` as the build command and deploy the `dist/` directory.
