# Workspace

## Overview

Google Form Bot — a tool to parse Google Forms and automate submitting responses. Paste a form URL, detect fields, configure values, and submit once or in bulk.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite (artifacts/form-bot), dark orange theme
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Features

- Parse Google Form URL → extract field IDs, labels, types, and options
- Fill in field values with smart inputs per field type (text, radio, checkbox, select, scale)
- Submit once or bulk (N times) with configurable delay between submissions
- Submission history log with status codes and response data
- Stats dashboard: total, successful, failed, last 24h, success rate

## Key Routes

- `POST /api/forms/parse` — fetch + parse a Google Form URL
- `POST /api/forms/submit` — submit one response
- `POST /api/forms/bulk-submit` — submit multiple responses
- `GET /api/forms/submissions` — submission history
- `GET /api/forms/stats` — aggregate stats

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
