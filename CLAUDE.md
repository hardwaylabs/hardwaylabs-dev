# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This is a Hugo static site generator project for Hard Way Labs (hardwaylabs.dev).

## Common commands

### Development

```bash
# Start local development server
hugo server

# Start development server with drafts
hugo server -D

# Start development server on custom port
hugo server -p 8080
```

### Building

```bash
# Build the site
hugo

# Build with drafts included
hugo -D

# Build with verbose output
hugo -v
```

### Content creation

```bash
# Create new content
hugo new content/posts/my-post.md

# Create new page
hugo new content/about.md
```

## Project structure

This is a standard Hugo project with the following key directories:

- `content/` - Markdown content files for the site
- `layouts/` - HTML templates for rendering content
- `static/` - Static assets served directly (images, CSS, JS)
- `assets/` - Assets that need processing (SCSS, TypeScript, etc.)
- `themes/` - Hugo themes directory
- `archetypes/` - Content templates for new pages
- `hugo.toml` - Main configuration file

## Configuration

The site is configured in `hugo.toml` with:
- Base URL: https://hardwaylabs.dev/
- Language: en-us
- Title: Hard Way Labs
- Theme: Hextra (modern documentation theme)