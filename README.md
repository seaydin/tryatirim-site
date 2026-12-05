# tryatirim-site

The website of the TRYatırım app, served at <https://tryatirim.app>. Plain HTML and CSS: no build step, no JavaScript, nothing loaded from other sites.

| File | What it is |
| --- | --- |
| `index.html` | Home page |
| `privacy/index.html` | Privacy policy, at `/privacy` |
| `404.html` | Shown for any address that does not exist |
| `styles.css` | The one stylesheet, light and dark |
| `_headers` | Security headers Cloudflare Pages adds to every response |
| `_redirects` | Serves the policy at `/privacy` without a redirect |
| `robots.txt` | Lets every search engine in |

## Publishing

Cloudflare Pages is connected to this repository and publishes the `main` branch as it is: the build command is empty and the output directory is `/`.

To change a text:

1. Edit the page. For the privacy policy, change the "Son güncelleme" date too, both the text and the `datetime` attribute.
2. Commit and push to `main`.
3. Cloudflare publishes it by itself, usually within a minute.

## Previewing

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. `_headers`, `_redirects` and `404.html` only take effect on Cloudflare.
