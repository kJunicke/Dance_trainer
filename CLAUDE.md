DanceTrainer is a mobile-first PWA for planning and practising dance: Kanban boards of practice cards, a practice queue and a helper sign-up plan for dance events. Vue 3, TypeScript, Pinia and Vite in `Dance_trainer_vue/`, with Supabase as the backend (migrations in `supabase/migrations/`). The Markdown files at the root are domain research on motor learning and practice design.

**Mobile first:** build and test at the smallest viewport, with touch and gestures in focus.

## Git

**Remote:** `https://github.com/kJunicke/Dance_trainer.git`, a public repo. A push to `main` builds the app and deploys it to GitHub Pages (`.github/workflows/deploy.yml`).

**Pre-merge gate** (what CI runs; there are no tests), in `Dance_trainer_vue/`:

```
npm ci
npm run build
```
