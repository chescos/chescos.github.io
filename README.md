## chescos.me

The personal website at [chescos.me](https://www.chescos.me): one static page with a headline and links to
[csgoskins.gg](https://csgoskins.gg) and [keys.gg](https://keys.gg).

## Files

| File | Purpose |
|------|---------|
| `index.html` | The page, with the script that tilts the stickers toward the pointer |
| `style.css` | The styles of the page and the 404 page |
| `404.html` | The page GitHub Pages shows for every unknown address |
| `favicon.svg` | The icon in the browser tab |
| `fonts/unbounded.woff2` | [Unbounded](https://fonts.google.com/specimen/Unbounded), self-hosted, under the SIL Open Font License |
| `CNAME` | The custom domain of GitHub Pages |
| `.nojekyll` | Makes GitHub Pages serve the files as they are |

## Development

There is no build step. The pages load their files from the root of the domain, so they need a web server
instead of being opened as a file:

```bash
python3 -m http.server 8000
```

The page then runs at `http://localhost:8000`.

## Deployment

GitHub Pages serves the `master` branch, so every push to `master` is live a minute later.
