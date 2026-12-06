# OSMR — One Sentence Media Reviews

Static [Hugo](https://gohugo.io) site (custom theme in `layouts/` + `assets/style.css`, no JS) migrated from Blogger (www.osmr.org).

**Hugo version: extended v0.171.1** (`HUGO_VERSION=0.171.1` — set this env var in Cloudflare Pages).

## Install Hugo (no sudo)

    V=0.171.1
    curl -sL https://github.com/gohugoio/hugo/releases/download/v$V/hugo_extended_${V}_linux-amd64.tar.gz | tar xz -C ~/.local/bin hugo

## Import from Blogger

    python3 scripts/import_blogger.py

Stdlib-only. Pages through `/feeds/posts/default?alt=json`, regenerates `content/posts/*.md` (title, date, tags, `aliases` = old Blogger path so old links redirect), and fails if the written count differs from the feed total. Comments are not imported. Re-running overwrites generated posts, so don't hand-edit posts and then re-import.

## Build / preview

    hugo --minify          # output in public/
    hugo server            # http://localhost:1313

## Deploy to Cloudflare Pages

- Build command: `hugo --minify`
- Build output directory: `public`
- Environment variable: `HUGO_VERSION=0.171.1`

Old Blogger URLs (`/YYYY/MM/slug.html`) are emitted as HTML meta-refresh redirect pages to `/posts/slug/`. Blogger label URLs (`/search/label/x`) redirect to `/tags/x/` via the generated `static/_redirects` (Cloudflare Pages format).
