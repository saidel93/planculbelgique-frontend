# PlanCul Belgique — Frontend (Next.js)

Site de rencontres Next.js 14 connecté à Sanity CMS.

## ⚡ Démarrage en 3 étapes

### 1. Ouvrez `.env.local` et mettez votre Project ID Sanity
```
NEXT_PUBLIC_SANITY_PROJECT_ID=votre_project_id_ici
```
Trouvez votre Project ID sur https://www.sanity.io/manage

### 2. Installez les dépendances
```bash
npm install
```

### 3. Lancez le site
```bash
npm run dev
# → http://localhost:3000
```

## 🚀 Déploiement Netlify (depuis GitHub)

1. Pushez ce dossier sur GitHub
2. Sur Netlify : **New site → Import from Git**
3. Build settings :
   - Build command : `npm run build`
   - Publish directory : `.next`
4. Variables d'environnement (Site settings → Environment variables) :
   - `NEXT_PUBLIC_SANITY_PROJECT_ID` = votre Project ID
   - `NEXT_PUBLIC_SANITY_DATASET` = `production`
5. Cliquez Deploy

## 📄 Pages et metadata SEO

| Page | Meta title | Meta description |
|------|-----------|-----------------|
| `/` | PlanCul Belgique – Rencontres authentiques | Statique |
| `/annonces` | Toutes les annonces – Célibataires en Belgique francophone | Dynamique selon filtre |
| `/profil/[slug]` | Prénom, âge ans à Ville | Dynamique avec OG image |
| `/regions` | Rencontres par région en Belgique francophone | Statique |
| `/regions/[slug]` | Rencontres à {Ville} | Dynamique par ville |
| `/categories` | Types de rencontres en Belgique francophone | Statique |
| `/categories/[slug]` | {Catégorie} en Belgique francophone | Dynamique par catégorie |
| `/tags` | Tags et centres d'intérêt | Statique |

## 🇧🇪 Configuration Belgique (planculbelgiquelbelgique.com)

### Backend Sanity (Studio)
Le dossier `studio/` contient le backend Sanity : tous les types de contenu (villes, catégories, profils, blog, réglages, textes, traductions, leads).

1. Créez un projet Sanity, puis copiez son Project ID.
2. Dans `studio/`, créez un fichier `.env` avec :
   ```
   SANITY_STUDIO_PROJECT_ID=votre_project_id
   SANITY_STUDIO_DATASET=production
   ```
3. Installez et importez le contenu de départ :
   ```bash
   cd studio
   npm install
   npx sanity dataset import ../sanity-seed/site-content.ndjson production
   npx sanity dataset import ../sanity-seed/cities.ndjson production
   npx sanity dataset import ../sanity-seed/test-profiles.ndjson production   # optionnel, noms aléatoires
   ```
4. Lancez le Studio en local (`npm run dev`) ou déployez-le (`npm run deploy`).

### Site (Netlify)
- Domaine `planculbelgiquelbelgique.com`. Le `netlify.toml` lance `npm run build` à la racine du dépôt.
- Variables d'environnement : `NEXT_PUBLIC_SANITY_PROJECT_ID`, `NEXT_PUBLIC_SANITY_DATASET=production`, `NEXT_PUBLIC_SITE_SLUG=planculbelgique`, `SANITY_API_TOKEN` (jeton Sanity avec droit d'écriture, pour la capture des emails).
