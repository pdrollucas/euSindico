# Equipe e acesso

Funcionários com acesso supervisionado aos prédios do síndico (RF29–RF34, RN16–RN22). Backend: `EquipeController`, `ConviteController`, `EquipeService`, `AutorizacaoPredioService`. Frontend: `EquipePredioView`, `AceitarConviteView`, `equipeStore`, `equipeService`.

## Modelo

- Vira um modelo de **membresia**: um prédio tem vários usuários, cada um com um perfil (RN18): `Sindico = 1`, `Gestor = 2`, `Colaborador = 3` (valores fixos, nunca renumerar). Os nomes indicam nível de permissão, não cargo.
- O perfil vive em `PredioUsuario` (`predio_usuarios`), por vínculo: o mesmo usuário pode ter papéis diferentes em prédios diferentes.
- `Predio.UsuarioId` continua sendo o dono/criador (só para o limite de 20 prédios). A autorização consulta sempre `predio_usuarios`. `PredioService.CriarAsync` cria a linha de dono (`CriarComoDono`) na mesma transação do prédio.
- **Cadastro de funcionário só por convite.** `POST /auth/registrar` cria só síndicos.
- `ConviteFuncionario`: guarda o hash do token (nunca o texto puro), `ExpiraEm`, `UsadoEm` nulo = pendente (RN17). O construtor rejeita `Papel = Sindico`. Validade proposta: 7 dias (a confirmar).

## Endpoints

| Método | Rota | Papel | Sucesso | Erros |
|---|---|---|---|---|
| `POST` | `/predios/{id}/convites` | Síndico | `201` | `400`, `403`, `404`, `409` (já é membro ou já convidado) |
| `GET` | `/predios/{id}/equipe` | Síndico ou Gestor (`VisualizarEquipe`, só leitura) | `200` | `403`, `404` |
| `DELETE` | `/predios/{id}/equipe/{usuarioId}` | Síndico | `204` | `400`, `403`, `404` |
| `GET` | `/convites/{token}` | Público | `200` com `contaJaExiste` | `400`/`404` (resposta única) |
| `POST` | `/convites/{token}/aceitar` | Público (rate limit `auth`) | `201` | `400`/`404` |

Os dois últimos são os únicos sem `[Authorize]: quem aceita ainda não tem sessão.

- **Convidar:** `GerenciarEquipe` → `409` se o e-mail já é membro ou tem convite pendente → gera o token e envia e-mail `multipart/alternative` (texto + HTML com botão; nome do síndico e do prédio com HTML-encode). Reenviar é chamar de novo (o antigo expirado não valida). Cancelar convite pendente está fora do escopo.
- **Aceitar:** valida hash, expiração e uso. Se o e-mail já tem conta, ignora `nome`/`senha`; senão exige nome e senha (RNF04) e cria o usuário. Cria o vínculo (`CriarComoConvidado`) e marca o convite como usado. **Sem auto-login**: o cliente chama `/auth/login` depois. O token (só de quem recebeu o e-mail) já prova a posse do e-mail.
- **Remover (RF32):** apaga só o vínculo. O Síndico não pode remover a si mesmo (`400`, deixaria o prédio sem dono). Os compromissos continuam apontando para o usuário removido (FK `Restrict`, RN22).

## Autorização (RF33): `AutorizacaoPredioService`

`VerificarAcessoAsync(usuarioId, predioId, AcaoPredio)` é a checagem **compartilhada por todos os módulos**. Sem vínculo → `404` (`PredioNaoEncontradoException`, anti-enumeração). Vínculo sem permissão → `403` (`AcaoNaoPermitidaException`). Permitido → devolve o `PapelPredio`. A classe é concreta, sem interface, como `AuthService`. O enum `AcaoPredio` ganha um valor por módulo.

| Ação | Síndico | Gestor | Colaborador |
|---|---|---|---|
| Editar/excluir prédio, convidar/remover equipe | ✅ | ❌ | ❌ |
| Visualizar a equipe (escolher responsável) | ✅ | ✅ | ❌ |
| Criar/editar/remover/concluir compromisso | ✅ qualquer | ✅ qualquer | ✅ só os próprios |
| Reatribuir responsável ou mover de prédio | ✅ | ✅ | ❌ |
| Ver compromisso alheio | ✅ | ✅ | ❌ (`403` por id; fora da lista) |
| Criar/editar/remover planejamento | ✅ | ✅ | ❌ |
| Ver planejamentos | ✅ | ✅ | ✅ (leitura) |
| Gerar relatório | ✅ | ✅ | ❌ |
| Excluir relatório | ✅ | ❌ | ❌ |
| Listar/abrir/baixar relatório | ✅ | ✅ | ✅ |
| Enviar ata/norma | ✅ | ✅ | ❌ |
| Excluir ata/norma | ✅ | ❌ | ❌ |
| Listar/abrir/baixar ata/norma | ✅ | ✅ | ✅ |

Esta tabela é a fonte de verdade: atualize-a a cada nova `AcaoPredio`.

## Compromissos e responsável (RN20, RN21, RF34)

Detalhes em [COMPROMISSOS.md](COMPROMISSOS.md).
- **Criar:** o Colaborador é sempre o próprio responsável (indicar outro dá `403`). Síndico e Gestor podem indicar um membro da equipe (fora dela → `400`); omitido, vale o criador.
- **Listar:** o Colaborador **sempre** vê só os seus, mesmo com `escopo=todos` (RN21 é restrição rígida, não preferência de UI); o papel é avaliado por prédio. Síndico e Gestor abrem em `meus` e podem pedir `todos`.

## Segurança

- Token de convite com a mesma construção do refresh token (alta entropia, só o hash persistido). `GET /convites/{token}` inválido, expirado ou usado dá a mesma resposta.
- `POST .../convites` pode dar `409` explícito: quem chama é o síndico autenticado, não um endpoint público testável em massa.
- `403` vs `404`: sem vínculo, `404`; com vínculo mas sem permissão, `403` (já sabe que o prédio existe).

## Frontend

- `PredioDetalheView` mostra a seção "Equipe" só quando o `equipeStore` resolve que o usuário é Síndico daquele prédio. O papel vem do backend junto com o prédio, nunca é inferido.
- `AceitarConviteView` é pública (`/convite/:token`), no `AuthLayout`. O convidado chega direto pelo e-mail, sem passar pela landing.
- Com funcionários, "Prédios" passa a ser "os prédios a que tenho acesso" (o rótulo continua o mesmo).
- Filtro "meus/todos" de Compromissos: Síndico e Gestor abrem em "meus". Para o Colaborador o filtro **nem aparece** (nunca teria efeito); a restrição real é do backend. Como o papel é por prédio, o seletor aparece se algum prédio do contexto (o filtrado, ou qualquer um) não é de Colaborador.

## Pendências

Cancelar convite pendente (`DELETE .../convites/{id}`); alterar o papel de um vinculado sem remover e reconvidar (`PATCH .../equipe/{usuarioId}`).
