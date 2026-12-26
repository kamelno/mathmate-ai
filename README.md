# MathMate AI

A bilingual mathematics study web application that helps students work through questions using uploaded course material and an AI-backed solving workflow.

> **Fork notice:** this repository is a fork of [youssif07/mathmate-ai](https://github.com/youssif07/mathmate-ai). Review the upstream project and this fork's commit history to distinguish upstream work from changes made in this account.

## Overview

The React frontend supports English and Arabic interfaces, student question entry and file uploads, solution history, and course-oriented features. A Supabase Edge Function processes solve requests, retrieves course context from Supabase, and calls configured model providers. The UI includes additional student and administration views; access to protected data depends on the deployed Supabase schema, policies, and function configuration.

## Architecture and data flow

```mermaid
flowchart LR
    Student[Student browser] --> Web[React + Vite application]
    Web -->|Public URL and anon key| Supabase[Supabase Auth and Postgres]
    Web -->|Solve request and uploaded content| Edge[solve-math Edge Function]
    Edge --> Retrieval[Course material retrieval]
    Retrieval --> DB[(Supabase Postgres and pgvector)]
    Edge --> Model[Configured AI provider]
    Model --> Edge
    Edge --> Web
    Admin[Administrators] -->|Configure content and access| Supabase
```

The browser uses the Supabase URL and anon key, which are public client configuration and must be protected by correct database policies. Model credentials and administrative passcodes are configured server-side as Supabase Edge Function secrets. Do not place those secrets in `VITE_*` variables or frontend code.

## Main capabilities in this codebase

- English and Arabic (right-to-left) interface support.
- Student question-solving workflow and solution history.
- Course content, uploaded sheets, exams, and review-related screens.
- Supabase authentication and database integration.
- Supabase Edge Function with model-provider and retrieval logic.
- GitHub Actions deployment workflow for GitHub Pages.

These are code-level capabilities; successful production use still depends on correctly configured Supabase schema, row-level security, secrets, model-provider settings, and GitHub Pages configuration.

## Technologies

React 18, TypeScript, Vite, Tailwind CSS, KaTeX, PDF.js, Supabase Auth/Postgres/Edge Functions, Deno, and configured LLM providers.

## Local setup

Requirements: Node.js 20+ and npm.

```bash
git clone https://github.com/kamelno/mathmate-ai.git
cd mathmate-ai
npm ci
cp .env.example .env
```

Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in `.env`, then:

```bash
npm run dev
npm run build
```

The frontend requires a Supabase project for authenticated and data-backed functionality. The repository includes an initial SQL migration at [`supabase/migrations/001_init_rag.sql`](supabase/migrations/001_init_rag.sql) and the Edge Function at [`supabase/functions/solve-math/index.ts`](supabase/functions/solve-math/index.ts). Review the migration and function configuration against the live project before deployment; the migration alone may not represent all schema changes used by this fork.

## GitHub Pages deployment

The checked-in workflow builds the static application on pushes to `main`. Configure `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` as GitHub Actions secrets, enable GitHub Pages with GitHub Actions as the source, and verify that the Vite base path in `vite.config.ts` matches the repository name.

The package scripts provide development, production build, and preview commands. No `npm test` script is currently defined. `bench/` contains benchmark inputs/results, not a configured test runner.

## Repository layout

```text
.
├── src/                         # React application and UI features
├── supabase/
│   ├── functions/solve-math/    # Edge Function and model orchestration
│   └── migrations/              # SQL migration(s)
├── bench/                       # Benchmark input and result files
├── .github/workflows/deploy.yml
└── package.json
```

## Limitations and next steps

- Document the upstream baseline and meaningful fork-specific changes.
- Keep Supabase policies and server-side model credentials aligned with the deployed code.
- Add reproducible tests for the Edge Function and critical frontend flows.
- Verify uploaded-file privacy, data retention, and access-control behavior before real student use.
- Avoid presenting benchmark files as independently validated model-quality results without a reproducible evaluation procedure.
