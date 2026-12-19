# euSíndico

Aplicação web **mobile-first** para síndicos profissionais organizarem o dia a dia dos condomínios que administram: prédios, compromissos, planejamentos, documentos e relatórios em um só lugar. TCC de Engenharia de Software da Católica SC. Problema, requisitos, regras de negócio e modelo de dados: **[RFC](documentation/RFC/RFC.md)**.

O uso de referência é o **celular** (RNF08). A partir de 840px, a mesma aplicação ganha menu lateral, tabelas e barra de filtros, sem alterar o fluxo mobile ([DESIGN.md](frontend/documentation/DESIGN.md)).

## Funcionalidades

- **Prédios**, **compromissos** (agenda com responsável, conclusão e filtros), **planejamentos futuros** (obras com orçamento).
- **Relatórios mensais** em PDF e **documentos** (atas e normas).
- **Equipe**: convite de funcionários com os perfis Síndico, Gestor e Colaborador.
- **Conta**: perfil, troca de e-mail e senha, recuperação de senha, suporte e exclusão de conta.

Fora do escopo (RFC 2.6): gestão financeira do condomínio, comunicação com moradores, controle de portaria e app nativo.

## Stack

| Área | Tecnologias |
|---|---|
| Frontend | Vue 3 + TypeScript, Vite, Vuetify, Pinia, Vue Router, Axios, VeeValidate + Zod |
| Backend | ASP.NET Core (.NET 10) em camadas, EF Core + MySQL 8, JWT + BCrypt, FluentValidation, QuestPDF, MailKit, AWS S3, OpenAPI + Scalar, OpenTelemetry (Grafana Cloud) |
| Testes e qualidade | xUnit + Moq, Vitest, Cypress, ESLint + Oxlint + Prettier + vue-tsc, SonarCloud, GitHub Actions |
| Infraestrutura | Docker Compose, Caddy (HTTPS), AWS (EC2, ECR, S3, CloudFormation, Systems Manager) |

## Estrutura

```
backend/         API .NET (código e testes)
frontend/        SPA Vue (código, testes e DESIGN.md)
deploy/          Compose, Caddyfile, CloudFormation e scripts de produção
documentation/   Documentação do projeto (índice abaixo)
.github/         CI e deploy
```

## Como rodar

Requer .NET 10 SDK, MySQL 8+ e Node.js 22.18+. Com os segredos configurados ([GETTING_STARTED.md](documentation/GETTING_STARTED.md)):

```bash
cd backend/euSindico.Api && dotnet run     # API
cd frontend && npm install && npm run dev  # frontend, em outro terminal
```

## Documentação

Uma fonte de verdade por assunto, em `documentation/` (cada módulo traz seu backend e seu frontend juntos):

| Documento | Conteúdo |
|---|---|
| [RFC](documentation/RFC/RFC.md) | Requisitos, regras de negócio, fluxos, modelo de dados |
| [GETTING_STARTED](documentation/GETTING_STARTED.md) | Ambiente, configuração, migrations e comandos |
| [ARCHITECTURE](documentation/ARCHITECTURE.md) | Camadas do backend e estrutura do frontend |
| [AUTHENTICATION](documentation/AUTHENTICATION.md) | Tokens, sessão, conta e recuperação de senha |
| [SECURITY](documentation/SECURITY.md) | Medidas de segurança e o porquê de cada uma |
| [QUALITY](documentation/QUALITY.md) | Testes, lint, SonarCloud, CI e convenções |
| [modulos/](documentation/modulos/) | `PREDIOS`, `EQUIPE`, `COMPROMISSOS`, `PLANEJAMENTOS`, `DOCUMENTOS`, `RELATORIOS` |
| [frontend/documentation/DESIGN](frontend/documentation/DESIGN.md) | Tema, padrões de componente e layout responsivo |
| [deploy/README](deploy/README.md) | Hospedagem, deploy e operação |

## Licença

[MIT](LICENSE)
