# Relatórios

Relatório mensal de compromissos concluídos em PDF (RF26–RF28, RNF09, RNF10, RN06, RN13, RN14, RN33–RN36). Backend: `RelatorioController`, `RelatorioService`, `RelatorioRepository`, `RelatorioPdfGenerator` (QuestPDF, na Application). Frontend: `RelatoriosListView`, `relatorioStore`, `relatorioService`. A tabela `relatorios` já existia desde a `InitialCreate`.

## Regras

- **Rotas aninhadas** `/predios/{predioId}/relatorios`; sem listagem global. Autorização só por vínculo e papel (relatório não tem dono).
- **Papéis (RN35/RN36):** Síndico e Gestor geram; os três listam, consultam e baixam; só o Síndico exclui. Prédio excluído é `404` (RN09).
- **Cada geração cria um registro e um PDF novos** (histórico, RN33), até **3 por prédio e mês de referência** (RN36), contando o mês de referência e não o de geração. Excluir libera vaga, e isso permite excluir e gerar de novo; quem faz é o próprio síndico. Contar e inserir não são atômicos, então duas gerações simultâneas podem passar de 3 (aceito).
- **Período (RN34):** qualquer mês até o corrente no fuso `America/Sao_Paulo`; o corrente gera relatório parcial; futuro dá `400`. Sem concluídos no mês, `422` (distinto do `400` para o front mostrar a mensagem do fluxo alternativo do RFC 3.2). O mês do compromisso é o da `dataCompromisso` (o modelo não guarda a data de conclusão).
- O relatório inclui os concluídos de **todos** os responsáveis; o Colaborador não gera, mas lê.
- Só os metadados ficam no MySQL; `UrlArquivo` guarda a **chave** do S3 (nunca exposta). O PDF não tem URL pública: o download passa pela API.

## Endpoints

| Método | Rota | Sucesso | Erros |
|---|---|---|---|
| `POST` | `/predios/{id}/relatorios` `{ "mes": 9, "ano": 2026 }` | `201` + `Location` | `400` (corpo ou mês futuro), `403`, `404`, `409` (3 no mês/ano), `422` |
| `GET` | idem (`ano` ≥ 1, `mes` 1..12, `page`, `pageSize`) | `200` paginado | `400`, `404` |
| `GET` | `.../{id}` | `200` | `404` |
| `GET` | `.../{id}/download` (`attachment`, `application/pdf`) | `200` | `404` |
| `DELETE` | `.../{id}` (só Síndico) | `204` | `403`, `404` |

`RelatorioDto`: `id`, `mesReferencia`, `anoReferencia`, `nomeArquivo`, `predioId`, `predioNome`, `geradoEm`. Ordem `gerado_em DESC, id DESC`. Ano mínimo 2000. Exceções: `RelatorioNaoEncontradoException` (`404`), `PeriodoRelatorioFuturoException` (`400`), `RelatorioSemCompromissosException` (`422`), `LimiteRelatoriosAtingidoException` (`409`).

## Fluxos

- **Gerar:** acesso (`GerenciarRelatorios`) → período futuro → limite de 3 → `ListarConcluidosDoMesAsync` (só `concluido = true`, ordem cronológica, com o responsável) → PDF → grava no S3 → registro. **Arquivo primeiro, registro depois:** se o registro falhar, o arquivo é removido; se o upload falhar, nenhum registro é criado. Nunca existe linha apontando para arquivo inexistente.
- **Obter e baixar:** relatório inexistente ou de outro prédio dá o mesmo `404`. Arquivo ausente no storage vira `404`, não `500`. O S3 copia o objeto para memória (PDFs são pequenos) para descartar a resposta do SDK na própria chamada; o controller devolve `FileStreamResult`.
- **Excluir:** remove o registro e depois o arquivo. Falha ao apagar o arquivo não vira erro: a chave vai ao log como órfã.

## Conteúdo do PDF

A4, nesta ordem: título "Relatório de atividades" (azul `#1E4FA8`, de `vuetify.ts`); nome e endereço do prédio; período (`Setembro de 2026`) e "Gerado em" (fuso da aplicação); **total de concluídos**; **orçamento total do mês** (soma do `orcamento` dos que informaram; a linha só aparece se ao menos um informou) e **"Compromissos sem orçamento informado"** (só se > 0, para o total não ser lido como o gasto completo); depois, entre divisores azuis, um bloco por compromisso em ordem cronológica: título, data e horário, responsável e, se preenchidos, prestador, orçamento e detalhes. Valores em `R$ 1.500,50` (pt-BR, independente da cultura do servidor); orçamento `0,00` conta como informado.

Canto superior direito de toda página: "Arquivo gerado pelo sistema euSíndico"; rodapé "Página X de Y". Times New Roman 12 (título 20; cabeçalho e rodapé 9), margem de 40 pt, rótulos em negrito, um compromisso nunca é cortado entre páginas, sem agrupamento por dia. Arquivo baixado: `{NomeDoPredio}_Relatorio_{AAAA-MM}.pdf`, com o nome sem acentos, espaços e símbolos (`NomeArquivoRelatorio`). Os textos entram como texto puro, e o conteúdo já é validado na entrada ([SECURITY.md](../SECURITY.md)).

