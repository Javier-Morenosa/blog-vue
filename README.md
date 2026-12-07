# Javier Morenosa — research blog

Personal site for notes and experiments on NLP, information retrieval and LLM
systems.

Live site: https://javier-morenosa.github.io/blog-vue/

## Stack

Vue 3, Vite and a small static post catalogue in `src/data/posts.js`.

## Development

```bash
npm ci
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

The production build is written to `dist/`.

## Deployment

Pushes to `main` build and deploy the site to GitHub Pages through
`.github/workflows/deploy.yml`. The Vite base is `/blog-vue/` and the router
uses hash history so direct links work on project Pages.

## License

MIT.