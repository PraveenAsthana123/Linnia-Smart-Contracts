# linnia-smart-contracts

> Purpose: NOT DOCUMENTED in package.json. Add a one-line description.

> Generated from the repository code on 2026-12-24. Facts only; items marked NOT DOCUMENTED / NOT RUN were not found or not executed.

## At a glance

| Item | Status |
|---|---|
| Pages found | 0 |
| API routes found | 0 |
| Database | detected () |
| Local AI (Ollama) referenced in code | no |
| Tests present | yes |
| CI workflow | no |
| Dockerfile | no |
| Lockfile | yes |
| Install + build (this audit) | INSTALL OK, no build script |
| Tailwind in dependencies | no |

## Technology stack

- **babel-polyfill** ^6.26.0: NOT DOCUMENTED
- **babel-preset-es2015** ^6.24.1: NOT DOCUMENTED
- **babel-preset-stage-2** ^6.24.1: NOT DOCUMENTED
- **babel-preset-stage-3** ^6.24.1: NOT DOCUMENTED
- **babel-register** ^6.26.0: NOT DOCUMENTED
- **bs58** ^4.0.1: NOT DOCUMENTED
- **ethereumjs-util** ^5.1.3: NOT DOCUMENTED
- **ganache-cli** ^6.0.3: NOT DOCUMENTED
- **multihashes** ^0.4.13: NOT DOCUMENTED
- **solidity-coverage** ^0.4.9: NOT DOCUMENTED
- **solium** ^1.1.3: NOT DOCUMENTED
- **truffle** ^4.0.6: NOT DOCUMENTED
- **zeppelin-solidity** 1.6.0: NOT DOCUMENTED

Full table with runtime, CI and schema: [docs/TECH_STACK.md](docs/TECH_STACK.md).

## Architecture

Context and container views: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Role views (solution, enterprise, security, GRC, strategy): [docs/architecture/](docs/architecture/).

### Request flow

```mermaid
flowchart LR
  B[Browser] --> P[Next.js page] --> R[API route] --> D[(Database)]
```

More: [docs/FLOWCHARTS.md](docs/FLOWCHARTS.md) and [docs/SEQUENCE_DIAGRAMS.md](docs/SEQUENCE_DIAGRAMS.md).

## Run it

```bash
npm ci
npm run start   # npm run start:testrpc
npm run test   # truffle test
```

Default URL: http://localhost:7545

## Configuration

No environment variables found in code.


## Pages


## API routes

None found.

## Known gaps

- No CI workflow.
- Security review, load test and accessibility audit: NOT RUN.

## License

Private repository. No licence granted.