QuestPDF usa a licença **Community** (definida em `RelatorioPdfGenerator`): confira os termos (receita anual) antes de operar comercialmente.

## Armazenamento (S3)

Os documentos usam o mesmo `S3FileStorageService` ([DOCUMENTOS.md](DOCUMENTOS.md)).

- **Chave** `relatorios/{predioId}/{guid}.pdf`: só ids e guid, nunca dado do usuário. O bucket é privado, com objetos `AES256`.
- **Configuração:** `S3:BucketName` e `S3:Region` (padrão `us-east-2`). Credenciais **nunca** em `appsettings`: cadeia padrão da AWS (variáveis, perfil local, role da EC2). O cliente é criado sem rede, então a API sobe sem AWS; só gerar e baixar falham (`500`).
- **IAM mínima:** `s3:PutObject`, `GetObject` e `DeleteObject` em `relatorios/*` e `documentos/*`, e `s3:ListBucket` no bucket restrito a esses prefixos (condição `s3:prefix`). A listagem é necessária para a limpeza da exclusão de conta; sem ela os arquivos ficam órfãos.
- **Exclusão de conta do Síndico:** após o commit, `PerfilService` chama `RemoverPrefixoAsync("relatorios/{predioId}/")` por prédio apagado (`ChaveRelatorio.Prefixo`). O prefixo é obrigatório e termina em `/` (senão `relatorios/1` apagaria `relatorios/10/...`, e vazio apagaria o bucket). Lista em páginas de 1000 e apaga em lote; falha parcial do `DeleteObjects` vira exceção. Falha do S3 não derruba a exclusão da conta (vai ao log). Se o servidor cair entre o commit e a limpeza, os PDFs ficam órfãos; uma fila com nova tentativa só vale com garantia estrita. Ver [AUTHENTICATION.md](../AUTHENTICATION.md).

## Segurança

Mesmo `404` para inexistente, outro prédio, sem vínculo e excluído; `403` só para quem já é membro (Colaborador tentando gerar). Download sempre pela API autenticada, revalidando o vínculo (RNF09).

## Pendências

- Nenhum teste contra S3 real (validar manualmente com um bucket antes do deploy) nem contra MySQL real (SQLite em memória).
- **Fontes na imagem Docker:** o PDF pede Times New Roman; no Linux cai para **Liberation Serif** (mesmas métricas). A imagem precisa de `fontconfig` e `fonts-liberation`, senão o texto sai em outra fonte ou com acentos quebrados. Testar um PDF gerado no container.

## Frontend

- **Só a lista, sem tela de detalhe:** clicar no card **abre o PDF em nova aba** (já é a pré-visualização) e um ícone **baixa**. Iframe de PDF funciona mal no celular (iOS mostra só a primeira página). Rota `/predios/:id/relatorios`, "voltar" calculado do `:id`; o card "Relatórios de atividade" aparece para **todos os papéis**.
- **Papéis (RN35/RN36):** o papel vem de `predioStore.predioAtual`. Síndico e Gestor veem o FAB de gerar; só o Síndico vê a lixeira. A restrição real é do backend.
- **Gerar em diálogo:** seletores `Mês` e `Ano` e o botão "Gerar relatório". O ano vai do atual até 2000 e os meses futuros do ano corrente ficam **desabilitados** (RN34), evitando um `400`; trocar para o ano corrente com mês futuro puxa o mês para o atual. Padrão: mês corrente. Depois de gerar, o diálogo fecha e a lista recarrega (mais recente primeiro).
- **Erros dentro do diálogo**, que continua aberto: `409` (limite de 3, RN36) e `422` (sem concluídos) mostram o `title` do backend, que já é uma mensagem pronta; os demais, mensagem própria.
- **PDF protegido por token → Blob:** `relatorioService.baixar` faz requisição autenticada com `responseType: 'blob'` e força `application/pdf`. O nome vem do `nomeArquivo` do DTO, não do `Content-Disposition` (o navegador não o expõe ao JS sem `Access-Control-Expose-Headers`). Utilitários em `utils/arquivo.ts`.
- **Abrir em nova aba sem bloqueio:** o PDF só chega depois de uma requisição, e Safari e celulares bloqueiam a aba aberta depois da espera. A aba em branco nasce **dentro do clique** (`abrirAbaEmBranco`) e depois é apontada para o PDF (`mostrarArquivoNaAba`); se a busca falha, fecha a aba e avisa. Se bloquearem até a aba em branco, o aviso orienta liberar pop-ups ou baixar. O endereço do Blob é liberado após 60 s.
- **Item** (`RelatorioListItem`): "Setembro de 2026" e "Gerado em dd/mm/aaaa hh:mm". O `geradoEm` vem em UTC, às vezes sem o "Z" (o EF devolve o `DateTime` sem designador), e `formatarDataHoraUtc` o trata como UTC antes de converter. Desabilitado enquanto busca o PDF. Sem filtros: com no máximo 3 por mês a lista cresce devagar, então só "Carregar mais".
