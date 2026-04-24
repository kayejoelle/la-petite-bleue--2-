# La Petite Bleue — Brunch & Coffee · Opéra

Site web officiel du restaurant La Petite Bleue, situé au 13 Rue Auber, 75009 Paris.

Construit avec **TanStack Start (React 19 + Vite 7)** et **Tailwind CSS v4**.

## 🚀 Démarrage local

```bash
# 1. Installer les dépendances
npm install
# ou: bun install / pnpm install

# 2. Lancer le serveur de dev
npm run dev

# 3. Build de production
npm run build

# 4. Prévisualiser le build
npm run preview
```

Le site sera accessible sur `http://localhost:5173`.

## 📦 Déploiement sur GitHub

1. Créez un nouveau dépôt sur https://github.com/new
2. Depuis ce dossier :

```bash
git init
git add .
git commit -m "Initial commit - La Petite Bleue"
git branch -M main
git remote add origin https://github.com/VOTRE-USER/VOTRE-REPO.git
git push -u origin main
```

## ▲ Déploiement sur Vercel

### Option A — via le dashboard Vercel (recommandé)

1. Allez sur https://vercel.com/new
2. Importez votre dépôt GitHub
3. Vercel détectera automatiquement Vite. Vérifiez :
   - **Framework Preset**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `.output/public` (déjà configuré dans `vercel.json`)
4. Cliquez sur **Deploy**

### Option B — via la CLI Vercel

```bash
npm i -g vercel
vercel
```

Le fichier `vercel.json` inclus configure le rewrite SPA pour que toutes les routes
TanStack Router fonctionnent correctement (pas de 404 au refresh).

## 🗂️ Structure

- `src/routes/` — Pages (file-based routing TanStack Router)
- `src/components/` — Composants réutilisables (Header, Footer, OpenStatus...)
- `src/components/ui/` — Composants shadcn/ui
- `src/lib/hours.ts` — Logique des horaires d'ouverture en temps réel (heure de Paris)
- `src/styles.css` — Design system (tokens couleurs, typo)
- `src/assets/` — Images du site (générées en haute qualité)

## ✨ Fonctionnalités

- 🕐 **Statut ouvert/fermé en temps réel** basé sur l'heure de Paris
- 📅 **Réservation en ligne** (formulaire front-end)
- 📱 **100% responsive** (mobile, tablette, desktop)
- 🎨 **Design "Between Earth & Ocean"** avec palette bleue signature
- 🔍 **SEO optimisé** (meta tags, OG, descriptions par page)

## 📝 Pages

- `/` — Accueil
- `/menu` — Carte complète
- `/reservation` — Réservation en ligne
- `/a-propos` — À propos du restaurant
- `/contact` — Coordonnées et carte Google Maps

## 📞 Contact restaurant

- 📍 13 Rue Auber, 75009 Paris
- ☎️ 01 45 71 68 60
- 🌐 Instagram: @lapetitebleue.opera
