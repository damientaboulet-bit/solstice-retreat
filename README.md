# Solstice Retreat

Site vitrine de Solstice Retreat — retraites en petit comité au cœur des Alpes françaises.

## Stack

Site statique en HTML / CSS / JavaScript vanilla. Aucune dépendance, aucun build step.

## Polices

- **Mbah Liel** — titres display (correspond au logo)
- **Love Ya Like A Sister** — texte courant

Les deux polices sont chargées depuis `assets/fonts/` au format WOFF2 (avec fallback TTF).

## Couleurs

- Crème : `#f6ddcd`
- Bordeaux : `#52100f`

## Pages

- `index.html` — Accueil
- `nos-retraites.html` — Les trois formats
- `retraite.html` — Page type d'une retraite (Le Long Pas — Aravis)
- `destinations.html` — Aravis, Chartreuse, Mercantour
- `a-propos.html` — Histoire, valeurs, équipe
- `temoignages.html` — Avis clients
- `contact.html` — Formulaire

## Déploiement

Site statique. Déployable tel quel sur Vercel, Netlify, GitHub Pages, etc.

## Développement local

```bash
python3 -m http.server 8765
```

Puis ouvrir <http://localhost:8765/>.
