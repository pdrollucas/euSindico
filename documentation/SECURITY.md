# Segurança

Medidas de segurança do backend e do frontend, com o porquê das decisões. Os fluxos estão em [AUTHENTICATION.md](AUTHENTICATION.md); as intenções, na seção 6 do [RFC](RFC/RFC.md). O euSíndico é tratado como produto real, com esse padrão.

## 1. Tokens

Modelo (duração, transporte, guarda) em [AUTHENTICATION.md](AUTHENTICATION.md).

- **Por que dois tokens:** com um JWT único de 8 h, um token roubado valia até 8 h depois do logout. Agora o access vazado vale ≤30 min e não renova se o refresh foi revogado. A UX é a mesma (a renovação é invisível).
- **Revogação do refresh:** rotação a cada renovação, logout (só a sessão atual) e troca/redefinição de senha (todas as sessões). Revogar não invalida o access já emitido; só impede a próxima renovação.
- **Atributos do cookie:** `HttpOnly` (um XSS não lê o token), `Secure` (só HTTPS), `Path=/auth` (só vai aos endpoints que o usam), `Expires` igual ao `expira_em` do banco. `SameSite=None` foi escolhido quando front e API podiam estar em domínios diferentes; em produção são subdomínios do mesmo site, então endurecer para `Lax` é melhoria possível, não pendência.
- **Access token só em memória:** a janela de exposição fica em ≤30 min e só com a aba aberta.
- **CSRF:** o cookie só trafega em `/auth/refresh` e `/auth/logout`. O CORS nunca usa `AllowAnyOrigin` e a API só aceita `application/json`, então toda escrita é requisição não simples e exige preflight aprovado. Origem não cadastrada não passa dele e o cookie nunca é enviado. O resto da API usa `Bearer`, que o navegador não anexa sozinho. O frontend não precisa de token CSRF.
- **Validação do JWT** (`Program.cs`): assinatura, `Issuer`, `Audience`, expiração sem tolerância de relógio.

## 2. Senhas

BCrypt; a senha em texto puro nunca é persistida nem logada. Troca exige a senha atual, e trocar ou redefinir revoga todas as sessões. O login não valida força (só ajudaria um invasor a descobrir as regras).

## 3. Entrada e XSS

**Duas camadas.** A primária é o escape do Vue (`{{ }}`). A secundária é a validação no backend, que **rejeita** (nunca sanitiza) o que não parece dado legítimo, para que scripts nem sejam persistidos e outros consumidores (PDF, e-mail) não dependam de lembrar de escapar.

| Campo | Validator | Regra |
|---|---|---|
| Nome | `NomeValidator` | `^[\p{L}\s'-]+$` |
| E-mail | `EmailValidator` | Regex HTML5, mais rígida que o `.EmailAddress()` padrão |
| `titulo`, `nomePrestadorServico` | `TituloValidator`, `PrestadorServicoValidator` | Allowlist (letras, números, espaço e `. , : ; ' - ( ) / º ª & % # ! ? + @ $ °`), máx. 150 |
| `detalhes` | `DetalhesValidator` | Texto livre: máx. 2000 e sem `<` `>` (uma allowlist barraria "R$ 1.200,00" ou "a@b.com") |
| Nome de arquivo | validação de documentos | Rejeita `< > " \` { } \| \ / : * ?`, controle e ponto inicial |

`TituloValidator` e `DetalhesValidator` também servem aos Planejamentos. Não há regra genérica: cada campo novo precisa da sua.

**Frontend:**
- `v-html` é proibido (regra ESLint `vue/no-v-html`), assim como `eval`, `new Function` e `innerHTML`. Se um dia for preciso, passar por DOMPurify.
- VeeValidate + Zod replicam as regras do backend (nome, e-mail, senha). **É UX, não segurança:** o backend revalida tudo e é a fonte de verdade.

## 4. Arquivos (RN12)

- **Backend:** extensão em allowlist (PDF, DOCX, JPG, PNG), 20 MB, **conteúdo conferido pela assinatura (magic bytes)** e não pelo `Content-Type`. Download sempre como anexo com `X-Content-Type-Options: nosniff`. O nome do usuário nunca entra na chave do S3. Detalhes em [DOCUMENTOS.md](modulos/DOCUMENTOS.md).
- **Frontend:** valida nome, extensão e tamanho antes do upload (`utils/arquivoDocumento.ts`) só para feedback rápido. O `accept` do seletor não é validação.
- **Abrir em nova aba:** o tipo do Blob vem da **extensão** (`contentTypeDe`), nunca do `Content-Type` da resposta. Só PDF e imagem abrem; DOCX é baixado. Um Blob `text/html` rodaria no origin do app.
- **Limites:** 10 envios/min por usuário (`429`), 10 normas por prédio e 5 atas por mês (`409`). O frontend só exibe a mensagem; não conta nada.

## 5. Erros e autorização

`ApplicationExceptionHandler` traduz exceções de negócio em HTTP: `EmailJaCadastrado` 409, `CredenciaisInvalidas` e `RefreshTokenInvalido` 401, `SenhaAtualIncorreta` 400, `UsuarioNaoEncontrado` 404. Qualquer outra vira 500 com texto genérico fixo; a mensagem real só vai ao log.

