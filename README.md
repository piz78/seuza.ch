# seuza.ch

Statische Startseite von [seuza.ch](https://seuza.ch/), dem Lab von [Martin Weber](https://martinweber.com/).

## Inhalt

- `public/index.html`: Einzelne, in sich geschlossene Seite (HTML + CSS inline, kein Build-Schritt).

## Features

- Card-Layout, responsiv, automatischer Dark Mode
- SEO: Meta-Description, Canonical, Open Graph, Twitter Card, JSON-LD (Schema.org)

## Lokal ansehen

```sh
python3 -m http.server 8000 --directory public
# http://localhost:8000
```

## Deployment (Cloudflare Worker)

Die Seite wird als Worker mit Static Assets ausgeliefert.

Direkt aus Git: In Cloudflare unter *Workers & Pages* → *Create* → *Import a repository* das Repo `piz78/seuza.ch` wählen, Branch `main`. Build-Befehl leer lassen, Deploy-Befehl `npx wrangler deploy`. Danach deployt jeder Push auf `main` automatisch. Der Worker-Name in Cloudflare muss dem `name` in `wrangler.jsonc` (`seuza-ch`) entsprechen.

Manuell:

```sh
npx wrangler deploy
```

Die Domain `seuza.ch` wird im Cloudflare-Dashboard unter *Settings* → *Domains & Routes* mit dem Worker verbunden.
