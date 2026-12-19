# Planejamentos futuros

CRUD de planejamentos (RF18–RF21, RNF10, RN04, RN09, RN11, RN29–RN32). Backend: `PlanejamentoController`, `PlanejamentoService`, `PlanejamentoRepository`. Frontend: `PlanejamentosListView`, `PlanejamentoDetalheView`, `planejamentoStore`, `planejamentoService`. A tabela `planejamentos` já existia desde a `InitialCreate` (sem migration nova).

## Regras

- **Rotas aninhadas** `/predios/{predioId}/planejamentos`: planejamento só existe dentro de um prédio (RN04) e não há tela global. O prédio vem da rota, nunca do corpo, e o `PUT` não o muda.
- **Papéis:** vínculo via `AutorizacaoPredioService` e prédio não excluído (RN09). Síndico e Gestor têm CRUD; o **Colaborador só lê** (criar, editar e remover dão `403`). Não há "posse" (não existe responsável), então a decisão é só por papel.
- Sem conclusão (RN11): é uma intenção futura, não uma tarefa. Remoção física (RN32).
- **Data opcional, mas nunca no passado** (RN30). A entidade tem `DataPlanejamento?`, `OrcamentoPrevisto?` (`decimal(10,2)`), `NomePrestadorServico?` e `Detalhes?`.

## Endpoints

| Método | Rota | Papéis | Sucesso | Erros |
|---|---|---|---|---|
| `POST` | `/predios/{predioId}/planejamentos` | Síndico, Gestor | `201` + `Location` | `400`, `403`, `404` |
| `GET` | idem | Todos | `200` paginado | `400`, `404` |
| `GET` | `.../{id}` | Todos | `200` | `404` |
| `PUT` | `.../{id}` | Síndico, Gestor | `200` | `400`, `403`, `404` |
| `DELETE` | `.../{id}` | Síndico, Gestor | `204` | `403`, `404` |

Corpo (`PlanejamentoFormDto`): `titulo` (único obrigatório), `dataPlanejamento`, `orcamentoPrevisto`, `nomePrestadorServico`, `detalhes`. No `PUT`, omitir um campo **o limpa**. A resposta traz também `id`, `predioId`, `predioNome` e `criadoEm`.

**Obter:** o acesso ao prédio da rota é checado antes de carregar o planejamento. Um planejamento inexistente **ou de outro prédio** dá o mesmo `404`: o id só vale dentro do prédio da rota.

**Editar**, nesta ordem: acesso de gerenciar (Colaborador `403`) → o planejamento existe naquele prédio (`404`) → data não é passada (`400`). **A regra da data vale em toda edição**, mesmo sem mudança: um planejamento vencido não pode nem ter o título corrigido sem trocar ou limpar a data. Se virar atrito, validar só quando a data mudar.

`Titulo`, `NomePrestadorServico` e `Detalhes` levam `Trim()`; opcional vazio vira `null`.

## Listagem

| Parâmetro | Valores | Padrão |
|---|---|---|
| `titulo` | até 150 | — |
| `orcamentoMinimo`, `orcamentoMaximo` | decimal `>= 0`, inclusivos; mínimo > máximo dá `400` | — |
| `page`, `pageSize` | `>=1`, `1..20` | `1`, `10` |

- **Planejamento sem orçamento nunca casa com a faixa:** informar o mínimo **ou** o máximo já tira os sem orçamento (`NULL` não compara).
- **Ordenação (RN31):** primeiro os **com data**, da mais distante para a mais próxima; depois os **sem data**. Em cada grupo, o criado mais recentemente vem antes, e `id` decrescente desempata. É o contrário de compromissos: o topo é o que está mais longe no futuro.

## Validação

Reaproveita `TituloValidator`, `PrestadorServicoValidator` e `DetalhesValidator` (ver [COMPROMISSOS.md](COMPROMISSOS.md) e [SECURITY.md](../SECURITY.md)). `OrcamentoPrevisto`: `0 <= x <= 99.999.999,99`, até 2 casas. Mais casas são **rejeitadas** com `400`, não arredondadas: o banco arredondaria em silêncio e o usuário veria outro valor. O DTO não expõe `Id`, `PredioId` nem `CriadoEm`.

**Fuso:** "hoje ou futura" precisa do dia **no Brasil**, e o servidor roda em UTC (entre 21h e 24h, um planejamento de hoje seria rejeitado por engano). A regra fica no `PlanejamentoService`, que recebe o `TimeProvider` (`FusoHorarioTimeProvider`, ver [COMPROMISSOS.md](COMPROMISSOS.md)), e não no validator. Exceções: `PlanejamentoNaoEncontradoException` (`404`), `DataPlanejamentoNoPassadoException` (`400`).

## Segurança e exclusão de conta

Sem vínculo, prédio excluído e prédio inexistente dão o mesmo `404`; planejamento de outro prédio também (`403` só para o Colaborador tentando escrever). A exclusão de conta do Síndico já apaga os planejamentos antes dos prédios; funcionário não tem planejamentos próprios.

## Pendências

- Ver planejamentos de todos os prédios numa tela só (hoje cada prédio é consultado isoladamente).
- Sem teste de integração contra MySQL real (os de repositório rodam em SQLite; `Contains` difere em maiúsculas/minúsculas).

## Frontend

- **Rotas aninhadas:** `/predios/:id/planejamentos`, `.../novo`, `.../:planejamentoId`. O "voltar" é calculado do `:id`: a lista volta para `/predios/:id`; `novo` e detalhe voltam para a lista. O card "Planejamentos futuros" do prédio aparece para **todos os papéis**.
- **Colaborador só lê (RN29):** o papel vem de `predioStore.predioAtual` (nunca inferido). Sem permissão, a lista esconde o FAB e a lixeira, o detalhe abre `readonly` sem salvar/remover, e `/novo` mostra um aviso. Enquanto o papel não carrega, nada de escrita aparece. A restrição real é do backend.
- **Sem conclusão:** o item não tem checkbox nem animação de saída, só título, data (ou "Sem data"), orçamento e lixeira. Remover é definitivo, com `ConfirmDialog`.
- **Filtros:** busca por título com debounce e faixa de orçamento (`PlanejamentoFiltrosSheet` no celular, `PlanejamentoFiltrosBarra` no desktop, via `useFaixaOrcamento`). Os campos de valor aplicam ao sair do campo, no Enter ou em "Ver resultados", não a cada tecla. Mínimo maior que máximo é barrado na própria folha. A faixa ativa vira um chip fechável sob a busca. Os filtros só zeram ao sair de `/predios/:id/planejamentos/**`.
- **Data (RN30):** `<input type="date">` opcional com `min` igual a hoje e regra no schema, para evitar um `400` previsível. "Hoje" é o do navegador (`hojeIso`); o backend valida no fuso `America/Sao_Paulo` e é a verdade.
- **Orçamento com máscara de moeda** (`utils/moeda.ts`: `mascararMoeda`, `mascararMoedaDigitada`): texto com `inputmode="numeric"` e prefixo "R$". Os dígitos são lidos como centavos (`150050` → `1.500,50`). Apagar tudo esvazia o campo; `0` vira `0,00` (zero é válido). É texto mascarado no formulário e vira número em `planejamentoService` (`moedaParaNumero`), com teto de 99.999.999,99. Os campos mínimo/máximo da folha usam a mesma máscara; a exibição usa `formatarMoeda`.
