# Primeiros passos

Rodar o backend e o frontend localmente. Produção e deploy: [deploy/README.md](../deploy/README.md).

## Pré-requisitos

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) e MySQL 8+ (local ou Docker)
- Node.js 22.18+ ou 24.12+ (traz o npm)
- VS Code com Vue (Official), sem a extensão Vetur, que conflita; ou Visual Studio 2026
- Uma vez por máquina: `dotnet tool install --global dotnet-ef`

```bash
git clone <url-do-repositorio>
cd euSindico
```

## Backend

Credenciais nunca vão para o Git. Em desenvolvimento use [User Secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) (o ASP.NET não lê `.env`):

```bash
cd backend/euSindico.Api
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Port=3306;Database=eusindico;User=root;Password=SUA_SENHA;"
dotnet user-secrets set "Jwt:SecretKey" "<chave aleatória de 32+ caracteres, só sua>"
dotnet user-secrets set "Frontend:BaseUrl" "http://localhost:5173"   # link de convite (RF29)
# SMTP: só POST /auth/esqueci-senha, convites e suporte dependem (os demais endpoints não)
dotnet user-secrets set "Smtp:Host" "smtp.gmail.com"
dotnet user-secrets set "Smtp:Port" "587"
dotnet user-secrets set "Smtp:Usuario" "seu-email@gmail.com"
dotnet user-secrets set "Smtp:Senha" "SENHA_DE_APP"
dotnet user-secrets set "Smtp:RemetenteEmail" "seu-email@gmail.com"
dotnet user-secrets set "Smtp:RemetenteNome" "euSíndico"
```

Para o SMTP local, use o [Mailtrap](https://mailtrap.io) ou uma [senha de app do Gmail](https://myaccount.google.com/apppasswords) (nunca a senha da conta). Para gerar a chave: `openssl rand -base64 48`.

```bash
dotnet run    # perfil Development; abre https://localhost:7091/scalar/v1 (OpenAPI + Scalar, só em Development)
```

### Migrations

A partir de `backend/`, sempre que uma entidade ou o `AppDbContext` mudar:

```bash
dotnet ef migrations add NomeDaMigration --project euSindico.Infrastructure --startup-project euSindico.Api
dotnet ef database update --project euSindico.Infrastructure --startup-project euSindico.Api
```

### Configuração opcional

| Chave | Uso |
|---|---|
| `S3:BucketName`, `S3:Region` (padrão `us-east-2`) | Bucket privado dos relatórios e documentos. Sem ele a API sobe, mas gerar ou baixar arquivo responde `500`. As credenciais **não** vão na configuração: o SDK usa a cadeia padrão da AWS (`aws login`/`aws configure` localmente, role da instância em produção). O pacote `AWSSDK.Signin` permite ler as credenciais do `aws login` |
| `TimeZoneId` (padrão `America/Sao_Paulo`) | Fuso do "agora" nos filtros "hoje"/"atrasados" e na regra de data de planejamentos. A imagem Docker precisa de `tzdata` (as Alpine não trazem), senão a primeira requisição que usar o relógio falha |
| `Observability:OtlpEndpoint`, `Observability:OtlpHeaders` | OpenTelemetry (traces, métricas, logs). Só exporta se o endpoint estiver definido. Use a **base** do gateway OTLP do Grafana Cloud, sem `/v1/...` (OTLP/HTTP protobuf). Em produção, `Observability__OtlpEndpoint` e `Observability__OtlpHeaders` |
| `ReverseProxy__KnownNetworks__0` | CIDR do proxy, para o rate limit ver o IP real (ver [SECURITY.md](SECURITY.md)); sem ele `X-Forwarded-For` é ignorado |
| `Suporte:EmailDestino` | Caixa que recebe `POST /suporte` |

`GET /health` responde `200` sem autenticação e sem consultar o banco.

### Ambientes

Precedência de configuração (a última vence): `appsettings.json` (sem segredos) → `appsettings.{Environment}.json` → User Secrets (só em Development) → variáveis de ambiente (produção, com `__` no lugar de `:`).

## Frontend

```bash
cd frontend
npm install
cp .env.example .env.local     # VITE_API_BASE_URL=https://localhost:7091 (não versionado)
npm run dev                    # http://localhost:5173, com HMR
```

Precisa da API rodando para tudo além da landing. O CORS já libera `http://localhost:5173`; se usar outra porta, adicione-a em `Cors:AllowedOrigins`.

| | Desenvolvimento | Produção |
|---|---|---|
| Frontend | `npm run dev` | Build estático servido pelo Caddy |
| `VITE_API_BASE_URL` | `.env.local` | Build arg da imagem: `https://api.eusindicogestao.com.br` |
| CORS no backend | `http://localhost:5173` (`appsettings.Development.json`) | `Cors__AllowedOrigins__0=https://eusindicogestao.com.br` |

## Comandos

| Comando | O que faz |
|---|---|
| `dotnet test` (em `backend/`) | Todos os testes xUnit |
| `npm run lint` / `type-check` / `build` | Lint, tipos e build do frontend |
| `npm run test:unit` (`:watch`) | Vitest |
| `npm run cypress:open` | Cypress interativo |
| `npm run cypress:run:component` / `cypress:run:e2e` | Cypress headless (o E2E sobe o dev server sozinho) |

Estratégia de testes e CI em [QUALITY.md](QUALITY.md).