**Anti-enumeração:** login, refresh, logout, `esqueci-senha` e `redefinir-senha` respondem igual para os casos "não existe", "errado" e "expirado". O cooldown anônimo é silencioso, e a UI nunca afirma que um e-mail existe.

Autorização: `[Authorize]` em tudo fora de `/auth/*`; `usuarioId` sempre da claim `sub`.

## 6. Segredos e dados

- Nada de segredo versionado (`appsettings.json` só tem placeholders): User Secrets em desenvolvimento, variáveis de ambiente em produção. No CI, `JWT_SECRET_KEY_TEST_FOR_SONAR` só sobe a API nos testes de integração.
- A chave JWT é aleatória (256+ bits), diferente em cada ambiente, e a API **falha na inicialização** se faltar (sem isso o erro só apareceria na primeira requisição).
- Variáveis `VITE_*` ficam visíveis no bundle: **nunca segredo**. `.env.example` é versionado; `.env.local`, não.
- EF Core parametrizado (sem SQL manual). FKs `Restrict`; exclusões em massa são explícitas no código.
- CI roda `npm audit` (falha em severidade alta/crítica); `package-lock.json` é versionado.

## 7. Comunicação

- **HTTPS:** o Caddy termina o TLS (Let's Encrypt), redireciona HTTP e envia HSTS de 1 ano. A API só recebe HTTP na rede Docker e o esquema chega por `X-Forwarded-Proto`. O dev server do Vite roda em HTTP, aceitável em `localhost`.
- **CORS** (policy `Frontend`): origens de `Cors:AllowedOrigins`, fail-closed se vazio, com `AllowCredentials()` (por isso `withCredentials: true` em toda chamada Axios). Dev libera `http://localhost:5173`; produção usa `Cors__AllowedOrigins__0=https://eusindicogestao.com.br`. Testes em `CorsTests.cs`.
- **Headers** (`deploy/Caddyfile`): CSP `default-src 'self'` com `connect-src` da API (`style-src 'unsafe-inline'` por causa do Vuetify; `blob:` para PDFs abertos em aba); `frame-ancestors 'none'`; `nosniff`; `Referrer-Policy: strict-origin-when-cross-origin`; `Permissions-Policy` sem câmera, microfone e geolocalização; sem cabeçalho `Server`.

## 8. Rate limiting

Rate limiter nativo do ASP.NET Core, janela fixa, sem fila (`QueueLimit = 0`), resposta `429`.

| Política | Limite | Partição | Endpoints |
|---|---|---|---|
| `auth` | 5/min | IP + rota | login, registrar, refresh, recuperação de senha, troca de e-mail |
| `upload` | 10/min | usuário (`sub`) | envio de atas e normas |
| `suporte` | 3/h | usuário (`sub`) | `POST /suporte` |

- **Por IP e não por conta:** bloquear a conta após N erros deixaria qualquer um trancar a conta alheia (DoS).
- **Sem lockout progressivo:** com RNF04, 5 tentativas/min já inviabilizam força bruta, e escalar exigiria estado compartilhado (Redis) se a API tiver várias instâncias. Fica como melhoria futura. O limiter também é em memória, por instância.
- **Atrás do Caddy:** o `ForwardedHeadersMiddleware` só confia em `X-Forwarded-For` e `X-Forwarded-Proto` de redes em `ReverseProxy:KnownNetworks` (CIDR), com `ForwardLimit = 1`. Sem rede configurada, nem é registrado (fail-closed), então ninguém forja IP. O Caddy descarta um `X-Forwarded-For` recebido de fora. Testes em `ForwardedHeadersTests.cs`.
- **Recuperação de senha:** o cooldown de 2 min por conta complementa o limite por IP (5/min por IP ainda daria dezenas de e-mails/h contra a mesma conta). O envio de e-mail é síncrono, adequado a RNF07 (100 usuários simultâneos); fila própria seria evolução futura.

## 9. Mapeamento com o RFC 6.1 (OWASP)

| Medida | Onde |
|---|---|
| Autenticação segura | JWT + BCrypt (1, 2) |
| Autorização | `[Authorize]` + claim `sub` (5) |
| Validação de entrada | FluentValidation e Zod (3) |
| SQL Injection | EF Core parametrizado (6) |
| XSS | Escape do Vue + validação (3) |
| HTTPS | Caddy, HSTS, CSP (7) |
| Erros sem dados sensíveis | `ApplicationExceptionHandler` (5) |
| Força bruta | Rate limiting (8) |
| Recuperação de conta | Código por e-mail, anti-enumeração, uso único (5, [AUTHENTICATION.md](AUTHENTICATION.md)) |

## 10. Pendências

Configuração obrigatória em produção (ambiente, não código):
- `Cors__AllowedOrigins__0=https://eusindicogestao.com.br`: sem ela o frontend não chama a API.
- `ReverseProxy__KnownNetworks__0` com a rede Docker do Caddy: sem ela o rate limit trata todos os usuários como um só.
