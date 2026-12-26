# Homestead Ledger for ZimaOS

Turns the single-file `homestead-ledger.html` into a self-hosted ZimaOS app.
The page keeps all of its behavior — crops, plots, harvests, stores &
preserves, supplies, task boards, journal, and equipment — and gains one new thing:
**data is saved to your NAS disk** via a tiny storage bridge, instead of
living only in the browser's localStorage.

The Ledger now has an **Income / expenses** breakdown with an itemized list of
every entry, grouped by category with subtotals, plus This month / This year /
All time toggles. The **Today** dashboard keeps it simple: just all-time income,
expenses, and net totals plus summed totals per category (e.g. all Eggs or
Savings entries added together), with no itemized entries — click a category to
open its entries in the Ledger. Each entry can optionally carry its own
**line items** (item, quantity, unit price); when itemized, the entry's amount
is calculated from those items automatically. Entries synced from animals,
supplies, plants, and harvest savings continue to work as single-total entries.

## How it works

- `app/server.js` is a dependency-free Node HTTP server.
  - Serves `app/homestead-ledger.html` with a small `window.storage` bridge
    injected, plus the current NAS ledger inline as `window.__HOMESTEAD_SEED__`
    so the page loads the freshest data on every visit. The page already
    checks for `window.storage` first and falls back to localStorage, so a
    downloaded copy of the file still works standalone.
  - Exposes `GET/PUT /__storage__/<key>`, persisted to
    `/data/homestead-ledger.json`.
- `Dockerfile` builds a `node:20-alpine` image.
- `Apps/HomesteadLedger/docker-compose.yml` is the ZimaOS/CasaOS app manifest
  (`x-casaos` metadata) that mounts `/DATA/AppData/homestead-ledger` into the
  container. The `Apps/` folder layout is what ZimaOS's third-party store
  loader scans for apps.

## Files

```
zimaos-homestead-ledger/
  app/
    homestead-ledger.html   the app itself
    server.js               web server + storage bridge
  Apps/
    HomesteadLedger/
      docker-compose.yml   ZimaOS app manifest (store entry)
      icon.svg             app icon
      thumbnail.svg        store card image
      screenshot.svg       store screenshot
  Dockerfile
```

## Install on ZimaOS

Two paths — pick one.

### A. Build & run it yourself (no store needed)

Copy this folder to the ZimaOS device (or push to a git repo and clone it),
then over SSH/terminal:

```sh
docker build -t homestead-ledger:latest .
docker run -d --name homestead-ledger \
  -p 8190:8080 \
  -v /DATA/AppData/homestead-ledger:/data \
  --restart unless-stopped \
  homestead-ledger:latest
```

Open `http://<zimaos-ip>:8190`.

### B. Add it as an app in the ZimaOS app store

1. Push this repo to GitHub (as `tboltsp951/zimaos-homestead-ledger`).
2. Build and push the image so ZimaOS can pull it (or just rely on the
   included GitHub Actions workflow, which builds `linux/amd64` + `linux/arm64`
   and publishes to GHCR on every push to `main`):
   ```sh
   docker login ghcr.io
   docker build -t ghcr.io/tboltsp951/zimaos-homestead-ledger:latest .
   docker push ghcr.io/tboltsp951/zimaos-homestead-ledger:latest
   ```
   (Or push to Docker Hub and update the `image:` line in
   `Apps/HomesteadLedger/docker-compose.yml` accordingly.)
3. In ZimaOS: **Settings → App Store → Add third-party store**, then paste
   the archive URL of your repo:
   `https://github.com/tboltsp951/zimaos-homestead-ledger/archive/refs/heads/main.zip`
4. Install **Homestead Ledger**. The default host port is **8190**; change it
   in the UI if you prefer.

The icon/thumbnail URLs in the manifest point at raw GitHub files, so they
only resolve once the repo is public.

## Testing locally (no Docker needed)

```sh
node app/server.js          # DATA_DIR defaults to app/data, PORT defaults to 8080
```

Then open `http://localhost:8080`, add a crop, and confirm
`app/data/homestead-ledger.json` appears on disk.

## Notes

- The container runs as root so the bind mount at
  `/DATA/AppData/homestead-ledger` is always writable. Fine for a single-user
  home tool.
- Google Fonts (Zilla Slab / Inter / IBM Plex Mono) are loaded from the web;
  the app still works offline, it just falls back to system fonts.
- Multi-browser sharing works because storage is server-side now.
