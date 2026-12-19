# Compromissos

CRUD de compromissos (RF12–RF17, RF34, RNF10, RN03, RN06, RN09, RN10, RN14, RN20–RN22). Backend: `CompromissoController`, `CompromissoService`, `CompromissoRepository`. Frontend: `CompromissosListView`, `CompromissoDetalheView`, `compromissoStore`, `compromissoService`.

## Regras

- **Rota única `/compromissos`.** A tela global e a de um prédio chamam o mesmo `GET`; a segunda só acrescenta `predioId`. Não existe `/predios/{id}/compromissos`.
- **Autorização em duas camadas:** (1) vínculo com o prédio via `AutorizacaoPredioService` (`GerenciarCompromissos`, os três papéis) e prédio não excluído (RN09); (2) **posse**, no `CompromissoService`: o Colaborador só mexe nos que é responsável (RN21). A segunda não cabe no `AutorizacaoPredioService` porque depende do compromisso, não só do papel.
- Todo compromisso tem um **responsável** (`responsavel_usuario_id`, RN20), que define o "meu" (RF34). FK `Restrict` (RN22).
- **Remoção física** (sem `excluido`). **Concluir é reversível** e o concluído continua editável e removível (o checkbox do celular é fácil de errar).
- Data e horário obrigatórios (RN10): `DateOnly?`/`TimeOnly?` com `NotNull` (um `TimeOnly` vazio viraria `00:00`). **Datas passadas são permitidas** (registro de atividade realizada).
- Ordem fixa `data, horário, id ASC` (RN14); o `id` estabiliza a paginação. Relatórios consideram só os concluídos (RN06).
- `orcamento` (`DECIMAL(10,2)` opcional) alimenta o total do relatório mensal. No `PUT`, omiti-lo o limpa. A coluna `responsavel_usuario_id` nasceu com `DEFAULT 0`: num banco com compromissos inseridos à mão, limpe a tabela antes de migrar.

## Endpoints

| Método | Rota | Ação | Sucesso | Erros |
|---|---|---|---|---|
| `POST` | `/compromissos` | Criar | `201` + `Location` | `400`, `403`, `404` |
| `GET` | `/compromissos` | Listar, paginado | `200` | `400`, `404` (`predioId` sem vínculo ou excluído) |
| `GET` | `/compromissos/{id}` | Detalhes | `200` | `403` (Colaborador, alheio), `404` |
| `PUT` | `/compromissos/{id}` | Editar, reatribuir, mover | `200` | `400`, `403`, `404` |
| `PATCH` | `/compromissos/{id}` | Concluir/reabrir `{ "concluido": bool }` | `200` | `400`, `403`, `404` |
| `DELETE` | `/compromissos/{id}` | Remover | `204` | `403`, `404` |

Corpo de `POST`/`PUT` (`CompromissoFormDto`): `predioId`, `titulo`, `dataCompromisso`, `horarioCompromisso` e, opcionais, `nomePrestadorServico`, `orcamento`, `detalhes`, `responsavelUsuarioId`. A resposta (`CompromissoDto`) traz também `id`, `concluido`, `predioNome`, `responsavelNome` e `criadoEm`, sem segunda chamada.

**`PATCH` e não `PUT` para concluir:** o checkbox só informa o estado desejado. Um `PUT` reenviaria o compromisso inteiro e um clique poderia sobrescrever a edição de outra pessoa. `PATCH` é parcial e idempotente, e as permissões são as de editar (por isso não há `POST .../concluir`). `concluido` é obrigatório: um `{}` não reabre por engano.

## Listagem

Todos os parâmetros são opcionais e combináveis.

| Parâmetro | Valores | Padrão | Observação |
|---|---|---|---|
| `titulo` | até 150 | — | Trecho do título |
| `predioId` | id | todos os do usuário | Exige vínculo (senão `404`) |
| `escopo` | `meus`, `todos` | `meus` | Ver abaixo |
| `situacao` | `proximos`, `hoje`, `atrasados`, `concluidos`, `todos` | `proximos` | Ver abaixo |
| `ano`, `mes` | `2000..2100`, `1..12` | — | Andam juntos. **Obrigatórios** em `proximos`, `concluidos` e `todos`; opcionais em `atrasados`; ignorados em `hoje` |
| `page`, `pageSize` | `>=1`, `1..20` | `1`, `10` | RNF10 (`PagedResultDto<T>`) |

- **`escopo`:** `meus` = os de que sou responsável. `todos` = tudo dos prédios onde não sou Colaborador, mais os meus. **O Colaborador ignora `escopo`** (RN21 é restrição, não preferência). Como o papel é por prédio, quem é Síndico em A e Colaborador em B com `todos` vê tudo de A e só o próprio de B. A visibilidade sai de uma única consulta; prédios excluídos já ficam fora dela.
- **`situacao`** (no fuso da aplicação): `proximos` = não concluídos de hoje em diante; `hoje` = não concluídos de hoje; `atrasados` = não concluídos com data anterior a hoje, ou de hoje com horário anterior a agora; `concluidos` = todos os concluídos; `todos` = ambos. Um compromisso de hoje já vencido e não concluído aparece em `proximos`, `hoje` **e** `atrasados`. No horário exato ainda não é atrasado.
- Parâmetros inválidos dão `400`, inclusive `escopo` e `situacao` numéricos fora do enum (o model binder aceitaria `situacao=9`).

## Escrita

