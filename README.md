# OSMR — One Sentence Media Reviews

Static [Hugo](https://gohugo.io) site (custom theme in `layouts/` + `assets/style.css`; the only JS is the [Pagefind](https://pagefind.app) search on `/search/`) migrated from Blogger (www.osmr.org).

**Hugo version: extended v0.171.1** (`HUGO_VERSION=0.171.1` — set this env var in Cloudflare Pages).

## Install Hugo (no sudo)

    V=0.171.1
    curl -sL https://github.com/gohugoio/hugo/releases/download/v$V/hugo_extended_${V}_linux-amd64.tar.gz | tar xz -C ~/.local/bin hugo

## Writing a review

- **Admin:** [osmr.org/admin/](https://osmr.org/admin/) is [Sveltia CMS](https://github.com/sveltia/sveltia-cms) (`static/admin/`). Saving a review commits a new `content/posts/<slug>.md` to `main`. See the comments in `static/admin/config.yml` for how sign-in works.
- **By hand:** add `content/posts/<slug>.md` with `title`, `date`, `tags` (e.g. `["book"]`) and the sentence as the body, then push.

A push to `main` only goes live once Cloudflare Workers Builds is connected (below). Until then, run the deploy command yourself.

## Feed

`/index.xml` is RSS from `layouts/rss.xml`: Hugo's built-in template with a `<category>` per tag and the full review in `<description>`. `qslambda/syndicate.py` reads it every night, so keep both of those. The old Blogger feed path `/feeds/posts/default` redirects here.

## Import from Blogger

    python3 scripts/import_blogger.py

Stdlib-only. Pages through `/feeds/posts/default?alt=json`, regenerates `content/posts/*.md` (title, date, tags, `aliases` = old Blogger path so old links redirect), and fails if the written count differs from the feed total. Comments are not imported. Re-running overwrites generated posts, so don't hand-edit posts and then re-import.

## Build / preview

    scripts/build.sh       # hugo --minify, then npx -y pagefind --site public  (needs Node/npx)
    hugo server            # http://localhost:1313 (no search index; run build.sh and serve public/ to test search)

Search is [Pagefind](https://pagefind.app): static and client-side, no server. `build.sh` indexes review title, text and tags (only pages carrying `data-pagefind-body`, i.e. single reviews) into `public/pagefind/`. The header box submits to `/search/?q=…`, which renders the Pagefind UI. `public/pagefind/` is generated, so never commit it.

## Deploy (Cloudflare Workers static assets)

`wrangler.jsonc` serves `public/` as static assets. Deploy with:

    scripts/build.sh && npx wrangler deploy

**Automatic deploys** (needed for the admin): in the Cloudflare dashboard go to Workers & Pages → `osmr` → Settings → Build → Connect to Git (`elialbert/osmr`, branch `main`). Use build command `scripts/build.sh`, deploy command `npx wrangler deploy`, and build variable `HUGO_VERSION=0.171.1`. More generally, if deploying through Cloudflare's Git integration, set the build command to `scripts/build.sh` (Hugo extended v0.171.1 on PATH or `HUGO_VERSION=0.171.1`, Node available), with output directory `public`.

Old Blogger URLs (`/YYYY/MM/slug.html`) are emitted as HTML meta-refresh redirect pages to `/posts/slug/`. Blogger label URLs (`/search/label/x`) redirect to `/tags/x/` via the generated `static/_redirects`.
