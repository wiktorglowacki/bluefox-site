# BlueFox for MorphOS — Hugo Website

Dark-only static Hugo site for **BlueFox for MorphOS** with zero JavaScript and zero external CDN dependencies.

## Build & Preview

```sh
hugo server -D
# or build static output to public/
hugo --minify
```

## Updating Releases

1. Edit `data/releases.yaml` (version, date, archive filenames, GitHub download URLs, and SHA-256 digests for the G4/AltiVec and X5000/e5500 builds).
2. Add a release note page under `content/releases/<version>.md`.
3. Rebuild with `hugo --minify` and deploy `public/` to any static host or GitHub Pages.
