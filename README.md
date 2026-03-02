# Project Structure

```
my-project/
├── apps/
│   ├── web/                         # Next.js frontend
│   │   ├── app/                     # App Router pages
│   │   ├── components/              # UI components
│   │   ├── hooks/                   # React hooks
│   │   ├── lib/                     # Frontend utilities / API client
│   │   ├── public/                  # Static assets
│   │   ├── styles/                  # Styles if needed
│   │   ├── middleware.ts
│   │   ├── next.config.mjs
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── .env.local
│   │
│   └── api/                         # Backend app
│       ├── src/
│       │   ├── routes/              # API routes
│       │   ├── controllers/         # Request handlers
│       │   ├── services/            # Business logic
│       │   ├── models/              # DB models / schemas
│       │   ├── middlewares/         # Auth / validation
│       │   ├── config/              # Env + app config
│       │   ├── utils/               # Backend helpers
│       │   └── index.ts             # Entry point
│       ├── package.json
│       ├── tsconfig.json
│       └── .env
│
├── packages/
│   ├── shared-types/                # Shared TS types/interfaces
│   │   ├── src/
│   │   │   ├── auth.ts
│   │   │   ├── user.ts
│   │   │   ├── property.ts
│   │   │   └── index.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── validation/                  # Shared schemas (e.g. Zod)
│   │   ├── src/
│   │   │   ├── auth.schema.ts
│   │   │   ├── property.schema.ts
│   │   │   └── index.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   └── config/                      # Shared configs
│       ├── eslint/
│       ├── typescript/
│       └── package.json
│
├── docs/
│   ├── architecture.md
│   ├── api-contracts.md
│   └── setup.md
│
├── scripts/                         # Dev/setup scripts
│   ├── dev.sh
│   └── build.sh
│
├── package.json                     # Root workspace scripts
├── pnpm-workspace.yaml              # pnpm workspaces config
├── turbo.json                       # Turborepo (optional but recommended)
├── .gitignore
├── .env.example
└── README.md
```
