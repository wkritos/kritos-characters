# KRITOS ANIMATION — Character Poses

Character pose library for [KRITOS ANIMATION](https://www.7achech.com): 11 characters × 50 poses = 550 transparent WebP poses (640×640), served to the platform via jsDelivr CDN.

Structure: `<character-slug>/<pose>.webp`, e.g. `07-dark-shadow/welcome.webp`.

CDN base URL: `https://cdn.jsdelivr.net/gh/wkritos/kritos-characters@main`

Platform env: `NEXT_PUBLIC_CHARACTER_ASSETS_BASE_URL=https://cdn.jsdelivr.net/gh/wkritos/kritos-characters@main`

`manifest.json` lists every file with byte size and sha256.

Updating poses: push new/changed files to `main`. jsDelivr caches branch files up to ~12h; for instant updates use a version tag (e.g. `@v1.1.0`) or commit SHA in the base URL and update the platform env.
