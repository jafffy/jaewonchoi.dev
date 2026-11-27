# jaewonchoi.dev

Personal site for Jaewon Choi: a [nat.org](https://nat.org/)-style highlights page and a full public career archive.

- Repository: https://github.com/jafffy/jaewonchoi.dev
- Intended live URL: https://jaewonchoi.dev
- Archive: https://jaewonchoi.dev/archive/

Static HTML and CSS only (no JavaScript). English-only. No email address is published here.

## Local preview

```bash
python3 -m http.server 8765
# open http://127.0.0.1:8765/ and http://127.0.0.1:8765/archive/
```

Pretty URLs use directory `index.html` files (`/archive/` → `archive/index.html`), which Cloudflare Pages serves without a `.html` suffix. `/cv` redirects to `/archive/`.

## Cloudflare Pages

Connect this GitHub repository to a Cloudflare Pages project on the account that already owns the `jaewonchoi.dev` zone:

1. Open [Workers & Pages](https://dash.cloudflare.com/2ac5b7ce54b72df7ad2276ffed70973a/pages) and create a project from Git, selecting `jafffy/jaewonchoi.dev`.
2. Production branch: `main`. Framework preset: None. Leave the build command empty. Set the build output directory to `/`.
3. After the first deploy, add custom domains `jaewonchoi.dev` and `www.jaewonchoi.dev`. Because the zone is already on Cloudflare, the dashboard can create the DNS records. Point `www` at the Pages hostname (or redirect it to the apex).
