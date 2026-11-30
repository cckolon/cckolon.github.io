# carlkolon.com

This is my personal website, hosted with Cloudflare Pages and built with
[rustle](https://github.com/cckolon/rustle-blog).

## Deploying

`.github/workflows/deploy.yml` builds the site and uploads it to Cloudflare
Pages: pushes to `main` go to production, and pull requests get a preview.
The rustle version it uses is the tag on the `cckolon/rustle-blog@vX.Y.Z` step
in that file.

## Building

Install rustle:

```bash
cargo install --git https://github.com/cckolon/rustle-blog
```

Build the site into `_site/`:

```bash
rustle build
```

Or serve it locally at <http://127.0.0.1:4000> with live reload:

```bash
rustle serve
```

## Writing

- Posts go in `_posts/` as `YYYY-MM-DD-title.md`.
- Math is `$inline$` or `$$display$$`. Write a literal dollar sign as `\$`.
- Code goes in fenced blocks with a language name.
- Images are plain `![alt](/assets/media/...)`. rustle generates WebP
  variants and adds `srcset`, `width` and `height` at build time, so there is
  no need to convert or measure images by hand.
- A caption is a paragraph ending with a `{.img-caption}` line.

See the rustle README for templates and configuration (`rustle.toml`).
