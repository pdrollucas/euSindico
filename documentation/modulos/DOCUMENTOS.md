# Documentos (atas e normas)

Envio, consulta, download e exclusão (RF22–RF25, RNF09, RNF10, RN05, RN12, RN37–RN41). Backend: `AtaController`, `NormaController` (sobre `DocumentoControllerBase`), `DocumentoService`, `DocumentoRepository`. Frontend: `DocumentosListView`, `documentoStore`, `documentoService`. As tabelas `documentos` e `tipo_documento` (com "Atas" e "Normas" semeadas) já existiam desde a `InitialCreate`.

## Regras

- **Uma rota por tipo** (o front tem uma tela para cada): `/predios/{predioId}/atas` e `/normas`. Por baixo há um só `DocumentoService`; os controllers fixam o prefixo e o `TipoDocumentoPredio` (`Ata = 1`, `Norma = 2`, nunca renumerar; um teste garante que o seed bate com o enum). Um documento só é alcançado pelo tipo com que foi enviado.
- **Papéis (RN37):** só vínculo e papel (documento não tem dono). Síndico e Gestor enviam; os três listam, consultam e baixam; só o Síndico exclui. Prédio excluído é `404` (RN09).
- Sem edição: para trocar, envia-se o novo e exclui-se o antigo. Nomes repetidos são permitidos.
- **Limites:** no máximo **10 normas por prédio** (RN40) e **5 atas por mês, por prédio** (RN41), contando os existentes; excluir libera vaga. O mês é o do fuso `America/Sao_Paulo`, convertido para UTC. Estourar dá `409`. Contar e inserir não são atômicos, então dois envios simultâneos podem passar um arquivo do limite (aceito). Os limites estão fixos em `DocumentoService`.
- O arquivo vai ao S3 por `IFileStorageService` e só os metadados ficam no MySQL. `Documento.UrlArquivo` guarda a **chave**, não uma URL, e nunca é exposta. Nunca há URL pública: o download passa pela API.

## Endpoints

Os mesmos cinco para `…/atas` e `…/normas`:

| Método | Rota | Sucesso | Erros |
|---|---|---|---|
| `POST` | `…/{tipo}` (`multipart/form-data`, campo `arquivo`) | `201` + `Location` | `400`, `403`, `404`, `409`, `413`, `429` |
| `GET` | `…/{tipo}` | `200` paginado | `400`, `404` |
| `GET` | `…/{tipo}/{id}` | `200` | `404` |
| `GET` | `…/{tipo}/{id}/download` (`attachment`) | `200` | `404` |
| `DELETE` | `…/{tipo}/{id}` (só Síndico) | `204` | `403`, `404` |

Filtros do `GET`: `nome` (trecho, até 255), `page`, `pageSize` (padrão `1`/`10`, máx. 20). Ordem `criado_em DESC, id DESC`. `DocumentoDto`: `id`, `nomeArquivo`, `predioId`, `predioNome`, `criadoEm`.

## Fluxos

- **Enviar:** o controller recusa cedo (arquivo ausente, vazio ou > 20 MB, e `[RequestSizeLimit]` de 21 MB → `413`). O `DocumentoService` confere a permissão **antes** de validar (quem não pode enviar não aprende as regras), valida o arquivo **antes** do limite (mais barato primeiro), grava no S3 e só então o registro. Se o registro falhar, remove o arquivo; se o upload falhar, não cria registro. Nunca existe linha apontando para arquivo inexistente.
- **Obter e baixar:** documento inexistente, de outro prédio ou de outro tipo dá o mesmo `404`. O content type vem da **extensão do nome gravado**, nunca do que o cliente declarou. Arquivo ausente no storage vira `404`, não `500`. O controller devolve `FileStreamResult`.
- **Excluir:** remove o registro e depois o arquivo. Se apagar o arquivo falhar, não vira erro: a chave vai ao log como órfã. Não há lixeira.

## Validação do arquivo (RN12)

`ArquivoDocumento.Validar`, no Service (regra de negócio, testável sem HTTP). Ordem:

| Checagem | Rejeita quando |
|---|---|
| Nome | vazio, > 255, começa com `.`, tem `< > " \` { } \| \ / : * ?` ou controle |
| Extensão | fora de `.pdf .docx .jpg .jpeg .png` |
| Vazio / tamanho | 0 bytes / > 20 MB |
| Conteúdo | assinatura não bate com a extensão |

