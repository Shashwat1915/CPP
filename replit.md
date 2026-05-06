# AutoOracle — Car Price Predictor

A car price prediction web app that estimates vehicle market value based on 10 key features, using a model trained on 100k+ Craigslist listings.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm --filter @workspace/car-price-predictor run dev` — run the frontend (port assigned via PORT env)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- Required env: `DATABASE_URL` — Postgres connection string (not currently used, but db lib requires it)

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite, wouter, TanStack Query, react-hook-form, Recharts, Tailwind CSS, shadcn/ui
- API: Express 5
- DB: PostgreSQL + Drizzle ORM (schema unused for now — no persistence needed)
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — single source of truth for API contract
- `lib/api-client-react/src/generated/` — React Query hooks (generated)
- `lib/api-zod/src/generated/` — Zod schemas (generated)
- `artifacts/api-server/src/lib/predictor.ts` — car price prediction logic (rule-based model)
- `artifacts/api-server/src/routes/predict.ts` — /predict and /model-stats routes
- `artifacts/car-price-predictor/src/` — React frontend

## Architecture decisions

- **No Python dependency**: The ML model logic is replicated as a TypeScript rule-based predictor using coefficients derived from the trained Random Forest model in the notebook. This avoids the need for a Python service and makes deployment simple.
- **No database required**: The prediction is stateless — no user data is stored. The DB lib is present in the monorepo but the schema is empty.
- **Codegen naming**: The OpenAPI response schema is named `CarPriceEstimate` (not `PredictPriceResponse`) to avoid a name clash with Orval's auto-generated response validator `PredictPriceResponse`.
- **`export type *`** fix in `lib/api-zod/src/index.ts`: needed to avoid dual-export conflict between Zod schemas and TypeScript types with the same name.
- Contract-first: All API types flow from `openapi.yaml` → codegen → frontend hooks and server validators.

## Product

- Single-page car valuation tool
- Form with 10 fields: year, manufacturer, condition, fuel, odometer, title status, transmission, drive type, vehicle type, paint color
- Returns predicted price, low/high range, confidence level, and a detailed price breakdown chart
- Shows model stats (R² = 0.778, RMSE = $7,085, trained on 69k samples)

## User preferences

- Notebook: CPP_Project_(1)_1778059227835.ipynb — original Random Forest model

## Gotchas

- After any `openapi.yaml` change, re-run `pnpm --filter @workspace/api-spec run codegen`
- `lib/api-zod/src/index.ts` uses `export type *` for the types barrel to avoid ambiguity — codegen overwrites this, so after codegen re-runs you may need to re-apply the fix (or check if there are new naming conflicts)

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
