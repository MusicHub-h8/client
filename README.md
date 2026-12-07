# MusicHub client

The MusicHub web client, built with the [T3 Stack](https://create.t3.gg/):
Next.js App Router, TypeScript, and Tailwind CSS.

The backend lives in the separate `server` repository, so this project is
scaffolded without the full-stack T3 pieces (tRPC, Prisma, auth). Those get
chosen and connected when the real backend work starts; until then the client
runs on its own against mock data.

## Requirements

- Node.js 22 or newer
- pnpm 12

## Getting started

```bash
pnpm install
pnpm dev
```

Open <http://localhost:3000>.

## Scripts

| Script         | Description                          |
| -------------- | ------------------------------------ |
| `pnpm dev`     | Start the development server         |
| `pnpm build`   | Create a production build            |
| `pnpm start`   | Serve the production build           |
| `pnpm test`    | Run the Playwright end-to-end tests  |
| `pnpm lint`    | Lint the project                     |
| `pnpm typecheck` | Type-check the project             |
| `pnpm check`   | Run lint and type checking together  |

The end-to-end tests live in `e2e/` and start their own server. Install the
browser once with `pnpm exec playwright install chromium`.

## Docker

```bash
docker build -t musichub-client .
docker run --rm -p 3000:3000 musichub-client
```

## Project structure

```
e2e/            Playwright end-to-end tests
src/app/        Next.js App Router pages and layouts
src/styles/     Global Tailwind CSS
```

## Continuous integration

`.github/workflows/ci.yml` runs lint, type checking, the production build, and
the end-to-end tests on every pull request and on pushes to `master`/`main`.
