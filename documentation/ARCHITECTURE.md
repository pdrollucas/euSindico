# Arquitetura

Estrutura do backend e do frontend. Requisitos e modelo de dados: [RFC](RFC/RFC.md) (seção 5). Hospedagem: [deploy/README.md](../deploy/README.md). Decisões por módulo: [modulos/](modulos/).

## Backend (.NET 10, em camadas)

```
euSindico.Api ──> euSindico.Infrastructure ──> euSindico.Application ──> euSindico.Domain
     └──────────────────────────────────────────────────┘
```

**As setas só apontam para dentro.** A Application declara as interfaces (`IUsuarioRepository`, `IPasswordHasher`...) e a Infrastructure as implementa, nunca o contrário. A Api é o *composition root* (injeção de dependência).

| Camada | Responsabilidade | Depende de | Tecnologia |
|---|---|---|---|
| **Domain** | Entidades e invariantes (`Usuario`, `Predio`, `PredioUsuario`, `ConviteFuncionario`, `Compromisso`, `Planejamento`, `Documento`, `Relatorio`...); sem acesso a dados, HTTP ou infraestrutura | Nada | Nenhuma |
| **Application** | Casos de uso (`*Service`), DTOs, interfaces, `AutorizacaoPredioService`, geração do PDF; sem EF, AWS nem HTTP | Domain | QuestPDF |
| **Infrastructure** | `AppDbContext` e migrations, repositories, S3, BCrypt, JWT, MailKit (SMTP), `FusoHorarioTimeProvider`; não expõe tipos de EF, SDK ou MailKit para fora | Application | EF Core + Pomelo (MySQL), AWSSDK.S3 |
| **Api** | Controllers, `Program.cs` (DI, JWT, CORS, rate limit, middlewares, OpenAPI/Scalar), FluentValidation, tratamento global de erros, cookie do refresh token | Application; Infrastructure só para o DI | JwtBearer, Scalar, FluentValidation |

- Controllers só recebem, delegam ao Service e respondem. Não instanciam repository nem `DbContext`.
- A Application recebe e devolve só o valor do token (`string`); cookies são assunto da Api.
- O "agora" vem de um `TimeProvider` com o fuso da aplicação (ver [GETTING_STARTED.md](GETTING_STARTED.md)).

Fluxo de uma requisição: Controller (valida o DTO) → Service (regras, usando as entidades) → Repository via interface (EF Core ou AWS SDK) → resposta DTO.

## Frontend (Vue 3 + TypeScript SPA)

| Tecnologia | Papel |
|---|---|
| Vue 3 (`<script setup>`), Vuetify, Vue Router, Pinia, Axios, Vite | Base do app (RFC 5.4) |
| TypeScript | Decisão desta camada: o backend é fortemente tipado e, sem TS, a tipagem se perderia na borda entre os dois. Os tipos espelham os DTOs |
| Zod | Valida em runtime as respostas na fronteira de `services/`; os mesmos schemas validam formulários via VeeValidate (uma fonte de verdade por DTO) |
| Vitest, Cypress | Testes ([QUALITY.md](QUALITY.md)) |

A **landing page pública** antes do login não está no RFC 2.1.0 (que começa no login): é uma mudança de escopo registrada aqui.

```
src/
├── assets/  components/  composables/  layouts/  views/  router/
├── stores/  services/  schemas/  types/  utils/  plugins/
cypress/ { e2e, component, fixtures, support }
```

| Pasta | Faz | Não faz |
|---|---|---|
| `views/` | Monta a tela: compõe componentes, usa a store, reage à rota | Chamar `axios`, ter regra de negócio complexa |
| `components/` | Renderiza por `props` e emite `emits` | Conhecer store ou HTTP |
| `stores/` | Estado compartilhado, orquestra os `services/` | Conhecer status ou headers HTTP |
| `services/` | Uma função por endpoint; valida a resposta com `schemas/` | Guardar estado |
| `schemas/`, `types/` | Schemas Zod; tipos inferidos deles (`z.infer`), nunca escritos à mão | Lógica de UI ou HTTP |
| `composables/` | Lógica reativa reutilizável (`useX`) | Fazer parte da árvore de componentes |
| `router/` | Rotas e guarda de autenticação | Lógica de tela |

