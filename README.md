# Portfolio de Soumana Kailou Soumailou

Portfolio d'Ingénieur Logiciel & DevOps, déployé sur [kailousoumana.github.io](https://kailousoumana.github.io/).

## Stack

- **Framework** : [Astro](https://astro.build/) (site statique)
- **Styles** : [Tailwind CSS v4](https://tailwindcss.com/) (thème clair / sombre)
- **SEO** : Sitemap (`@astrojs/sitemap`), JSON-LD Schema.org, OpenGraph
- **Déploiement** : GitHub Pages via GitHub Actions (`.github/workflows/deploy.yml`)

## Structure

```text
├── public/                 # Fichiers statiques (CV PDF, portrait, favicon, robots.txt)
├── src/
│   ├── components/         # Composants UI (Hero, Projects, Experience, Skills, etc.)
│   ├── data/site.ts        # Données du site (profil, projets, expériences, compétences)
│   ├── layouts/Base.astro  # Layout principal, SEO et thème
│   ├── pages/index.astro   # Page d'accueil
│   └── styles/global.css   # Variables CSS et classes utilitaires
└── astro.config.mjs
```

## Commandes

```bash
npm install
npm run dev
npm run build
```
