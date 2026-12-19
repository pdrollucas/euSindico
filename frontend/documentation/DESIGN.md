# Design do frontend

Decisões visuais e de UX e padrões reutilizáveis: o *porquê* e o *como* que o código não mostra. Estrutura e camadas ficam em [ARCHITECTURE.md](../../documentation/ARCHITECTURE.md). Os valores do tema (cores) vivem em [`src/plugins/vuetify.ts`](../src/plugins/vuetify.ts), que prevalece sobre este texto.

## 1. Princípios (em ordem de prioridade)

1. **Simples e consistente.** Reaproveite um padrão da seção 4 antes de inventar outro.
2. **Sem grandes efeitos.** Sem gradientes, animações chamativas, parallax ou sombra pesada: superfícies planas, bordas finas, muito branco.
3. **Mobile-first** (RNF08). O celular é a referência e o desktop é a adaptação. Cuidado com telas de ~360px.
4. **Fonte única do tema.** Cores e defaults saem do `vuetify.ts`, não de cada tela.

## 2. Tema

Só tema claro, derivado do azul da logo (tema `euSindico`).

| Token | Papel |
|---|---|
| `primary` | Ações (botões, links, ícones ativos). **Azul é sinal de ação**: se não é clicável nem a marca, não é azul |
| `secondary` | Fundos suaves em baixa opacidade (`rgba(..., 0.1–0.16)`), nunca cheio |
| `background` | Branco levemente azulado, para suavizar o contraste |
| `surface` | Branco puro, para os cards se destacarem do fundo |

Texto secundário usa `text-medium-emphasis`, nunca cor inventada.

**Logos** (`src/assets/`): `logo-eusindico.svg` (principal) quando é o elemento central e há espaço (hero, abertura); `logo-eusindico-icon.svg` (só ícone) pequena e ao lado do texto "euSíndico" (cabeçalhos, topo de login/cadastro).

## 3. Layout responsivo

O celular é a referência. A partir de 840px (`md` do Vuetify) a área logada se adapta **sem alterar o fluxo mobile**, seguindo os layouts adaptativos do Material Design 3. A mesma view troca só as peças de apresentação com `useDisplay().mdAndUp`; a lógica (store, filtros, paginação, permissões) fica num lugar só.

**Por que assim:** num primeiro desenho, o desktop era uma coluna de 480px com FAB preso ao canto da janela. Uma coluna de 720px ainda parecia "um celular dentro do monitor", e o que sobrava de celular eram as convenções de interação (FAB, cards grandes, filtros escondidos). Daí o cabeçalho de página, a tabela e a barra de filtros. Lista e detalhe lado a lado foram testados e descartados: as duas telas disputavam a atenção.

- **Largura:** `max-width: var(--app-largura-conteudo)` + `margin-inline: auto` (480px abaixo de 840px; acima, o disponível até 1200px). As variáveis (largura, cabeçalho, rail, FAB) estão em [`main.css`](../src/assets/main.css); tela nova usa a variável, não um número.
- **FAB:** preso à coluna de conteúdo (`right: var(--app-fab-right)`, nunca `right: 24px`). No máximo um por tela. Na Home é o Logout; nas filhas, a ação de adicionar/criar/gerar.
- **Navigation rail** (`AppNavRail.vue`, 88px, só ≥840px): marca no topo; Compromissos, Prédios e Configurações no meio; **Sair** (`error`) no rodapé. O item ativo é marcado pelo prefixo do caminho. Módulos do prédio não entram.
- **Sem Home no desktop:** a tela inicial é Compromissos. Somem o atalho da Home e, nas telas de topo, o "voltar".
- **Cabeçalho de página** (`AppHeader`): título à esquerda e, à direita, o slot `#acoes` com a ação principal (botão `primary` com ícone e texto) **no lugar do FAB**. A view sempre passa o slot e o celular não o renderiza. O fundo vai de borda a borda (sombra com spread + `clip-path`, sem `width: 100dvw`, que criaria rolagem horizontal). No detalhe do prédio, o menu "⋮" vira "Editar" e "Remover".
- **Grade** (`.app-grade`): listas e hubs viram 2–3 colunas (`minmax(320px, 1fr)`). Itens de linha inteira levam `.app-grade-linha`.
- **Bloco de formulário** (`.app-bloco-form`): no máximo 720px, centralizado.
- **Tabelas no lugar dos cards:** `AppTabela` (prédios, planejamentos, relatórios, atas/normas, equipe) e `CompromissosTabela` (tem checkbox e animação de concluir). Card `flat` + borda + `v-table`; a linha inteira abre o detalhe, o nome é o link real (teclado) e as ações ficam na última coluna. Sem ordenação pelo cabeçalho: a lista é paginada no backend e ordenar só o que veio enganaria. Mesmos `data-cy` dos cards.
- **Filtros em barra** (`CompromissoFiltrosBarra`, `PlanejamentoFiltrosBarra`): ficam à vista no lugar da folha, com lugar fixo para cada peça, sem nada que apareça ou suma ("Limpar filtros" só fica desabilitado). Regras compartilhadas com a folha em `utils/filtrosCompromisso.ts` e `composables/useFaixaOrcamento.ts`.
- **QR code** (`QrCodeCelular`): sob login e cadastro, só no desktop, apontando para a mesma tela. Não vai à landing nem à área logada.
- **Não mudam:** diálogos (`max-width="400"`), bottom sheets, auth e landing.

