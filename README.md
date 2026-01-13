# TradeMax Academy Multi-Step Enrollment Form  

This repository contains the static assets for the **Multi-Step Enrollment Form** of **TradeMax Academy**. The form guides prospective students through a five-step enrollment process in a polished, responsive design. The site is built with Rocket and the compiled JavaScript files are organized under the `_next/static` directory.  

## File structure  

- `index.html` – Main HTML entry point.  
- `_next/static/` – Compiled JavaScript and CSS bundles for the application.  
- `static.rocket.new/` – Contains site-specific scripts (`rocket-web.js`, `rocket-shot.js`).  
- A nested `trademax-academy-78e2b74.public.builtwithrocket.new/` folder – replicates the root due to the original packaging.  

## Deployment  

1. Serve the `index.html` file together with the `_next/static` and `static.rocket.new` directories from the same relative paths.  
2. When deploying to a static host (Netlify, Vercel, GitHub Pages, etc.), set the publish directory to the root of these assets.  
3. After deployment, visiting the hosted site will present users with the exact multi-step enrollment form as on the original site.  

---  

This README provides context about the project and guidance for deploying the site.
