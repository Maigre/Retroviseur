# Deploy (self-hosted)

The app is a static SPA. `npm run build` writes everything to `build/`.

## Production: https://retroviseur.waverz.net

```
phone ──HTTPS──▶ kxkm-prod ──HTTP──▶ holden ──HTTP──▶ gaff:3001
                 (TLS *.waverz.net, (nginx vhost,     (pm2 → deploy/server.mjs
                  no access log)     LXC on rachael)   → build/, VM on rachael)
```

| Hop | What | Where it's defined |
|---|---|---|
| DNS | `retroviseur.waverz.net A 80.14.246.218`, `camera.waverz.net CNAME retroviseur.waverz.net` (Infomaniak); old `retroviseur.37m.gr A 80.14.246.218` (Gandi) | Infomaniak API / Thomas |
| kxkm-prod | `*.waverz.net` cert (acme.sh, DNS-01 `dns_infomaniak`, cron-renewed, installed in `/etc/nginx/ssl/wildcard.waverz.net/`); `retroviseur.waverz.net` block + `camera.waverz.net` 301; the old `retroviseur.37m.gr` block | [`deploy/kxkm-prod/`](../deploy/kxkm-prod/) (mirrors — change both sides) |
| holden | vhost for both names → `10.2.37.103:3001` | [`deploy/holden/retroviseur.conf`](../deploy/holden/retroviseur.conf) (mirror — change both sides) |
| gaff | git checkout of this repo at `/srv/apps/retroviseur`, pm2 app `retroviseur` serving `dist/` | [`deploy/ecosystem.config.cjs`](../deploy/ecosystem.config.cjs), [`deploy/server.mjs`](../deploy/server.mjs), [`deploy/update.sh`](../deploy/update.sh) |

`deploy/server.mjs` is a zero-dependency static server: SPA fallback to
`index.html`, `immutable` caching for `/_app/immutable/*`, `no-cache` for the
rest, `Permissions-Policy: camera=(self)`.

### Deploy / upgrade

Push to `main`, then from the laptop:

```sh
deploy/deploy.sh          # = ssh -J rachael mgr@10.2.37.103 /srv/apps/retroviseur/deploy/update.sh
```

On gaff, `deploy/update.sh` does `git fetch` + `reset --hard origin/main` (the
checkout is deploy-only — never edit there), `npm ci`, tests, build, then
`rsync build/ → dist/` so the live site keeps serving the old version until the
new one is complete, `pm2 startOrReload` + `pm2 save`, and a local health check.

### The Android APK

```sh
npm run android           # signed APK + version.json in dist-android/ (docs/ANDROID.md)
npm run android:publish   # → gaff /srv/apps/retroviseur-data/android/, served at /android/
```

### First install on a fresh VM

```sh
git clone https://github.com/Maigre/Retroviseur.git /srv/apps/retroviseur
/srv/apps/retroviseur/deploy/update.sh
```

### The lab's data

Rolls live in `/srv/apps/retroviseur-data/lab` on gaff (`LAB_DIR`), outside the
checkout: deploys never touch them. One folder per roll; the server's janitor
deletes them on time (docs/LAB.md). Nothing in there can be read without the
tickets, which the server never sees.

### Holden vhost changes

```sh
ssh rachael 'pct exec 100 -- sh -c "cat > /etc/nginx/sites-available/retroviseur.conf && nginx -t && systemctl reload nginx"' \
  < deploy/holden/retroviseur.conf
```

### kxkm-prod vhost changes

```sh
ssh kxkm-prod 'cat > /etc/nginx/sites-enabled/retroviseur.waverz.net.conf && nginx -t && systemctl reload nginx' \
  < deploy/kxkm-prod/retroviseur.waverz.net.conf
```

### The old address: soft move, then 301 (D56)

From 2026-09-26, `retroviseur.37m.gr` kept serving the app, which moved each phone
over as soon as it held no roll of its own (`src/lib/move.ts`). **Since 2026-11-08
it is a hard 301** (no roll was in progress, so it closed a week ahead of the
planned 2026-11-15). In `deploy/kxkm-prod/retroviseur.37m.gr.conf` only `location /`
changed, from the proxy to holden to:

```nginx
    location / {
        return 301 https://retroviseur.waverz.net$request_uri;
    }
```

Everything else in the server block stays as it was: TLS, `access_log off`, the
server-level limits, and the whole `location /api/lab/` (both `limit_req` zones,
http/1.1, 120 s timeouts), so uploads already under way on an old page still
finish. nginx runs `return` before `limit_req`, so the 301 itself isn't
rate-limited; a redirect costs nothing upstream. Apply a change to it like the
blocks above:

```sh
ssh kxkm-prod 'cat > /etc/nginx/sites-enabled/retroviseur.37m.gr.conf && nginx -t && systemctl reload nginx' \
  < deploy/kxkm-prod/retroviseur.37m.gr.conf
```

The app code for the old host (`src/lib/move.ts`) can go a release or two later.

## Validating on a phone from the laptop (LAN)

```sh
npm run preview:lan     # production build, served on https://<laptop-ip>:4173
npm run dev:lan         # same, with hot reload, on https://<laptop-ip>:5173
```

`HTTPS=1` turns on a **self-signed** certificate (`@vitejs/plugin-basic-ssl`),
enough for a secure context — the camera works once the warning is accepted:

- **Android Chrome**: *Advanced → Proceed to …*
- **iOS Safari**: *Show Details → visit this website*

Limits: a self-signed origin won't register a service worker reliably and
can't be installed as a real PWA; use the Rachael deployment for install tests.
The phone must be on the same Wi-Fi as the laptop.