- **Criar:** valida acesso ao prédio. O Colaborador é sempre o próprio responsável (indicar outro dá `403`). Síndico e Gestor podem indicar um membro (fora da equipe dá `400`, mesma resposta para "não existe" e "não é do prédio"); omitido, vale o criador.
- **Editar** (mesmo DTO), nesta ordem: acesso ao compromisso (Colaborador em alheio, `403`) → **mover** (`predioId` diferente; só Síndico e Gestor, com vínculo e papel Síndico/Gestor também no **destino**) → **responsável** (omitido mantém o atual; o novo é validado contra a equipe do prédio de destino). **Se nada disso mudou, não revalida a equipe**, para que um compromisso de ex-funcionário continue editável (RN22). Colaborador não move nem reatribui (`403`).
- **Obter, concluir, remover:** mesmas checagens de acesso. Compromisso inexistente, de prédio sem vínculo e de prédio excluído dão **o mesmo `404`**. O Colaborador em compromisso alheio recebe `403`: já é membro, então o risco é baixo. Relatórios já gerados não mudam ao remover (PDFs persistidos, RN13).
- `Titulo`, `NomePrestadorServico` e `Detalhes` levam `Trim()`; opcional vazio vira `null`.

## Validação

Duas camadas ([SECURITY.md](../SECURITY.md)): allowlist no backend e escape do Vue.

| Campo | Regra |
|---|---|
| `Titulo` (`TituloValidator`) | Obrigatório, máx. 150, allowlist |
| `NomePrestadorServico` (`PrestadorServicoValidator`) | Opcional, máx. 150, mesma allowlist |
| `Detalhes` (`DetalhesValidator`) | Opcional, máx. 2000, sem `<` `>` (texto livre: "R$ 1.200,00", quebras de linha) |
| `Orcamento` | Opcional, `0 <= x <= 99.999.999,99`, até 2 casas |
| `DataCompromisso`, `HorarioCompromisso` | Obrigatórios |
| `PredioId`, `ResponsavelUsuarioId` | `> 0` |

`TituloValidator` e `DetalhesValidator` também servem aos Planejamentos. O DTO não expõe `Id`, `Concluido` (só via `PATCH`) nem `CriadoEm`. Exceções novas: `CompromissoNaoEncontradoException` (`404`), `ResponsavelInvalidoException` (`400`).

## Fuso horário

Data e horário não têm fuso (horário de parede do síndico), e o servidor roda em UTC: entre 21h e 24h em Brasília, "hoje" em UTC já seria amanhã. O `CompromissoService` recebe um `TimeProvider` e a Infrastructure registra o `FusoHorarioTimeProvider` com `TimeZoneId` (padrão `America/Sao_Paulo`, ver [GETTING_STARTED.md](../GETTING_STARTED.md)). O repositório não conhece relógio nem fuso: recebe `Hoje`/`Agora` já resolvidos no `CompromissoFiltro`, o que também torna os testes determinísticos.

## Exclusão de conta

Detalhes em [AUTHENTICATION.md](../AUTHENTICATION.md). **Síndico:** apaga os prédios e tudo ligado, inclusive os compromissos da equipe. **Funcionário:** os compromissos dele passam ao dono do prédio. O que sobra de gaps: `GET /predios/{id}/equipe` aceita Síndico e Gestor (`VisualizarEquipe`), para o seletor de responsável (RN20); o Gestor passa a ver nome e e-mail dos membros.

## Segurança

- Posse do Colaborador checada no Service **antes** de qualquer escrita, e a listagem aplica a mesma regra na consulta: não depende de o front esconder botões.
- Mover exige papel nos dois lados (senão um Gestor "doaria" compromissos a um prédio onde é Colaborador, ou puxaria um de prédio sem acesso).
- Busca por título com `Contains` parametrizado pelo EF. Sem rate limit (tráfego normal da UI).

## Pendências

- Realocar ou notificar os compromissos de um funcionário ao removê-lo (hoje ficam com o ex-membro).
- Os testes de repositório rodam em SQLite em memória (cobrem escopo × papel, situação, ordem e exclusão de conta com FKs ativas), mas a tradução de `Contains` difere do MySQL (maiúsculas/minúsculas). Não há teste de integração contra MySQL real.

## Frontend

**Rota e filtros.** O card "Compromissos" do prédio abre `/compromissos?predioId=X`. A URL é a fonte do filtro de prédio; `novo` e `:id` herdam o `?predioId=` para o "voltar" retornar à mesma lista (`utils/rotasCompromisso.ts`). Os demais filtros (situação, escopo, busca) ficam na `compromissoStore` e só zeram ao sair de `/compromissos/**`. Filtros em folha (`CompromissoFiltrosSheet`) no celular e em barra (`CompromissoFiltrosBarra`) no desktop; regras compartilhadas em `utils/filtrosCompromisso.ts`.

**Detalhe em página própria**, não em diálogo (7 campos no celular): `CompromissoDetalheView` atende `/compromissos/novo` e `/compromissos/:id`, com formulário, switch "Concluído" e remoção com `ConfirmDialog` (definitiva).

**Responsável (RN20/RN24):** o seletor vem de `GET /predios/{id}/equipe`; o Colaborador nem o vê. Na edição, só Síndico e Gestor movem de prédio, e só para prédios onde também têm esse papel. Um responsável que já saiu da equipe continua selecionável, marcado "(fora da equipe)", em vez de ser trocado em silêncio.

**Concluir pela lista:** o item anima (riscado + fade) e só sai quando o `PATCH` confirma; um snackbar oferece "Desfazer". Se o `PATCH` falha, o item volta com aviso. Animação em [DESIGN.md](../../frontend/documentation/DESIGN.md).
