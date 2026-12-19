# Autenticação e conta

Fluxos de autenticação e gerenciamento de conta (RF01–RF07, RF35, RNF02–RNF05, RN01, RN15, RN43–RN46 do [RFC](RFC/RFC.md)), do backend ao frontend. O raciocínio de risco está em [SECURITY.md](SECURITY.md).

## Modelo

| | Access token | Refresh token |
|---|---|---|
| Formato | JWT HMAC-SHA256 (`sub`, `email`, `exp`) | String aleatória opaca de 256 bits |
| Duração | ~30 min (`Jwt:AccessTokenMinutes`) | 8 h fixas desde o login (a rotação herda o `expira_em`) |
| Transporte | Corpo JSON; `Authorization: Bearer` | Só `Set-Cookie`: `HttpOnly; Secure; SameSite=None; Path=/auth` |
| Guarda | Memória (`authStore`), nunca persistido | Cookie do navegador; no banco, só o hash SHA-256 (`refresh_tokens`) |
| Revogável | Não (stateless) | Sim (`revogado_em`) |

- Todo endpoint fora de `/auth/*` exige `[Authorize]` (RN01). O `usuarioId` vem sempre da claim `sub`, nunca de rota ou query (RN02).
- Senhas com BCrypt. Força (RNF04): 8+ caracteres com maiúscula, minúscula, número e especial. E-mail (RNF05): regex HTML5. O login só exige presença.
- `/auth/registrar` cria só contas "raiz" (síndico). Funcionários nascem de um convite aceito (RF29/RF30, ver [EQUIPE.md](modulos/EQUIPE.md)).

## Backend: quem faz o quê

| Peça | Camada |
|---|---|
| `AuthController`, `PerfilController`, `SuporteController` | Api: valida (FluentValidation), delega, devolve o status |
| `AuthService`, `PerfilService`, `SuporteService` | Application: regras e orquestração |
| `IUsuarioRepository`, `IRefreshTokenRepository`, `ICodigoRedefinicaoSenhaRepository`, `ICodigoTrocaEmailRepository` | Interface na Application, implementação na Infrastructure |
| `IPasswordHasher` (BCrypt), `ITokenService` (JWT, refresh, códigos), `IEmailSender` (MailKit) | Interface na Application, implementação na Infrastructure |
| `UseAuthentication()` + `AddJwtBearer()` (`MapInboundClaims = false`, `ClockSkew = 0`) | `Program.cs` |

## Fluxos

**Cadastro** (`POST /auth/registrar`): valida, `409` se o e-mail existe, grava com hash, `201`.

**Login** (`POST /auth/login`): `401` idêntico para "e-mail inexistente" e "senha errada" (anti-enumeração). Em sucesso, grava o hash do refresh token e responde `{ accessToken }` + `Set-Cookie`.

**Renovação** (`POST /auth/refresh`, rate limit `auth`): sem cookie, `401` sem tocar o banco. Com cookie, busca por hash entre os não revogados; se inválido, expirado ou revogado, `401`. Se válido, revoga o token usado (rotação, uso único) e emite novo access e novo cookie, herdando o `expira_em`.

**Logout** (`POST /auth/logout`, autenticado): revoga o refresh token da sessão atual, só se ele for do usuário do token. Sempre `204` e sempre limpa o cookie (idempotente, sem distinguir casos). Outros dispositivos continuam logados. O access token vive até expirar (≤30 min), mas não renova mais.

**Perfil** (autenticado):
- `GET /perfil`; `PUT /perfil` aceita só o nome.
- `PUT /perfil/senha { senhaAtual, novaSenha }`: exige a senha atual, revoga **todos** os refresh tokens e avisa por e-mail (RN45; falha do envio só vai ao log).
- `DELETE /perfil { senha }` (RN44): definitivo, em uma transação, apagando os filhos antes dos pais (FKs são `Restrict`): compromissos, planejamentos, documentos, relatórios, convites e `predio_usuarios` dos prédios dele; vínculos dele em prédios alheios; prédios; tokens e códigos; usuário. Compromissos de que ele era responsável em prédios alheios passam ao dono do prédio (RN22). Depois do commit, apaga `relatorios/{predioId}/` no S3 (falha vai ao log) e avisa por e-mail.

