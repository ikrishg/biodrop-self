<div align="center">
  <img src="https://github.com/ikrishg/biodrop-self/raw/main/assets/biodrop.png" height="100px" alt="BioDrop logo" />
  <br />
  <h1>BioDrop-Self</h1>
  <p>A self-hosted profile page built on top of the BioDrop API.</p>
</div>

> **Status: archived, does not build.** BioDrop (an EddieHub project) was replaced by a layouts feature and then shut down; its upstream repository is archived, see [EddieHubCommunity/BioDrop#7310](https://github.com/EddieHubCommunity/BioDrop/issues/7310). The profile API this site read from (`https://biodrop.io/api/profiles/<username>`) now answers with an HTML 404 page, so `astro build` stops with an error. Nothing here is maintained.

## What it was

A one-page [Astro](https://astro.build) site. At build time it fetched your public BioDrop profile (name, bio, links) and rendered it with TailwindCSS, so you could keep your BioDrop data and host your own design of it on Vercel.

| Desktop | Mobile |
| --- | --- |
| ![Desktop screenshot of the page, showing the author's own profile](https://github.com/ikrishg/biodrop-self/raw/main/assets/screenshots/desktop.png) | ![Mobile screenshot of the same page](https://github.com/ikrishg/biodrop-self/raw/main/assets/screenshots/mobile.png) |

## What it depended on that is gone

- The BioDrop profile API (`biodrop.io/api/profiles/...`). There is no replacement, so the site has no data source.
- The Vercel deploy button and the `biodrop-self.xkrish.co` demo from the old README are removed because the demo is offline.

## If you want to reuse the design

The layout lives in `src/pages/index.astro` and `src/components/Link.astro`. The expected profile shape is in `src/types/user.ts`. Replace the `fetch` in `index.astro` with your own data (a JSON file, for example) and it will build.

```bash
yarn install --frozen-lockfile
cp .env.example .env     # set BIODROP_USERNAME to your GitHub username; the favicon uses that avatar
yarn dev
```

## Notes

- `yarn lint` runs `astro check`, which needs `@astrojs/check` and `typescript`. They are not in `package.json`, so the CI workflow installs them on the fly.
- Built with Astro 4, TailwindCSS 3 and the Vercel adapter; dependency versions are from late 2024.

## License

GPL-3.0-only. See [LICENSE](LICENSE).
