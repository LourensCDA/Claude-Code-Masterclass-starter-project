# Pocket Heist

The starter project for Net Ninja's Claude Code Masterclass. Pocket Heist is a light-hearted app for planning small office "heists": swiping the last coffee or the good stapler. You plan a heist, pick your accomplices and finish before the clock runs out. The course uses it to practise building features with Claude Code.

## What's built so far

- A splash page, plus login and signup pages that share an `AuthForm` component. There is no real sign-in yet: submitting a form only logs what was typed.
- `Navbar`, `Avatar` and `Skeleton` components, with tests for `AuthForm`, `Avatar` and `Navbar`
- The heist pages (`/heists`, `/heists/create`, `/heists/[id]`) are placeholders still to be built

## What it uses

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, lucide-react icons, and Vitest with Testing Library for tests.

## Run it

```bash
npm install
npm run dev
```

The app opens at http://localhost:3000.

| Command | What it does |
|---|---|
| `npm test` | Runs the tests in watch mode (`npm test -- run` runs them once) |
| `npm run lint` | Checks the code with ESLint |
| `npm run build` | Makes a production build |

`CLAUDE.md` describes the project layout and conventions for Claude Code.