**Recuperação de senha** (RF06-A, anônima, 3 endpoints, rate limit `auth`):
1. `POST /auth/esqueci-senha { email }`: sempre `204`. Só gera e envia o código se o e-mail existe e o último código tem 2+ min (cooldown). Invalida códigos anteriores.
2. `POST /auth/verificar-codigo { email, codigo }`: `400` genérico se inválido. Existe só pela UX.
3. `POST /auth/redefinir-senha { email, codigo, novaSenha, confirmarSenha }`: **revalida** o código, troca a senha e revoga todas as sessões.

O código (`codigos_redefinicao_senha`) tem 6 caracteres A–Z/0–9 sem ambíguos (`0 O 1 I L`), vem de `RandomNumberGenerator`, é guardado só como hash SHA-256, vale 15 min e é de uso único (RN15). A entrada é normalizada (sem espaços, maiúsculas) antes do hash. Sem índice único em `codigo_hash`: a busca é sempre por `usuario_id` + hash.

**Troca de e-mail** (RF05, RN43, autenticado, rate limit `auth`):
1. `POST /perfil/email/solicitar { novoEmail, senhaAtual }`: `400` senha errada, `409` e-mail em uso, `429` cooldown de 2 min (aqui há feedback, pois o usuário está autenticado). Envia o código ao **novo** e-mail (`codigos_troca_email`).
2. `POST /perfil/email/confirmar { codigo }`: troca o e-mail e avisa o endereço **antigo** (RN45). Não revoga sessões, pois o JWT usa `sub`.

**Suporte** (RF35, RN46): `POST /suporte { assunto, mensagem }` envia e-mail à caixa `Suporte:EmailDestino`, com `Reply-To` do usuário. Assunto de 3–100 caracteres sem controle (evita injeção de cabeçalho), mensagem de 10–2000, tudo com `HtmlEncode`. Rate limit `suporte` (3/h por usuário). Não persiste.

## Frontend

| Peça | Papel |
|---|---|
| `stores/authStore.ts` | Guarda o access token em memória; ações `login`, `logout`, `bootstrap` |
| `services/authService.ts` | Uma função por endpoint de `/auth/*`, tipada com Zod |
| `plugins/axios.ts` | `withCredentials: true` em toda chamada; anexa o `Authorization`; trata `401` renovando a sessão |
| `router/index.ts` | Guarda de rota: sem sessão vai para `/login` |

**Bootstrap (F5):** o JavaScript não enxerga o cookie `HttpOnly`, então a única forma de saber se há sessão é tentar `POST /auth/refresh`. A guarda do router chama `authStore.bootstrap()` só quando a rota exige login, o usuário não está autenticado em memória e o bootstrap ainda não foi tentado (`authStore.bootstrapped`). Sem isso, a landing pública gastaria um `401` à toa.

**Renovação automática:** o interceptor de resposta reage a `401` chamando `/auth/refresh`, atualiza o `authStore` e repete a requisição original. Se o refresh falhar, limpa a memória e vai para `/login`. Nenhuma view ou store sabe que isso aconteceu.

**Logout:** (1) `POST /auth/logout`; (2) `authStore.logout()` apaga o access token **sempre**, com `catch` na chamada (um `try/finally` sem `catch` deixaria o erro propagar e o redirecionamento nunca rodaria; bug real pego num E2E); (3) redireciona para `/login`. Só a `HomeView` tem o botão de sair (e o rail no desktop, via `useSair`).

**Recuperação de senha:** o estado entre as três telas fica em `stores/recuperacaoSenhaStore.ts`, nunca na URL. E-mail e timestamp do cooldown vão para `sessionStorage` (o timer sobrevive ao F5); o **código nunca é persistido**. O cooldown de 2 min (`COOLDOWN_REENVIO_MS`) só desabilita o botão; quem garante é o backend. A cópia é sempre condicional ("se houver uma conta com esse e-mail...") para não revelar cadastros.
