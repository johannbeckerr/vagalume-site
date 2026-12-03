# vagalume-site

The website for [Vagalume](https://www.vagalumeapp.com), a free menu bar app for the light on the lid of the MacBook Pro.

- `index.html`: the landing page (six languages, styles and script inline)
- `privacy/index.html`: the privacy policy
- `vercel.json`: sends the old `/Vagalume.zip` address to the latest release

The app itself is not in this repository. Each version is a GitHub release with
the notarized build attached as `Vagalume.zip`; the Download buttons point to
the latest one, and the page shows the total download count once it reaches 100.
- `icon.png`: the app icon

A static site with no build step. Pushing to `main` deploys it on Vercel.

To preview it locally:

```sh
python3 -m http.server 8765
# open http://127.0.0.1:8765/
```
