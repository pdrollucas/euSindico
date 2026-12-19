<h1 align="center">euSíndico</h1>

<p align="center">
  <strong>Tudo o que o síndico profissional precisa para organizar o dia a dia dos condomínios, no celular.</strong><br>
  Prédios, compromissos, planejamentos, atas, normas e relatórios mensais em um só lugar.
</p>

<p align="center">
  <img src="documentation/images/landing.png" alt="Página inicial do euSíndico" width="260">
</p>

> Projeto de TCC de Engenharia de Software da Católica SC, pedido por um síndico profissional real. Problema, requisitos e regras de negócio: **[RFC](documentation/RFC/RFC.md)**.

## Por que o euSíndico

Síndicos profissionais cuidam de vários condomínios ao mesmo tempo, e visitas, reuniões, obras e documentos acabam espalhados por agenda, WhatsApp e planilhas. As soluções existentes focam na gestão financeira ou trazem funcionalidades demais. O euSíndico foca no **dia a dia do síndico**:

- **Pensado para o celular.** Telas desenhadas primeiro para a visita ao condomínio. No desktop, a mesma aplicação ganha menu lateral, tabelas e filtros à vista.
- **Um lugar só.** Compromissos, planejamentos, documentos e relatórios ligados a cada prédio.
- **Relatório em um toque.** O PDF mensal sai pronto dos compromissos concluídos.
- **Equipe com permissões.** Convide funcionários como Gestor ou Colaborador, cada um vendo só o que deve.

## Funcionalidades

| | |
|---|---|
| **Prédios** | Cadastro dos condomínios administrados |
| **Compromissos** | Agenda de reuniões, visitas técnicas e inspeções, com responsável, orçamento, conclusão e filtros |
| **Planejamentos** | Obras e melhorias futuras, com data e orçamento previsto |
| **Relatórios** | PDF mensal das atividades concluídas, com total e orçamento do mês |
| **Documentos** | Atas de reunião e normas internas de cada prédio |
| **Equipe** | Convite por e-mail com os perfis Síndico, Gestor e Colaborador |
| **Conta** | Perfil, troca de e-mail e senha, recuperação de senha, suporte e exclusão de conta |

Fora do escopo (RFC 2.6): gestão financeira do condomínio, comunicação com moradores, controle de portaria e app nativo.

## Telas

<table>
  <tr>
    <td align="center"><img src="documentation/images/login.png" alt="Login" width="220"><br><sub>Login</sub></td>
    <td align="center"><img src="documentation/images/home.png" alt="Home" width="220"><br><sub>Home</sub></td>
    <td align="center"><img src="documentation/images/compromissos.png" alt="Lista de compromissos" width="220"><br><sub>Compromissos</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="documentation/images/compromisso-filtros.png" alt="Filtros de compromissos" width="220"><br><sub>Filtros</sub></td>
    <td align="center"><img src="documentation/images/predios.png" alt="Lista de prédios" width="220"><br><sub>Prédios</sub></td>
    <td align="center"><img src="documentation/images/predio-detalhes.png" alt="Detalhes do prédio" width="220"><br><sub>Detalhes do prédio</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="documentation/images/documentos.png" alt="Atas e normas" width="220"><br><sub>Documentos</sub></td>
    <td align="center"><img src="documentation/images/equipe.png" alt="Equipe" width="220"><br><sub>Equipe</sub></td>
    <td align="center"><img src="documentation/images/relatorios.png" alt="Relatórios" width="220"><br><sub>Relatórios</sub></td>
  </tr>
</table>

### No desktop

<p align="center">
  <img src="documentation/images/desktop-compromissos.png" alt="Compromissos no desktop, com menu lateral, tabela e filtros" width="760">
</p>

### Relatório mensal em PDF

<p align="center">
  <img src="documentation/images/relatorio-pdf.png" alt="Relatório mensal completo em PDF" width="520">
</p>

## Qualidade