## 4. Padrões de componente

- **Card de conteúdo** (landing): `variant="flat"` + `border` + `rounded="lg"`; ícone em círculo `secondary` ~0.16; título `subtitle-1` negrito; texto `body-2` `text-medium-emphasis`.
- **Card de formulário** (auth): `rounded="lg"` + `elevation="2"`; título `text-h5` negrito + subtítulo curto; erros em `v-alert` `variant="tonal"` `type="error"`; links de rodapé em `text-primary`, com a ação secundária ("Esqueci minha senha") acima do cruzamento de conta.
- **Auth chrome:** a marca (logo secundária + wordmark, link para `/`) fica no `AuthLayout`, não nas views.
- **Botões:** primária `color="primary"`; em formulário, `size="large"` + `block`; secundária `variant="outlined"`. Um único peso primário por bloco.
- **Campos:** `prepend-inner-icon` para contexto; senha com olho. A dica das regras (`persistent-hint`, RNF04) só aparece ao **criar/definir** senha, nunca no login. `autocomplete`: `new-password` (criar/redefinir), `current-password` (login), `one-time-code` (código), `name`/`email` nos demais.
- **Campo de código:** 6 caracteres em caixa alta, centralizado, com `letter-spacing`, só em CSS (o backend normaliza). `maxlength="6"`.
- **Cooldown:** ações com rate limit ficam desabilitadas com a contagem no rótulo ("Reenviar e-mail em 4:59"), via `useContagemRegressiva` + `utils/tempo.ts`. É UX do cooldown real do backend ([SECURITY.md](../../documentation/SECURITY.md)).
- **Espaçamento no celular:** não some `pa-*` no `v-card` por cima do padding de `v-card-text`/`v-card-item`; não use `pb-0` no `v-card-item` (cola o subtítulo no campo); `persistent-hint` já reserva uma linha.
- **Item de lista com ações** (`CompromissoListItem`): card flat + borda; título/subtítulo é o link, e checkbox e lixeira (`error`) ficam fora do link. Ação destrutiva sempre passa por `ConfirmDialog`.
- **Concluir:** o título é riscado por uma linha que cresce (350 ms), o card some com fade (300 ms) e os de baixo sobem (`TransitionGroup`). Respeita `prefers-reduced-motion`. Os tempos ficam em `utils/animacao.ts` (CSS e `setTimeout` precisam concordar). Um snackbar com "Desfazer" reverte (vale também para reabrir).
- **Card que abre arquivo** (`RelatorioListItem`, `DocumentoListItem`): a área de texto é um `<button>` nativo que abre o arquivo em nova aba; ao lado, baixar (`primary`) e, só para quem pode, a lixeira. `DocumentoListItem` tem ícone por tipo (PDF, imagem, DOCX). DOCX baixa em vez de abrir. Desabilitado enquanto busca.
- **Diálogo de ação** (gerar relatório, enviar arquivo, editar prédio): título, uma frase do que acontece, erro do backend em `v-alert` tonal **dentro do diálogo** (continua aberto), campos e botão primário `block` no fim. Opções que o backend recusaria (meses futuros) ficam desabilitadas, não escondidas. No `v-file-input`, `prepend-icon=""` (o ícone vai dentro do campo).
- **Folha de filtros** (`CompromissoFiltrosSheet`, `v-bottom-sheet`): aberta pelo ícone ao lado da busca (ponto azul se há filtro). Mudanças valem na hora; rodapé com "Limpar filtros" e "Ver resultados". Prédio filtrado vira `v-chip` fechável.
- **Formulário longo:** botão primário `sticky` no rodapé, em fundo sólido. Data e hora com `<input type="date|time">` nativos e `persistent-placeholder`.
- **`data-cy`:** todo elemento interativo relevante tem um estável. Ao redesenhar, **preserve os existentes**.
- **`v-alert`:** o ícone vem alinhado ao topo no Vuetify e fica torto com mensagem de várias linhas; corrigido globalmente em `main.css`, que é reservado a isso e às variáveis de layout.

## 5. Voz e conteúdo

- **Evite "operacional"**: remete a portaria e câmeras, fora do escopo (RFC 2.6). Fale de "compromissos, visitas, documentos, relatórios".
- **Posicionamento:** organiza o trabalho **do síndico** e não faz gestão financeira (RFC 1.3). Diga isso em um único lugar por tela.
- **O hero mostra resultado e os cards provam:** a enumeração concreta vive só nos cards.
- **Copy enxuta:** uma ideia por bloco.
- **Recuperação de senha:** copy sempre condicional ("se houver uma conta com esse e-mail, enviaremos um código"), nunca "enviamos para X", por anti-enumeração.
