# fjallupplevelser.com (static mirror)

Static snapshot of the former WordPress site, served as-is (no build step).

- GitHub Pages: Settings → Pages → deploy from branch, root `/`. `.nojekyll` is included.
- Cloudflare Pages: no build command, output directory `/`.
- Custom domain: add a `CNAME` file (GitHub Pages) or attach the domain in Cloudflare.

Links are relative/root-relative, so the site must be served from a domain root.
Dynamic WP features (search, booking, forms, wp-json) are not functional in the static copy.