Análise estática contínua no SonarCloud, com testes automatizados em cada camada (xUnit no backend; Vitest e Cypress no frontend) e CI no GitHub Actions.

<table>
  <tr>
    <td align="center"><img src="documentation/images/sonar-backend.png" alt="SonarCloud, backend" width="420"><br><sub>Backend</sub></td>
    <td align="center"><img src="documentation/images/sonar-frontend.png" alt="SonarCloud, frontend" width="420"><br><sub>Frontend</sub></td>
  </tr>
</table>

O backend (~5 mil linhas de C#) passa no Quality Gate com nota A em segurança, confiabilidade e manutenibilidade, 100% dos *security hotspots* revisados, **95,2% de cobertura** e apenas 0,9% de duplicação. Nenhuma vulnerabilidade nem bug foi detectado, e a cobertura alta reflete a regra de que toda funcionalidade nova chega com testes. O frontend (~9,1 mil linhas de TypeScript e Vue) também tem nota A em segurança e manutenibilidade, 100% dos hotspots revisados e duplicação de 0,2%, mas não passa no Quality Gate: a cobertura está em 47,7%, abaixo do mínimo de 80% exigido, e restam 10 issues de confiabilidade (nota B). **Os resultados mostram um código limpo e seguro nas duas pontas**, com o backend bem coberto por testes automatizados e a cobertura do frontend como o ponto em evolução.

Estratégia de testes e convenções em [QUALITY](documentation/QUALITY.md).

## Stack

| Área | Tecnologias |
|---|---|
| Frontend | Vue 3 + TypeScript, Vite, Vuetify, Pinia, Vue Router, Axios, VeeValidate + Zod |
| Backend | ASP.NET Core (.NET 10) em camadas, EF Core + MySQL 8, JWT + BCrypt, FluentValidation, QuestPDF, MailKit, AWS S3, OpenAPI + Scalar, OpenTelemetry (Grafana Cloud) |
| Testes e qualidade | xUnit + Moq, Vitest, Cypress, ESLint + Oxlint + Prettier + vue-tsc, SonarCloud, GitHub Actions |
| Infraestrutura | Docker Compose, Caddy (HTTPS), AWS (EC2, ECR, S3, CloudFormation, Systems Manager) |

## Como rodar

Requer .NET 10 SDK, MySQL 8+ e Node.js 22.18+. Com os segredos configurados ([GETTING_STARTED](documentation/GETTING_STARTED.md)):

```bash
cd backend/euSindico.Api && dotnet run      # API
cd frontend && npm install && npm run dev   # frontend, em outro terminal
```

## Estrutura

```
backend/         API .NET (código e testes)
frontend/        SPA Vue (código, testes e DESIGN.md)
deploy/          Compose, Caddyfile, CloudFormation e scripts de produção
documentation/   Documentação do projeto
.github/         CI e deploy
```

## Documentação

| Documento | Conteúdo |
|---|---|
| [RFC](documentation/RFC/RFC.md) | Requisitos, regras de negócio, fluxos, modelo de dados |
| [GETTING_STARTED](documentation/GETTING_STARTED.md) | Ambiente, configuração, migrations e comandos |
| [ARCHITECTURE](documentation/ARCHITECTURE.md) | Camadas do backend e estrutura do frontend |
| [AUTHENTICATION](documentation/AUTHENTICATION.md) | Tokens, sessão, conta e recuperação de senha |
| [SECURITY](documentation/SECURITY.md) | Medidas de segurança e o porquê de cada uma |
| [QUALITY](documentation/QUALITY.md) | Testes, lint, SonarCloud, CI e convenções |
| [modulos/](documentation/modulos/) | `PREDIOS`, `EQUIPE`, `COMPROMISSOS`, `PLANEJAMENTOS`, `DOCUMENTOS`, `RELATORIOS` |
| [DESIGN](frontend/documentation/DESIGN.md) | Tema, padrões de componente e layout responsivo |
| [deploy/README](deploy/README.md) | Hospedagem, deploy e operação |

## Licença

[MIT](LICENSE)
