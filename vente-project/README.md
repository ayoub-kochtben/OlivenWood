# Oliven Wood — 100% static showcase website (Angular)

Showcase website for olive-wood creations. No backend required: the catalog is hard-coded in the frontend, and the site can be deployed on any static host (Netlify, Vercel, GitHub Pages...).

## 📁 Structure
```
vente-project/
├── frontend-angular/    → Static Angular application
└── ai-service/          → AI service (FastAPI) for the chatbot
```

## 🚀 Run locally
```bash
cd frontend-angular
npm install
npm start
```
→ App available at **http://localhost:4200**

## 📦 Production build
```bash
npm run build
```
→ Output in `dist/vente-frontend` (static files to deploy).

## 🗂 Catalog data
Products and categories are defined in:
`src/app/core/data/site-data.ts`

To add or edit a product or a category, simply edit this file (images are in `src/assets/images`).

## 📄 Pages
| Page | Route | Content |
|---|---|---|
| Home | `/` | Banner, creations, story (carousel) |
| Categories | `/categories` | List of categories |
| Category details | `/categories/:id` | Products in the category |
| Product details | `/produit/:id` | Product page + order via WhatsApp |
| About / Contact | `/a-propos` | Presentation, map, contact form (FormSubmit) |
| Location | `/localisation` | Map + directions |
| AI chatbot | Floating widget | Conversational assistant |

## 🤖 AI chatbot (optional)
The widget at the bottom of the page queries the `ai-service` (FastAPI + RAG). To run it:
```bash
cd ai-service
pip install -r requirements.txt
uvicorn main:app --port 8000
```
The service URL is set by the `AI_SERVICE_URL` constant in `src/app/shared/components/ai-agent/ai-agent.component.ts` (adjust it for production). Without this service, the site remains fully functional.

## 🛒 Ordering (no cart)
This is a showcase site: on each product page, an **"Order via WhatsApp"** button opens a pre-filled conversation with the product's name and price.
