# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
# TO-DO-PREMIUM

Aplicație Todo List avansată realizată cu **React + Vite**

## Funcționalități principale
- Adăugare / ștergere / editare / bifare task-uri
- Priorități (Low / Medium / High) + sortare automată
- Categorii (Personal / Work / Other)
- Deadline cu afișare status (overdue, today, în X zile)
- Dark / Light mode persistent (salvat în localStorage)
- Drag & Drop pentru reordonare task-uri
- Căutare + filtrare după status și categorie
- Statistici live (total / active / completed)
- Notificări toast la completare task
- Salvare automată în localStorage

## Tehnologii folosite
- React 18+
- Vite
- @hello-pangea/dnd (drag & drop)
- react-toastify
- date-fns

## Cum rulezi local

```bash
git clone https://github.com/catalinnastasa2026/TO-DO-PREMIUM.git
cd TO-DO-PREMIUM
npm install
npm run dev
