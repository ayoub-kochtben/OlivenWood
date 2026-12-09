# Oliven Wood

Site vitrine de créations en **bois d'olivier**, avec catalogue, commande via WhatsApp et chatbot IA.

En ligne : <https://oliven-wood.vercel.app> · GitHub Pages : <https://ayoub-kochtben.github.io/OlivenWood/>

## Fonctionnalités

- Catalogue de produits par catégories, fiche produit détaillée
- Commande sans panier : bouton « Commander via WhatsApp » avec message prérempli (nom + prix du produit)
- Pages À propos / Contact (formulaire FormSubmit) et Localisation (carte + itinéraire)
- Site multilingue (ngx-translate)
- Chatbot IA optionnel (FastAPI + RAG) dans un widget flottant
- 100 % statique : aucun backend requis pour le site

## Stack

- **Frontend** : Angular 17, TypeScript, SCSS, ngx-translate
- **Service IA** : Python, FastAPI, pipeline RAG (recherche vectorielle + BM25)
- **Déploiement** : GitHub Pages (GitHub Actions) et Vercel

## Structure

```
.github/workflows/deploy.yml   Build et déploiement sur GitHub Pages
vente-project/
├── frontend-angular/          Application Angular
│   └── src/app/core/data/site-data.ts   Produits et catégories
└── ai-service/                Service IA du chatbot (FastAPI + RAG)
```

## Lancer en local

### Site

```bash
cd vente-project/frontend-angular
npm install
npm start          # http://localhost:4200
```

Build de production : `npm run build` → `dist/vente-frontend`.

### Chatbot IA (optionnel)

```bash
cd vente-project/ai-service
pip install -r requirements.txt
uvicorn main:app --port 8000
```

Routes : `GET /health`, `POST /chat` (`{"question": "..."}`).
L'URL du service se règle dans `AI_SERVICE_URL` (`src/app/shared/components/ai-agent/ai-agent.component.ts`). Sans ce service, le site reste entièrement fonctionnel.

## Modifier le catalogue

Les produits et catégories sont dans `vente-project/frontend-angular/src/app/core/data/site-data.ts`, les images dans `src/assets/images`.

## Pages

| Page | Route |
| --- | --- |
| Accueil | `/` |
| Catégories | `/categories` |
| Détail catégorie | `/categories/:id` |
| Détail produit | `/produit/:id` |
| À propos / Contact | `/a-propos` |
| Localisation | `/localisation` |

## Déploiement

Chaque push sur `main` lance le workflow GitHub Actions qui construit le site Angular et le publie sur GitHub Pages.

Plus de détails : [vente-project/README.md](vente-project/README.md).
