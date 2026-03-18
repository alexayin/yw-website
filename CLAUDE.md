# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static website for Yinnovest, a founder-led investment and advisory firm. Deployed via GitHub Pages at `yinnovest.com`.

## Development

No build system or package manager. To serve locally, use any static file server:

```bash
python3 -m http.server 8080
# or
npx http-server
```

## Architecture

The entire site is a single file: `index.html`. All HTML structure, CSS styles (with custom properties), and JavaScript are inline in this one file.

**Sections** (navigable via anchor links): Hero → About → Portfolio → Services → Contact

**CSS custom properties** (defined in `:root`):
- `--primary: #1a365d`, `--secondary: #2c5282`, `--accent: #3182ce`
- Mobile breakpoint: `768px`

**Assets** are in `assets/images/` — founder photo and portfolio company logos.

## Deployment

Push to `main` branch deploys automatically via GitHub Pages. The `CNAME` file sets the custom domain to `yinnovest.com`.
