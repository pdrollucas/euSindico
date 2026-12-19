# Prédios

CRUD de prédios (RF08–RF11, RNF10, RN02, RN07–RN09, RN16, RF33). Backend: `PredioController`, `PredioService`, `PredioRepository`. Frontend: `PrediosListView`, `PredioDetalheView`, `predioStore`, `predioService`.

## Regras

- **Dois escopos de checagem.** *Criar* (RF08) é escopado ao **dono** (`Predio.UsuarioId`): o limite e a duplicidade não sofrem influência de prédios de outros síndicos. *Listar, obter, editar e remover* usam o **vínculo** (`predio_usuarios`, RN16) via `AutorizacaoPredioService`, nunca `predios.usuario_id`.
- **Papéis:** `GET` vale para qualquer vínculo (Síndico, Gestor, Colaborador); `PUT`/`DELETE` só para Síndico (RF33). `GET /predios` lista **todos** os prédios com qualquer vínculo, senão o convidado nunca veria os seus.
- **Exclusão lógica (RN08):** `Excluido = true` + `ExcluidoEm`; nada é apagado. Prédio excluído é "não existe" em toda leitura e escrita, e o filtro de RN09 é de leitura, nunca cascata. A confirmação (RN07) é do frontend. Excluir um prédio já excluído dá `404`. A linha de dono em `predio_usuarios` permanece.
- **Regras além do RFC:** `Nome`+`Endereco` não repetem entre prédios **ativos** do mesmo dono (só `Nome` pode repetir; comparação após `Trim()`), e no máximo 20 prédios ativos por usuário, checado só na criação.

## Endpoints

| Método | Rota | Papel | Sucesso | Erros |
|---|---|---|---|---|
| `POST` | `/predios` | Qualquer usuário (vira Síndico) | `201` + `Location` | `400`, `409` (duplicado ou limite) |
| `GET` | `/predios?page=&pageSize=` | Qualquer vínculo | `200` paginado | `400` |
| `GET` | `/predios/{id}` | Qualquer vínculo | `200` com `PredioDto.Papel` | `404` |
| `PUT` | `/predios/{id}` | Síndico | `200` | `400`, `403`, `404`, `409` |
| `DELETE` | `/predios/{id}` | Síndico | `204` | `403`, `404` |

- Criar insere `predios` e a linha de dono (`PredioUsuario.CriarComoDono`) **na mesma transação**; sem ela o criador não passaria na autorização do próprio prédio.
- Editar repete a duplicidade com `excluirId` (senão salvar sem mudanças daria falso positivo) e não checa o limite.
- A listagem faz join em `predio_usuarios`, ordenada por `Nome`. O índice único `(predio_id, usuario_id)` já cobre.
- Duplicidade e limite são checados por consulta, não por índice único: um prédio excluído ocuparia a linha e bloquearia recriar o mesmo nome+endereço, e o MySQL não tem índice parcial. A janela de corrida é aceitável para o volume (RNF07).
- `PredioFormDto(Nome, Endereco)` serve a criar e editar; o cliente não define `Id`, `UsuarioId` nem `Excluido` (mass assignment).

## Validação

Allowlists (ver [SECURITY.md](../SECURITY.md)): `PredioNomeValidator` (máx. 150, letras, números, espaço e `. , ' - ( ) / º ª`, porque nomes de prédio levam números) e `EnderecoValidator` (máx. 255, mesma ideia). `PredioDuplicadoException` e `PredioLimiteAtingidoException` dão `409`. `PredioNaoEncontradoException` (`404`) vem de Equipe.

**Anti-enumeração (IDOR):** `404` cobre "não existe", "não é seu" e "excluído" com a mesma resposta. `403` só aparece com vínculo e papel insuficiente, quando o usuário já sabe que o prédio existe. Sem rate limit em `/predios/*`: é tráfego normal da UI e sem risco de força bruta.

## Paginação (RNF10)

Padrão dos demais módulos: `page` (padrão 1) e `pageSize` (padrão 10, máx. **20**, mobile-first). Fora da faixa dá `400`, sem clamp silencioso. Envelope genérico `PagedResultDto<T>`: `items`, `page`, `pageSize`, `totalCount`, `totalPages`.

## Pendência: restaurar prédio excluído

Fora do escopo, sem migration necessária: `Predio.Reativar()`, `GET /predios/excluidos` e `POST /predios/{id}/restaurar`. Pode esbarrar no limite de 20 ou numa duplicidade (mesmas exceções de hoje). A decidir: sugerir restauração ao criar um nome+endereço excluído, e um prazo de retenção (LGPD, Art. 6º VI), que exigiria um agendador que o projeto não tem.

## Para os demais módulos

Todo Service que recebe um `predioId` chama `AutorizacaoPredioService.VerificarAcessoAsync` (com a `AcaoPredio` própria) e confere `!Excluido` (RN09).