Dependências: `views → stores → services → schemas/types`, e `views → components` (que não conhecem store nem service).

### Módulos

| Módulo | Views | Store | Endpoints |
|---|---|---|---|
| Landing | `LandingView` | — | — |
| Autenticação | `LoginView`, `RegistrarView`, `EsqueciSenhaView`, `VerificarCodigoView`, `RedefinirSenhaView` | `authStore`, `recuperacaoSenhaStore` | `/auth/*` |
| Configurações | `ConfiguracoesView` (hub), `PerfilConfigView`, `SegurancaConfigView`, `SuporteConfigView`, `ContaConfigView` | `perfilStore`, `suporteStore` | `/perfil*`, `/suporte` |
| Prédios | `PrediosListView`, `PredioDetalheView` | `predioStore` | `/predios/*` |
| Equipe | seção em `PredioDetalheView`, `AceitarConviteView` (pública) | `equipeStore` | `/predios/{id}/convites`, `/equipe`, `/convites/{token}` |
| Compromissos | `CompromissosListView`, `CompromissoDetalheView` | `compromissoStore` | `/compromissos` |
| Planejamentos | `PlanejamentosListView`, `PlanejamentoDetalheView` | `planejamentoStore` | `/predios/{id}/planejamentos` |
| Documentos | `DocumentosListView` (atas e normas) | `documentoStore` | `/predios/{id}/atas`, `/normas` |
| Relatórios | `RelatoriosListView` | `relatorioStore` | `/predios/{id}/relatorios` |

As decisões de tela de cada módulo estão na seção "Frontend" do respectivo doc em [modulos/](modulos/). Os módulos de um prédio guardam o papel do usuário em `predioStore.predioAtual` (do backend, nunca inferido).

### Rotas e layouts

| Rota | Pública? | Layout |
|---|---|---|
| `/` | Sim | `LandingLayout` |
| `/login`, `/registrar`, `/esqueci-senha`, `/verificar-codigo`, `/redefinir-senha`, `/convite/:token` | Sim | `AuthLayout` |
| `/home`, `/predios/**`, `/compromissos/**`, `/configuracoes` | Não (`meta.requiresAuth`) | `AppLayout` |

- **Guarda** (`router.beforeEach`): sem sessão, vai para `/login` (nunca `/`: quem tenta uma rota protegida já quer entrar). Dispara o bootstrap da sessão ([AUTHENTICATION.md](AUTHENTICATION.md)). O convite chega direto pelo link do e-mail, sem passar pela landing.
- **Navegação logada:** a Home é o hub (cards de Compromissos, Prédios e Configurações) e o único lugar com o FAB de Logout. Cada tela filha tem o `AppHeader` compartilhado (voltar, título, atalho da Home) e seu FAB de ação. `AppLayout` é só a casca (`v-app` + `v-main` + `router-view`).
- **"Voltar" não usa `router.back()`** (quebra em F5 e deep link): cada rota declara `meta.voltarPara`, uma função pura calculada dos parâmetros da própria rota (`/predios/:id/planejamentos` sempre volta para `/predios/:id`).
- **Desktop (≥840px):** `AppNavRail` com os destinos do hub e "Sair". Não há Home no desktop: a guarda redireciona `home` → `/compromissos` (`ehDesktop()`, em `utils/layout.ts`) e o `AppLayout` faz o mesmo `replace` se a janela for redimensionada. A mesma view troca só as peças de apresentação (`useDisplay().mdAndUp`); detalhes visuais em [DESIGN.md](../frontend/documentation/DESIGN.md).

### Comunicação com o backend

- Uma instância do Axios (`plugins/axios.ts`), com `baseURL` de `VITE_API_BASE_URL` (nunca fixo no código). Token e renovação: [AUTHENTICATION.md](AUTHENTICATION.md).
- **Erros:** a API responde só `title` + `status` (sem `type`/`code`). O frontend **decide comportamento pelo `status`, nunca pelo texto do `title`**. Em geral a mensagem exibida é do próprio frontend (um `409` no cadastro vira "este e-mail já está cadastrado"). Quando um `status` cobre exceções com significados diferentes (um `409` de prédio é duplicidade **ou** limite de 20) e o `title` já é uma mensagem pronta, o frontend o mostra direto (`error.response.data?.title`, tipado por `types/erroApi.types.ts`).
