# vagalume-site

The website for [Vagalume](https://www.vagalumeapp.com), a free menu bar app for the light on the lid of the MacBook Pro.

- `index.html`: the landing page (six languages, styles and script inline)
- `privacy/index.html`: the privacy policy
- `Vagalume.zip`: the notarized build the Download button serves
- `icon.png`: the app icon

A static site with no build step. Pushing to `main` deploys it on Vercel.

To preview it locally:

```sh
python3 -m http.server 8765
# open http://127.0.0.1:8765/
```
