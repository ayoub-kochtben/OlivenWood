# Oliven Wood

Showcase website for **olive-wood** creations, with a catalog, WhatsApp ordering and an AI chatbot.

Live: <https://oliven-wood.vercel.app> · GitHub Pages: <https://ayoub-kochtben.github.io/OlivenWood/>

## Features

- Product catalog by category, detailed product pages
- Ordering without a cart: an "Order via WhatsApp" button with a pre-filled message (product name + price)
- About / Contact pages (FormSubmit form) and Location (map + directions)
- Multilingual site (ngx-translate)
- Optional AI chatbot (FastAPI + RAG) in a floating widget
- 100% static: no backend required for the site

## Stack

- **Frontend**: Angular 17, TypeScript, SCSS, ngx-translate
- **AI service**: Python, FastAPI, RAG pipeline (vector search + BM25)
- **Deployment**: GitHub Pages (GitHub Actions) and Vercel

## Structure

```
.github/workflows/deploy.yml   Build and deployment to GitHub Pages
vente-project/
├── frontend-angular/          Angular application
│   └── src/app/core/data/site-data.ts   Products and categories
└── ai-service/                Chatbot AI service (FastAPI + RAG)
```

## Run locally

### Website

```bash
cd vente-project/frontend-angular
npm install
npm start          # http://localhost:4200
```

Production build: `npm run build` → `dist/vente-frontend`.

### AI chatbot (optional)

```bash
cd vente-project/ai-service
pip install -r requirements.txt
uvicorn main:app --port 8000
```

Routes: `GET /health`, `POST /chat` (`{"question": "..."}`).
The service URL is set in `AI_SERVICE_URL` (`src/app/shared/components/ai-agent/ai-agent.component.ts`). Without this service, the site remains fully functional.

## Editing the catalog

Products and categories are in `vente-project/frontend-angular/src/app/core/data/site-data.ts`, images in `src/assets/images`.

## Pages

| Page | Route |
| --- | --- |
| Home | `/` |
| Categories | `/categories` |
| Category details | `/categories/:id` |
| Product details | `/produit/:id` |
| About / Contact | `/a-propos` |
| Location | `/localisation` |

## Deployment

Every push to `main` triggers the GitHub Actions workflow, which builds the Angular site and publishes it to GitHub Pages.

More details: [vente-project/README.md](vente-project/README.md).
