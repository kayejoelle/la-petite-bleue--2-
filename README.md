# La Petite Bleue

Site web du brunch & coffee La Petite Bleue (Paris Opéra).
Stack : TanStack Start + React 19 + Tailwind v4.

## Développement local

```bash
npm install
npm run dev
```

## Déploiement

### Vercel
1. Pousser le dépôt sur GitHub
2. Sur https://vercel.com/new, importer le dépôt
3. Framework Preset : **Other** (laisser tel quel, `vercel.json` gère le build)
4. Deploy

### GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <url-de-votre-repo>
git push -u origin main
```

## Build production

```bash
npm run build
```
