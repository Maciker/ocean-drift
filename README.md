# OceanDrift

Exploratory map for floating-debris surface drift in a Mediterranean region. The default demo loads a **labeled synthetic** current fixture so the UI and drift engine run without credentials. An optional offline pipeline can load [Copernicus Marine](https://marine.copernicus.eu/) surface currents when private credentials are available ([docs/data-pipeline.md](docs/data-pipeline.md)). Demo UI is in English. This is **not** an operational emergency forecast.

| | |
| --- | --- |
| Linear project | [OceanDrift — Copernicus Marine](https://linear.app/maciker/project/oceandrift-copernicus-marine-8a30dc28bd9c) |
| Hackathon notes | [docs/hackathon.md](docs/hackathon.md) |
| Product brief | [docs/product-brief.md](docs/product-brief.md) |
| Demo storyboard | [docs/demo-storyboard.md](docs/demo-storyboard.md) |
| Validation | [docs/validation.md](docs/validation.md) |
| Hosting | [docs/hosting.md](docs/hosting.md) |
| Pitch script | [docs/pitch-script.md](docs/pitch-script.md) |
| Delivery checklist | [docs/delivery-checklist.md](docs/delivery-checklist.md) |
| Workflow integration | [docs/workflow-integration.md](docs/workflow-integration.md) |

## Architecture (brief)

MapLibre map + English control panel → Web Worker drift engine (Euler/RK2) over a labeled current fixture → optional sensitivity compare → illustrative exposure ranking → deterministic JSON/HTML export. Static Vite build (`vercel.json`). See [docs/architecture.md](docs/architecture.md), [docs/drift-engine.md](docs/drift-engine.md), [docs/validation.md](docs/validation.md).

## Stack

- Node **22+**, **pnpm** (see `packageManager` in `package.json`)
- React + Vite + TypeScript (strict)
- MapLibre GL JS (MapLibre demotiles basemap — no API key)
- Agent workflow from [`agent-workflow-code-ts`](https://github.com/Maciker/agent-workflow-code-ts) (pinned in `docs/workflow-provenance.json`)
- Synthetic current-field fixture for engine wiring; real Copernicus fetch blocked without private credentials ([docs/data-pipeline.md](docs/data-pipeline.md))

## Setup

```bash
pnpm install
pnpm setup:hooks   # optional local git hooks
pnpm data:generate-synthetic
pnpm dev
```

## Scripts

```bash
pnpm typecheck
pnpm lint
pnpm test
pnpm test:e2e       # Playwright smoke on `pnpm build` + preview (see docs/hosting.md)
pnpm build
pnpm quality:fast      # typecheck + lint + test
pnpm quality:full      # + arch, knip, jscpd, ratchet
pnpm ai:sync           # regenerate vendor adapters from .ai/
pnpm vendors:check
pnpm dogfood:check
pnpm data:fetch-episode   # requires private Copernicus credentials
pnpm data:build-fixture   # after a successful fetch
```

## Layout

```text
.ai/            canonical agent workflow (do not hand-edit vendor projections)
src/
  domain/       drift engine, playback, exposure, export
  data/         synthetic episode + illustrative exposure zones
  ui/           React app, controls, MapLibre view
  worker/       drift Web Worker
tools/          quality, vendor sync, QA harness
docs/           product, pipeline, validation, storyboard
```

## Licence and attribution

- Application code: [MIT](./LICENSE)
- Workflow third-party notices: [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)
- Ocean data: the shipped default fixture (`synthetic-steady`) is labeled local demo data, not a CMEMS product. When a real episode is fetched, redistribute under the [Copernicus Marine Service licence](https://marine.copernicus.eu/user-corner/service-commitments-and-licence) with mandatory credit
- Basemap: [MapLibre demotiles](https://demotiles.maplibre.org/)

## Visibility

Repository `Maciker/ocean-drift` is **public**. No secrets in the repo; see `.env.example`.
