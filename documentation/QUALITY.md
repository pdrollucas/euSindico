# Testes e qualidade

**Regra:** toda funcionalidade nova (backend: Service, Repository, Controller; frontend: view, componente, store, composable, service, schema) vem com os testes correspondentes antes do PR. Os comandos estão em [GETTING_STARTED.md](GETTING_STARTED.md).

## Backend (xUnit + Moq)

Um projeto de teste por camada em `backend/tests/` (`Domain`, `Application`, `Infrastructure`, `Api`). Os de `Api` são de integração: sobem a API inteira em memória com `WebApplicationFactory` (por isso o CI injeta `Jwt__SecretKey`).

## Frontend

| Camada | Ferramenta | O que cobre | Onde |
|---|---|---|---|
| Unitário | Vitest (Node + jsdom) | `utils/`, composables, stores, schemas Zod, interceptors | `*.spec.ts` ao lado do código |
| Componente | Cypress (`cy.mount`) | Props, eventos, estados, com stores e services mockados | `cypress/component/**` |
| E2E mockado | Cypress + `cy.intercept` | Fluxos de tela a tela, sem backend | `cypress/e2e/**` |

Convenções:
- Seletores só por `data-cy`, nunca classe CSS ou texto, para que estilo e copy não quebrem testes alheios.
- Em `cy.mount`, o spy de um evento entra como prop `onNomeDoEvento`; sem isso o alias não existe.
- Interceptors do Axios: testar com `axios-mock-adapter` (troca só o transporte). Um `vi.mock('axios')` não exercita os interceptors reais.
- Schemas Zod são testados rejeitando payload malformado. Fixtures em `cypress/fixtures/` espelham os DTOs e acompanham o schema.
- Regras replicadas do backend (`SenhaForteValidator`, `EmailValidator`, `NomeValidator`) devem ficar em sincronia. Um teste vermelho aqui indica divergência.
- **Viewport:** os E2E usam celular (390×844, `cypress.config.ts`) porque o produto é mobile-first. Os de desktop (rail, QR code, tabelas) ficam em `cypress/e2e/desktop/` com `cy.viewport(1280, 800)`.
- `dev:cypress` roda o Vite com `CYPRESS=true`, que desliga o Vue DevTools: o painel cobria elementos e causava falhas intermitentes de "element is being covered". Usa a porta 5173 (origem já liberada no CORS) e `cross-env` por causa do Windows.

**Lacuna conhecida:** E2E completo (frontend + API + MySQL de teste) não existe. Faria sentido antes da implantação final.

## Análise estática e CI

| Ferramenta | Papel |
|---|---|
| oxlint → ESLint (`--max-warnings=0`) | Lint em duas passadas; inclui `vue/no-v-html` |
| Prettier | Formatação |
| vue-tsc `--build` | Tipos em `.vue` (os *project references* exigem `--build`) |
| Zod | Valida em runtime o formato real das respostas |
| SonarCloud | Duplicação, complexidade, vulnerabilidades, cobertura |

- **CI:** `backend-ci.yml` (build, testes, Sonar) e `frontend-ci.yml` (lint, type-check, build, Vitest com cobertura, Cypress componente e E2E, Sonar). Rodam em push/PR que toquem a pasta; em falha do frontend, vídeos e screenshots viram artifact. Deploy: [deploy/README.md](../deploy/README.md).
- **SonarCloud:** um projeto por parte (o frontend usa `SONAR_TOKEN_FRONTEND`, config em `frontend/sonar-project.properties`). Quality Gate padrão "Sonar Way": cobertura em código novo ≥ 80% (Vitest + Cypress, via `lcov`) e duplicação ≤ 3%. A *New Code Definition* é "30 dias", configurada na UI do Sonar, não no repositório. Na primeira análise, o gate passa trivialmente (sem referência, não há código novo).
- **Observabilidade:** o backend exporta OpenTelemetry para o Grafana Cloud (ver [GETTING_STARTED.md](GETTING_STARTED.md)). O frontend não tem (ex.: Sentry), item futuro.

## Convenções

- Vue: componentes `PascalCase.vue` com `<script setup lang="ts">`; composables `useX`; stores `useXStore`; um componente por arquivo, sem regra de negócio em `components/`.
- Acessibilidade: usar os componentes do Vuetify em vez de reimplementar botão, input ou diálogo; `alt` nas imagens e `label` em todo input.
- Commits: `tipo(escopo): descrição` (ex.: `feat(frontend-auth): ...`).
- **Fluxo git (dev solo):** commits direto em `develop`; PR só para `develop` → `main` quando um fluxo completo está validado. Com mais pessoas, PR passa a ser obrigatório também em `develop`. O CI precisa estar verde antes de qualquer merge em `main`.
- Pendência: hooks de pre-commit (`husky` + `lint-staged`); hoje só o CI garante o lint.