Assinaturas: PDF `%PDF-`; JPG `FF D8 FF`; PNG `89 50 4E 47 0D 0A 1A 0A`; DOCX começa com `PK\x03\x04` **e** contém `word/document.xml` (recusa planilha ou ZIP renomeado). Lê só o índice do ZIP, nunca o conteúdo comprimido (sem zip bomb). XLSX e `.doc` antigo não são aceitos. Não há antivírus: a validação garante que *é* do formato, não que seja inofensivo, por isso o download é sempre anexo.

## Armazenamento (S3)

- **Chave** `documentos/{predioId}/{guid}{extensão}`: só ids, guid e extensão validada; o nome do usuário nunca entra (sem path traversal nem colisão). O nome original fica em `nome_arquivo`.
- Bucket privado, objetos com `AES256` (mesma `S3FileStorageService` dos relatórios). A role precisa cobrir `documentos/*` e a condição `s3:prefix` do `ListBucket` (ver [RELATORIOS.md](RELATORIOS.md)); sem isso, o envio responde `500`.
- **Exclusão de conta do Síndico:** após o commit, `PerfilService` chama `RemoverPrefixoAsync("documentos/{predioId}/")` ao lado do de relatórios, cada um independente (falha vai ao log).
- O arquivo (≤20 MB) é lido inteiro em memória para validar a assinatura. Adequado a RNF07; se a carga crescer, validar só o cabeçalho e enviar em stream.

## Segurança

- Mesmo `404` para inexistente, outro prédio, outro tipo, sem vínculo e excluído; `403` só para quem já é membro.
- Download sempre como anexo com `X-Content-Type-Options: nosniff`, revalidando o vínculo a cada pedido: o navegador nunca renderiza arquivo do usuário no contexto da API. Não confia no `Content-Type` nem só na extensão.
- Nome rejeitado, não sanitizado ([SECURITY.md](../SECURITY.md)); o front o exibe com o escape do Vue.
- **Rate limit `upload`:** 10/min por **usuário** (`sub`), janela fixa, sem fila, `429`. Independe do `ForwardedHeaders` e não pune quem divide IP. Atas e normas dividem a contagem, e toda tentativa conta (inclusive as recusadas). Os limites de quantidade são outra camada: o rate limit só contém rajadas. O contador é em memória, por instância.

## Pendências

Nenhum teste contra S3 real (validar manualmente envio, download e exclusão antes do deploy) nem contra MySQL real; sem antivírus (se aceitar documentos de terceiros, avaliar varredura assíncrona).

## Frontend

- **Duas rotas, uma view:** `DocumentosListView` atende as duas; `route.meta.tipoDocumento` (`'atas' | 'normas'`) escolhe textos, ícone e limite em `TIPOS_DOCUMENTO` (`utils/documentoTipo.ts`). O "voltar" é calculado do `:id`. Os cards "Atas" e "Normas" do prédio aparecem para **todos os papéis**. Como trocar de rota reaproveita a instância, a view observa `tipo` e `predioId` e recomeça.
- **Store com uma lista por tipo:** `documentoStore` guarda `listas.atas` e `listas.normas` (documentos, página, busca), cada uma com sua guarda contra resposta antiga. As ações recebem o tipo como primeiro argumento.
- **Papéis (RN37):** o papel vem de `predioStore.predioAtual`. Síndico e Gestor veem o FAB de enviar; só o Síndico vê a lixeira. A restrição real é do backend.
- **Nova aba em vez de pré-visualização** (mesmo caminho dos relatórios): PDF e imagem abrem numa nova aba; **DOCX baixa**; um ícone baixa sempre. Sem tela de detalhe e sem iframe de PDF (funciona mal no celular).
- **Enviar em diálogo, um arquivo por vez:** `v-file-input`, formato/tamanho aceitos e o limite do tipo ("até 5 atas por mês, por prédio" / "até 10 normas por prédio"). Valida antes (`validarArquivoDocumento`, só UX) e envia `multipart/form-data` (campo `arquivo`) sem definir `Content-Type`. Depois do envio, fecha, recarrega a primeira página e mostra um snackbar. Abre sempre vazio.
- **Erros dentro do diálogo** (`mensagemErroEnvio`, `utils/documentoErro.ts`): `400` e `409` mostram o `title` do backend (já é uma mensagem pronta); `403`, `413` e `429` têm mensagem própria; o resto, genérica.
- **Busca por nome** com debounce de 500 ms (Enter e X buscam na hora), sem folha de filtros. Sem resultado: "Nenhum arquivo encontrado.". Só "Carregar mais" (RNF10, páginas de 20).
- **Item** (`DocumentoListItem`): ícone por tipo, nome e "Enviado em dd/mm/aaaa hh:mm" (`formatarDataHoraUtc`, que trata o horário como UTC mesmo sem o "Z"). Desabilitado enquanto busca o arquivo.
