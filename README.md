<p align="center">
  <a href="https://northbloom.pages.dev/en/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/brand/northbloom-wordmark-mono-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="docs/brand/northbloom-wordmark-mono-light.svg">
      <img src="docs/brand/northbloom-wordmark-mono-light.svg" alt="Northbloom logo" width="260">
    </picture>
  </a>
</p>

<p align="center"><strong>Grow forward.</strong></p>

# KATS

KATS (Kandelborg API TypeScript Starter) is a starter for a GraphQL API: Prisma 1 for the database, Nexus for a code-first schema, GraphQL Shield for access rules, and JWT login.

Built by [Northbloom](https://northbloom.pages.dev/en/) · [Start a project](https://northbloom.pages.dev/en/contact/#contact)

**This is an archive from 2019, kept for reference.** The dependencies are as they were then (Prisma 1, Nexus 0.12 beta, GraphQL Yoga 1), they are not maintained, and Prisma 1 is no longer supported. It was not installed or run when this repository was prepared. The original commit history is not included.

The front end that goes with it is [mona-starter-kit](https://github.com/northbloomhq/mona-starter-kit).

## What it contains

- Models in `database/`: Post, Project, Project Category, Album and User (a Page model is also there but is not listed in `prisma.yml`)
- Custom resolvers in `src/resolvers`: queries for posts, projects and project categories (by id, by slug, all, a feed), a `me` query, and mutations for user create, user login and liking a post
- Login and sign-up with bcryptjs password hashing and JWT tokens
- Access rules with GraphQL Shield in `src/rules`
- A `/generate-signature` route that signs Cloudinary uploads
- CORS limited to the domains in `ALLOWED_DOMAINS`
- Generated Prisma client, Nexus types and schema files in `generated/`
- A `docker-compose.yml` with the Prisma server and Postgres
- A webpack build, and a PM2 file (`ecosystem.config.js`)

## Run it

You need Node 8 or later, Docker with docker-compose, and optionally a Cloudinary account for uploads.

```console
npm install
npm install -g prisma@beta
cp .env.example .env     # then fill in the values
docker-compose up -d
prisma deploy -e .env
npm run dev
```

The Prisma server is then on `http://localhost:4466`. After a deploy, the hooks in `prisma.yml` generate the Prisma client and the Nexus types. The API starts on port 4000 (`PORT`).

Commands in `package.json`: `dev` (ts-node-dev), `build` (webpack), `generate` (Prisma client and Nexus types), `lint`.

## Settings

All settings come from environment variables. See `.env.example`; the placeholder values there are not real. Types are in `typings/globals.d.ts`.

| Variable | Meaning |
| --- | --- |
| `APP_SECRET` | Signs the JWT tokens and the Prisma service secret. Set your own. |
| `PORT` | Port of the API |
| `DOMAIN` | Domain of the API |
| `ALLOWED_DOMAINS` | Domains allowed by CORS |
| `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, `CLOUD_NAME`, `PRESET` | Cloudinary account and signed upload preset |

The `docker-compose.yml` uses the throwaway database password `prisma`. Change it for anything but local use.

## Naming

The original README describes a convention that puts the type first in generated mutation names (`PostCreate`, `PostUpdate` instead of `createPost`), so related names sort together. Custom queries are named type first (`postBySlug`, `projectById`).

## Notes on this archive

- `CHANGELOG.md` links point to a GitHub account that no longer exists.
- The release and bot configuration of the original repository (Renovate, CircleCI, semantic-release) was removed. The `semantic-release` script remains in `package.json`, unused.
- `CONTRIBUTING.md` was removed. This repository does not take contributions.
- The original author's working copy had unfinished, uncommitted work (Redis sessions, Passport, e-mail confirmation). It is not included; this is the last committed state.

## Northbloom

We build and improve products and IT for small and mid-sized companies. We help keep your systems, tools and infrastructure running smoothly.

[northbloom.pages.dev](https://northbloom.pages.dev/en/) · [Start a project](https://northbloom.pages.dev/en/contact/#contact)

## License

MIT, see [LICENSE](LICENSE). It is the licence the project was originally published under.
