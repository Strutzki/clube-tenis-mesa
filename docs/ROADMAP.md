# Roadmap — a fonte de verdade sobre o que fazer a seguir

Estado: **07/09/2026** no corpo, com revisões datadas depois — a última pelo
**Curador em 12/10/2026, árvore `0cdb524` + 6 modificados**, que abriu a seção de
itens **1.1–1.10** da Onda 1 (o piloto real **começou**) e corrigiu o "Onde estamos",
que afirmava que nenhum 2º circuito havia rodado. A revisão anterior foi do
**Supervisor de Curadoria em 29/09/2026 (noite), commit `60ccc86`**, que atualizou a
contagem da bateria, marcou **duas** decisões pendentes como **resolvidas** (o desempate
do Cap. 09 e o pareamento do Sistema B) e acrescentou **oito** pendências novas em
"Decisões ainda em aberto". Este arquivo manda. Se outro documento discordar dele,
este está certo — ou este precisa ser corrigido. Consulte antes de propor
qualquer coisa, inclusive a seção **Fora do escopo** no fim, que registra o que
já foi decidido *não* fazer, e por quê.

⛔ **LEIA ANTES DE EDITAR QUALQUER REGULAMENTO:** o **`vB-01` saiu da janela de
edição** — 3 atletas reais o aceitaram. Detalhe e a consulta obrigatória em **1.2**.

Os planos das fases já concluídas estão em `historico/`, com o motivo de terem
saído de cena. Eles continuam valendo como registro de *por que* cada decisão
foi tomada.

## Onde estamos

O multi-circuito **está funcional de ponta a ponta no código** — criar circuito,
inscrever, parear, processar rodada, virar temporada, organizador com login
próprio, atleta em mais de um circuito.

⚠️ **ATUALIZADO PELO CURADOR EM 12/10/2026 — O PARÁGRAFO ANTIGO FICOU FALSO.** Ele
dizia *"nenhum segundo circuito real rodou ainda: existe 1 circuito no banco (o BH),
com 15 atletas"*. Hoje, conferido por mim no banco: existem **2 circuitos** — o
**`bh`** (legado, **encerrado**, ver topo do `CLAUDE.md`) e o **`bh2`** (*CIRCUITO
BH 2*, Sistema B, `vB-01`, R$ 50,00, fase `inscricoes`, **3 atletas reais**, **1ª
etapa em 01/11/2026**). O total de atletas segue **15** na tabela global `atletas`,
porque identidade é global e os 3 do `bh2` já existiam.

**O piloto deixou de ser plano e virou operação.** A distinção "pronto tecnicamente,
não validado em campo" continua valendo, mas agora com dado: a validação em campo
**começou** e já derrubou um defeito de **dinheiro** (preço R$ 0,00 para quem devia
pagar R$ 50,00, 2 de 3 atletas sem pagar por causa dele), um de **consentimento**
(texto de privacidade alterado em produção sem versão nem re-aceite) e um de
**calendário** — este **fechado em 07/11/2026**, nas duas metades (item **1.3**).
Ver a Onda 1.

---

## Onda 0 — Dívidas que ninguém escolheu contrair

Não estavam em plano nenhum; apareceram ao mapear o banco e o repositório em
07/09/2026. Nenhuma é urgente hoje; todas cobram juros.

- **0.1 — A bateria cobre o motor e começou a cobrir o front.** ⚠️ **O número
  desta linha é histórico, de 07/09/2026: eram 154 asserções. Hoje são 1930**
  (conferido pelo Curador em 12/10/2026, árvore `0cdb524` + 6 modificados, somando
  as **18 seções** que a bateria imprime — rode `npm run teste` e some as seções,
  não cite daqui; esta linha dizia 1149 por algumas horas, e **1357 por treze
  dias**, enquanto a onda do piloto a levava a 1930).
  Ligadas ao `atualizar.sh`. O `src/App.jsx` saiu do zero: `pacote.mjs` e
  `erros-na-tela.mjs` leem o fonte e travam decisões.
  **Do "falta cobrir" original, já foi coberto:** o `athlete-action` (executado),
  o `login-atleta` (`PARTICIPAR` e `SESSAO`), o **pareamento do Sistema B**
  rodando temporada completa, e os desempates do **Sistema B**.
  **Acrescentado em 29/09/2026 (noite), nas quatro rodadas de guardiões:** o
  `circuito-dados` **em execução** (PIN, freio, público × privado) e a
  `anonimizar-atleta` **em execução** — esta última era a função que apaga dado
  pessoal a pedido do titular e **nunca tinha sido executada por teste nenhum**.
  **Continua faltando:** o resto do front, o pareamento **por rating** em
  temporada completa, os desempates do **Sistema A** (`cmpRankingDB`), o
  `LOGIN`/`RENOVAR` do `login-atleta`, e o financeiro. O carregador já serve para
  todas — faltam as asserções.
  Ver `testes/README.md`.
- **0.2 — O Instagram não tem dono.** `instagram_config` guarda credenciais da
  Meta, `instagram_publicacoes` tem 42 publicações registradas, e nada disso
  aparece em plano, roadmap ou changelog. O token da Meta **expira a cada ~60
  dias** e nada avisa quando. Decidir: documentar e manter, ou desligar.
- **0.3 — Tabelas de tentativa só crescem (TTL).** `tentativas_login_admin` passou de
  mil linhas; `tentativas_busca_telefone` e `tentativas_busca_cpf` também não
  têm limpeza. Falta uma rotina que apague registro velho.
  ⚠️ **Subiu de prioridade em 29/09/2026, por dois motivos.** (1) A
  `tentativas_login_admin` deixou de ser lida por uma função só: o `circuito-dados`
  passou a usar **a mesma tabela e a mesma contagem** para o PIN do super-admin, então
  a tabela que ninguém limpa agora está no caminho de **duas** funções. (2) Ela é a
  mesma tabela do item *"o freio anti-força-bruta não tem escopo por IP"* em "Decisões
  ainda em aberto" — e **os dois consertos mexem nas mesmas linhas**: quem for
  acrescentar a coluna de IP faz o TTL na mesma migração, ou paga a migração duas
  vezes. Tratar juntos. E há **precedente de política**: o Juliano decidiu retenção de
  **6 meses** para os backups em 29/09/2026 — o prazo destas tabelas é bem menor (a
  janela do freio é de minutos), então aqui não há decisão dele a pedir, só a rotina a
  escrever.
- **0.4 — `partidas_historico` sem chave primária.** Nada impede a mesma partida
  ser arquivada duas vezes numa virada de temporada repetida.
- **0.5 — Os mandatos dos agentes estão em dois lugares.** `.claude/agents/` (o
  que o Claude lê) e `docs/agente-*.md` (cópia). Vão divergir. Decidir quem é a
  cópia oficial e deixar só um.
- **0.6 — RPC `arquivar_partidas_temporada` virou código morto** depois que a
  virada passou a usar a versão escopada por circuito. Restringir ou remover.

## Onda 0.5 — O que os guardiões abriram em 07-08/09/2026

Tudo isto saiu de revisões supervisionadas destes dois dias, não de suposição.
Cada item diz o que é, por que importa e quando morde.

- **0.5.1 — As decisões de permissão do organizador não estão no ar.** ⬅️ *a mais séria*
  Em 07/09 o Juliano decidiu, item a item, tirar do organizador: `EXCLUIR_ATLETA`,
  `ABRIR_PROXIMA_TEMPORADA`, `CANCELAR_PROXIMA` e `DEFINIR_RODADAS`; e criar o
  portão `org_ve_financeiro` (padrão desligado) para as ações de dinheiro. Isso
  está no repositório e **não foi publicado** — a produção ainda concede tudo
  aquilo. Hoje é inofensivo: **zero organizadores cadastrados**. Vira falha de
  autorização no minuto em que existir o primeiro. **Publicar antes de nomear
  qualquer organizador.** Achado do Supervisor de Segurança.

- **0.5.2 — A conferência de senha devolve telefones.** O login do admin confere
  a senha chamando `LISTAR_ORGANIZADORES`, que devolve `nome` e `telefone` dos
  organizadores. Hoje volta vazio (zero organizadores). Criar uma ação
  `VERIFICAR_PIN` que só responde sim ou não. Cuidado de ordem: a função tem de
  subir **antes** do app que a chama.

- **0.5.3 — Teto de 200 mensagens.** `LISTAR_MENSAGENS` lê no máximo 200 linhas;
  só agosto gravou 165. Quando o teto estourar, mensagem antiga sai da janela e
  **volta a aparecer como pendente** — o sintoma de 08/09, por outra causa.
  Subir o limite ou escopar a leitura por mês.

- **0.5.4 — O token do atleta sobrevive ao logout.** `clearAtletaCred()` e
  `revogarSessaoAtleta()` existem em `src/App.jsx` e **nunca são chamadas**: ao
  sair, o token continua no aparelho e válido no servidor por 90 dias.

- **0.5.5 — Qualquer pessoa na internet pode trancar o painel.** O freio do PIN
  de admin conta falhas **globalmente**: 5 tentativas erradas de qualquer origem
  bloqueiam o painel por 15 minutos, inclusive para o Juliano. Avaliar contagem
  por origem. Aconteceu de verdade em 08/09.

- **0.5.6 — Falta `Vary: Origin`** nas respostas das Edge Functions. Sem ele, um
  cache intermediário pode servir a uma origem a resposta dada a outra. Risco
  baixo hoje (sem CDN na frente), uma linha para resolver.

- **0.5.7 — Decidir o destino do `localhost` na lista de origens.** Ou tentar o
  proxy do Vite (que exigiria tirar a URL fixa do `src/App.jsx:104`) e remover as
  linhas, ou registrar que ficam e por quê. Condição levantada e não cumprida.

- **0.5.8 — A bateria não testa o arquivo que vai ao ar.** `carregarFuncao` lê
  sempre `supabase/functions/<nome>/index.ts`. Enquanto o repositório estiver à
  frente da produção, o deploy é montado à mão e testá-lo exige trocar arquivos
  de lugar. Fazer `carregarFuncao` aceitar um caminho.

- **0.5.9 — Reconciliar a fila ao voltar do WhatsApp.** O `keepalive` faz o
  pedido chegar, mas não garante que a resposta seja processada — no iPhone a
  aba pode ser descartada. A prova real seria recarregar `mensagens_enviadas` do
  servidor quando a página volta a ficar visível. A verdade passaria a vir do
  banco, não da promessa.

## Onda 0.6 — Antes de nomear o primeiro organizador ⛔

O Juliano pretende nomear o primeiro organizador **em dias** (08/09/2026). A
rodada completa dos 6 guardiões, nesse mesmo dia, deu **NO-GO** para isso — não
para o código, que já foi ao ar na v58, mas para o ato de nomear. A lista abaixo
é o que falta, em ordem de quem trava o quê.

**Nada aqui é urgente enquanto o número de organizadores for zero.** Vira falha
real no minuto em que deixar de ser. Conferido no banco em 27/09/2026:
`circuito_organizadores` = **0 linhas**, `circuitos` = **1** (só o BH).

**O ⛔ continua depois da fatia de 27/09/2026** — e o porquê precisa ficar escrito,
senão a próxima leitura vê cinco ✅ e conclui que dá para nomear. Aquela fatia
tirou do caminho o que impedia o organizador de **trabalhar**; não tirou o que
impede **nomear**. Seguem de pé: **0.6.6** (com a cobrança ligada, o atleta pago
fica fora do pareamento), **0.6.7** (base jurídica — pede advogado, não código),
**0.6.8** (PIX e desconto passam com o financeiro bloqueado), **0.6.5**, **0.6.9**,
**0.6.10**, **0.6.11**, **0.6.12**, e o gatilho paralelo "antes de nomear o 1º
organizador" da Onda 0.10.

**E dois travões NOVOS, nascidos na própria fatia de 27/09** — por isso ela fechou
5 itens e o ⛔ ficou mais longe, não mais perto: **0.6.17** (o escopo do comprovante
de W.O. é derrotável; o código já está em produção na v3, inalcançável só porque
não existe organizador) e **0.6.18** (`writeAtleta` respondendo sucesso com a
escrita falhada). É honesto dizer que a Onda 0.6 fechou 6 itens e abriu 6.

### Trava o organizador de trabalhar

- **0.6.1 — ✅ RESOLVIDO em 08/09/2026.** O app não mostrava os erros do
  servidor. `dispatchAndSync` grava a
  mensagem de erro sem ligar o estado que a barra de aviso lê, e o `dispatch`
  otimista já mudou a tela antes. Efeito: o organizador clica em excluir um
  atleta, o atleta some da lista, o servidor recusa com 403 e **nada aparece**.
  Ele acredita que excluiu. É uma linha de conserto, e enquanto ela não existir
  toda a proteção da v58 é invisível para quem esbarra nela. *(Experiência do Admin)*
- **0.6.2 — ✅ RESOLVIDO em 27/09/2026 *(no ar: `admin-action` v62, `comprovante-url` v3)*.** Duas metades: (a) `LISTAR_TELEFONES`
  entrou na `ACOES_ORG` **escopada por circuito** (lê os membros em
  `circuito_atletas` e filtra), com o ramo do BH byte-idêntico ao anterior;
  (b) o erro deixou de morrer no `console.warn` — agora usa a barra de aviso do
  admin, com texto próprio ("não deu para carregar os telefones"), e não repete o
  aviso a cada troca de aba. 9 asserções em `testes/permissoes.mjs`, uma delas
  travando que a ação devolve **só `id` e `telefone`** (nunca `pin_hash`).
  *Era:* A tela de inscrições nunca carrega. O organizador não pode ler
  telefones, então todo telefone fica em "carregando…" para sempre, sem
  mensagem, e o botão de WhatsApp fica morto. Cuidado ao corrigir:
  `LISTAR_TELEFONES` hoje devolve o telefone de **todos** os atletas da
  plataforma, sem filtro de circuito — precisa de uma versão escopada primeiro.
- **0.6.3 — ✅ RESOLVIDO em 27/09/2026 *(no ar: `admin-action` v62, `comprovante-url` v3)*.** Ação `DESARQUIVAR_ATLETA` no motor, na
  allowlist e no `ORG_MEMBRO_FIELD`. Devolve o atleta ao **backlog** (`status`
  "ativo" + `pendente_circuito` true), não para dentro do circuito: entrar numa
  rodada já pareada é `INCLUIR_NO_CIRCUITO`, e só o caminho do backlog respeita o
  corte do último terço (Cap. 11) e o teto de 20. Recusa quem pediu exclusão de
  dados e quem já foi anonimizado. 18 asserções, incluindo a de ponta a ponta
  (desarquivar → `INICIAR_ETAPA` → o atleta recebe chave e é pareado) e a do
  caminho do BH.
  **Lição registrada:** a primeira versão gravava a string `"ativo_backlog"`, que
  é **rótulo do `<select>` da tela** e não existe no banco. Nenhuma lista casava,
  o `promoverBacklog` nunca o promovia e, no BH, o atleta **perdia o login**. As
  asserções iniciais exigiam justamente a string errada — carimbavam o defeito.
  Pego pelos guardiões antes de subir.
  *Era:* Arquivar é porta de mão única. Ele arquiva um atleta e não
  consegue desarquivar: o botão "Reativar" chama `EDITAR_ATLETA`, que ele não
  tem. Falta uma ação `DESARQUIVAR_ATLETA`.
- **0.6.4 — ✅ RESOLVIDO em 27/09/2026 *(no ar: `admin-action` v62, `comprovante-url` v3)*.** `comprovante-url` passou a aceitar
  telefone+PIN de organizador, com escopo por recurso: só assina comprovante
  cujo `solicitacoes_wo.circuito_id` é o circuito dele, e a autorização corre
  **antes** do storage. 16 asserções rodando a função de verdade, incluindo as
  que provam que **nada é assinado** quando recusa.
  *Era:* Ele decide W.O. sem ver a prova. Abrir o comprovante do W.O.
  justificado exige o PIN do super-admin.
- **0.6.5 — A janela de pré-inscrição.** Perder `ABRIR_PROXIMA_TEMPORADA` não
  tira dele a virada de temporada (essa nunca foi dele) — tira a capacidade de
  **vender a temporada seguinte enquanto joga a atual**, 3 vezes por ano, com
  prazo colado (a renovação prioritária fecha 7 dias antes do início — ⚠️ **esta frase reproduz
  a inversão do item 0.6.15**: pelo Cap. 13 a janela **abre** em `início−7` e as
  vagas só abrem a partir do início). Enquanto
  a janela estiver fechada, **o card "Quero renovar" não existe no app do
  atleta**. Pior: se a temporada virar sem essa janela ter sido aberta, todos os
  atletas viram como **não-pagos**. Desenho proposto: devolver a ação com filtro
  **por campo** — calendário livre, valores e chave PIX só com o portão ligado.

- **0.6.15 — ✅ RESOLVIDO em 28/09/2026 (no fonte).** *A janela dos 7 dias estava
  invertida, e isso atingia o atleta todo dia.* Decisão do Juliano: *"arrumar esses dois
  pontos"*.
  **A causa de fundo eram TRÊS contas separadas** — o card do admin, a mensagem de
  renovação e o lembrete —, e eram três justamente porque nada as obrigava a concordar.
  Agora é **uma** função, `janelaRenovacao()`, com a constante `DIAS_PRIORIDADE_RENOVACAO`
  num lugar só. A janela **abre** em `início − 7` e **fecha no início**; as vagas só
  abrem depois disso, como o Cap. 13 manda.
  O que mudou na prática: o card deixou de dizer "prazo encerrado" no dia em que a
  prioridade **começa**; a mensagem de renovação deixou de mandar *"confirme até
  {início−7}"* e passou a dizer *"ela vale até {início}"*; e o lembrete
  "dos últimos 3 dias", que disparava entre `início−10` e `início−7` — **antes de a
  janela abrir** —, passou a disparar nos 3 dias antes do fim.
  **29 asserções, e são de um tipo que o projeto não tinha:** `App.jsx` não é executado
  por teste nenhum, mas `janelaRenovacao` é função **pura**, então ela é extraída do
  fonte e **executada** com datas reais. Conta de data só se protege assim.
  **8 mutações, 8 vermelhas** — cada uma reintroduz uma metade do defeito original.
  **A revisão das 8 duplas (28/09) achou a meia-correção que sobrou:** a conta estava
  certa e a **frase em volta dela** continuava apontando para o modelo velho — o card
  glosava a data do início como "(7 dias antes do início)", e o ternário de dois
  galhos anunciava "Janela aberta" durante as semanas **antes** de ela abrir. Cinco das
  oito duplas pegaram a mesma linha. Corrigido: o card mostra o **intervalo** e ramifica
  nos três estados que a função já calculava (`jaAbriu`, `aberta`, `encerrada`), que até
  então eram testados e **não consumidos**.
  *Descrição original, mantida como registro:*
  ⬅️ *achado de 27/09/2026, na revisão do 0.6.11* — **decisão do Juliano, não minha.**
  O Cap. 13 (v03-12 §prioridade de renovação, idem v03-13, e é o texto que o
  atleta lê na tela) diz: *"nos 7 dias anteriores ao início, os atletas do
  circuito atual têm prioridade para renovar"* e *"após o prazo de prioridade, as
  vagas não confirmadas abrem para a fila de espera"*. Logo a janela **vai de**
  `início−7` **até** `início`, e as vagas abrem **a partir do início**.
  O app trata `início−7` como o **fim** do prazo, em quatro lugares — o card de
  renovação do admin, a mensagem `renovacao` ("confirme até {início−7}"), o
  `lembrete_renovacao` (cujo "empurrão nos últimos 3 dias" cai **antes** de a
  janela abrir) e o cálculo do botão de liberar vagas. **Efeito prático: o atleta
  recebe 0 dos 7 dias de prioridade que o regulamento promete.**
  **Tamanho certo do problema, para decidir com ele na mão** (precisado pelo
  Guardião do Regulamento em 27/09/2026): hoje **nenhuma vaga é tirada errado**. A
  ação que tirava saiu do motor, e na virada de temporada a vaga é decidida pelo
  **pagamento** — que é exatamente o que o Cap. 13 manda. O que está errado hoje é
  o **prazo que o atleta lê**, em quatro lugares. É erro de informação, não de vaga
  nem de dinheiro. Continua sendo o único prazo do app que *virá* a custar a vaga
  dele, e por isso tem de ser resolvido antes de a ação voltar.
  E o app se contradiz na mesma tela: um texto diz *"a janela abre 7 dias antes"*
  e o outro trata a mesma data como encerramento. Um dos dois está errado.
  Dois caminhos: (a) corrigir o app nos quatro pontos (a leitura do regulamento
  é a que vale), ou (b) mudar o Cap. 13 nas duas versões **com aviso prévio e
  re-aceite** — que é a máquina que a Onda 0.10.15 construiu. Não dá para deixar
  como está: é o único prazo do app que custa a vaga do atleta.

- **0.6.21 — ✅ RESOLVIDO em 27/09/2026, NO AR** (`login-atleta` v10, bundle `index-xuSt1ncM.js`).** *"Participar de outro
  circuito" gravava aceite de um regulamento que o atleta nunca viu.*
  Achado pelo Juliano em 27/09/2026, testando a inscrição, ao perguntar: *"como vou
  saber se é o regulamento correto?"*. O fluxo tinha três telas — identificação,
  CPF, pronto — e **nenhuma mencionava regulamento**; o `login-atleta` gravava
  `aceite_regulamento: true` com a versão certa do circuito. Recibo de
  consentimento apontando para um texto que o atleta nunca abriu. E a rede do
  re-aceite **não pegava**, porque a versão gravada já era a do circuito: não havia
  divergência para o app detectar.
  Ficou urgente com a **decisão do Juliano de criar o 2º circuito por PONTOS**
  (caminho 1 da 0.6.22): um atleta vindo do BH (rating) entraria "aceitando" um
  regulamento com pontuação, pareamento e encerramento diferentes.
  **Conserto:** a tela mostra o regulamento do circuito ALVO, com o sistema dele,
  e exige o aceite antes do PIN; o servidor passou a exigir que o atleta
  **declare** qual versão aceitou e compara com a do circuito (molde do
  `ACEITAR_REGULAMENTO`), recusando divergência. **De carona, a brecha do menor de
  idade:** o responsável legal era exigido só pela tela — o servidor aceitava um
  menor sem responsável se o pedido viesse sem os campos. Agora é o servidor que
  exige.
  **38 asserções rodando o `login-atleta` de verdade** — é a primeira vez que essa
  função é executada pela bateria — mais 6 checagens de fonte na tela. 8 testes de
  mutação, 8 vermelhos.

- **0.6.23 — ✅ RESOLVIDO em 27/09/2026, NO AR** (bundle `index-CBpXC3qt.js`).** *O `vB-01` mentia em dois pontos
  e calava em três.* **Decisão do Juliano, 27/09/2026:** *"já está definido que são 3
  meses por temporada e dois jogos por mês, ajustar tudo o que fala diferente"* — e
  ajustar o regulamento.
  **Deu para corrigir NO LUGAR, sem trocar de versão e sem re-aceite,** porque o banco
  mostra **zero** atletas com `vB-01` e **zero** circuitos de sistema B: não havia texto
  assinado sendo reescrito. Se houvesse, o caminho seria outro — carimbar uma versão
  nova e colher re-aceite, que é a máquina da Onda 0.10.15.
  **As duas falsas, corrigidas:** (a) "o número de etapas é configurável por circuito"
  virou *"3 meses e 2 jogos por mês — 6 rodadas em 3 etapas; esse número é fixo"*, que
  é o que o motor faz; (b) o 6º critério de desempate deixou de prometer um "sorteio
  registrado pelo admin" que não existe e passa a apontar para o **Cap. 13 (casos
  omissos)**, com o Cap. 13 explicando o empate absoluto e prometendo o critério
  **informado aos envolvidos**.
  **Os três silêncios, escritos:** teto de 20 com fila de espera (e o aviso de que
  *aprovação não é vaga garantida*), sem entrada nas duas últimas rodadas, e mínimo de
  8 para a temporada começar.
  **12 asserções novas** em `testes/regulamento-por-circuito.mjs` travando as duas
  frases que não podem voltar e as cinco que passaram a existir, mais a que confere que
  o motor realmente fixa 6. 3 mutações, 3 vermelhas.
  *Descrição original, mantida como registro:* Achado do Guardião do Regulamento em 27/09/2026, ao
  revisar o 0.6.21. Ele leu o texto inteiro, não só os títulos: **a matemática está
  certa** (pontuação, pareamento por sorteio ou grupos, bye rotativo, W.O., os cinco
  primeiros desempates — tudo confere com o motor). O que falta é a camada
  administrativa. **Fechar antes de `inscricoes_abertas = true` no circuito novo** —
  não antes de criá-lo: ele pode existir fechado enquanto o texto é escrito.

  **Duas afirmações FALSAS — o texto promete o que o motor recusa. Piores que silêncio:**
  1. Cap. 12: *"O número de etapas da temporada é **configurável por circuito**."* O
     motor fixa 6 rodadas e o `DEFINIR_RODADAS` recusa de saída. A mesma promessa
     falsa está em `docs/REGULAMENTOS_NOVOS_CIRCUITOS.md` e precisa cair junto.
  2. Cap. 09, 6º critério de desempate: *"**Sorteio registrado pelo admin**"*. O motor
     ordena por UUID (`localeCompare`). Não há sorteio, não há registro, e nada
     aparece na tela. Precisa de empate quíntuplo para bater — raro, não impossível
     num circuito pequeno.

  **Três omissões que o motor aplica CONTRA o atleta:** teto de 20 e fila de espera
  (ser aprovado e **não entrar**); corte do último terço (entrar tarde e esperar a
  virada); mínimo de 8 para abrir (a temporada não começar).

  Ou se corrige o texto, ou se corrige o motor — mas as duas falsas não podem
  sobreviver ao primeiro atleta que aceitar o `vB-01`.

- **0.6.27 — ✅ RESOLVIDO em 27/09/2026, NO AR.** *Dois silêncios que sobraram no
  `vB-01`, e o primeiro era o que mais provavelmente morderia num circuito pago.*
  **Decisão do Juliano: "resolver as duas coisas pendentes".**
  1. **Pagamento como pré-requisito de pareamento, escrito no Cap. 11:** *"O pagamento é
     confirmado pelo administrador. Enquanto não confirmado, o atleta não é incluído nos
     confrontos da rodada — nem na entrada, nem nas rodadas seguintes."* Espelha a frase
     que o regulamento de rating já tinha. **E a primeira frase do Cap. 10 foi
     corrigida**: dizia *"após a aprovação do administrador, passa a ser pareado"*, o que
     implicava que aprovação basta; agora diz que o aprovado *"entra na fila para ser
     pareado"*.
  2. **A temporada continua abaixo de 8, escrito no Cap. 10:** *"se, durante a temporada,
     o número de ativos cair abaixo de 8, a temporada continua normalmente com quem
     ficou: a queda não interrompe o circuito."*
  8 asserções novas, cada uma com a linha do motor que a sustenta
  (`exigePagamento) q = q.eq("pagamento_confirmado", true)`, as duas chamadas com
  `!!financeiro_ativo`, e o `São necessários ao menos 2 atletas ativos` do
  `AVANCAR_RODADA`). 3 mutações, 3 vermelhas.
  *Descrição original, mantida como registro:* Achados pelo Guardião do Regulamento em 27/09/2026, na revisão da
  própria correção — são o 4º e o 5º da mesma família, e o primeiro é o que mais
  provavelmente morde num circuito **vendido**:
  1. **Pagamento confirmado é pré-requisito para ser pareado**, e o `vB-01` não diz.
     `getAtivosNoCircuito(circuitoId, exigePagamento)` filtra `pagamento_confirmado`, e
     é chamado com `!!financeiro_ativo` no `INICIAR_ETAPA` e no `AVANCAR_RODADA`; o
     `promoverBacklog` filtra igual. O texto do Sistema A diz isso com letra (*"enquanto
     não confirmado, o atleta não é incluído nos confrontos"*); o de pontos, nada.
     **E é pior que silêncio neutro:** a primeira frase do Cap. 10 diz *"após a
     aprovação do administrador, passa a ser pareado nas rodadas"* — o que implica que
     aprovação basta, quando com o financeiro ligado falta o pagamento. Corrigir a
     frase junto.
  2. **A temporada CONTINUA se os ativos caírem abaixo de 8.** O `vB-01` só diz que o
     *início* é adiado; o `AVANCAR_RODADA` exige apenas 2 ativos. O texto do Sistema A
     já explica isso. É a pergunta que um atleta pagante de um circuito que esvazia faz
     na hora.

- **0.6.28 — Registros que não podem ser redescobertos.** Todos de 27/09/2026:
  1. **A promessa do "critério informado aos envolvidos"** (Cap. 13 do `vB-01`, empate
     absoluto) é **compromisso humano, sem mecanismo**: não existe ação no motor para
     registrar desempate manual, não há campo, e nenhuma tela avisa que houve empate
     nos cinco critérios — o administrador só sabe se notar. É coerente com o que
     "casos omissos" sempre foi aqui, mas **nada pode escrever que o app garante isso**.
     Melhoria barata quando alguém passar por ali: o painel sinalizar o empate.
  2. **O BH segue com a cláusula falsa das rodadas até carimbar a v03-13.** É assumido,
     não esquecido: a v03-12 está em vigor e foi aceita, e reescrevê-la apagaria a prova
     do que cada pessoa leu (regra 7 do `CLAUDE.md`). Fecha no carimbo, e o card de
     re-aceite alcança **todos os 15** aceites, porque o gatilho é divergência de
     versão, não uma versão específica.
  3. **O Sistema A é MENOS determinístico que o B no empate absoluto.** `cmpRankingDB`
     termina em `rating − rating`, que devolve 0 no empate total → a ordem fica a da
     consulta ao banco. É silêncio, não promessa falsa — mas quando o BH trocar de
     versão, o A merece herdar o mesmo apontamento para casos omissos que o B ganhou.
  4. **Quando o `vB-01` ganhar a prioridade de renovação (ver 0.6.15), os dois textos
     precisam aterrissar juntos.** Hoje o motor não aplica prazo nenhum
     (`LIBERAR_NAO_RENOVANTES` não existe), mas a tela e as mensagens já falam de prazo
     — inclusive para atleta de circuito B, cujo regulamento não menciona prioridade.

- **0.6.24 — ✅ RESOLVIDO em 28/09/2026 (no fonte).** *O `INSCREVER` não tinha guarda de
  menor de idade nenhuma.* Decisão do Juliano: *"arrumar esses dois pontos"*.
  A porta da frente passou a exigir, **no servidor**: data de nascimento obrigatória
  (fail-closed — idade que não dá para calcular é recusa), data absurda recusada, e nome
  **e** CPF do responsável para menor de 18. Mesmo desenho do `PARTICIPAR`, inclusive o
  comentário que proíbe reescrever `idade < 18` como `idade !== null && idade < 18`,
  que pareceria limpeza e transformaria idade desconhecida em liberação silenciosa.
  As três recusas entraram na lista de mensagens que o app mostra inteiras ao atleta,
  porque cada uma diz o que ele precisa fazer.
  **21 asserções rodando o `athlete-action` de verdade**, incluindo a fronteira dos 18
  (véspera e dia seguinte) e a prova de que a recusa **não grava nada** — nem o atleta,
  nem o documento. **6 mutações, 6 vermelhas.**
  **FECHA INTEIRO, e só depois da revisão das 8 duplas (28/09).** O Guardião Jurídico
  avisou que o item **não** podia ser marcado fechado enquanto a ressalva do
  `login-atleta` estivesse de pé — porque o próprio 0.6.24 amarrou a ressalva a ele
  (*"a ressalva morre quando o `INSCREVER` exigir a data"*). O gatilho disparou no mesmo
  commit e o texto tinha ficado. Agora morreu de verdade: `idadeArquivo === null` recusa
  com `cadastro_sem_data_nascimento`, e a recusa **nomeia o remédio** (falar com o
  organizador), porque aquela tela não tem campo para corrigir a data.
  **E o comentário que proibia a reescrita `idade !== null && idade < 18` não bastava.**
  O Guardião de Segurança aplicou a reescrita proibida e a bateria ficou **verde**: com
  a guarda de cima de pé, a linha nunca recebe nulo, e nenhuma asserção de comportamento
  consegue distinguir as duas formas. A regra passou a ser explícita
  (`idadeInsc === null || idadeInsc < 18`), com asserção de fonte impedindo a volta.
  **Comentário não é portão** — foi a lição da rodada.
  *Descrição original, mantida como registro:* Achado
  independente do Guardião Jurídico e do de Segurança em 27/09/2026, e os dois o
  classificaram acima do que eles mesmos vieram cobrar. A comparação é o que dói:
  **a porta de serviço ficou mais rígida que a porta da frente.**
  O `PARTICIPAR` (atleta existente entrando num 2º circuito) passou a exigir data de
  nascimento e, se menor, nome e CPF do responsável — pelo servidor. O `INSCREVER`,
  que é a **porta de entrada de todo atleta novo** e o **único caminho para o BH**,
  não tem nada: a única linha é `if (p.responsavelCpf)`, que valida o dígito **se o
  campo vier**. A trava é só a tela.
  E há um efeito de ordem que anula parte do conserto: o documento do atleta nasce no
  `INSCREVER`; quando ele depois chama o `PARTICIPAR`, a guarda nova lê a idade **do
  arquivo** — que o `INSCREVER` pode ter gravado nula. Hoje isso passa de propósito
  (recusar trancaria adulto de cadastro antigo), e a ressalva morre quando este item
  fechar. **PRAZO, e não é "algum dia"** (precisado pelo Guardião Jurídico): a ressalva do
  0.6.21 — documento com data nula passa — é inócua **hoje** porque
  `atleta_documento` tem 0 linhas, mas fica **viva na primeira inscrição nova em
  produção**, porque o CPF é obrigatório desde a Fatia 5 e todo `INSCREVER` novo cria
  documento. E o que vai gerar inscrições novas é justamente **o 2º circuito de
  pontos abrindo**. Logo: **fechar antes de o 2º circuito abrir inscrições.**
  Art. 14 da LGPD: dado de criança e adolescente pede consentimento específico e
  destacado de um dos pais. Amarrado ao **0.6.7** e ao **0.7.2**.

- **0.6.25 — O `login-atleta` tem seis ações sem asserção nenhuma.** A fatia 0.6.21
  fez a bateria executar essa função pela primeira vez, mas só no `PARTICIPAR`.
  Seguem descobertas: **`SESSAO`** (prioridade — é o caminho silencioso de todo
  atleta que reabre o app; uma quebra ali **desloga todo mundo** sem ninguém clicar
  em nada), **`LOGIN`**, **`PRECO`** (devolve preço: é dinheiro), `DEFINIR_PIN`,
  `LOGIN_ORGANIZADOR` e `LOGOUT_SESSAO`. Não é condição de nenhuma onda: a regra da
  casa é "regra **nova** nasce com asserção", não "toda regra antiga vira asserção
  nesta onda". *(Correção de escopo: o `RENOVAR` não é desta função — mora no
  `athlete-action`.)*

- **0.6.26 — `INSCRICAO_VALIDAR` escreve `rating_inicial` na tabela GLOBAL, mesmo em
  circuito de pontos.** Achado da Experiência do Admin em 27/09/2026. O guard do
  Sistema B no `writeAtleta` apaga `rating`, `rating_pico` e `rating_historico` da
  escrita de identidade — **mas não `rating_inicial`**, que também não está nas
  colunas sazonais. Então aprovar um atleta **federado** num circuito de **pontos**
  sobrescreve o `atletas.rating_inicial` dele, que é global e compartilhado com o BH.
  Alcance real, para não superdimensionar: `rating_inicial` não entra em conta de
  competição nenhuma — aparece no perfil e na exportação de dados do atleta. E o
  gatilho é estreito (circuito B + federado + entrando pela inscrição, não pelo
  `PARTICIPAR`). Mas é escrita de identidade cruzando circuito, que é exatamente o
  que a regra 2 do `CLAUDE.md` existe para impedir. Conserto: um
  `delete identidade.rating_inicial` junto dos outros três.
  **No mesmo lugar, e da mesma família:** num circuito de pontos, o painel do admin
  exibe e **ordena por** rating, e o gate "Rating obrigatório para federado" obriga o
  admin a digitar um número que o circuito nunca lê.

- **0.6.22 — Decisão tomada em 27/09/2026: o 2º circuito será de PONTOS, e será um
  circuito NOVO.** Não é o BH mudando de sistema.
  A pergunta do Juliano foi se o BH poderia virar pontos na próxima temporada. Não
  pode, hoje, e por dois motivos que valem ficar escritos:
  1. **O sistema do BH está cravado no motor**: `getSistema` faz
     `if (circuitoId === bh) return "A"` e nem lê a coluna `circuitos.sistema`.
  2. **Não existe ação para trocar o sistema** de circuito nenhum — ele é definido
     só no `CRIAR_CIRCUITO`.
  **E mudar a coluna na mão seria o pior cenário:** o app lê a coluna
  (`setSistemaAtivo`) e passaria a mostrar pontos — selo, desempates do ranking,
  regulamento `vB-01` — enquanto o motor continuaria calculando **rating**. Tela e
  motor discordando.
  O que o caminho 2 (o BH virar pontos) exigiria, se um dia for a decisão: ação
  nova para trocar o sistema, só entre temporadas e com confirmação-por-nome;
  tirar a linha cravada; um regulamento (o `vB-01` não descreve o BH — sem torneio
  de encerramento, entrada diferente) e re-aceite dos 14; e duas decisões de dado:
  **`saldo_temp` muda de significado** (no A acumula variação de rating; no B são
  pontos, 2/1) e **o rating congela** (no B o motor nunca escreve rating), com o
  histórico de posições das temporadas antigas calculado por outro critério. O
  pareamento também muda: rating por proximidade no A, sorteio ou grupos no B.

- **0.6.17 — O escopo por recurso do comprovante de W.O. é derrotável.** ⛔ *bloqueia
  nomear o primeiro organizador* — achado do Guardião de Segurança em 27/09/2026,
  na revisão do 0.6.4.
  O `comprovante-url` confere que o caminho pedido consta de um W.O. do circuito do
  organizador. Só que `comprovante_url` **é gravável por quem chama**: o
  `athlete-action`, no `SOLICITAR_WO`, copia o valor cru do payload, e esse caso
  **não exige token de sessão** (é a metade habilitante, já registrada no 0.7.1).
  Então o organizador planta um W.O. no circuito dele apontando para o caminho de
  **outro** circuito, e a conferência casa com a linha que ele mesmo plantou — e ele
  baixa a foto/print do W.O. alheio. As três peças, com as linhas: o `.eq`
  auto-referente em `comprovante-url` (busca por `comprovante_url`), o
  `comprovante_url: p.comprovanteUrl || null` do `athlete-action`, e o
  `SOLICITAR_WO` que só exige que o `athleteId` participe do `matchId`.
  **Inalcançável hoje:** `circuito_organizadores` = 0 linhas e **nenhum** dos 5 W.O.
  do banco tem comprovante. Passa a existir por um ato deliberado — nomear o
  primeiro organizador.
  **Conserto desenhado, e cabe inteiro dentro do `comprovante-url`** (não toca o
  caminho do atleta): validar no ramo do organizador o formato que o app gera —
  `wo-<matchId>-<timestamp>.jpg`, e os ids de partida em produção são
  `[A-Za-z0-9_]+`, sem hífen, então a extração é sem ambiguidade —, tirar o
  `matchId` do caminho e exigir que **a partida** seja deste circuito. É o mesmo
  escopo-por-partida que o `admin-action` já faz no `ORG_MATCH_FIELD`, e é prova que
  o atacante não controla. Não há comprovante legado para acomodar.
  **Asserção que precisa nascer com ele** (hoje ficaria vermelha): plantar em
  `solicitacoes_wo` uma linha do circuito do organizador apontando para o caminho de
  outro circuito, e exigir **403 com zero assinaturas**. Com teste de mutação.
  Amarrado ao **0.6.7** (base jurídica) e ao **0.7.1** (`athlete-action` sem token).

- **0.6.18 — ✅ RESOLVIDO em 29/09/2026 (no fonte), antes de existir o 2º circuito.**
  *`writeAtleta` responde "sucesso" quando a única escrita falhou.*
  O `mirrorSazonal` passou a saber se é **espelho** ou **escrita única**, e quem
  decide é o **fato** (algo foi gravado em `atletas`?), não uma lista de ações — que
  envelheceria na primeira ação nova. No BH nada muda: lá o espelho continua
  best-effort, porque lá ele é mesmo espelho.
  **5 asserções rodando o motor** com o banco recusando a gravação, mais o caminho
  feliz (senão eu teria "consertado" fechando tudo) e a guarda de que o conserto
  não vazou para o BH. **3 mutações, 3 vermelhas** — inclusive a que faz o erro
  subir SEMPRE, que quebraria o BH.
  *Descrição original, mantida como registro:*
  Achado do Guardião de Confiabilidade em 27/09/2026. Em circuito **não-BH**,
  `status` e `pendente_circuito` são colunas sazonais, então `identidade` sai vazio
  e a única escrita é o `mirrorSazonal` — que é *best-effort* e **engole o erro**
  (só registra no console e segue). A ação responde `sucesso: true` e o atleta
  continua como estava. A decisão de best-effort vem da Fase 4B e tem justificativa
  no BH ("nunca quebrar a operação do BH"); **em circuito não-BH o espelho não é
  espelho, é o registro principal**, e ali o best-effort está errado.
  Vale para `ARQUIVAR_ATLETA`, `DESARQUIVAR_ATLETA`, `INCLUIR_NO_CIRCUITO`,
  `RECUSAR_CIRCUITO` e `DEFINIR_DESCONTO_ATLETA` — é classe, não caso.
  **Inalcançável hoje:** existe 1 circuito (o BH), e no ramo do BH o `writeAtleta`
  **lança** o erro de verdade. A tela também se autocorrige, porque roda
  `loadFromSupabase()` depois da ação — o admin vê "sucesso" e o atleta como antes:
  confuso, mas sem perda nem corrupção de dado.
  **Conserto:** `mirrorSazonal` propagar o erro quando `identidade` estiver vazio.
  Mexe no `writeAtleta`, usado por quase toda ação que escreve atleta → exige as
  **8 duplas completas**. Nenhuma asserção pega hoje: o upsert do banco falso nunca
  falha, então o conserto precisa nascer com `banco.recusar(...)`.

- **0.6.19 — ✅ RESOLVIDO em 29/09/2026 (no fonte).** *Número de capítulo errado em
  toda tela de circuito não-BH.* O descompasso, medido: **"Como Participar"** é o
  Cap. 11 no BH e o **Cap. 10** no regulamento de pontos; **"Estrutura das Rodadas"**
  é 13 e **12**. As telas citavam a numeração do BH, fixa.
  **Conserto: nomear o capítulo, não numerá-lo** — o número muda por versão, o nome
  não. É o mesmo caminho que já tinha sido usado dentro do regulamento.
  *Descrição original, mantida como registro:*
  Achado do Guardião do Regulamento em 27/09/2026. O `RegulamentoView` **renumera**
  os capítulos por versão (o `vA-nc-01` tira o capítulo do torneio e reindexa; o
  `vB-01` tem lista própria de 13), mas as telas de admin citam a numeração do BH,
  fixa. É off-by-one **sistemático**, não avulso:

  | regra | BH (v03-12/v03-13) | `vA-nc-01` e `vB-01` | o app cita |
  |---|---|---|---|
  | Como Participar (último terço, teto, fila) | Cap. 11 | **Cap. 10** | Cap. 11 |
  | Valor da Temporada | Cap. 12 | Cap. 11 | — |
  | Estrutura das Rodadas (mínimo 8, nº de rodadas) | Cap. 13 | **Cap. 12** | Cap. 13 |

  **Não é urgente porque nenhum atleta vê número errado** — o texto que ele aceita
  é internamente coerente; os números errados só aparecem em tela de admin, e
  apontam para regras que são verdadeiras nas três famílias. É ponteiro errado para
  regra certa.
  **O que vale promover ao topo deste item**, porque não é typo: o `IniciarEtapaPanel`
  diz *"os confrontos serão gerados por **proximidade de rating** … (Cap. 03)"*. O
  **número está certo** (Cap. 03 é Sistema de Pareamento nas duas famílias) e a
  **afirmação está errada**: em circuito Sistema B o pareamento é por sorteio ou
  grupos, nunca por rating. É declaração falsa sobre o que o motor vai fazer, no
  primeiro botão que um organizador novo aperta.

- **0.6.20 — `autenticarOrganizador` virou cópia em dois lugares.**
  Achado do Guardião Jurídico em 27/09/2026, ao revisar o 0.6.4. O `comprovante-url`
  recebeu uma cópia fiel de `autenticarOrganizador` + `_verifyPin` do
  `admin-action`. **O risco não é elegância:** as duas cópias implementam a trava de
  5 tentativas e o bloqueio de 15 minutos. Um conserto nessa trava numa não chega na
  outra, e o sintoma seria silencioso — a função "esquecida" continuaria aceitando
  tentativas. Cópia fiel hoje, conferida linha a linha; o risco é o tempo.
  Fica junto do **0.7.1**, que é da mesma família (código de autenticação).
  As duas também leem a tabela `atletas` inteira, **sem limite**, para achar um
  atleta por telefone — o hash de PIN de todo mundo em memória a cada tentativa. E
  o 429 do bloqueio é um oráculo de "este telefone está cadastrado", que também
  permite travar o PIN de qualquer atleta por 15 minutos. Pré-existente; agora em
  dois endpoints.

- **0.6.16 — ✅ RESOLVIDO em 29/09/2026 (no fonte).** *O atleta em backlog não sabe
  que está em backlog.* Quem está aprovado aguardando vaga sai do ranking, então a
  POSIÇÃO virava "—" enquanto pontos e rating continuavam na tela — com cara de
  **defeito**, não de decisão, e sem uma linha explicando em lugar nenhum.
  Agora a tela dele abre com uma caixa: *"Sua inscrição foi aprovada — você está na
  fila de espera"*, dizendo que entra assim que abrir vaga, que até lá não aparece
  no ranking, e — o que faltava — que **não é erro do app**.
  **O que ela deliberadamente NÃO faz:** prometer posição na fila ou data. A ordem é
  por inscrição, mas `INCLUIR_NO_CIRCUITO` recebe um id e o regulamento diz que a
  entrada é "mediante aprovação do administrador". Número na tela criaria expectativa
  que o app pode quebrar **legitimamente** — seria trocar um silêncio por uma promessa
  falsa. *(A frase é o item; o número, se um dia, vem depois dela — Guardião da
  Experiência do Atleta.)*
  **E a mensagem de WhatsApp prometia mais que o regulamento:** dizia *"Você entra na
  próxima etapa/temporada"*, no afirmativo e sem condição, enquanto o texto que ele
  aceitou diz *"entra quando abrir vaga: aprovação não é o mesmo que vaga garantida"*.
  As duas frases ganharam o *"assim que houver vaga"*.
  **11 asserções, 3 mutações, 3 vermelhas.**
  **Continua aberto:** não há aviso quando ele **entra**. Precisaria de um marcador
  de "entrou em" no banco, que não existe — e derivar isso de heurística seria
  frágil. Fica para quando houver a coluna.
  *Descrição original, mantida como registro:*
  Achado de 27/09/2026. Quem está `ativo` + `pendente_circuito` (aprovado
  aguardando vaga — o estado em que o desarquivado cai, e em que a inscrição
  aprovada já caía antes desta fatia) vê a POSIÇÃO virar "—" no card, sem o selo
  de classificação, **mas com pontos e rating ainda na tela**. Fica com cara de
  defeito, não de decisão, e não existe uma linha explicando. Não há categoria de
  mensagem para o evento. Pré-existente, não criado pela 0.6.3 — mas a 0.6.3 cria
  um caminho novo para esse estado. O projeto já decidiu duas vezes contra si
  mesmo nesse ponto ("a garantia que tranquiliza estava SÓ no WhatsApp").

### Trava o atleta

- **0.6.6 — ⚠️ RESOLVIDO NA METADE que não depende de organizador (29/09/2026).**
  *Com a cobrança ligada, o atleta pago fica fora do pareamento.*
  **A metade universal, feita:** o pareamento é **fotografado** no início da rodada, e
  quem não estava com pagamento confirmado naquele instante **perde a rodada inteira**
  — pagar depois não traz de volta. Ninguém era avisado disso, nem o admin nem o
  atleta. Agora o painel avisa **antes do clique**, com os **nomes**: *"N atleta(s) sem
  pagamento confirmado ficam de fora desta rodada… Quem pagar depois entra só na
  rodada seguinte."*
  **E dois avisos vizinhos estavam mentindo junto:** a paridade (*"número ímpar: um
  atleta terá folga"*) e o mínimo de 8 contavam os **ativos**, não quem **vai jogar**.
  Com a cobrança ligada e 3 inadimplentes, a tela dizia "12, número par" enquanto o
  motor parearia 9. Os dois passaram a contar quem vai jogar.
  **7 asserções, 3 mutações, 3 vermelhas.**
  **A metade que continua aberta, e é só com organizador:** quando o portão financeiro
  está fechado, **só o super-admin confirma pagamento** — então o organizador vê o
  botão dizer *"registre o pagamento antes de incluir"*, que é justamente o que ele não
  pode fazer. Isso é do bloco "trava o organizador", e não morde enquanto o circuito
  for operado pelo dono da plataforma. *(Atleta)*

### Trava juridicamente

- **0.6.7 — Não há base formal para um terceiro tratar esses dados.**
  `TERMOS_ORGANIZADOR.md` é minuta declarada, com prazos em branco, **sem
  revisão de advogado**; `NOMEAR_ORGANIZADOR` grava três campos e **nenhum
  aceite** (o atleta tem aceite versionado com data — o organizador não tem
  nada); e o acervo dá **três respostas diferentes** sobre quem é o controlador.
  Isso precisa de advogado, não de código. *(Jurídico)*

  **A fatia de 27/09/2026 AUMENTOU a superfície que este item não cobre**, e é
  preciso dizer com letra: o organizador passou a poder ler o **telefone** dos
  atletas do circuito dele e a abrir o **comprovante de W.O.** (foto do local,
  print de conversa entre dois atletas — dado pessoal de quem nem pediu nada).
  Inerte hoje, porque não existe organizador. Mas some-se que o organizador é
  obrigatoriamente **um atleta ativo do mesmo circuito** (`NOMEAR_ORGANIZADOR`
  recusa quem não está ativo): quem abre a prova que decide pontuação é um
  competidor do mesmo ranking. Três coisas concretas que o Guardião Jurídico
  levantou e que são **decisão do Juliano**:
  1. A tela que colhe o consentimento diz *"seus dados não são vendidos nem
     compartilhados com terceiros"*, sem ressalva, e é o **único** texto que o
     atleta vê — a `docs/POLITICA_PRIVACIDADE.md` (que prevê o compartilhamento
     com o organizador) **não está linkada em lugar nenhum do app**. No dia em que
     existir um organizador, essa frase fica falsa. Corrigi-la mexe no texto do
     aceite, então provavelmente pede versão nova e re-aceite.
  2. A política não lista o **comprovante de W.O.** entre os dados tratados.
  3. `NOMEAR_ORGANIZADOR` grava três campos e **nenhum aceite versionado** — o
     atleta tem aceite com data e versão; o organizador, que vai tratar o dado de
     dezenas, não tem nada. Recomendação do guardião: a ação **recusar** enquanto
     não gravar, para o portão ser o servidor e não a memória de alguém.
  E o modal "Não vou conseguir jogar" diz que *"o **admin** vai analisar"* — o
  atleta precisa saber, **antes de anexar a foto**, que quem vai abrir é o
  organizador.

### Fresta no portão do dinheiro

- **0.6.8 — Duas ações escapam do portão.** `DEFINIR_CONFIG_CIRCUITO` permite
  reescrever a **chave PIX** — o destino do dinheiro do atleta — e
  `DEFINIR_DESCONTO_ATLETA` grava `desconto_pct` e `isento`. As duas passam com
  o financeiro bloqueado. Hoje a tela não oferece o campo do PIX, mas o portão é
  o servidor, não a tela. *(Segurança)*

### Pequenos, e baratos

- **0.6.9 —** `veFinanceiro` é uma foto do login guardada na sessão: ligar o
  portão não tem efeito até o organizador sair e entrar de novo.
- **0.6.10 —** A aba de pagamentos some sem explicação. O texto que explica
  existe só na tela do super-admin. Para um cliente pagante, aba ausente sem
  aviso lê como defeito.
- **0.6.11 —** `LIBERAR_NAO_RENOVANTES` é despachado pelo app e **não existe no
  servidor** — cai em "Ação desconhecida". Pré-existente. **CONTINUA ABERTO.**
  Foi implementado e depois **retirado** em 27/09/2026, antes de subir, porque a
  revisão desenterrou que a regra do prazo está invertida (item 0.6.15) e que a
  tela e o motor não concordam. Implementar antes de decidir a regra seria
  carimbar a regra errada em cima de vaga vendida — e no BH, com `writeAtleta`
  escrevendo na tabela global, **12 de 12 atletas ativos** estavam no alvo do
  filtro, num clique, sem desfazer. O que precisa vir junto quando voltar:
  (a) ~~a decisão do 0.6.15~~ — **RESOLVIDA em 28/09/2026**: a janela vai de
  `início−7` até o início, e `prazoPassou` passou a significar "a janela fechou";
  (b) gate do BH ou asserção provando o caminho do BH;
  (c) confirmação-com-nome na tela (é escrita destrutiva em massa);
  (d) o retorno dizendo quantas vagas saíram, e quantas falharam — o laço não tem
  transação; (e) gate na tela igual ao do motor: a condição de habilitar é
  `prazoPassou` **E** `state.proximaAberta`, porque o painel também renderiza com
  `phase === "inscricoes"` e `proximaAberta === false`, estado em que o motor recusa
  com 409 e o botão acenderia à toa *(precisado pelo Guardião do Regulamento e pelo
  de Admin, 28/09)*; (f) um único cálculo de prazo, num único fuso — e a
  recomendação concreta, que é melhor que "usar hora local no motor": **a regra tem
  granularidade de DIA, não de instante.** O Cap. 13 fala de um prazo que é uma
  **data**. Então o motor deve **comparar datas, não instantes** — derivar `hoje` no
  fuso do circuito e comparar `AAAA-MM-DD` com `proxima_data_inicio` como string.
  Isso elimina a costura de 3h **por construção**, em vez de tentar alinhar dois
  relógios que nunca vão bater. *(Guardião do Regulamento, 28/09/2026.)*
  **(g) — novo, 28/09:** a janela do **lembrete** deveria ser **7 dias, não 3**, para
  o primeiro aviso coincidir com a **abertura** da prioridade e não com a véspera de
  perdê-la — e porque o que garante a vaga é o admin registrar o pagamento, um passo
  que não depende do atleta. Três dias atravessando um fim de semana é apertado.
  *(Experiência do Atleta.)*
  **(h) — novo, 28/09:** decidir se este card deve aparecer quando **não** há próxima
  temporada aberta. Ele renderiza em dois modos, e no modo `phase === "inscricoes" &&
  !proximaAberta` ele calcula a janela sobre a temporada **corrente** (cuja renovação
  já passou) enquanto as duas mensagens devolvem `[]` — ninguém está sendo avisado de
  nada. A leitura do Guardião de Admin, que eu subscrevo: o card só faz sentido com
  `proximaAberta`. *(Experiência do Admin.)*
  **E continua aberto, do 0.6.16:** não há aviso nenhum quando o atleta **perde** a
  vaga. Hoje o único texto que menciona a consequência é o lembrete — enviado
  **antes** do fato. Depois do fato, silêncio. Quando o 0.6.11 voltar, esse par
  precisa nascer junto.
- **0.6.12 —** Ovo e galinha: `NOMEAR_ORGANIZADOR` exige um atleta ativo, e
  circuito novo nasce vazio. A ordem obrigatória (abrir inscrições → o futuro
  organizador se inscreve → aprovar → nomear) não está escrita em lugar nenhum.
- **0.6.13 — ✅ RESOLVIDO em 27/09/2026 *(no ar: `admin-action` v62, `comprovante-url` v3)*.** `LER_COBRANCA_PLATAFORMA` recusa o BH
  com 400, como a irmã que escreve. Inerte na tela (o card já é escondido para o
  BH): é defesa em profundidade. 2 asserções.
- **0.6.14 — ✅ RESOLVIDO em 27/09/2026 *(no ar: `admin-action` v62, `comprovante-url` v3)*.** `CobrancaPlataformaCard` desempacotava
  a resposta duas vezes e mostrava tudo em branco mesmo com configuração salva.
  **Sem asserção** — é front, e nenhum teste executa `src/App.jsx`.
  Consertar isto **acendeu** três coisas que ficavam escondidas atrás dos campos
  vazios, e as três foram corrigidas na mesma fatia: o card guardava a
  configuração do circuito ANTERIOR ao trocar de circuito (e "Salvar" gravaria no
  novo) — resolvido com `key={circuitoSelId}`; os valores reabriam com ponto
  decimal ("49.9") num campo de real; e o negativo saía "R$ -50,00" em vez de
  "-R$ 50,00".

## Onda 0.7 — O que a revisão da 0.6.1 desenterrou (08/09/2026)

Nada disto foi criado pela 0.6.1. Apareceu porque seis duplas de guardiões foram
olhar o fluxo de erro de ponta a ponta, e **está tudo em produção hoje**. A
0.6.1 subiu sem esperar por estes itens — decisão do Juliano em 08/09, caminho
"subir o conserto e separar o resto": segurá-la não consertava nenhum deles.

### Autenticação — o mais sério

- **0.7.1 — O `athlete-action` não autentica ninguém.** Não há token de sessão
  nem PIN: o `athleteId` vem do corpo da requisição, e a chave que o app manda
  está no pacote que todo visitante baixa. Vale para **todas** as ações do
  atleta — `ENVIAR_PLACAR`, `SOLICITAR_WO`, `RENOVAR`, `ATUALIZAR_PERFIL` —, não
  só a exclusão. Onde dói mais: qualquer pessoa pode marcar **qualquer** atleta
  como tendo pedido exclusão de dados, e o admin não tem como distinguir pedido
  legítimo de forjado antes de executar uma anonimização **irreversível**.
  Vetores: assédio (marcar um rival) e indução do controlador ao erro.
  A peça já existe — o `login-atleta` emite token de sessão e o `circuito-dados`
  já sabe consumi-lo (`body.sessionToken`); o `athlete-action` é que não exige.
  *(Guardião Jurídico, confirmado pelo supervisor.)*

### Exclusão de dados (LGPD)

- **0.7.2 — A anonimização não toca `atleta_documento`.** Sobrevivem à exclusão:
  `cpf_hash`, `data_nascimento`, `responsavel_nome`, `responsavel_cpf_hash` e
  `cpf_consent_ip` — inclusive dado de **menor** e de **terceiro** (o responsável,
  que não é quem pediu). A `POLITICA_PRIVACIDADE.md` §7 prometia que o hash de
  CPF era purgado; **o texto foi corrigido em 08/09** para descrever o que o
  sistema faz. Falta decidir o código.
  **Decisão pendente do Juliano** (o jurídico separou o que é e o que não é opção):
  - *Não é opção* — `responsavel_nome`, `responsavel_cpf_hash`, `data_nascimento`
    e `cpf_consent_ip` devem ser apagados em qualquer cenário.
  - *É opção* — o `cpf_hash`: apagar (libera recadastro e derruba a dedup
    nacional), reter por prazo declarado (ex.: 2 anos, alinhado ao consentimento),
    ou reter enquanto a plataforma existir (o mais frágil frente ao art. 6º, III).
- **0.7.3 — Segundo pedido de exclusão reinicia o prazo legal.**
  `athlete-action` grava `exclusao_solicitada_em` incondicionalmente, então um
  clique novo apaga a data do primeiro e empurra o vencimento do art. 18 §3º
  para frente. Correção: só gravar se estiver nulo.
- **0.7.4 — Sucesso silencioso com zero linhas.** O update tem
  `.neq("status","arquivado")` e ninguém confere quantas linhas mudaram: pode
  responder `sucesso: true` sem ter gravado nada. Mesma família do defeito que a
  0.6.1 consertou, um degrau abaixo.
- **0.7.5 — O porteiro não devolve `exclusao_solicitada_em`.** Em circuito
  privado não-BH, `circuito-dados` e `porteiroRankingToCa` não carregam o campo,
  então o recibo do pedido não tem de onde vir. Contornado no front pela 0.6.1
  (um sinalizador que só liga com confirmação do servidor); a correção de raiz é
  o porteiro passar a devolver o campo.

  > **Verificado e DESCARTADO em 08/09:** a suspeita de que o botão "Finalizar
  > exclusão" nunca funcionara (o `verify_jwt` da `anonimizar-atleta` está ligado
  > e o app manda chave publicável, não JWT). Teste sem escrita — POST com corpo
  > vazio — devolveu **HTTP 400 "pin e id são obrigatórios"**: o portão deixa
  > passar e a função roda. Os zero POSTs em 24h eram ausência de pedidos, não
  > recusa. Fica o registro para não se reinvestigar isso.

### Mensagem de erro na tela — as quatro portas

A 0.6.1 fechou a porta nova. Três continuam abertas, e a correção certa das
quatro é **um saneador compartilhado**, não quatro remendos.

- **0.7.6 — `DbBar` mostra o corpo inteiro do PostgREST, com `details` e `hint`,
  para todo mundo — inclusive o visitante.** É estruturalmente a pior das quatro
  (`details` é justamente o campo que carrega o valor que violou a regra) e já
  está no ar. **Fazer primeiro.**
- **0.7.7 — Login do atleta** (`setErr(e.message)`) e **troca de foto**
  (`Erro: ${errMsg}`, ecoando o corpo do Storage) mostram texto cru ao atleta.
- **0.7.8 — `erroCod` estável no `athlete-action`.** Hoje o app casa mensagens
  por texto (lista branca em `MSGS_ATLETA`). Funciona e está travado por
  asserção, mas o certo é o motor devolver um código estável ao lado da frase.
  Quando entrar, a asserção de paridade é aposentada.
- **0.7.9 — `resetar-pin-atleta` sem catch-all:** o `throw` vira 500 do Deno sem
  cabeçalho CORS, o navegador corta e o erro chega sem status nem corpo.
- **0.7.10 — Dívidas das asserções novas:** escopar a asserção de escopo ao corpo
  do `syncToSupabase` (hoje varre o `App.jsx` inteiro, então uma chamada nova a
  uma função já existente passa verde).

### Tela

- **0.7.11 — `NovaTemporadaPanel` não filtra por `modoOrg`.** O painel de virada
  de temporada aparece para o organizador, que sempre levará 403 (o motor é
  fail-closed, `NOVA_TEMPORADA` não está em `ACOES_ORG`). Não é falha de
  segurança; é botão que nunca funciona, com um aviso de "não pode ser desfeita"
  para uma ação que não é dele. Desde a 0.6.1 ele ao menos **vê** o 403.
- **0.7.12 — O padrão otimista é sistêmico.** Todo o admin muda a tela antes de o
  servidor confirmar (`NOVA_TEMPORADA`, `AVANCAR_RODADA`, `PROCESSAR_RODADA`,
  `APLICAR_WO`, `ARQUIVAR_ATLETA`). A 0.6.1 fez a reversão acontecer e ficar
  visível; o padrão em si continua.
- **0.7.13 — Dívida de marca:** `#c25a45` é uma 5ª cor, fora da paleta de 4 do
  manual, usada ~37 vezes. Ou o manual ganha seção de "cor semântica de sistema",
  ou o app migra. Decisão do Juliano, via curador.

## Onda 0.8 — O que a correção de nomes desenterrou (10/09/2026)

O Juliano reportou que a tela de inscrição oferecia "Clube do Tênis de Mesa BH"
em vez do circuito. A causa era o nome gravado, não o código — mas a revisão
achou que o mesmo circuito tinha **cinco nomes diferentes** pelo app, e destravou
uma pilha de coisas cravadas em texto que deviam vir do dado.

Decisões dele, para o registro: **o app é "Clube do Tênis de Mesa"**, sem "BH";
**o circuito é "Circuito BH"**, sem número (o número é da temporada, e cravá-lo
faria o nome envelhecer sozinho na virada).

### Precisam de decisão dele

- **0.8.1 — ✅ RESOLVIDO em 10/09/2026.** Havia dois pares de índice+log do
  curador (`claude/` e `docs/`), divergidos: o de `claude/` congelado desde 05/09,
  o de `docs/` escrito até 07/09. Decisão do Juliano: **`docs/` é o registro
  único**. A pasta `claude/` foi removida (histórico no git), a entrada de 08/09
  que só existia lá foi trazida, e o mandato do curador passou a apontar para o
  lugar certo — senão ele voltaria a escrever numa pasta que não existe.
- **0.8.2 — ✅ RESOLVIDO em 10/09/2026.** O nome da marca aparecia com "de Mesa"
  em terracota itálico na tela de entrada — tratamento que o manual reserva ao
  slogan, e que ficava duas linhas acima do slogan de verdade, os dois brigando
  pelo mesmo destaque. O nome ficou inteiro em off-white. *(Designer)*

### Texto cravado que devia vir do dado

- **0.8.3 — "masculino adulto (18+)" está cravado em três lugares**, incluindo o
  regulamento que o atleta assina (Cap. 02 e Cap. 11) e o mini-resumo do passo 3.
  É fato do BH, não regra da plataforma, e `circuitos` não tem coluna de
  categoria — então é trabalho de banco, não de texto. Três `// TODO` deixados no
  código em 10/09 para não repetir o esquecimento que causou esta onda.
- **0.8.4 — "Temporada 1" cravada** no mini-resumo do passo 3 e no Cap. 02 do
  regulamento. Envelhece sozinha na virada.
- **0.8.5 — ✅ RESOLVIDO em 10/09/2026** (era: `RegulamentoView` não ramifica por
  `regulamento_versao`). A coluna
  existe e está preenchida (`v03-12` no BH), mas o componente escolhe o texto só
  por sistema (A/B). Consequência: um 2º circuito de rating herdaria o
  regulamento do BH, **com o capítulo do torneio presencial**, que não é dele —
  o correto seria `vA-nc-01`. **Bloqueia vender um 2º circuito Sistema A.**
  *(Curador)*
- **0.8.6 — Fallback cravado no `SeletorCircuito`:** `"Circuito BH"` em texto,
  usado quando o circuito atual não é encontrado. Inofensivo hoje (é o valor
  real), fica velho se o BH for renomeado de novo. *(Confiabilidade)*

### Instagram — tem dono agora, e tem data

Complementa a Onda 0.2, que dizia "o Instagram não tem dono". Verificado em
10/09: **está vivo e publicando** (53 peças, a última no próprio dia 10/09).

- **0.8.7 — O token vence em 29/10/2026** e nada avisa quando se aproxima. Se
  vencer sem troca, as publicações param em silêncio.
- **0.8.8 — A anotação em `instagram_config` está desatualizada e engana.** Diz,
  desde 30/08: "Acesso do app revogado pela conta; aguardando novo token. Religar
  ativo=true depois de gravar o token novo e testar." Mas `ativo` já está ligado
  e as publicações saem normalmente. A rotação terminou e o bilhete ficou.
- Verificado e **descartado**: as 53 publicações não citam "Temporada BH" nem
  "BH" — o rename do circuito não desencosta nada do Instagram.

### Campo em edição × recarga

- **0.8.9 — Campo do admin perde o que está sendo digitado se outro admin salvar.**
  O `nomeEdit` ganhou resync em 10/09 (era ele que desfazia o rename sozinho), e
  isso troca um defeito por um risco menor: com dois admins logados — possível
  desde a v58 — o texto não salvo de um é descartado quando o outro grava.
  `nomeNova` em `AbrirProximaPanel` não tem resync nenhum, e é o defeito antigo.
  Só vira uso real quando houver organizador. *(Confiabilidade)*

## Onda 0.9 — Dívidas do contador de mensagens (10/09/2026)

Saíram do conserto do contador (ver `CHANGELOG.md`, 10/09). Nenhuma bloqueia nada
hoje; todas são do mesmo padrão — **estado carregado sob demanda sendo lido por
quem não checa se já chegou**.

- **0.9.1 — A corrida do `msgsCircRef`.** `msgsCircRef.current = CIRCUITO_ATIVO`
  lê a variável global no momento em que a RESPOSTA chega, não no início da
  chamada. Se o super-admin trocar de circuito com um `LISTAR_MENSAGENS` em voo,
  a resposta tardia é carimbada para o circuito errado. Pré-existente, só
  super-admin multi-circuito, autocorrige na busca seguinte. Correção: capturar
  `const circAlvo = CIRCUITO_ATIVO` antes do `await` e só aplicar se ainda bater —
  o mesmo espírito do `loadGenRef` que o arquivo já usa noutro fluxo.
  *(Confiabilidade)*
- **0.9.2 — Card em "···" a sessão inteira.** Quem entra por biometria e nunca
  visita Inscrições, Mensagens ou W.O. fica sem o número no painel até a primeira
  ação. É o preço de não abrir modal de PIN numa leitura de fundo, e é o lado
  certo do erro — mas um "toque para carregar" no card resolveria.
  *(Confiabilidade)*
- **0.9.3 — Chamada dupla de `LISTAR_MENSAGENS`** quando o admin clica em "Msgs"
  logo após entrar: o guard do ref só é setado no sucesso. Leitura idempotente,
  desperdício de uma chamada. *(Admin)*
- **0.9.4 — Rótulo do botão de disparo fora do padrão local.** "carregando o
  histórico…" não tem emoji nem maiúscula, ao contrário dos outros botões da
  tela. Estética. *(Admin)*
- **0.9.5 — `resultado_comunicado` é por JOGO, mas são DUAS mensagens.** Gatilho:
  quando alguém reclamar que um dos dois atletas não recebeu o resultado.
  Cada jogo validado gera uma mensagem por atleta, e o filtro que esconde o que
  já foi enviado é `m.validated && !m.resultadoComunicado` — um campo só, do jogo
  inteiro. Enviar a do **primeiro** atleta marca o jogo, e a do segundo some da
  lista de pendentes.

  **Por que não morde hoje:** a fila é congelada no clique (`setFilaCongelada`),
  então dentro de um disparo normal as duas mensagens já estão na fila e são
  percorridas. Conferido no banco em 14/09/2026: todos os jogos com mensagem de
  resultado têm exatamente **duas**, nunca uma. Morde se o disparo for
  interrompido entre os dois atletas (fechar a aba, perder conexão, sair do
  WhatsApp e não voltar) — aí o segundo atleta nunca mais aparece como pendente.

  **Correção:** o "já enviei" do resultado tem de ser por atleta, não por jogo —
  o log em `mensagens_enviadas` já grava `atleta_id` + `match_id`, que é
  exatamente o par necessário. O campo `resultado_comunicado` continuaria útil
  como marca persistente do jogo (é o que impede o resultado antigo de voltar a
  pendente a cada par mensal de rodadas), mas o filtro da lista deveria consultar
  o log por atleta.

  **Contexto:** achado em 14/09/2026 ao consertar o defeito irmão — o
  `if (atual.matchId)` que deixava um **lembrete** marcar o resultado como
  comunicado (reportado pelo Juliano: Fabio x Juliano, rodada 5, mensagem de
  resultado nunca apareceu). Aquele foi corrigido e travado com asserção; este
  é o resíduo do mesmo mecanismo, e ficou registrado em vez de corrigido junto
  para não misturar dois defeitos num conserto só.

## Onda 0.10 — Antes de abrir o 2º circuito ⛔ (10/09/2026)

Saiu da revisão da 0.8.5 pelas 8 duplas. **Nada aqui morde hoje** — existe um
circuito, o BH, e ele está provado intocado. Tudo aqui tem **gatilho**, não data:
o dia em que nascer o segundo circuito, ou em que for nomeado o primeiro
organizador. Registrado com gatilho a pedido do Guardião Jurídico: *"se virar
backlog sem gatilho, o defeito volta a ser descoberto no pior momento — com
atleta inscrito."*

### Gatilho: antes de criar o 1º circuito Sistema A que não seja o BH

- **0.10.1 — ✅ FEITO (13/09/2026). O fallback da versão do regulamento não é fail-closed.** Se a
  leitura de `circuitos.regulamento_versao` falhar, o app cai em `v03-12` — e
  mostraria ao atleta de um circuito novo o regulamento do BH, **com torneio e
  com a taxa**, enquanto o servidor carimba `vA-nc-01`. O recibo ficaria
  provadamente falso. Consentimento é a última coisa que pode ser fail-open.
  *Achado independentemente pelo Guardião Jurídico E pelo de Segurança — os dois
  chegaram nele por caminhos diferentes, o que é sinal de que é real.*
- **0.10.2 — ✅ FEITO (13/09/2026), por outro caminho. O "80%" está cravado em três textos que o atleta aceita**
  (`src/App.jsx` ~2200 no portão do aceite, ~2675, ~2697), e
  `percentual_entrada_meio` é configurável por circuito. Organizador que puser
  50% terá atletas com aceite prometendo 80%. **Mesma classe do teto** — e o
  Jurídico recomendou o mesmo remédio que funcionou lá: em vez de o texto seguir
  a configuração, **a configuração passar a caber dentro do que o atleta
  aceitou**.

  **Como foi resolvido:** não fazendo a configuração caber no texto, e sim
  **abolindo a regra**. Decisão do Juliano, 12/09/2026: o atleta paga o mesmo
  valor entrando em qualquer etapa; desconto vira ato do organizador, por atleta.
  Circuito novo nasce com `percentual_entrada_meio: 100`, a virada o devolve a
  100, e o valor-padrão do motor deixou de ser 80. Para o **BH**, que tinha o 80%
  prometido no v03-12 já aceito, criou-se a **v03-13** e uma **trava**: a virada
  do BH é recusada (409) enquanto ele declarar uma versão que promete o desconto.
  Ver 0.10.15 para o que falta (carimbo + aviso).
- **0.10.3 — ⚠️ RESOLVIDO PARA O `vB-01`; o `vA-nc-01` fica para quando houver
  circuito de rating novo (29/09/2026).** *Um documento que o atleta aceita
  juridicamente morando só dentro de um JSX.*
  **Ao ir consertar, descobri que era pior do que o item dizia:** o item falava do
  `vA-nc-01`, mas o **`vB-01` também não tinha documento** — e é o do circuito que o
  Juliano vai criar. O único arquivo do Sistema B era uma **nota de projeto**
  ("RASCUNHO v2"), e ela **contradizia o código em dois pontos**.
  **Feito:** `docs/REGULAMENTO_vB-01.md`, **gerado** por
  `scripts/gerar-regulamento.mjs` a partir do texto que o app exibe. 13 capítulos.
  **Por que gerado e não escrito:** transcrever criaria a segunda cópia da mesma
  regra — o defeito que esta semana inteira desfez. Um documento à mão diverge da
  tela no primeiro ajuste e ninguém percebe; e aqui a divergência é entre o que o
  atleta **leu** e o que o clube pode **provar** que ele leu.
  **A trava:** a bateria regenera e compara. Mudar o texto na tela sem regerar deixa
  o teste **vermelho** — medido por mutação. **6 asserções, 3 mutações, 3 vermelhas.**
  **Exercitada em 29/09/2026** pela correção do Cap. 03 (0.10.34): o texto mudou na
  tela, o documento foi regenerado, e o arquivo bate.
  **Falta o `vA-nc-01`:** o gerador já tem o formato para recebê-lo (basta uma
  entrada em `ALVOS`), mas o conteúdo dele é o do Sistema A com ramificações por
  versão, e gerar isso pede o mesmo cuidado que o B teve. Fica para quando existir um
  circuito de rating novo — hoje não existe nenhum.
  ⚠️ **Duas coisas ficaram por dizer, e o Curador as levantou em 29/09/2026** — o
  cabeçalho do script **anuncia** o alvo `A-nc` que o `ALVOS` não tem (rodar cai em
  `uso:` e sai 2), e o campo **`resumo` é escrito à mão dentro do gerador**, sem
  proteção nenhuma: a trava compara o arquivo com a saída do próprio script, e o
  `resumo` está nos dois lados. Detalhe e conserto proposto em **"Decisões ainda em
  aberto"**.
  *Descrição original, mantida como registro:* Ele existe como
  prosa no `REGULAMENTOS_NOVOS_CIRCUITOS.md` e como ramificação no `App.jsx`.
  Não há `docs/REGULAMENTO_vA-nc-01.md`. Um documento que o atleta aceita
  juridicamente mora só dentro de um JSX de 9.700 linhas. *(Jurídico)*
- **0.10.4 — Duas referências a capítulo nas telas do admin ficam off-by-one**
  num circuito sem torneio: `App.jsx:7672` ("Cap. 13", vira 12) e `:8031`
  ("Cap. 11", vira 10). As de "(Cap. 03)" e "(Cap. 07)" **não** quebram — são
  anteriores ao capítulo removido. Conserto: nomear o capítulo, como foi feito
  dentro do regulamento. Não tocado porque alteraria a tela do BH.
- **0.10.5 — ✅ RESOLVIDO em 29/09/2026 (no fonte), e eram TRÊS superfícies, não
  uma.** *O corte dos 8 no ranking vira promessa vazia.* O item só citava o
  `RankingView`; varrendo, o torneio vazava em três lugares, e o item subestimava
  os dois piores:
  - **(a) o ranking** — desenhava "Zona de classificação", cortava no 8º e marcava
    os primeiros com "C", com a legenda "classificado para o torneio final";
  - **(b) o cartão que o atleta COMPARTILHA** — estampava "✓ ZONA DE CLASSIFICAÇÃO",
    e ele **sai do app**, vai para o WhatsApp, fora do contexto em que alguém
    poderia corrigir;
  - **(c) a convocação do torneio** — que não é rótulo: é **mensagem enviada**
    dizendo *"você está no Torneio Presencial"*, de um evento que o regulamento
    daquele circuito não menciona. É a pior das três.
  As três passaram a perguntar a **uma** função, `circuitoTemTorneio(state)`, que lê
  a versão do circuito — antes cada tela decidia sozinha, e nenhuma decidia: todas
  prometiam sempre. **Fail-closed:** versão desconhecida **não** tem torneio.
  Prometer um evento que talvez não exista é pior que omitir um que existe — o
  segundo o organizador corrige com uma mensagem; o primeiro já criou expectativa.
  E o ranking passou a mostrar **todo mundo** quando não há corte, em vez de cortar
  no 8º em silêncio. **10 asserções, 6 mutações, 6 vermelhas.** O BH não é tocado:
  `v03-12` e `v03-13` têm torneio, e para elas tudo continua como estava.

### Gatilho: antes de nomear o 1º organizador

- **0.10.6 — `login-atleta` precisa subir como v9.** ⚠️ **Descrição corrigida em
  19/09/2026 — o diff contra o ar se inverteu.** Quando este item foi escrito, o
  repositório estava **à frente** do ar por conter o `org_ve_financeiro` no
  `LOGIN_ORGANIZADOR`. Hoje é o contrário: esse trecho foi **removido do
  repositório** (decisão 3 do 0.10.15 — a liberação do financeiro do organizador
  segue amarrada ao 1º circuito vendido), e o que o repositório tem a mais que o
  ar é a **guarda fail-closed do `PARTICIPAR`** (0.10.18). Ou seja: a v9 sobe por
  causa do regulamento, **não** do financeiro.

  **O que continua pendente deste item:** a aba Financeiro **nunca apareceria**
  para o organizador, porque nem o ar nem o repositório devolvem
  `org_ve_financeiro`. Dormente (0 organizadores, e o BH é excluído desse fluxo
  por `slug !== "bh"`), e o portão real do servidor está no ar desde a v58.
  Gatilho: o 1º circuito vendido — não esta onda.
  *Nota de método, do Guardião de Segurança:* `supabase functions download`
  devolve o código **transpilado** — para comparar fonte com o que está no ar,
  só pela MCP.
- **0.10.7 — ⚠️ RESOLVIDO EM DUAS DAS TRÊS PONTAS em 28/09/2026 (no fonte).** *O
  admin é cego para o regulamento do próprio circuito.* Eram três coisas — *não é
  avisado, não vê, não muda* — e duas foram fechadas:
  - **não é avisado → resolvido.** O formulário de criação passou a dizer, **antes**
    de criar, qual versão o circuito vai usar (`vA-nc-01` ou `vB-01`), que é o texto
    que **todo atleta daquele circuito vai aceitar**, e a diferença que só aparece no
    documento: **circuito de rating NOVO nasce sem o Torneio Presencial de
    Encerramento**, porque aquele capítulo é do BH.
  - **não vê → resolvido.** O card "⚙️ Configuração do circuito" mostra a versão em
    vigor, lida do circuito carregado. E o `CRIAR_CIRCUITO` passou a **devolver** o
    campo no `select`, então a tela de confirmação mostra o que o **servidor gravou**,
    não o que a tela mandou.
  - **não muda → NÃO FEITO, e de propósito.** Trocar a versão de um regulamento já
    aceito muda retroativamente o que o recibo do atleta prova — é exatamente o que a
    **regra 7** do `CLAUDE.md` proíbe. A tela diz isso ao admin, em vez de oferecer o
    botão. Se um dia precisar existir, é com aviso prévio e re-aceite, como a v03-13
    fez, não como um salvamento de configuração. Há asserção provando que o
    `DEFINIR_CONFIG_CIRCUITO` **não toca** `regulamento_versao`.
  **11 asserções** — 1 rodando o motor (o recibo que ele devolve) e 10 de fonte —
  dentro das 37 de `testes/segundo-circuito.mjs`. *(Admin)*
- **0.10.8 — ✅ RESOLVIDO em 29/09/2026, corrigindo o DOCUMENTO — não o código.**
  *O torneio virou decisão de ninguém.* O `REGULAMENTOS_NOVOS_CIRCUITOS.md` prometia
  que o torneio era *"opcional, a critério do admin do circuito"*; o código entrega
  "sempre não", e **não há caminho nenhum** para um circuito novo ter torneio.
  **Corrigi o documento, e essa é a escolha, não a preguiça:** quem define torneio é a
  **versão do regulamento**, e isso é a arquitetura certa — a tela não pode prometer
  um evento sem documento atrás, e a elegibilidade ao torneio está listada entre o que
  a temporada **inclui**, então acrescentá-lo sem trocar a versão mudaria o que o
  dinheiro compra sem tocar no contrato. Dar ao admin um interruptor de torneio seria
  desfazer isso.
  **E o mesmo parágrafo tinha uma segunda afirmação falsa**, que só ficou falsa hoje:
  dizia que *"o corte visual dos 8 primeiros permanece em A e B"*. Não permanece — o
  0.10.5 o tirou de circuito sem torneio nesta mesma data.
  **Se um dia um circuito novo dever ter torneio**, o caminho é publicar uma versão que
  o descreva e pô-la em `VERSOES_COM_TORNEIO` — e aí o `CORTE = 8` vira o item 0.10.29.
  *Descrição original, mantida como registro:* O
  `REGULAMENTOS_NOVOS_CIRCUITOS.md` promete que ele é "a critério do admin do
  circuito"; o código entrega "sempre não", travado na criação. Um organizador
  que queira fazer torneio não tem caminho. *(Admin)*
- **0.10.9 — ❌ DESFEITO em 29/09/2026, por decisão do Juliano. O item deixa de
  existir.** *Não havia campo para editar o teto de um circuito existente.*
  A fatia chegou a ser escrita e revisada pelas 8 duplas (commit `f229432`), e foi
  **desfeita antes de subir**. O motivo não é técnico: perguntei ao Juliano se a
  decisão dele de **10/09/2026** — *o teto é regra da plataforma, 20 para todos* —
  ficava revogada pelo código, que tinha ido para o outro lado em duas ondas. Ela
  **fica de pé**.
  Ou seja: **não havia campo porque não deve haver campo.** O item era uma lacuna
  aparente, criada por eu ter lido a divergência entre código e decisão como defeito
  do código. O conserto certo foi o inverso: o motor voltou a cravar 20, nenhuma tela
  pergunta, e os três textos do regulamento voltaram a dizer "20".
  **O que sobrou de bom da fatia desfeita, e por isso ela valeu:**
  (a) o defeito de **ressincronização** que ela expôs — campo inicializado a partir do
  estado sem `useEffect`, que fazia o Salvar gravar o valor de um circuito no outro —
  virou asserção **genérica**: todo campo do painel nessa condição precisa
  ressincronizar, e ela pega o próximo que nascer torto;
  (b) a frase falsa do card (*"é o texto que os atletas **aceitaram**"*, falso para 14
  de 15 no BH) foi achada e corrigida, e o card passou a **contar** quem não aceitou;
  (c) o **0.10.7** foi resolvido em duas pontas e fica (ver acima);
  (d) e o terceiro furo de instrumento em 48h foi encontrado — o banco falso não
  recortava colunas na escrita.
  **E desfez um desvio da regra 7 que não estava registrado:** a linha do teto é
  conteúdo compartilhado do Sistema A e renderiza para o **v03-12**, que tem aceite.
  A troca de 27/09 alterou o texto que aquele recibo aponta, sem re-aceite. Restaurar
  a frase original devolve o texto ao que era quando os aceites foram colhidos.

### Gatilho: antes do 1º circuito de terceiro (e pede advogado)

- **0.10.10 — ✅ RESOLVIDO em 27/09/2026, pelo item 0.6.21, e NO AR.** O mesmo defeito
  chegou por outra porta: o Juliano o achou **usando o app**, testando a inscrição,
  ao perguntar "como vou saber se é o regulamento correto?". O conserto fechou as
  duas pontas (a tela mostra o regulamento do circuito alvo e exige o aceite; o
  servidor exige que o atleta declare a versão e a compara com a do circuito).
  Detalhe e as 38 asserções em 0.6.21. *Descrição original, mantida como registro:*
  Ao entrar num
  **segundo** circuito, `login-atleta:314` grava `aceite_regulamento: true` com
  data e versão — e o `ParticiparFlow`, única tela desse fluxo, **nunca mostra o
  regulamento** nem tem checkbox. Hoje a exposição é **exatamente zero** (o
  fluxo recusa o BH por construção) e passa a ser **100% no dia 1 do circuito 2**.
  Não há zona cinzenta. *(Jurídico — e é ele quem nota que a 0.8.5 transforma
  isso de inofensivo em falso: com versões diferentes por circuito, o registro
  passa a afirmar que o atleta aceitou um documento que só existe lá e que ele
  nunca viu.)*
- **0.10.11 — Os 15 aceites do BH estão desatualizados.** Nenhum atleta tem
  `v03-12` gravado: 12 têm `v03-3`, 1 tem `v03-5`, 1 tem `v03-8`, 1 tem `v03-11`
  — e todos jogam sob o v03-12, que traz cláusulas penais (W.O. culposo −15,
  suspensão, **banimento permanente** por fraude). `RENOVAR` não re-colhe aceite
  nem atualiza a versão. **Recomendação do Jurídico: re-colher na próxima
  renovação** (o ponto de contato já existe; falta ele gravar), e fazer isso
  **depois** de 0.10.12, senão gasta-se o atrito sem comprar a proteção.
- **0.10.12 — Falta a regra "texto mudou → versão nova".** Hoje a string de
  versão não identifica um texto com segurança: este próprio avanço quase
  alterou o v03-12 sem trocar a versão. Proposta do Jurídico: a regra, mais
  `docs/REGULAMENTO_<versao>.md` como texto de registro, mais uma asserção que
  compare o documento com o fonte.
- **0.10.13 — O consentimento de CPF do `ParticiparFlow` é mais fino que o do
  cadastro**, sob o **mesmo** rótulo de versão: uma linha, sem controlador, sem
  retenção, sem direitos. Dois textos materialmente diferentes com uma etiqueta
  só. *(Jurídico)*

- **0.10.31 — ✅ RESOLVIDO em 29/09/2026 (no fonte). Duas MENSAGENS vazavam o rating
  de outro circuito.** Achado na varredura que o Juliano pediu (*"faça uma análise
  mais profunda do app para ver se está tudo bem mesmo"*), antes de criar o 2º
  circuito.
  As duas mensagens de **maior frequência** — *Resultados Confirmados* (a cada
  partida) e *Ranking para Todos* (a cada rodada) — citavam **Rating** sem ramificar
  por sistema. E o número não seria zero nem vazio: `a.rating` vem da tabela **global**
  `atletas`, que é a identidade compartilhada entre circuitos. **O atleta de um
  circuito de pontos receberia, no telefone dele, o rating que tem em OUTRO circuito.**
  É a contaminação que o `CLAUDE.md` nomeia — e a pior forma dela, porque a mensagem
  **sai do app**, onde ninguém pode corrigir.
  Mesma família do torneio (0.10.5) e do RATING nas telas: o app tinha **quatro**
  superfícies e três já estavam protegidas. Esta era a que faltava, e era a única que
  viaja por WhatsApp.
  **E o rótulo da categoria** também prometia *"envia resultado e novo rating"* ao
  admin, no painel, antes do disparo.
  **8 asserções, 4 mutações, 4 vermelhas** — inclusive a que apagaria o rating do
  circuito **de rating**, que seria o conserto errado.

- **0.10.32 — ✅ RESOLVIDO em 29/09/2026 (no fonte). A auditoria multi-circuito: o
  que o estado da tela carregava de um circuito para o outro.**
  Pedida pelo Juliano antes de criar o 2º circuito. Cinco achados, e os três
  primeiros **gravam dado errado no circuito errado**:
  - **A chave PIX.** `AbrirProximaPanel` guardava `pix` de `state.pixChave` e não
    ressincronizava, e o painel-pai era o **único** dos quatro sem
    `key={circuitoSelId}`. Abrir a próxima temporada de A, trocar para B e confirmar
    gravaria a **chave PIX de A no circuito B** — e essa chave **sai por WhatsApp**
    na mensagem de renovação. Os atletas de B pagariam na chave de A.
    **Conserto: a `key` no painel inteiro**, não campo a campo — tapar `pix` e
    `nomeNova` fecharia um caminho de uma classe, e o próximo painel nasceria torto.
  - **A troca que falhava em silêncio.** `trocarCircuito` devolvia `undefined` em
    duas saídas. Os Despachos do Dia trocam de circuito e em seguida mandam
    `PROCESSAR_RODADA` — que calcula rating/pontos e **não pode ser desfeito**. Com a
    troca no-opada, processava a rodada do circuito **errado**, e a faixa verde
    anunciava o nome do circuito que não foi tocado. Agora devolve booleano e quem
    chama **aborta**.
  - **A agenda de telefones.** É por circuito, e não era invalidada na troca. Além do
    botão de WhatsApp montar link sem destinatário, o modal de editar abria com o
    telefone **vazio** e salvar gravava `telefone: ""` na tabela **global** `atletas`
    — a **credencial de login** do atleta em todos os circuitos. Agenda invalidada na
    troca, mais guarda de última linha que recusa salvar telefone vazio.
  - **A categoria do torneio** aparecia em circuito sem torneio: o gerador
    perguntava, o **filtro** não. O chip surgia e a fila vinha vazia.
  - **E a minha asserção genérica era FALSA, do jeito mais perigoso — ela parecia
    proteção.** Prometia "todo campo do painel ressincroniza" e a janela ia até a
    próxima `function`, que é justamente `AbrirProximaPanel`: enxergava **um** campo
    e parava exatamente onde os tortos começavam. A bateria estava **verde com o
    defeito dentro do painel que ela dizia cobrir**, sem precisar de sabotagem.
    Refeita: varre o **arquivo inteiro** com **lista declarada** — componente novo
    com campo derivado do estado obriga alguém a dizer como ele está protegido.
  **19 asserções, 7 mutações, 7 vermelhas.**

- **0.10.33 — ✅ RESOLVIDO em 29/09/2026 (no fonte, commit `f1cd61c`). Bloco 1 da
  auditoria: o que CORROMPIA DADO em circuito não-BH.** Quatro defeitos, todos com
  asserção **rodando o motor** (não regex) e mutação provada vermelha:
  - `AVANCAR_RODADA` caía num `|| "key_1"` — **a chave do BH** — quando o circuito não
    tinha chave. Recusa com 409 agora; e o `INICIAR_ETAPA` deixou de engolir o erro do
    insert da chave.
  - `ENVIAR_PLACAR` lia `configuracao` id=1 (a tabela legada **do BH**) para decidir
    auto-validação em **qualquer** circuito. O botão do organizador gravava em
    `circuitos.auto_validar_placar`, coluna que **ninguém lia**. Com o BH ligado — o
    estado de produção — o circuito novo auto-validava sem ter como desligar.
  - O `mirrorSazonal` do `athlete-action` era best-effort **sem exceção**, e em circuito
    não-BH ele é a **única** escrita. O re-aceite respondia `sucesso: true` **sem gravar
    o recibo de consentimento**; na inscrição era pior, porque em `atletas` não existe
    coluna de circuito e a linha de `circuito_atletas` é o **único** registro de que o
    atleta é daquele circuito — sem ela, atleta órfão e o app dizendo "inscrição feita".
  - `NOVA_TEMPORADA` montava o ranking final com `validado && !rejeitado` e a tela com
    `calculado && !rejeitado`. Discordam nos **W.O.**, que são calculados e pontuam mas
    nunca são validados: **quem fazia a temporada em W.O. sumia do histórico** e todos
    abaixo subiam uma posição — permanente, sem desfazer. Virou **uma** conta,
    `idsNoRankingFinal`, nos três lugares que perguntavam isso.
  ⚠️ **Registrado porque pegou o autor:** ao unificar, o `PROCESSAR_RODADA` perdeu a
  **estreia no ranking** (as partidas só viram `calculado` no fim da própria ação) e a
  bateria ficou **verde** — não havia asserção para a estreia. Tem agora.
  **Bateria 1011 → 1035.**

- **0.10.34 — ✅ RESOLVIDO em 29/09/2026 (no fonte, commit `6266f11`). Bloco 2 da
  auditoria: o que CONTRADIZIA O REGULAMENTO.** ⚠️ **Com meia correção declarada e uma
  decisão aberta** — ver as duas entradas novas em "Decisões ainda em aberto".
  - **O número de W.O. injustificados nunca chegava à tela em circuito não-BH.** Ele é
    **sazonal** (mora em `circuito_atletas`) e os dois adaptadores do app o descartavam —
    um deles com um comentário dizendo que era de propósito, *"paridade com hoje"*. A
    paridade era **com o BH**, onde o servidor grava também no registro global. Em
    circuito novo o app lia sempre **zero**, e duas regras morriam juntas: o **2º
    desempate do Cap. 09 do Sistema B** — que é justamente o sistema dos circuitos
    não-BH — e o **painel de suspensão do Cap. 07**, que sumia ao recarregar a tela. O
    `circuito-dados` já devolvia o campo; era o app que jogava fora.
    ⚠️ **Falta metade, e ela não é do autor resolver** — ver a decisão pendente.
  - **O contador era ACUMULADO e nunca decrementava.** Três caminhos suspendiam (Cap. 07,
    2 faltas) quem tinha uma só: aplicar o W.O. duas vezes na mesma partida, aprovar a
    justificativa depois, trocar culposo por justificado. Agora é **derivado** das
    partidas (`recontarWoCulposos`) — idempotente por construção — e o `RESPONDER_WO`
    reconta ao aprovar.
  - **MUDANÇA DE REGRA NO `vB-01`.** O Cap. 03 prometia *"sem repetir adversário na
    temporada"*, em **três** lugares (regulamento, card de criação, resumo da inscrição),
    e o motor trata repetição como **penalidade altíssima** num pareamento que minimiza
    custo — não como proibição. Medido em **120 temporadas completas por configuração**:
    8 atletas/sorteio → **13 em 120** com uma repetição; 8/grupos → 0; 9, 10 e 12/sorteio
    → 0. Ou seja, **a promessa já era falsa no mínimo de 8 atletas, ~1 temporada em 8.**
    Texto corrigido para *"evitando repetir"*, com a explicação de quando repete.
    **Regra 7 cumprida:** `vB-01` conferido no banco com **zero aceites** antes de editar,
    então é edição no lugar, sem versão nova. `docs/REGULAMENTO_vB-01.md` regenerado.
  - **O motor de pareamento do Sistema B ganhou cobertura** — era o maior buraco da
    bateria: o modelo do 2º circuito não tinha asserção nenhuma rodando pareamento. Agora
    roda 6 rodadas completas em três configurações.
  **Bateria 1035 → 1109**, mais 40 execuções seguidas sem falha para descartar
  instabilidade.

- **0.10.35 — ✅ RESOLVIDO em 29/09/2026 (no fonte, commit `707c40f`). Bloco 3 da
  auditoria: o que TRAVAVA A OPERAÇÃO.**
  - **O atleta aprovado no circuito novo NUNCA conseguia entrar no app.** O bloqueio mais
    grave da auditoria, e o mais silencioso. `INSCREVER` cria a linha em `atletas` com
    status `"pendente"`; a aprovação chama `writeAtleta`, e `status` é **sazonal** — num
    circuito não-BH ele vai só para `circuito_atletas`, e `atletas.status` fica
    `"pendente"` **para sempre**. O `login-atleta` recusa com `cadastro_inativo` (403) em
    `SESSAO`, `PARTICIPAR` e `LOGIN_ORGANIZADOR` olhando justamente o global, e a tela
    fecha com *"Seu cadastro ainda não foi aprovado pelo admin"*. **No BH não aparecia**
    porque lá o servidor grava nos dois lugares. Provado rodando os dois motores.
    `promoverIdentidadeGlobal` promove **só para cima**: reprovar num circuito não tranca
    a porta dos outros circuitos da pessoa.
  - **`rating_inicial` escapava da guarda do Sistema B.** O `writeAtleta` já barrava
    `rating`, `rating_pico` e `rating_historico` num circuito de pontos; faltava
    `rating_inicial` — justamente o que a porta de entrada escreve. **Aprovar alguém no
    circuito de PONTOS reescrevia o `rating_inicial` global dessa pessoa**: o número com
    que ela entrou no circuito de **rating**.
    ⚠️ **Registrado porque o autor errou:** a 1ª asserção testou só `rating` — que **já**
    estava protegido — e a mutação ficou **verde**. Ele passou pelo motivo errado e quase
    "consertou" dentro de dois `case`, criando a **terceira cópia** da mesma regra. O
    conserto é **uma linha na guarda única**.
  - **O escopo por recurso valia só para o organizador.** Não é pergunta de permissão, é
    de **coerência**: se a ação diz um circuito e o `matchId` é de outro, isso nunca é
    intenção. Com a tela no circuito B e um `matchId` do A sobrando, o motor validava,
    imputava resultado ou aplicava W.O. **no outro circuito**, em silêncio. Agora vale
    para o super-admin também, nas **5** ações que recebem `matchId` e nas que recebem
    atleta. **Exceção deliberada:** no BH a checagem de **membro** não se aplica ao
    super-admin, porque lá a participação é a própria linha de `atletas` (roster legado) e
    há atleta do BH sem linha de vínculo — a bateria pegou isso na hora quando o autor
    apertou demais.
  Conferido no banco antes de apertar o escopo: **0 atletas sem vínculo, 0 partidas sem
  circuito** — nenhuma operação legítima de hoje passa a ser recusada.
  **Bateria 1109 → 1149.**

### Sem gatilho — higiene

- **0.10.28 — O circuito de rating NOVO promete certificado do Top 3, e ninguém
  decidiu se ele existe.** *(Regulamento, 29/09/2026 — decisão de produto do Juliano,
  não defeito.)* O texto de rating diz *"Top 3 recebe certificado digital"* **sem
  portão de versão**, então o `vA-nc-01` promete. O `vB-01` (pontos) não promete
  nada disso. Em 29/09 eu escrevi no aviso da criação que o rating novo também não
  tinha — **estendendo ao `vA-nc-01` uma ausência que só confirmei para o `vB-01`** —
  e a assimetria era na pior direção: o **admin** lia que não há certificado (logo
  não emitiria) enquanto o **atleta** lia que está incluído no que pagou. Corrigi o
  **aviso**, não o regulamento, porque entre mudar o que o atleta foi prometido e
  corrigir o meu texto, corrige-se o meu.
  **A decisão que falta:** um circuito de terceiro deve entregar certificado? Quem
  emite — a plataforma ou o organizador? Se a resposta for "não", o portão nasce nos
  **dois** lugares (`Cap. 09` e a lista do `Cap. 12`) e o aviso volta a dizer o que
  dizia. Hoje é inócuo: não existe circuito de rating novo.
- **0.10.29 — O corte do torneio (8) mora em três lugares.** *(Regulamento,
  29/09/2026 — profilaxia, não defeito.)* `const CORTE = 8` no ranking, `minhaPos < 8`
  no cabeçalho do atleta, e "Top 8" no texto do regulamento. **Não é o mesmo caso do
  "teto de 20"**: ali existia coluna configurável por circuito e o texto já podia
  estar falso; aqui não há nada equivalente no motor — procurei `corte|classificados|
  top8|vagas_torneio` e não há nada —, e as **únicas** versões com torneio são as
  duas do BH, que dizem 8. Então o 8 é verdadeiro em todo circuito que tem torneio.
  Vira problema no dia em que existir uma terceira versão com torneio e corte
  diferente. A forma que não apodrece: trocar o `Set VERSOES_COM_TORNEIO` por um
  **mapa versão → corte**, e o fato passa a morar num lugar só, entrando junto com a
  versão.
- **0.10.30 — Os backups do motor apontam para duas versões atrás.**
  *(Confiabilidade, 29/09/2026.)* `docs/backups/motor-no-ar-2026-09-27/` guarda
  **v62, v21, v9 e v2**; no ar hoje estão **v63, v22, v11 e v3**. Os quatro andaram.
  Na próxima publicação de qualquer função, os quatro precisam ser atualizados —
  senão o "voltar" leva para duas versões atrás. Não é urgente; é para não ser
  descoberto no dia do susto.

- **0.10.26 — ✅ RESOLVIDO em 29/09/2026 pela decisão do teto fixo.** *O teto editável
  alcançava o BH, cujo regulamento crava "20" sem ressalva.* Com o teto voltando a ser
  regra da plataforma, o texto do BH está **correto** e o campo que o contradizia
  deixou de existir. O item nasceu e morreu no mesmo dia, e fica como registro de que
  a pergunta foi feita.
- **0.10.27 — O "✅ Incluir agora" oferece o que o servidor recusa quando o circuito
  está cheio.** *(Admin, 28/09/2026 — continua aberto, e é pré-existente.)* O gate da
  tela (`podeIncluirBacklog`) confere o último terço e o pagamento, **não o teto**. O
  admin clica e o motor recusa com *"Circuito cheio (N/X)."* A mensagem do servidor é
  boa, então não quebra nada — mas é o padrão "a tela oferece, o servidor recusa" que
  já apareceu três vezes nesta onda. Alcançável com o circuito cheio em 20, que é o
  caso do BH quando lotar. `motivoBloqueioInclusao` já tem o formato para dizer
  "circuito cheio (N/X)".
- **0.6.29 — O rate-limit do CPF é chaveado num cabeçalho que o cliente pode
  escolher.** *(Segurança, 28/09/2026 — precisa de verificação AO VIVO, não de
  código.)* `athlete-action` toma `ipReq` do **primeiro** elemento do
  `X-Forwarded-For`. A convenção é que cada proxy **acrescenta** ao cabeçalho, então o
  primeiro elemento tende a ser o que o próprio cliente mandou. Se for esse o caso na
  borda do Supabase, um atacante escolhe a própria chave de cota e roda 12 tentativas
  por valor inventado — e a segunda camada anti-oráculo do `cpf_duplicado` deixa de
  valer. **Pré-existente, não desta fatia.** O passo é medir na borda (mandar dois
  `X-Forwarded-For` diferentes e ver qual vira linha em `tentativas_busca_cpf`), não
  mexer no código antes de saber.
- **0.6.30 — O campo de data de nascimento não tem `min`/`max`.** *(Confiabilidade,
  28/09/2026 — uma linha.)* `<input type="date">` sem limites aceita 1850 ou 2030; a
  tela deixa passar e só o servidor recusa. É o **único** caminho em que o atleta
  encontra a guarda nova de idade. Pôr os limites no input faz a tela recusar antes,
  sem tirar o backstop do servidor.
- **0.6.31 — O admin não tem como saber que um atleta é menor.** *(Experiência do
  Admin, 28/09/2026.)* Ele conversa com os atletas por WhatsApp direto do painel e hoje
  trataria um menor exatamente como um adulto. **Não** é para expor CPF nem nome do
  responsável na tela — seria andar para trás na minimização que acabou de ser
  acertada. O que resolve é um **sinal** derivado da data de nascimento (um selo
  `🔞 menor` no card), sem trazer nenhum campo do responsável. Ninguém está sendo
  prejudicado hoje; é preparação para quando houver menores de verdade.
- **0.6.32 — O carimbo do responsável prova que alguém digitou, não que consentiu.**
  *(Jurídico, 28/09/2026 — decisão de política do Juliano, não condição técnica.)*
  A tela **já faz a parte difícil**: quando é menor, o texto do aceite muda para a
  primeira pessoa do responsável (*"Na condição de responsável legal, consinto…"*).
  Mas isso é carimbado em `cpf_consent_em` / `_versao` / `_ip` — campos cujo nome diz
  que são o consentimento **do atleta**. O registro contradiz a tela. A versão barata é
  gravar `responsavel_consent_em` + versão no mesmo clique: não é tela nova nem recurso
  novo, é **registrar o que já acontece**. O conserto de verdade — confirmar com o
  responsável pelo canal **dele**, o WhatsApp que o app já usa — é decisão maior.
- **0.10.14 — `circuitos` tem RLS `USING (true)` e `pix_chave` legível pelo
  `anon`.** Pré-existente, não desta mudança. *(Segurança)*
- **0.10.25 — A `RegulamentoView` vira porta de entrada e não está pronta pra
  isso.** Três violações do manual da marca, todas **pré-existentes**, todas no
  cabeçalho, apontadas pelo designer visual em 19/09/2026 com print ao vivo em
  390px. Deixaram de ser canto esquecido porque o card de re-aceite do 0.10.15(b)
  leva os 12 atletas do BH para lá, obrigatoriamente, no primeiro acesso:
  1. **terracota como fundo de largura inteira** (`App.jsx`, `header` da
     `RegulamentoView`) — o manual diz "usar com moderação, **nunca como fundo
     grande**";
  2. **logo na versão SELO renderizado a 38px** (`logoWrap`) — o manual pede
     mínimo de 120px de diâmetro e a versão ÍCONE abaixo disso; o texto do selo
     já está ilegível nesse tamanho;
  3. ~~branco puro no título~~ **FEITO em 19/09** — trocado por `T.offwhite`.
  Os dois primeiros são decisão de design, não conserto óbvio: mexer no
  cabeçalho muda uma tela que todo mundo vê. Fica para uma rodada com o Visual
  decidindo o desenho, não para o meio de uma onda de regulamento.

  *(Nasceu numerado **0.10.23** em 19/09/2026, mas `0.10.23` e `0.10.24` já
  estavam ocupados desde 15/09 — o documento ficou com quatro itens e dois
  números. Renumerado para 0.10.25 pelo Curador na mesma data; um parecer do
  Visual que diga "0.10.23" e fale de marca refere-se a **este** item.)*

- **0.10.26 — O card do admin aponta para as Mensagens por texto, não por link.**
  O `RegulamentoDoCircuitoCard` diz "vá em Mensagens → Mudança de Regulamento",
  mas não leva. Um link de verdade exige passar `setTab` como prop até o card.
  Pequeno, e fecha o caminho entre "vejo quem falta" e "aviso quem falta".
  (Operações, 19/09/2026. Nasceu numerado **0.10.24**, número já ocupado desde
  15/09 — renumerado para 0.10.26 pelo Curador em 19/09/2026.)

- **0.10.27 — `circuito-dados` e `despachos-do-dia` não têm rollback possível.**
  Gatilho: **antes do próximo deploy de qualquer uma das duas** — e, de todo
  modo, antes do 2º circuito, porque `circuito-dados` é o porteiro dos circuitos
  privados.

  Conferido ao vivo em 19/09/2026 (`list_edge_functions` no projeto
  `eultwfzzlgcmcikobmmy`, não lido de doc): o `entrypoint_path` das duas —
  `circuito-dados` **v4** e `despachos-do-dia` **v6**, ambas sem redeploy desde
  **08/09/2026** — ainda aponta para uma pasta de **rascunho do projeto de
  torneios**
  (`.../JULIANO-APP-TORNEIO/.../scratchpad/publicar-so-cors/...`), não para este
  repositório. `admin-action` e `athlete-action`, redeployadas em 17/09, já
  apontam para `/Users/strutzki/clube-tenis-mesa-v2/...`.

  **É o mesmo achado que o Guardião de Segurança fez no `login-atleta`** (ver
  `CLAUDE.md`, Armadilhas — "o fonte pode não ser o que está no ar"), só que
  abrange **mais funções do que ele nomeou**. E a consequência é a mesma: como
  não há rollback de Edge Function — "voltar" é republicar o código antigo — e o
  fonte do repositório pode não ser o que está rodando, **não existe por onde
  voltar**. Para o `login-atleta` isso foi resolvido salvando a versão viva em
  `BACKUPS/motor-no-ar-2026-09-19/ar-login-atleta-v8.ts`; para estas duas
  **não há cópia equivalente**.

  **Conserto:** baixar as duas pela MCP (o `supabase functions download` devolve
  código **transpilado** e não serve para comparar com o fonte — nota de método
  do Guardião de Segurança, 0.10.6), salvar em
  `BACKUPS/motor-no-ar-<data>/`, conferir contra o repositório, e republicar
  **deste** repositório para o `entrypoint_path` passar a apontar para cá.
  `circuito-dados` já esteve no ar **sem código nenhum no repositório** uma vez
  (recuperada em 07/09/2026); é a função com o pior histórico de procedência do
  projeto.

  *(Curador, 19/09/2026 — achado além do que a rodada pediu. Sinalizado, não
  corrigido: mexer em deploy não é mandato do Curador, e isto precisa do rito de
  subida como qualquer publicação.)*

- **0.10.15 — A virada do BH para a v03-13: o que falta, em ordem.**
  Gatilho: **antes da próxima virada de temporada do BH**. O motor já recusa a
  virada (409) enquanto `circuitos.regulamento_versao` do BH não estiver numa
  versão sem desconto por etapa — a trava existe para nenhum destes passos ser
  esquecido. **Não é uma lista de desejos: é pré-requisito.**

  **STATUS EM 19/09/2026 — construído, ainda não publicado.** (a), (b) e (c)
  estão no fonte (`src/App.jsx`, `admin-action`, `athlete-action`; árvore
  provada por hash, bateria **535/0**, build OK). **As 8 duplas fecharam** e as
  correções da 2ª rodada foram aplicadas, com **12 testes de mutação** (5 no
  motor, 7 no app) provando que cada regra nova fica vermelha quando sabotada.
  Nada disto está no ar.

  **O que a 2ª rodada de revisão mudou (19/09/2026):**
  - **O par (versão, preço) virou invariante do motor.** A trava do
    `NOVA_TEMPORADA` protegia UMA ação, não o par — o guardião de Regulamento
    SIMULOU e chegou ao estado proibido por outro caminho: carimbar v03-13 →
    virar (preço vai a 100) → carimbar v03-12 de volta = texto prometendo 80%
    com o app cobrando 100%. Agora o `DEFINIR_REGULAMENTO_VERSAO` e o
    `DEFINIR_FINANCEIRO` recusam (409) a combinação que prejudica o atleta. A
    direção inversa (texto integral, cobrança reduzida) continua **permitida de
    propósito**: é a janela de transição obrigatória, e barrá-la criaria um
    impasse em que não se pode carimbar nem virar.
  - **O aviso prévio deixou de colidir com o lembrete.** Os dois gravavam
    `categoria: "regulamento"`, e a chave de "já enviada" é (atleta, categoria,
    mês): avisar antes marcava o lembrete posterior como já enviado para todo
    mundo, e a única mensagem acionável nunca entrava na fila. O prévio agora se
    registra como `regulamento_previo`.
  - **A versão-alvo do aviso passou a ser validada** contra as mesmas três
    famílias do motor, espelhadas no app com asserção que compara as duas
    listas. Sem isso o admin podia anunciar "V03-13" aos 12 do roster e só descobrir
    no carimbo que o motor recusa (a maiúscula não é normalizada de propósito).
  - **As três listas de "quem falta aceitar" passaram a coincidir.** Os 2
    atletas pendentes de inclusão (em v03-11 e v03-8) ficavam fora do aviso e
    da conta do painel, mas viam a pergunta no app — o painel podia dizer "✓
    todos os 12 aceitaram". O comentário que justificava excluí-los era
    factualmente falso: o `INCLUIR_NO_CIRCUITO` não recolhe aceite nenhum.
  - **As asserções do re-aceite eram teatro.** Eram regex sobre o fonte; o
    guardião quebrou a regra de três jeitos (aceite sem declarar versão,
    não-membro aceitando, recibo forjável) e a bateria ficou VERDE nos três.
    Substituídas por **7 cenários comportamentais** rodando o `athlete-action`
    de verdade, cada um com mutação.
  - **0.10.20 FEITO** — a virada passou a exigir confirmação-com-nome. Era a
    ação mais destrutiva do app e a única sem o padrão que o `CLAUDE.md` manda;
    o botão vizinho ("Cancelar pré-abertura") já usava `confirm()`. Deixou de
    ser teórico porque a trava do regulamento cai no instante do carimbo.
  - **Visual:** o botão "Confirmar aceite" usava a terracota que reprova no
    WCAG AA (3.87:1) tendo `T.terracotaBtn` (5.34:1) definido para isto na linha
    10; a caixa do aceite era `<input type="checkbox">` nativa, que renderiza
    AZUL (cor fora do manual) e era a única caixa de consentimento do app fora do
    padrão; o rodapé jurídico estava no contraste mais fraco do card.

  **PROCEDIMENTO OBRIGATÓRIO NA VIRADA (R2, não é código):** a trava força
  carimbar a v03-13 **antes** de virar, e nessa janela o circuito declara uma
  versão cujo próprio texto diz que ainda não vigora — e a `RegulamentoView`
  sempre mostra a versão corrente, então o texto que de fato governa a temporada
  em curso deixa de ser exibível no segundo do carimbo. Duas consequências são
  benignas (a cláusula de transição resolve em favor do atleta); a terceira não:
  **quem se inscrever nessa janela recebe recibo `versao_regulamento = v03-13`
  para uma temporada que a v03-13 diz ter corrido pela v03-12.** Com as
  inscrições abertas (estão), é alcançável. Logo:
  **fechar inscrições → carimbar v03-13 → `NOVA_TEMPORADA` → reabrir**, ou
  carimbar e virar colados, na mesma sessão.

  **ROLLBACK — o `login-atleta` não sai do git.** Provado em 19/09 pelo guardião
  de Confiabilidade, com `diff`: o HEAD do git carrega o bloco
  `org_ve_financeiro`/`veFinanceiro` e **o que está no ar não carrega**. Um
  `git show HEAD:...` devolveria um estado que nunca esteve no ar — e liberaria
  o financeiro do organizador sem o gatilho do 1º circuito vendido, exatamente o
  que a Segurança mandou reverter. A fonte de rollback desta função é
  `JULIANO/CLUBE DO TÊNIS DE MESA/BACKUPS/motor-no-ar-2026-09-19/ar-login-atleta-v8.ts`.
  Para `admin-action` e `athlete-action` o git continua correto (conferido por
  duas vias), **mas copiar as duas para `BACKUPS/` antes de publicar** é um `cp`
  e acabamos de provar que "o git deveria bastar" falha em silêncio.

  **(e) — o carimbo precisa de registro datado.** Entre "avisar" e "carimbar",
  anotar em lugar durável (CHANGELOG + a pasta do Juliano) **qual versão foi
  carimbada, em que data e por quem**. Enquanto o J5 não existir no banco, este
  registro manual é a única prova de quando o contrato mudou. (Jurídico, C3.)
  - **(a) FEITO** — `DEFINIR_REGULAMENTO_VERSAO` (super-admin,
    confirmação-com-nome, `trim`, recusa versão fora da família do circuito).
    As três exigências (recusar vazio, recusar versão de outro circuito,
    `trim`) e os três consertos de tela (trim simétrico, fallback do BH morto,
    `PARTICIPAR` fechado = 0.10.18) — todos no fonte.
  - **(b) FEITO** — `ACEITAR_REGULAMENTO` no `athlete-action`: autenticado por
    TOKEN de sessão (não pelo `athleteId` do payload — recibo de consentimento
    não pode ser forjável), fail-closed sem versão, recusa se a versão mudou
    entre a tela carregar e o clique, grava `versao_regulamento` +
    `data_aceite_regulamento`. Mostra o bloco de transição do Cap. 12 (não o
    resumo do portão), como o Jurídico pediu (peça 1).
  - **(c) FEITO, com a decisão de 18/09 embutida** — aviso prévio com dois
    modos: ANTES do carimbo (mensagem a TODOS os ativos, no futuro do
    presente — é o que o torna de fato prévio) e DEPOIS (lembrete só a quem
    ainda não deu o re-aceite). Entra na fila de disparo do admin logo após
    "resultados" (antes ficava fora da lista e nunca aparecia).
  - **Ainda ABERTO dentro do 0.10.15:** **(J5)** não existe registro da DATA
    do carimbo — `DEFINIR_REGULAMENTO_VERSAO` só grava `regulamento_versao`,
    não quando trocou; decisão de schema (armadilha 4 do `CLAUDE.md` — coluna
    nova em `circuitos` derruba o app pro `anon` se o grant não vier junto),
    fica como gatilho separado, não decidida nesta rodada.

    **(J2) — 🚩 BLOQUEIA O PUSH. É o único item desta lista que não dá para
    fazer depois.** Não existe snapshot dos aceites de HOJE, e ele precisa ser
    tirado **antes de o app subir**, não antes de carimbar. Motivo: o
    `ACEITAR_REGULAMENTO` **sobrescreve** `versao_regulamento` no lugar, sem
    guardar o valor anterior — então **o primeiro atleta que re-aceitar apaga a
    prova** de sob qual texto ele estava. Como o card de re-aceite vai ao ar com
    o app, a janela entre o push e o primeiro clique é de minutos, e não é
    controlável. **Nenhum** atleta do BH está em v03-12 hoje (11 v03-3, 1 v03-5,
    1 v03-8, 1 v03-11, mais 1 suspenso em v03-3 — conferido no banco em
    19/09/2026); depois do push, esse estado só existe por arqueologia — e nem
    isso, se ninguém tiver copiado.

    **Conserto: um `SELECT` de `circuito_atletas` (atleta_id,
    versao_regulamento, data_aceite_regulamento, aceite_regulamento) salvo em
    `docs/backups/` antes do `git push` — das 15 linhas do BH, SEM FILTRAR POR
    STATUS.** Não são "as 12" nem "as 14": pendente e suspenso também carregam
    versão antiga e também logam.
    (Ver a tabela das três contagens no rascunho do `CHANGELOG.md`.) É
    leitura, não toca produção, e custa um comando. *(Jurídico J2; mesmo achado
    do Regulamento C2, que apontou o fallback do BH pelo outro lado.)*

    **(b2)**
    liquidar as 3 pendências de pagamento — não verificado nesta rodada,
    confirmar contagem antes de carimbar. **(d)/(e)/(f)** seguem como
    processo de publicação, não código — nada disto muda com o que foi
    construído. **0.10.22 continua aberto** — o (b) construído nesta rodada
    dá ao atleta um botão "Ler o regulamento" **só dentro do card de
    re-aceite**, ou seja, só quando a versão dele diverge da vigente. Quem já
    está em dia (inclusive todo mundo, hoje, antes do primeiro re-aceite)
    continua sem nenhum caminho para reler o texto estando logado — o item
    0.10.22 não foi fechado por este trabalho, só ficou mais visível que ele
    é pré-requisito do (c) também no sentido inverso: quem aceita hoje não
    consegue voltar a conferir o que aceitou.

  **(a) Construir o carimbo.** Hoje `regulamento_versao` é escrito em um lugar
  só, `CRIAR_CIRCUITO`. **Nenhuma ação altera a versão de um circuito existente**,
  então destravar exigiria `UPDATE` manual em produção — o que a regra 1 do
  projeto proíbe. Falta `DEFINIR_REGULAMENTO_VERSAO` (super-admin,
  confirmação-com-nome). *(Guardião de Segurança, 13/09/2026.)*

  Três exigências da ação, que só custam uma linha de especificação agora:
  **recusar valor vazio ou em branco** — hoje o único escritor do campo é o
  `CRIAR_CIRCUITO`, que sempre preenche; a ação nova vira um segundo escritor, e
  um carimbo em branco **fecharia as inscrições do circuito em silêncio** (o
  `INSCREVER` agora recusa 409 sem versão). **Recusar versão que não é daquele
  circuito** — carimbar `vA-nc-01` no BH hoje libera a virada E apaga o Cap. 10
  da tela; a lista do motor responde "esta versão promete desconto?", não "esta
  versão é deste circuito?", e a ação nova é o lugar certo para a segunda
  pergunta. E **`trim` no que for gravado**, porque o valor é digitado à mão.
  *(Jurídico e Regulamento, 14/09/2026.)*

  Junto com (a), três consertos de tela que o Regulamento condicionou ao mesmo
  momento, porque todos viram mentira no dia do carimbo:
  - **`trim` simétrico.** O motor perdoa espaço (`"v03-13 "` passa); a tela não
    normaliza nada. O mesmo carimbo que a bateria assevera que deve passar faz o
    **Cap. 10 sumir da tela do BH** e a cláusula de transição sumir junto —
    enquanto o `athlete-action`, que trima, carimbaria `"v03-13"` no aceite. O
    atleta receberia recibo de um texto que não viu. *(Regulamento C1.)*
  - **Matar o fallback do BH.** `App.jsx:1922` cai em `"v03-12"` quando a leitura
    falha, e `:1926` isenta o BH do aviso de versão desconhecida — com o
    argumento, escrito no próprio comentário, de que "no BH a versão É a do
    fallback". **Verdade hoje, falsa no segundo seguinte ao carimbo.**
    *(Regulamento C2; o guardião do Atleta achou o mesmo.)*
  - **Fechar o `PARTICIPAR`** — é o 0.10.18. *(Regulamento C3, Segurança A1.)*

  **(b) Construir o re-aceite.** O texto anterior deste item dizia que "a
  renovação é o momento natural de re-colher o aceite". **Era falso.**
  `athlete-action` → `RENOVAR` grava só `quer_renovar` e `renovacao_em`: não
  exibe texto, não pede caixa de seleção, não grava `versao_regulamento`. O
  aceite só é colhido no `INSCREVER`. E dos **14** com `status='ativo'` (os 12 do
  roster **mais** os 2 pendentes de inclusão — ver a tabela das três contagens no
  rascunho do `CHANGELOG.md`), **nenhum** tem v03-12: 11 em v03-3, 1 v03-5,
  1 v03-8, 1 v03-11. Sem construir isto, a
  temporada nova roda **com preço diferente** e os atletas entram tendo aceitado
  textos de várias versões atrás, cujo único ato terá sido apertar "quero
  renovar". O re-aceite tem de ser **passo próprio e obrigatório**, anterior ou
  simultâneo à virada. *(Guardião Jurídico, 13/09/2026.)*

  **DECISÃO DO JULIANO, 18/09/2026: quem não re-aceitar NÃO sai do pareamento.**
  *"não tira do pareamento se não der o aceite, mantém."* O Jurídico tinha
  sugerido travar a participação na temporada nova até o aceite ser dado. O
  Juliano decidiu o contrário, e a decisão é dele: o atleta continua sendo
  pareado e jogando normalmente, com ou sem re-aceite.

  O que sobra como mecanismo, e é o que foi construído: o atleta **vê** o aviso
  ao abrir o app, com o texto em vigor e a caixa de aceite; o admin **vê** quem
  ainda não aceitou; e o aviso prévio sai por mensagem, com registro. Ninguém é
  impedido de jogar. A consequência a registrar, para não haver surpresa depois:
  **o Clube pode chegar à temporada nova com atletas jogando sob uma versão que
  não aceitaram** — o risco que o (c) e a visibilidade do admin existem para
  reduzir, e que não some com eles.

  **DECISÃO DO JULIANO, 19/09/2026: "segue".** Com essa ordem curta, coube a
  mim decidir três coisas no lugar dele durante a construção — registradas
  aqui, com o motivo de cada uma, para não passarem por decisão dele sem
  terem sido:
  1. **Construí o aviso prévio (c)**, na forma que o Jurídico recomendou —
     dois modos, mensagem a todos antes do carimbo e lembrete a quem falta
     depois. Não era obrigatório para destravar a virada (só (a) e (b) são
     pré-requisito técnico), mas o Cap. 12 promete o aviso e o item já estava
     especificado; construir junto evita uma segunda rodada de revisão.
  2. **Não construí o registro da data do carimbo** — é decisão de schema
     (coluna nova em `circuitos`, armadilha 4 do `CLAUDE.md`: sem grant ao
     `anon` na mesma migração, o app cai para todo mundo) e muda o que fica
     gravado permanentemente. Fica como gatilho separado (J5, acima), não
     decisão implícita numa sessão sem ele.
  3. **Reverti o `veFinanceiro` que uma versão anterior do `login-atleta`
     tinha devolvido** — a liberação do financeiro do organizador está
     retida até o 1º circuito vendido, por decisão do Juliano já registrada
     no `CHANGELOG.md` (08 e 07/09/2026). Publicar o `login-atleta` para
     corrigir o fail-closed do `PARTICIPAR` (0.10.18) não pode, de passagem,
     antecipar uma liberação amarrada a outro gatilho — mesmo que o campo já
     estivesse no fonte antes desta sessão.

  Quatro peças que faltavam na primeira redação deste item, sem as quais ele se
  improvisa na hora *(Jurídico, 14/09/2026)*:
  1. **O que exibe:** o bloco de transição do **Cap. 12**, não o resumo do portão
     de aceite. O resumo já carrega a frase que **tira** o desconto e não carrega
     a que **protege** — no re-aceite o atleta leria só a metade ruim.
  2. **O que grava:** `versao_regulamento`, `data_aceite_regulamento` e IP — os
     mesmos campos que o `INSCREVER` escreve. Re-aceite que não grava a versão
     deixa aberto exatamente o buraco que ele existe para fechar.
  3. **Onde entra na ordem:** **depois** do carimbo (antes, a tela mostraria o
     texto da v03-12 enquanto pede aceite da v03-13) e **antes** de parear ou
     cobrar na temporada nova. A sequência do item (e) não o inclui hoje.
  4. **O que acontece com quem recusa:** recusar **não é abandono** (sem −30 de
     rating, sem bloqueio de temporada — o Cap. 12 pune "abandono sem
     comunicação", e recusar pelo app É comunicação, mas quem recusa não tem de
     deduzir isso) e **não gera cobrança**. As duas garantias ditas no aviso.

  E uma inversão de ênfase que vale corrigir: **o re-aceite é a prova**, não o
  log de envio. `REGISTRAR_MENSAGEM_ENVIADA` prova que o Clube **declarou** ter
  enviado — é registro do próprio clube. O atleta clicando "aceito a v03-13"
  prova ciência melhor que qualquer log. O item (c) é camada de apoio; este é a
  espinha.

  **E um mérito que este item não reivindicava:** hoje o Clube **não consegue
  produzir o texto que nenhum dos 14 aceitou** — `docs/` só tem v03-12 e v03-13;
  v03-3, v03-5, v03-8 e v03-11 não existem como documento em lugar nenhum, só por
  arqueologia no histórico do `App.jsx`. Depois do re-aceite, todos ficam numa
  versão cujo texto existe e está assinado. Isso promove (b) de higiene ao item
  de maior valor de todo o 0.10.15.

  **(b2) Liquidar as pendências da temporada 1/2026 ANTES do carimbo.**
  Decisão do Juliano, 15/09/2026: *"nada muda do circuito atual, todas as
  mudanças se houver vão ser para as próximas etapas"*. Isso não é só política —
  tem consequência mecânica, e ela é a razão de este passo existir.

  A v03-13 promete que quem ingressou na 2ª etapa e ainda não quitou **paga os
  80%**. O app **não consegue cumprir essa promessa depois da virada**, por dois
  motivos somados: `percentual_entrada_meio` é **um número por circuito, não por
  atleta** (vira 100 para todo mundo), e o `NOVA_TEMPORADA` sobrescreve
  `pagamento_confirmado` com `pagamento_proxima_confirmado || false`
  (`admin-action:1236` e `:1337`) — ou seja, **a dívida da temporada que acaba
  deixa de existir no modelo**. Ninguém é cobrado a mais; a conta é que some.

  Havia **3 atletas não pagos** em 15/09/2026. Enquanto a temporada 1/2026 está
  aberta, o percentual do BH é 80 e a tela de registro de pagamento calcula
  certo. Depois do carimbo e da virada, não.

  **CONTEXTO QUE ENCOLHE ESTE ITEM, e que estava faltando aqui:** a temporada
  **1/2026 foi gratuita de propósito — foi a temporada de teste**. Decisão do
  Juliano, dita mais de uma vez. Por isso `desconto_global_pct = 100` e os **12
  pagamentos registrados têm todos `valor = 0`**. Os 3 não pagos (2 ativos,
  1 suspenso) devem **R$ 0**.

  Logo: "liquidar as pendências" aqui são **três marcações de valor zero, não
  três cobranças**, e a cláusula de não-retroatividade não protege ninguém na
  1/2026 — ela vale a partir da 2/2026, que é quando o preço passa a ser
  cobrado de verdade. O passo continua obrigatório mesmo assim, porque a
  marcação precisa existir **antes** do carimbo: depois da virada o flag some.

  **Portanto, na sequência:** conferir as pendências (contagem antes), marcar ou
  baixar cada uma sob a regra da v03-12 — "baixar" == a regra que o Cap. 12 já
  define, o atleta fica **retido até regularizar**, não é sanção nova —, conferir
  de novo (contagem depois), e só então carimbar.

  *(O contexto da temporada de teste faltava aqui, e a falta custou caro: quatro
  agentes debateram 80% contra 100% sobre uma temporada de graça. O guardião de
  Segurança chegou a mencionar o `desconto_global_pct = 100` de passagem, como
  "contexto que ninguém escreveu", e ninguém ligou os pontos. Antes de escrever
  regra sobre valor: ler o valor.)*

  *(Achado pelo supervisor do guardião de Regulamento, que foi conferir o outro
  lado da cláusula que o Jurídico tinha redigido. O `pagamentos` guarda o
  histórico, então o registro contábil sobrevive — o que zera é o "quem deve".)*

  **(c) Dar o aviso prévio — e provar que deu.** Não é cortesia: o portão de
  aceite já promete, no texto que os 14 assinaram, que *"o regulamento pode ser
  atualizado com aviso prévio"*. O ônus de provar que cumpriu é do clube.
  - **Forma:** grupo oficial de WhatsApp **e** aviso dentro do app. Só o grupo é
    frágil — mensagem em grupo se perde e não prova entrega.
  - **Prazo:** antes da abertura das inscrições da temporada nova, com folga para
    o atleta escolher **não** renovar. Sugestão: **15 dias**. Não é prazo legal;
    é o que torna o aviso efetivo (CDC art. 46).
  - **Conteúdo, os três:** o que muda; a partir de qual temporada; e que quem
    ingressou na 2ª etapa da temporada em curso não é cobrado a mais.
  - **Prova:** usar `REGISTRAR_MENSAGEM_ENVIADA` — o registro nasce no banco, com
    data, em vez de num print.

  **(d) Carimbar e virar na MESMA sessão.** O app mostra a versão do circuito ao
  vivo. No instante do carimbo, quem se inscrever no meio da temporada corrente
  já lê o texto novo — enquanto a v03-13 declara que a temporada em curso segue
  pela v03-12. A janela entre carimbar e virar tem de ser de minutos, não de
  dias. *(Guardião de Segurança.)*

  **(e) Ordem em relação à publicação:** o app novo tem de estar **no ar antes**
  do carimbo. O app que está no ar hoje trata "tem torneio" e "tem desconto de
  etapa" como a mesma chave; carimbar v03-13 com ele no ar faria o BH **perder o
  Cap. 10 da tela**. Ordem: publicar → conferir a tela → liquidar as pendências
  (b2) → avisar → carimbar → virar. *(Guardião do Regulamento.)*

  **Dentro do "publicar", a ordem das duas metades é: MOTOR PRIMEIRO, APP
  DEPOIS.** Eu tinha escrito o contrário no resumo, e estava errado — o guardião
  de Confiabilidade tinha dito motor primeiro e eu sobrescrevi. A comparação que
  eu não tinha feito:

  - **Motor primeiro (certo):** a trava já está no ar quando o app antigo, que
    ainda faz dispatch otimista, manda `NOVA_TEMPORADA`. O servidor recusa com
    409 **antes de arquivar ou apagar qualquer coisa**; a tela pisca "virada" por
    segundos e o `loadFromSupabase` desfaz. **Nada é escrito no banco.** Glitch
    visual, autolimitado, confinado à aba do admin.
  - **App primeiro (o que eu tinha dito):** o app novo — já com o modal correto —
    manda a ação para o motor **velho, que não tem trava**. A virada **acontece
    de verdade**: arquiva, apaga partidas e chaves, zera stats e grava
    `percentual_entrada_meio: 100` sem ler o regulamento declarado. **Irreversível.**

  Um glitch de tela que não escreve nada é estritamente menos grave que uma
  virada irreversível com preço incompatível com o regulamento declarado.
  *(Supervisor do guardião de Confiabilidade, 15/09/2026.)*

  **(f) Decisão em aberto, dois guardiões discordam.** O Jurídico quer trocar o
  cabeçalho do `REGULAMENTO_TENIS_DE_MESA_v03-12.md` de "Versão vigente" para
  "Versão histórica — vigorou até a temporada 1/2026" no dia do carimbo, porque
  o rótulo passa a mentir. O Curador diz para **não** mexer: o v03-12 está
  intocado de propósito, é o registro do que os atletas aceitaram, e o padrão do
  projeto é o texto **novo** declarar o que substitui. **Decisão do Juliano.**

- **0.10.16 — Não existe tela para dar desconto a um atleta.** Gatilho: **junto
  com 0.10.15**, e antes de afirmar que a regra nova está em pé.
  `DEFINIR_DESCONTO_ATLETA` está no motor, testada e na allowlist do organizador
  — e **não existe em tela nenhuma**. Enquanto o desconto de 80% era automático
  isso não doía (era o 0.6.8, adiado). Agora dói: depois de 12/09 é o **único**
  mecanismo declarado para conceder desconto ou isenção, e o texto que o atleta
  aceita **promete** que "eventual desconto é decisão exclusiva do organizador".
  Prometemos no contrato uma coisa que o app não consegue fazer. O contorno que
  existe (campo "Desconto individual (%)" ao registrar pagamento manual) grava
  `desconto_pct_aplicado` **naquele pagamento**, não em `atletas.desconto_pct` —
  então o atleta **nunca vê o preço combinado antes de pagar**, e não há isenção
  persistente. *(Guardião de Operações, 13/09/2026.)*

- **0.10.20 — ✅ FEITO (19/09/2026, no fonte — não publicado). A virada de
  temporada não pedia confirmação-com-nome.** Construído junto do 0.10.15, que
  é quando a trava sai da frente; sobe no mesmo pacote. O texto abaixo é o
  registro do porquê.
  O `CLAUDE.md` estabelece o padrão da casa: *"mudança destrutiva pede
  confirmação-com-nome (digitar o nome do circuito)"*, e o `CancelarCircuitoCard`
  já o implementa (`App.jsx:7313-7398`). A `NOVA_TEMPORADA` **não** — é a ação
  mais destrutiva do app (arquiva o ranking, apaga partidas e chaves, zera stats
  de todos os ativos, **não pode ser desfeita**) e hoje está protegida só por dois
  botões num modal. Não bloqueava agora porque a trava do regulamento impede
  qualquer virada do BH; vira a única barreira no dia em que a trava cair — e é
  exatamente por isso que foi fechado antes de a trava cair.
  *(Guardião de Operações, por iniciativa própria; o supervisor dele condicionou
  o APROVADO a este registro — eu tinha deixado o achado sem levar ao documento.)*

- **0.10.21 — `DEFINIR_FINANCEIRO` muda o preço da temporada ABERTA sem olhar o
  regulamento.** Gatilho: **antes de nomear o 1º organizador**, ou antes de
  afirmar em qualquer lugar que "o preço só muda com o carimbo".

  A trava da Onda 0.10 protege a **virada** (`NOVA_TEMPORADA` recusa 409 enquanto
  o circuito declarar uma versão que promete desconto). Ela **não protege o
  preço**. O `DEFINIR_FINANCEIRO` escreve `percentual_entrada_meio` direto na
  `configuracao` — a tabela viva da temporada em curso do BH — **sem checar
  `regulamento_versao` em momento nenhum**. É a mesma ação cujo defeito (J1)
  disparou metade desta onda: consertamos "campo vazio não vira número
  inventado", e não tratamos "esta ação muda o preço da temporada aberta a
  qualquer hora, sem carimbo, sem trava, fora da sequência do 0.10.15".

  **O item (d) do 0.10.15 não cobre isto** — ele fecha a janela entre carimbar e
  virar, e este caminho nem passa por ela.

  **Severidade hoje:** baixa, e por configuração, não por código.
  `org_ve_financeiro` do BH está `false`, então só o super-admin alcança a ação
  no BH. Nada no código impede o próprio Juliano de mudar o percentual da
  temporada 1/2026 amanhã, sem querer, sem que apareça em lugar nenhum que isso
  contraria o texto que os atletas aceitaram.

  **Duas saídas, e a escolha é do Juliano:** (a) espelhar a trava — recusar
  baixar o percentual do BH abaixo do que a versão declarada promete, enquanto
  ela estiver em `VERSOES_COM_DESCONTO_ETAPA`; ou (b) aceitar como está, e então
  **isto fica registrado como confiança operacional no super-admin, não garantia
  de código** — e ninguém pode escrever depois "o app garante que o preço só muda
  com o carimbo", porque a linha que sustentaria essa frase não existe
  (`CLAUDE.md`, regra 6).

  *(Levantado pelo guardião de Segurança (M4) e, independentemente, pelo
  supervisor do Jurídico, que o classificou como a resposta que faltava à
  pergunta "existe caminho em que alguém pague diferente do que aceitou?".)*

- **0.10.22 — O atleta logado não tem como reler o regulamento.** Gatilho:
  **antes do aviso prévio do 0.10.15(c)** — é o mesmo momento e o mesmo público.
  **Contagem atualizada em 19/09/2026 (o item continua ABERTO).** Eram **dois**
  pontos de entrada da `RegulamentoView`; hoje são **três**, e o terceiro não
  fecha o item:
  - `App.jsx:1595` — link "Regulamento oficial" da tela de login;
  - `App.jsx:1690` — "Ver regulamento" do fluxo de inscrição;
  - `App.jsx:9897` — **novo**, dentro da `ReAceiteRegulamentoCard` (0.10.15(b)).

  Os dois primeiros seguem **inalcançáveis depois do login**. O terceiro é
  alcançável logado, mas **condicional**: o card só renderiza para quem tem
  `versao_regulamento` diferente da vigente do circuito. Quem está **em dia** —
  o que inclui *todo mundo* depois do primeiro re-aceite, e é justamente o
  estado em que a pessoa quer conferir o que aceitou — continua sem porta. Quem
  já é do clube e está em dia precisaria **deslogar** para ler o texto que
  aceitou. (As duas primeiras linhas diziam `:1575` e `:1670`; o arquivo andou.)

  Isso é mais grave do que "a cláusula de transição só aparece para quem abre o
  Cap. 12": a cláusula **não tem porta de entrada nenhuma** a partir de onde o
  atleta logado está — e o atleta logado que vai renovar é exatamente o grupo
  que ela protege. Some-se a isso que a `RenovacaoCard` mostra só o preço final
  calculado, sem versão de regulamento e sem aviso de que algo mudou.

  **Conserto:** um caminho **incondicional** para a `RegulamentoView` a partir
  da área do atleta — o `:9897` já provou que a tela recebe os parâmetros certos
  de dentro do logado (`versao`, `sistema`, `circuitoNome`); falta só um ponto
  de entrada que não dependa de a versão estar divergente.
  Barato, e destrava o 0.10.15(c) — não adianta avisar "mudou o regulamento" se
  a pessoa não consegue abrir o regulamento.

  *(Guardião do Atleta, 15/09/2026, respondendo a uma pergunta do supervisor
  dele. Ele varreu os pontos de entrada em vez de supor.)*

- **0.10.23 — ✅ RESOLVIDO em 29/09/2026 (no fonte).** *Trocar de circuito e salvar o
  financeiro na mesma janela grava o preço do circuito errado.*
  `trocarCircuito` mudava `circuitoSelId` **antes** da carga. Como o `AdminFinanceiro`
  tem `key={circuitoSelId}`, ele **remontava na hora** com o id novo e os preços
  velhos — e salvar nessa janela gravava o preço de um circuito no outro. É a tela em
  que o erro custa dinheiro, e só existe com dois circuitos.
  **Conserto:** `circuitoAtivo` continua mudando antes (é ele que a camada de dados
  consulta), e `circuitoSelId` passou a mudar **depois** da carga — a tela remonta uma
  vez só, já com os dados certos. Durante a carga o seletor mostra o circuito
  anterior, que é honesto: é o que ainda está na tela.
  *Descrição original, mantida como registro:* Gatilho: **antes de existir o 2º circuito.**
  `trocarCircuito` (`App.jsx:4953-4963`) faz `setCircuitoSelId(circ.id)` **antes**
  do `await loadFromSupabase()`. Como `AdminFinanceiro` tem `key={circuitoSelId}`
  (`:6604`), ele remonta na hora e o `useEffect` de pré-preenchimento (`:6646`)
  enche os campos com o `state` daquele instante — ainda o do circuito
  **anterior** — enquanto o `chamarAdminAction` já aponta para o novo. Salvar
  nessa janela grava o preço do circuito A sobre o B.

  Janela de um round-trip, não de um frame, e **inalcançável hoje**: existe 1
  circuito, e `trocarCircuito` retorna cedo se o id for o ativo. Conserto de uma
  linha: mover o `setCircuitoSelId` para depois do `await`, junto do
  `setCircuitoAtivo` que já é revertido no `ok === false`.

  *(Supervisor do guardião de Segurança, 15/09/2026 — achado ao tentar salvar um
  achado maior que tinha caído na verificação. Ele registrou o próprio erro com a
  mesma precisão: o `grep` dele era sensível a maiúscula, não casou com
  `setDescGlobal`/`setPctMeio`, e ele leu a ausência de resultado como prova de
  ausência de código.)*

- **0.10.24 — ✅ RESOLVIDO em 29/09/2026 (no fonte). Os cinco níveis.** *O desempate
  do Sistema B está protegido em 3 dos 5.*
  Faltavam o **confronto direto** (nível 3) e o **saldo de sets** (nível 5) — este
  último "de fato descoberto": removê-lo deixava a bateria verde.
  **O que fez os dois novos pares funcionarem, e é a lição:** cada nível só é testável
  se ele **contrariar** o nível seguinte. No par do confronto direto, quem vence o
  duelo tem o aproveitamento **pior** — sem isso o aproveitamento decidiria sozinho e
  a mutação ficaria verde (já aconteceu aqui antes). No par do saldo de sets, os ids
  são de propósito ao **contrário** da ordem esperada, porque o último desempate é por
  id: com ids na ordem natural, remover o saldo de sets não mudaria nada.
  **4 mutações, 4 vermelhas** — remover e inverter cada um dos dois níveis.
  *Descrição original, mantida como registro:*
  Gatilho: **o dia em que o primeiro circuito de pontos abrir temporada** — o
  mesmo do 0.10.18.
  O cenário novo da virada do Sistema B discrimina **pontos → menos W.O. culposo
  → aproveitamento**, cada um com mutação que acende. Faltam dois níveis do
  `cmpRankingB` (`admin-action:392`):
  - **confronto direto** (nível 3): a função `confrontoDiretoDB` **já está
    discriminada** no bloco do Sistema A — lá, remover o nível acende. O que
    falta é provar a presença dela **na cadeia do B**, não a função em si.
  - **saldo de sets** (nível 5): `saldoSetsB` é exclusivo do Sistema B e está
    **de fato descoberto**. Remover o nível hoje deixa a bateria verde.

  Não bloqueia porque o Sistema B **não tem circuito em produção** — o próprio
  comentário do motor o chama de "inerte pro BH até a Fatia 2". Mas é débito
  conhecido, e a regra que a bateria já aplica ao `PARTICIPAR` (0.10.18) vale
  aqui: débito sem registro é débito esquecido.

  **A regra de teste que saiu desta rodada, e que generaliza:** cenário que
  discrimina N níveis roda **N mutações, inclusive a do primeiro** — a intuição
  de que "o nível primário obviamente decide" foi exatamente o que falhou três
  vezes aqui (a ordem de inserção acidental, o confronto direto comendo o
  aproveitamento, e o nível dos pontos do Sistema B). Vale para toda guarda em
  cadeia: permissões, validação de payload, desempates.

  *(Supervisor do guardião de Regulamento, 3ª rodada, condicionando o APROVADO a
  este registro.)*

- **0.10.17 — ✅ RESOLVIDO em 29/09/2026 (migração aplicada em produção).** *O banco
  ainda aplica a regra que o regulamento removeu.* As colunas
  `percentual_entrada_meio` de `circuitos` e `configuracao` tinham **`DEFAULT 80`** —
  a regra abolida em 12/09, esperando a primeira linha criada por um caminho que
  esquecesse o campo. Agora **`DEFAULT 100`**, conferido depois de aplicar.
  A migração só mexe no default: **nenhuma linha existente foi tocada**.
  **Sobra um valor de dado:** o BH ainda tem `80` gravado. Tentei corrigir por SQL e
  a trava de escrita recusou — corretamente. É um campo na aba Financeiro, e fica
  para o Juliano.
  *Descrição original, mantida como registro:*
  Gatilho: **antes do próximo `CRIAR_CIRCUITO`**. `circuitos.percentual_entrada_meio`
  e `configuracao.percentual_entrada_meio` têm `DEFAULT 80` em produção
  (conferido em 13/09/2026). O motor grava 100 explícito, e isso está asseverado
  — mas qualquer linha inserida sem a coluna pega 80 do banco. Migração de uma
  linha: `SET DEFAULT 100` nas duas. *(Guardiões do Regulamento e de Segurança.)*

- **0.10.18 — ✅ FEITO (19/09/2026, no fonte — não publicado). O `PARTICIPAR`
  do `login-atleta` gravava aceite sem saber a versão.**
  A guarda está em `login-atleta/index.ts` (hoje `:266-276`): lê
  `String(circ.regulamento_versao ?? "").trim()`, recusa **409
  `versao_regulamento_indisponivel`** se vazio — colocada junto das outras
  guardas do circuito, **antes do backfill de CPF**, para uma tentativa recusada
  não chegar a registrar dado pessoal — e o insert em `circuito_atletas` (`:328`)
  passou a carimbar a variável em vez de `circ.regulamento_versao || null`.
  Isso muda o gatilho do 0.10.19: **o `login-atleta` deixou de estar fora do
  pacote** (ver abaixo). O texto original do achado segue como registro.

  Gatilho original: **antes do primeiro circuito não-BH abrir inscrições.**
  `login-atleta/index.ts:314` (numeração de antes do conserto) gravava
  `aceite_regulamento: true` com
  `versao_regulamento: circ.regulamento_versao || null`. Com a versão ausente,
  nasce um **recibo de consentimento que não aponta para texto nenhum**. É o
  mesmo defeito que a Onda 0.10 fechou no `athlete-action` (que agora recusa
  409), na função irmã — e o `PARTICIPAR` é um fluxo de aceite de verdade: é o
  card "Entre em outro circuito aberto reusando o seu cadastro".

  **Por que não foi corrigido junto — razão VENCIDA em 19/09/2026:** o
  `PARTICIPAR` recusa o BH por construção (`circ.slug === "bh"` → 400) e não
  existe 2º circuito, então era inalcançável. Corrigi-lo obrigaria a publicar o
  `login-atleta`, que carregava uma mudança de escopo alheio (`veFinanceiro`).
  **Essa objeção caiu quando o `veFinanceiro` foi revertido do arquivo** — sem
  a carona, publicar o `login-atleta` passou a custar só o que ele mesmo mudou.

  **Conserto:** a mesma guarda do `INSCREVER` — `String(circ.regulamento_versao
  ?? "").trim()`, recusar 409 se vazio, **antes** do insert em
  `circuito_atletas`, e carimbar a variável. Nasce com asserção e mutação.

  **Registro de honestidade:** a bateria afirmava que esta função "segue
  fail-closed — as duas funções concordam agora". Era falso nas duas metades.
  Achado pelo guardião de Segurança em 14/09/2026; a asserção foi reescrita para
  dizer o que o código faz, e agora exige que este item continue existindo aqui.
  *(Segurança A1; mesmo achado do Regulamento C3.)*

- **0.10.19 — ⚠️ SUPERADO em 19/09/2026. O `login-atleta` ficou fora do pacote
  da Onda 0.10 (16/09) de propósito — mas voltou para dentro.**
  Gatilho original: **quando alguém for publicar o financeiro do organizador.**

  **O que mudou.** Escrito em 16/09, este item dizia "o arquivo **não foi
  tocado** nesta onda". **Isso deixou de valer:** em 19/09 o `login-atleta`
  recebeu a guarda fail-closed do `PARTICIPAR` (0.10.18) — que é assunto da
  própria Onda 0.10 — e, no mesmo movimento, **perdeu** o `veFinanceiro` que era
  a única razão de ele estar de fora. A carona foi desfeita em vez de
  embarcada: ver a decisão 3 registrada dentro do 0.10.15.

  Resultado: o `login-atleta` **sobe com o pacote, como v8 → v9**, e o que ele
  carrega agora é exatamente o assunto da onda, com nome próprio no resumo — que
  era a condição que este item exigia. O que **continua** amarrado ao gatilho
  original é só o **financeiro do organizador** (`org_ve_financeiro` /
  `veFinanceiro`): esse não entra, e o 0.10.6 registra o que falta dele.

  **Texto original, como registro do critério** (ele continua certo; só não se
  aplica mais a este arquivo): o que o faria subir como "v9" era o repositório
  estar à frente do ar desde o pacote anterior, e o que estava à frente era
  **funcional e de outro assunto** — o `LOGIN_ORGANIZADOR` lia
  `org_ve_financeiro` e devolvia `veFinanceiro`, que o app usa para mostrar ou
  esconder a aba "Pagam." do organizador. Nada na 0.10 dependia disso, e o
  efeito é nulo (`org_ve_financeiro = false` no único circuito, e o BH não
  admite organizador). Entraria de carona numa onda sobre regulamento, sem
  asserção e sem constar do resumo aprovado — se desse errado, ninguém
  procuraria a causa ali. Quando subir, sobe com nome próprio.
  *(Segurança C1; o Juliano foi avisado e não objetou. Superação registrada
  pelo Curador em 19/09/2026.)*

## Onda 1 — Piloto real ⬅️ **é aqui que estamos**

**Abrir um 2º circuito de verdade** (Sistema B, outra cidade), com atletas
reais, e rodar uma temporada curta. É ação do Juliano — o código e o dado já
estão destravados.

É o teste que nenhum harness substitui: descobre o que quebra na operação, não
no cálculo. Tudo na Onda 2 fica melhor decidido depois dele.

### ✅ O PILOTO COMEÇOU — e já cobrou o que nenhuma auditoria tinha cobrado

**Atualizado pelo Curador em 12/10/2026.** O 2º circuito **existe e tem gente
dentro**: `slug` **`bh2`**, nome **CIRCUITO BH 2**, **Sistema B**, regulamento
**`vB-01`**, `valor_temporada` **R$ 50,00**, `desconto_global_pct` **0**, fase
**`inscricoes`**, **3 atletas** inscritos — conferido por mim no banco nesta data.
**1ª etapa em 01/11/2026.** O texto acima ("nenhum segundo circuito real rodou
ainda", "existe 1 circuito no banco") estava escrito para o mundo de 07/09 e
**ficou falso**; fica como registro.

⚠️ **E a lição transversal do piloto, em uma linha:** os três defeitos de maior
consequência desta fase — o botão de criar circuito mudo (`7f8a42f`), os dois cards
que se contradiziam (`696b220`) e o **preço R$ 0,00** — foram achados **em uso real
pelo Juliano**, *depois* de oito duplas de guardião e supervisor passarem pelas
mesmas telas. **Auditoria lê o que está escrito; uso descobre o que não está.**
Nenhum dos três exigia cálculo: exigia alguém tentando usar.

Os itens abaixo são o que o piloto abriu. Numeração **1.x**, livre de colisão
(conferido: nenhum `1.x` existia neste arquivo — a colisão de 19/09 não se repete).

- **1.1 — ⚖️ Direito de arrependimento (CDC art. 49) não existe no `vB-01`.**
  **Com gente pagando e 1ª etapa em 01/11/2026, este é o item mais urgente da
  lista.** A inscrição é contratada **a distância** (pelo app), o que dá ao atleta
  **7 dias corridos** para desistir e receber **todo** o valor de volta, inclusive
  o que já foi pago. O `vB-01` **não tem cláusula de reembolso nenhuma** e o app
  **não tem caminho de estorno para o atleta** — o `ESTORNAR_PAGAMENTO` existe no
  `admin-action`, mas é ação do organizador, sem prazo, sem registro de motivo e
  sem nada na tela do atleta que prometa o direito.
  ⚠️ **E o conserto NÃO é editar o `vB-01`** — ver 1.2 e a regra 7: o `vB-01`
  **já tem 3 aceites gravados**. Direito do CDC **vale mesmo sem estar escrito**
  (é lei, não contrato), então o risco imediato é de **operação** (não saber o que
  fazer se alguém pedir), não de nulidade. Precisa de: decisão do Juliano sobre o
  procedimento, texto numa **versão nova** (`vB-02`) com re-aceite, e um caminho na
  tela. **Guardião Jurídico obrigatório.**

- **1.2 — ⛔ O `vB-01` SAIU DA JANELA DE EDIÇÃO — a regra 7 agora morde.**
  **Isto não é uma tarefa, é uma TRAVA, e está aqui para ninguém tropeçar nela.**
  Conferido por mim no banco em 12/10/2026, com a consulta que o `CLAUDE.md` torna
  obrigatória antes de editar qualquer regulamento:

  ```
  select c.slug, ca.versao_regulamento, count(*) from circuito_atletas ca
    join circuitos c on c.id = ca.circuito_id group by 1,2;
  ```
  | slug | versão | qtd |
  |---|---|---|
  | bh | v03-3 | 8 |
  | bh | **v03-13** | **4** |
  | bh | v03-12 | 1 |
  | bh | v03-11 | 1 |
  | bh | v03-5 | 1 |
  | bh2 | **vB-01** | **3** |

  O acervo afirmava, em `docs/curadoria-indice-app-tenis-de-mesa.md`, que *"o
  `vB-01` tem **ZERO** aceites gravados … e é por isso que aquela edição pôde ser
  feita **no lugar**, sem versão nova — regra 7"*. **Isso venceu.** Três atletas
  reais seguram o recibo do `vB-01`. ⇒ **`docs/REGULAMENTO_vB-01.md` e o texto do
  Sistema B na `RegulamentoView` estão CONGELADOS.** Correção de conteúdo entra em
  **`vB-02`**, com aviso prévio e re-aceite. *(E note o efeito colateral do
  gerador: como o `.md` é **gerado** da tela, editar a tela "só para melhorar o
  texto" muda retroativamente o que 3 recibos provam.)*
  **Também venceu:** a `v03-13` **foi carimbada** no BH (`circuitos.bh.
  regulamento_versao = v03-13`, 4 aceites) — o acervo dizia "ainda não é a versão
  do BH". O **0.10.15** pode ser revisitado como concluído na parte do carimbo.

- **1.3 — ✅ RESOLVIDO EM 07/11/2026 (o relato abaixo é o diagnóstico de 12/10,
  mantido como registro; a resolução está no fim do item). A TELA DOS MESES
  ESTAVA NO AR FALANDO COM UM MOTOR QUE NÃO ENTENDIA O CAMPO — e ela dizia
  "✓ Meses salvos".** O Juliano **acredita** ter configurado
  novembro, dezembro e fevereiro para o `bh2`. **`circuitos.meses_temporada` do
  `bh2` está `null`** (conferido por mim no banco, 12/10). **Com a 1ª etapa em
  01/11, isto desloca o prazo de rodadas de atletas reais.**

  **É a armadilha "o fonte pode não ser o que está no ar", com uma vítima nova.**
  A cadeia, medida e não deduzida:
  1. `admin-action` **v65** foi publicada em **03/10/2026 07:27:49**;
  2. o commit que ensina o motor a ler `mesesTemporada` (`9da18e4`) é de
     **03/10/2026 20:55:39** — **13h28 DEPOIS** — e **nunca foi publicado**;
  3. **prova direta, não inferência:** o corpo da função **no ar** (lido via
     `get_edge_function`) tem **ZERO** ocorrências de `mesesTemporada` e de
     `meses_temporada`, contendo `escalaCirculo` 3× (o que prova que é a v65
     íntegra, da onda de 29/09, e não um arquivo truncado);
  4. o **app** da tela dos meses (`0cdb524`) **está no ar** — `origin/main` =
     `HEAD`, e `git push` é publicar;
  5. o motor velho **ignora campos que não conhece** ⇒ grava nada e **responde
     sucesso**;
  6. **e o `catch` da tela é CÓDIGO MORTO:** `salvar()` faz
     `try { await dispatch(...) } catch { setMsg("✗ …") }`, mas
     **`dispatchAndSync` NUNCA lança** — ele captura e **devolve**
     `{ ok: false, erro }`. O ramo de erro é inalcançável, então
     `setMsg("✓ Meses salvos.")` roda **sempre**. *(O próprio `App.jsx` já
     documenta isso em outro ponto, `:10089`: "`dispatchAndSync` NUNCA lança".
     O conhecimento existia no arquivo e não chegou a esta tela.)*

  **Conserto:** publicar `admin-action` **v65 → v66** (o código já está commitado)
  **e** fazer a tela ler o `{ ok }` que `dispatchAndSync` devolve, em vez de
  esperar uma exceção. **Decisão do Juliano** — ver o aviso no fim da entrada de
  rascunho do `docs/CHANGELOG.md`.
  ⚠️ **Lição de método, e é a parte que escala:** as **14 asserções** de `0cdb524`
  dizem cobrir *"o caminho inteiro — banco → leitura → estado → reducer → tela →
  ação do motor"*, incluindo *"o nome do campo bate dos dois lados"*. **Todas
  verdes, e todas sobre o FONTE.** Asserção de paridade entre app e motor compara
  dois arquivos do repositório — **ela não sabe qual versão está no ar.** Ver
  `docs/GOVERNANCA_AGENTES.md`.

  ✅ **FECHADO EM 07/11/2026, nas duas metades — e elas levaram 25 dias de
  diferença.** A do **motor** subiu em 16/10 (`admin-action` v65 → v66 → **v67**,
  que é a versão no ar hoje, conferida com `npm run motor:listar`, não presumida):
  o motor passou a ler `mesesTemporada`. A da **tela** é de hoje: o `salvar()` do
  card agora faz `const r = await dispatch(...)` e, em `!r || r.ok === false`,
  escreve *"✗ Não foi possível salvar — os meses continuam como estavam"* e
  **sai** antes do visto. 6 asserções novas em `testes/erros-na-tela.mjs`, 3
  sabotagens, as 3 vermelhas. Ver `docs/CHANGELOG.md` 07/11/2026.
  ⚠️ **O que NÃO foi fechado junto, e é decisão dele:** `circuitos.meses_temporada`
  do `bh2` hoje é `[11, 12, 1]` — a 1ª etapa começou em **01/11** e as rodadas 1 e
  2 **já carregam prazo próprio gravado** (15/11 e 27/11), então o campo não
  afeta nada já jogado. Mas o Juliano disse em 07/11 que **não haverá rodada em
  janeiro**, e o `AVANCAR_RODADA` tira o mês **desta lista** (`mesDoPar`,
  `admin-action:1021`), não da data do clique — ou seja, trocar para
  `[11, 12, 2]` é o que faz a rodada 5 cair em fevereiro. **Não mexi no banco por
  fora de propósito:** agora que a tela diz a verdade, o lugar certo de fazer
  isso é o card, e o "✓" passa a valer como prova.

- **1.3b — ⛔ O `RENOVAR` FICOU PARA TRÁS NA TROCA DA PORTA.** Em 15/11/2026 a
  porta do app passou a ser o VÍNCULO com o circuito (`temAcessoAoApp`, no
  `login-atleta`). O `RENOVAR` do `athlete-action` **não** acompanhou: ele ainda
  faz `select("status").from("atletas")` e recusa com *"Apenas atletas ativos
  podem renovar"* (`athlete-action:631-634`). **Achado pelo Guardião de
  Confiabilidade na revisão da própria onda**, e registrado aqui porque sem isto
  a frase "a porta passou a ser o vínculo" promete mais do que o conjunto cumpre.
  **O efeito concreto:** se a promoção da identidade global falhar de novo — que
  é exatamente o defeito que a onda existe para neutralizar — o atleta passa a
  CONSEGUIR entrar no app e continua travado na renovação da temporada.
  **E tem um segundo defeito no mesmo lugar, que eu vi ao conferir:** o `RENOVAR`
  pergunta pelo status GLOBAL e **não confere vínculo com o circuito** em que a
  renovação está sendo pedida — ao contrário do `ACEITAR_REGULAMENTO`, dez linhas
  acima, que confere (`:615-618`). A pergunta certa é a mesma das duas: *esta
  pessoa é membro ativo DESTE circuito?*
  **Por que não entrou na onda:** consertar obriga a publicar o `athlete-action`
  (v24 → v25), que é a função do **ENVIAR_PLACAR** — em uso agora, com a rodada 2
  do bh2 aberta até 27/11. A onda da porta sobe só o `login-atleta`. **Decisão do
  Juliano.**
  **Janela natural:** antes da virada de temporada, que é quando o `RENOVAR` passa
  a ser chamado. Hoje ele não é usado: o BH encerrou e o bh2 está no meio da 1ª.
  *(Vizinhos medidos na mesma revisão, SEM impacto para o atleta, porque vivem no
  caminho do organizador: `circuito-dados:160` e `comprovante-url:57` também leem
  o status global.)*

- **1.3c — ⚠️ A PORTA NOVA DECIDE QUEM ENTRA; ELA NÃO EXPULSA QUEM JÁ ESTÁ
  DENTRO.** Levantado pelo Supervisor de Confiabilidade em 15/11/2026, ao revisar
  a própria onda que trocou a porta. **Não é regressão** — já era assim antes —,
  mas eu tinha escrito no código que o `SESSAO` era *"o portão DE VERDADE"*, e
  isso é falso. Está corrigido no comentário; fica aqui o que ainda não existe:
  1. **Sessão viva não é revogada.** Quem perde acesso (vínculo suspenso,
     reprovado ou arquivado) continua com o token valendo: `athlete-action` e
     `circuito-dados` validam o token por conta própria e **não** consultam a
     porta. E quando o `SESSAO` falha, a tela **preserva** a lista guardada em vez
     de deslogar — de propósito, para falha transitória de rede não derrubar
     ninguém. Conserto certo: apagar as linhas de `atleta_sessao` do atleta no
     momento em que o vínculo deixa de ser ativo (`INSCRICAO_VALIDAR` reprovando,
     `ARQUIVAR_ATLETA`, suspensão pelo `EDITAR_ATLETA`).
  2. **O login por biometria não pergunta à porta.** Ele entra pelo roster local.
  3. **O `PARTICIPAR` concede a própria porta.** Ele insere o vínculo já com
     `status: "ativo"` (e `pendente_circuito: true`), então quem entra num 2º
     circuito por ali ganha acesso ao app **na hora**, sem aprovação de ninguém.
     Não é laço — a guarda da porta roda **antes** do insert (`:405` antes de
     `:615`), então quem não tinha acesso não chega a criar o vínculo. Mas é
     **decisão de regra de negócio**: hoje, quem for suspenso no bh2 e entrar num
     3º circuito reabre o próprio acesso. **Decisão do Juliano.**
  4. **A porta nova depende do espelho `circuito_atletas`, e no BH ele é
     *best-effort*** (ver "escrita dupla" no CLAUDE.md). Se o espelho falhar, um
     atleta aprovado no BH fica trancado para fora. **Medido em 15/11/2026: 15
     atletas, 25 vínculos, nenhum sem espelho** — risco hoje é zero, mas é o
     mesmo formato de defeito que esta onda existe para matar, agora do outro
     lado. Vale uma asserção de consistência, ou tornar o espelho obrigatório.

- **1.3d — 🔴 TRÊS PORTAS DO `athlete-action` E DO `circuito-dados` ACEITAM
  `circuitoId` DO CLIENTE SEM CONFERIR VÍNCULO — e duas delas sem credencial
  nenhuma.** Achado pelo **Guardião de Segurança em 15/11/2026**, rodando as Edge
  Functions de verdade, ao auditar a troca da porta. **Nenhuma é introduzida por
  aquela onda** — todas são anteriores. Estão aqui porque ele as mediu e porque
  a onda muda o **peso** da primeira.
  1. **`RENOVAR` fabrica vínculo em circuito alheio, por anônimo.**
     `POST athlete-action {"acao":"RENOVAR","payload":{"athleteId":"<id público>",
     "circuitoId":"<circuito alheio>","quer":true}}` — **sem token e sem PIN** —
     responde **200** e **cria** uma linha em `circuito_atletas`. A única guarda é
     `atletas.status !== "ativo"` (`athlete-action:634`), que é o status global de
     quem o chamador escolher; os ids dos atletas são **públicos no ranking**. O
     mecanismo é o `upsert` com `onConflict` do `mirrorSazonal` — o mesmo que o
     `admin-action:517-521` já descreve por escrito e que foi consertado **só** no
     `APLICAR_WO`.
     ⚠️ **Por que não é crítico hoje, e por que virou urgente mesmo assim:** o
     atacante **não controla o `status`** (o objeto é montado no servidor e passa
     pelo `seasonalOnly`), então a linha nasce no **DEFAULT da coluna**, que é
     **`'pendente'`** — medido em produção. E `pendente` **não abre a porta**.
     Mas a onda de 15/11 promoveu `circuito_atletas.status` a **estado de
     autenticação do app**: a porta está **a um `DEFAULT` de distância** de ser
     forçável por anônimo.
     ⚠️ **EU ESCREVI AQUI QUE "a bateria passou a prender esse default" E ERA
     FALSO** — o Supervisor de Segurança mediu e devolveu. A asserção que eu
     tinha escrito guardava só o lado **consumidor**; o **produtor** ficava solto,
     e acrescentar `status: "ativo"` ao `RENOVAR` deixava a bateria **verde**. Era
     a 17ª mutação da onda e a única verde. O que prende agora (`5bis-B`) é o
     invariante de que a mitigação de fato depende: **o `RENOVAR` nunca escreve
     `status`** — mutação conferida, vermelha. O `DEFAULT` em si continua
     **não** modelado pelo banco de teste: ver **1.3e**.
     **Conserto:** exigir token + vínculo neste circuito, no molde do
     `ACEITAR_REGULAMENTO` (`athlete-action:615-618`), que faz certo dez linhas
     acima. E `grep -rn RENOVAR testes/*.mjs` dá 3 linhas, **todas comentário ou
     fatia de fonte**: o `RENOVAR` não tem teste de comportamento nenhum.
  2. **`CANCELAR_WO` apaga pedido de W.O. de qualquer circuito, por anônimo.**
     `athlete-action:695-708`: sem token, sem `athleteId`, com o `circuitoId`
     vindo do payload. **Destruição silenciosa de dado alheio, alcançável hoje.**
  3. **`circuito-dados` deixa entrar com vínculo de QUALQUER status.**
     `ehMembroOuOrg` (`:80-85`) seleciona `atleta_id` e faz `if (mem) return true`
     — **ignora o `status`**. Serve linha `pendente`, `reprovado`, `suspenso`.
     Combinado com (1): fabrica-se a linha `'pendente'` num circuito **privado** e
     lê-se o ranking inteiro e todas as partidas dele.
  *(E um quarto, menor, no mesmo relatório: `circuito-dados:160` ficou com a porta
  VELHA — gateia em `atletas.status` global no caminho telefone+PIN, e responde
  `circuito_privado`, que é a explicação errada. Falha para o lado fechado. Inerte
  hoje porque os 15 atletas estão `'ativo'` e os dois circuitos são públicos.)*

- **1.3e — 🧪 DUAS DÍVIDAS QUE A AUDITORIA DA PORTA DEIXOU MEDIDAS.** Ambas do
  Supervisor de Segurança, 15/11/2026, e ambas deliberadamente **fora** daquela
  onda.
  1. **O banco de teste não modela `circuito_atletas.status DEFAULT 'pendente'`.**
     Tentei acrescentar `status: () => "pendente"` a `PADROES_DO_BANCO`
     (`testes/ferramentas.mjs:117`) e **6 asserções do rodízio de bye ficaram
     vermelhas** — fixtures antigas dependem de `status` indefinido. O default
     está **certo** (é o mesmo espírito do `rejeitado`/`validado`/`calculado` que
     já mora ali pelo mesmo motivo); o que ele desmascara é fixture incompleta.
     Reverti e protegi o invariante por outro caminho. **Fazer com calma**, porque
     mexe no instrumento de que toda a bateria depende, e não na véspera de uma
     subida com rodada aberta.
  2. **Não existe banimento de plataforma acionável por organizador.** `status`
     está em `SEASONAL_COLS`, então o `ARQUIVAR_ATLETA` (`admin-action:1625`)
     roteia pelo `writeAtleta` e, **fora do BH, escreve só o vínculo** —
     `atletas.status` fica `'ativo'`. Ele provou rodando: arquivar num circuito
     devolve 200, o global não muda, e com um segundo vínculo ativo a pessoa
     entra. Com o BH encerrado e **10 dos 15 atletas em dois circuitos**, a única
     coisa que tranca alguém da plataforma inteira é a **anonimização LGPD**, que
     é apagamento irreversível — não sanção. **Decisão do Juliano:** se precisar
     de "banido da plataforma", ele quer campo próprio, e não reaproveitar
     `suspenso` nem forçar o `arquivado`.

- **1.3f — 📊 O `despachos-do-dia` subconta rodada com W.O. duplo.** Achado pelo
  Guardião de Confiabilidade em 15/11/2026, auditando a onda do W.O. duplo. As
  três listas `in("wo_tipo", ["culposo","a_favor","justificado"])` dessa função
  (`:147-172`) **não** incluem `duplo_culposo`, então o selo "processar" do painel
  multi-circuito conta a menos numa rodada que tenha duplos. **É cosmético** — não
  grava nada, não calcula ponto, só informa. Não bloqueou a subida.
  ⚠️ **Mas ela é a função do episódio nº 2 de "o fonte não é o que está no ar"**:
  roda a partir de uma pasta de rascunho do **projeto de torneios**
  (`entrypoint_path` aponta para lá, medido), está na **v6**, e não tem fonte
  fiel neste repositório. Consertar exige primeiro resolver essa procedência —
  e é por isso que não foi consertado junto.

- **1.3g — 🔴 O `ENVIAR_PLACAR` NÃO RECUSA PARTIDA QUE JÁ TEM W.O. — e isso pode
  CONTAR A MESMA PARTIDA DUAS VEZES.** Achado pelo Guardião de Confiabilidade em
  15/11/2026, auditando a onda do W.O. duplo. **É anterior à onda** — já valia
  para `culposo` e `a_favor` —, mas **o duplo agrava**.
  **A cadeia:** `athlete-action:491-498` só recusa partida `validado` ou
  `rejeitado`. Ele até **lê** `wo_tipo`, mas só para decidir a auto-validação. Então
  depois de um W.O. registrado um dos atletas ainda consegue mandar placar; se o
  organizador validar, a partida fica `validado: true` **e** com `wo_tipo`
  preenchido. E o `PROCESSAR_RODADA` monta **dois conjuntos** — `pendentes`
  (validadas) e `wos` — e a partida entra **nos dois**: pontua pelo placar **e**
  pelo W.O.
  **Por que o duplo agrava:** no duplo a segunda contagem soma **derrota aos
  dois**, além dos pontos do placar. Nos tipos antigos a sobreposição já existia,
  mas com um beneficiário só.
  ⚠️ **Honestidade sobre a medição:** o guardião mediu o `ENVIAR_PLACAR` (ele
  aceita). **Não** rodou a validação de ponta a ponta até ver a dupla contagem —
  essa parte é leitura do código, não medição. Quem for consertar **mede primeiro**.
  **Conserto:** guarda `if (partida.wo_tipo) → 409 "W.O. já registrado"` no
  `ENVIAR_PLACAR`, com asserção e mutação.
  ⚠️ **A CONSEQUÊNCIA GRAVE DISTO JÁ ESTÁ FECHADA** — ver **1.3i**: o
  `PROCESSAR_RODADA` não conta mais a partida duas vezes. O que resta aqui é o
  atleta ainda **conseguir enviar** placar numa partida já decidida por W.O.: o
  envio é inerte (o W.O. manda), mas a tela do atleta o deixa achar que o placar
  dele vale alguma coisa.
  ⛔ **E ESTE ITEM CHEGOU A DAR UM CONSELHO QUE DISPARAVA O DEFEITO.** A versão
  anterior dizia que a saída para um W.O. registrado por engano "seria o
  organizador imputar o resultado à mão" — que era **exatamente o gatilho** da
  dupla contagem do 1.3i. **Removido.** (Supervisor de Confiabilidade, 15/11/2026.)
  **Por que NÃO entrou nesta onda:** obriga a publicar o `athlete-action`
  (v24 → v25), a função do **lançamento de placar**, em uso com a rodada 2 aberta
  até 27/11. E falta decidir o que acontece com um W.O. registrado por engano —
  **hoje não existe forma de DESFAZER um W.O.**, só de reclassificá-lo.
  **Decisão do Juliano.**

- **1.3h — 🔴 "AMBOS JUSTIFICADOS" DÁ RESULTADO ERRADO, CALADO — e a linha existe
  no regulamento.** Achado pelo Guardião de Regulamento em 15/11/2026, **rodando o
  motor**, ao auditar a onda do W.O. duplo. **É anterior à onda.**
  O `vB-01` Cap. 07 prevê `| Ambos justificados | 1 | 1 |`. Com dois pedidos de
  W.O. na mesma partida e os dois aprovados, o segundo `RESPONDER_WO`
  **sobrescreve** o primeiro (`admin-action:1925` grava o faltoso/beneficiário da
  solicitação respondida). Medido:

  ```
  AMBOS JUSTIFICADOS aprovados: 200 200
  a1  saldo= 2  V= 1  D= 0
  a2  saldo= 1  V= 0  D= 1
  ESPERADO pelo Cap. 07: 1 e 1, sem vitória
  ```

  Ou seja: **uma vitória fabricada** para quem teve o pedido aprovado por último.
  ⚠️ Isto muda o enquadramento que eu tinha dado: a tabela do Cap. 07 não está
  "meio implementada" — ela tem **uma linha certa e uma linha errada**.
  **Conserto barato:** o `RESPONDER_WO` recusar (ou avisar) quando a partida já
  tem um `justificado` com o OUTRO atleta como faltoso.
  **E falta a rota na tela:** o organizador não tem botão para "os dois tinham
  motivo", e a pergunta do duplo ("Nenhum dos dois jogou?") é a que ele
  responderia SIM. O aviso do duplo é honesto sobre a consequência, mas falta uma
  linha mandando usar o fluxo de justificativa quando os dois tiverem motivo.

- **1.3i — ✅ CONSERTADO EM 15/11/2026 (na própria onda). A mesma partida era
  contada DUAS VEZES quando tinha placar validado E W.O.** Mesmo
  guardião, mesma auditoria, **também anterior à onda** — ele mediu com o
  `culposo` simples, então não é o duplo que cria:
  jogo normal `A1=2 / A2=1` → aplica culposo → reprocessa → **`A1=4, A2=4`**.
  A linha continua `validado: true` com placar e volta a `calculado: false`, então
  o `PROCESSAR_RODADA` a pega nas **duas** varreduras (`pendentes` **e** `wos`).
  Com o duplo daria `A1=4, A2=2` em vez de `0/0`.
  **É irmão do 1.3g** (o `ENVIAR_PLACAR` que não recusa partida com W.O.): os dois
  produzem a mesma dupla contagem por caminhos diferentes.
  ✅ **CONSERTADO na onda do W.O. duplo**, depois de o **Supervisor de
  Confiabilidade MEDIR** o que o guardião tinha só lido — e a medição mostrou que
  era pior: alcançável **só com o `admin-action`**, porque `VALIDATE_RESULT` e
  `ADMIN_IMPUTAR_RESULTADO` também não olham `wo_tipo`. Ou seja, **não** dependia
  de publicar o `athlete-action`, como eu tinha escrito.
  **O conserto:** o `pendentes` do `PROCESSAR_RODADA` ganhou `.is("wo_tipo", null)`.
  A regra, em uma linha: **partida com W.O. registrado tem o resultado decidido
  pelo W.O., nunca pelo placar.** Duas asserções rodando o motor (duplo e culposo
  sobre partida validada) e duas mutações vermelhas.
  *(Menor, do mesmo relatório: `APLICAR_WO` sobre partida **rejeitada** responde
  200 e grava o `wo_tipo` na linha rejeitada. Sem efeito — recontagem e
  processamento filtram `rejeitado` —, e é padrão pré-existente dos outros tipos.)*

- **1.3j — ✅ FECHADO EM 20/11/2026, na onda das telas. ERAM MUITO MAIS DE QUATRO
  LUGARES.** O gatilho foi o Juliano ver, na tela, o jogo Fabio × Molina do `bh2`
  — decidido por W.O. e com a rodada processada — anunciado como *"Vencida há 5
  dias"*. **O conserto:** a lista de tipos virou **uma** função de topo, `temWo`,
  e **catorze** pontos passaram a consultá-la, cada um com asserção ancorada e
  mutação vermelha. Os quatro originais estão entre eles.
  *(O relato original, mantido como registro:)*
  **1.3j — 🟡 QUATRO LUGARES DA TELA IGNORAM O W.O. — anteriores à onda.**
  Achados pelo Supervisor de Confiabilidade em 15/11/2026, ao procurar um "sexto
  ponto de uso" que eu pedi:
  - **`AthleteDashboard:12816`** — `open = myMatches.filter(!validated && !rejeitado)`:
    a partida com W.O. continua "em aberto" para os **dois atletas**, que seguem
    vendo a ação de enviar placar. É o que alimenta o **1.3g**;
  - **`saudeDaRodada` (`:9864-9876`)**, **`allCurrentValidated` (`:9805`)** e
    **`lembretes` (`:4630`)** — tratam `culposo`/`a_favor` como pendência.
  Nenhum é desta onda (os três últimos já ignoravam os W.O. antigos) e nenhum
  calcula ponto — são contagem e aviso. **Não bloqueiam.** O conserto natural é o
  mesmo `ehWo`, que já existe e já está protegido por asserção que o executa.

- **1.3k — ✅ FECHADO EM 15/11/2026, na onda do desfazer. REAPLICAR W.O. NUMA
  PARTIDA JÁ PROCESSADA CONTAVA EM DOBRO.**
  **O conserto:** o `APLICAR_WO` ganhou a mesma guarda `calculado` que o
  `DESFAZER_WO` já tinha — recusa com 409 em partida já processada. Entrou porque
  o Guardião de Regulamento mediu que, **sem ela, a guarda do `DESFAZER_WO` era
  contornável**: processa → desfazer recusa (certo) → reaplica o W.O. (que
  regravava `calculado: false`) → desfazer passa, e sobram pontos de um jogo que
  não existe. Asserção + mutação vermelha.
  *(O relato original, mantido como registro:)*
  Achado e **medido** pelo Supervisor de Confiabilidade em 15/11/2026, rodando o
  motor, ao responder a pergunta "o conserto do 1.3i deixa algum caminho de pé?".
  **É anterior à onda** e vale para os quatro tipos de W.O.
  **A cadeia:** o `APLICAR_WO` regrava `calculado: false` e **não tem guarda
  nenhuma sobre `calculado`**. Então: aplica W.O. → processa a rodada → corrige o
  W.O. → processa de novo, e os pontos/derrotas entram **outra vez**.
  **Medido:** duplo no Sistema B, processa, reaplica, processa → `processadas: 1`,
  mas os dois ficam com **2 derrotas** em vez de 1. Com os tipos antigos, o
  beneficiário levaria **+2 de novo**.
  **Hoje é INALCANÇÁVEL no `bh2`:** nenhum W.O. foi registrado e nenhuma rodada
  foi processada. Só morde depois que uma rodada **com** W.O. for processada e
  alguém corrigir o W.O. depois.
  ⚠️ **Não medido:** se a tela oferece o botão de correção numa partida já
  calculada. Se não oferecer, só se chega por chamada direta ao motor. **Quem for
  consertar mede isso primeiro** — foi o que separou o 1.3i de "leitura" para
  "defeito ativo".
  **Conserto:** recusar `APLICAR_WO` em partida `calculado: true`, ou estornar os
  efeitos antes de reaplicar. **Precisa de medição antes**, não de palpite.

- **1.3l — 🔴 O APP PROMETE A SUSPENSÃO DO CAP. 07 E NÃO A EXECUTA.** Achado pelo
  Supervisor de Regulamento em 15/11/2026. **Anterior à onda**, mas é a onda que o
  torna visível e que **o dispara em dupla**.
  `wo_culposos_temporada` é lido em **exatamente dois** lugares: o desempate
  (`cmpRankingB:591`) e a tela do organizador. **Não existe suspensão automática
  em lugar nenhum**, nem o *"aviso formal no 1º injustificado"* que o Cap. 07
  promete. Na prática a suspensão é ato manual do organizador — e nada no app o
  avisa de que chegou a hora.
  ⚠️ **Por que a onda do W.O. duplo muda o peso disto:** um único duplo leva
  **DOIS** atletas de 1 para 2 ao mesmo tempo — duas suspensões simultâneas. E a
  tela nova **diz** *"no 2º, suspensão"*. O texto está certo quanto à **regra**
  (é o que o regulamento manda), mas o app não executa nem avisa.
  **Conserto:** marcar quem atingiu 2 na lista do organizador (já existe
  `>= 2` em `App.jsx:11541`) e gerar o aviso do 1º. Decidir se a suspensão é
  automática ou continua ato do organizador — **decisão do Juliano**, porque
  suspender atleta é decisão de clube, não de software.

- **1.3m — 🧪 MAIS DOIS OPERADORES DO BANCO FALSO DIVERGEM DO POSTGRES EM NULL
  — e um deles PIOROU com o conserto do `neq`.** Auditoria completa dos nove
  comparadores feita pelo Supervisor de Regulamento em 15/11/2026, depois de eu
  perguntar se havia um terceiro operador com o mesmo problema. Havia dois:

  | operador | campo NULL → banco falso | → Postgres | |
  |---|---|---|---|
  | `eq(col, null)` | **MANTÉM** (`null===null`) | descarta | ❌ |
  | `not(col, op, v)` | **MANTÉM** (nega ingenuamente) | descarta | ❌ |
  | `ilike(col,'%')` | MANTÉM (`?? ""`) | descarta | ❌ (canto) |
  | `gte/lte/gt/lt` e `in` | descartam | descartam | ✅ **por acidente** |
  | `is` e `neq` | corretos | | ✅ |

  ⚠️ **E A HONESTIDADE QUE VALE REGISTRAR: o conserto do `neq` MOVEU
  `.not(col,"neq",v)` de acidentalmente-correto para incorreto.** Antes,
  `!comparar(null,"neq",v)` = `!true` = descarta (certo por acaso); depois,
  `!false` = mantém (errado). **Quem apontou foi o próprio supervisor que exigiu
  o conserto.** É a 5ª repetição da lição da casa, agora com o revisor no papel
  de quem a causou: **conserto de instrumento também é conserto de UM caminho.**

  **Por que NÃO bloqueou — medido, não suposto:** os **três** `.not()` vivos são
  todos `.not(col,"is",null)`, que é o caso modelado certo
  (`athlete-action:805`, `despachos-do-dia:106`×2 e `:164`); e `.neq` tem só
  **dois** pontos de uso, ambos sobre `atletas.status`, onde produção tem **zero**
  NULL. **Nada está quebrado hoje.**
  ⚠️ **Mas o que protege é o `DEFAULT`, não o esquema:** todas essas colunas são
  `is_nullable = YES`. Um `UPDATE ... SET rejeitado = null` passa.
  **Conserto:** no `not`, devolver `false` quando o campo for nulo **antes** de
  negar; guarda equivalente no `eq(col, null)`; asserção e mutação para cada. O
  `default: throw` do `comparar()` já é o instinto certo — vale estendê-lo.

- **1.3n — 📚 DÍVIDAS DE DOCUMENTO que esta onda deixou (para o Curador).**
  1. O `CLAUDE.md` manda contar os recortes executados com
     `grep -n 'new Function' testes/*.mjs` e afirma que dá **três**. Agora dá
     **seis linhas** e os recortes são **quatro**: `janelaRenovacao`,
     `circuitoTemTorneio`, o par de tradutores e agora **`aproveitamentoB`** (a
     conta de aproveitamento do Sistema B, extraída nesta onda — e ela satisfaz
     as quatro condições, conferido pelo supervisor).
  2. A bateria imprime **`ROLLBACK FALHOU — atleta orfao em 'atletas'` numa
     corrida VERDE** — é saída de um teste que afirma o caminho de relatório de
     falha, idêntica na corrida limpa. Palavra vermelha em corrida verde treina
     quem lê a pular linha: vale prefixar como esperado.
  3. **2119 asserções / 18 seções** — `testes/README.md` e `CLAUDE.md` seguem com
     números velhos, e a dívida da tabela de 12/10 (6 arquivos fora) continua.

- **1.3o — 🟠 NO SISTEMA A, DESFAZER W.O. SÓ EXISTE NO SERVIDOR.** Medido pelo
  Guardião de Regulamento em 15/11/2026, na onda do desfazer.
  No Sistema A o W.O. "Justificado" **anula** a partida (`rejeitado: true`), e o
  botão "↩️ Desfazer W.O." vive só na lista `woPendente` (`App.jsx:11579`), que
  filtra `!m.rejeitado`. Resultado: **a tela não oferece o botão**, e o
  `incomplete` e o `calculoPendente` também não a mostram.
  ⚠️ **E é justamente o botão que o 409 do W.O. duplo manda o organizador de A
  usar** ("Use o botão *Justificado (anula)*") — então o beco sem saída que o
  Juliano pediu para fechar **continua fechado** no sistema de rating.
  *Atendido em parte em 18/11/2026: o 409 passou a avisar, na própria mensagem,
  que a anulação não tem botão de desfazer. O aviso não é o conserto.*

  ⛔ **E O SERVIDOR TAMBÉM NÃO ACEITA, para o que já existe. Esta linha dizia
  "o motor aceita desfazer (200)" e o Supervisor de Regulamento mediu em
  18/11/2026 que é FALSO** para todas as linhas gravadas antes desta onda: os
  **7** justificados que o `bh` tem no banco têm `wo_tipo` **nulo** (só
  `rejeitado: true` + o motivo), e para eles o `DESFAZER_WO` responde **409
  "Esta partida não tem W.O. registrado"**. O conserto do discriminador trocou
  um falso-positivo perigoso (a frase digitável) por um falso-negativo seguro —
  está certo assim, mas o efeito é que **no único circuito Sistema A que existe
  o desfazer não funciona nem pela tela nem pelo servidor**. Só vale para
  justificados gravados a partir da v69.
  ⚠️ **E "o BH encerrou" não descreve o banco.** Esta linha dizia "hoje não
  morde: o BH encerrou". Medido: o `bh` está com `fase = "etapa"`,
  `publico = true` e essas 7 partidas em `calculado = false`. Encerrou como
  negócio; não está encerrado como estado. O `bh2` é Sistema B, e
  `CRIAR_CIRCUITO` aceita `"A"` — então um circuito novo de rating nasce com a
  funcionalidade pela metade.
  **Decisão pendente do Juliano:** fazer ou não o backfill
  `update partidas set wo_tipo='justificado' where rejeitado and
  motivo_rejeicao='W.O. Justificado' and wo_tipo is null`. O supervisor conferiu
  que é **inerte para pontuação** (o `PROCESSAR_RODADA` filtra `rejeitado=false`
  nas duas varreduras, e o `ehWo` da tela sai pelo `!m.rejeitado`).
  Recomendação dele e minha: **não fazer**, porque o BH encerrou.
  ✅ **DECIDIDO EM 20/11/2026 PELO JULIANO: não se faz.** Palavras dele: *"não
  mecher mais no circuito BH"*. O item deixa de ter decisão pendente. Os 7
  registros ficam como estão e o desfazer simplesmente não se aplica a eles — o
  que não custa nada, porque não há nada lá para desfazer. **O que continua aberto
  é outra coisa:** um circuito NOVO no Sistema A nasceria com o desfazer pela
  metade na tela. Isso é dívida de funcionalidade futura, não tarefa no BH.
  **Conserto:** uma lista própria para "W.O. que anulou a partida" no painel, ou
  incluir no `woPendente` as rejeitadas cujo `wo_tipo` é `justificado` — o que
  agora é possível, porque a onda passou a gravar esse campo no Sistema A.
  **A asserção de tela que existe prova PRESENÇA da string, não ALCANCE** — foi o
  guardião que apontou a diferença, e ela é a mesma lição da fatia 0.6.21.

- **1.3p — 🟠 A ORDEM DAS RODADAS DO CAP. 08 NÃO É GARANTIDA PELO MOTOR.**
  Medido pelo Supervisor de Regulamento em 18/11/2026, rodando o motor, na onda
  do desfazer. **A invariante 7 ("app × regulamento") passa a ✗ no motor** — era
  dada como ✓ no parecer do guardião, e é ✓ só no texto das telas.
  O v03-13 **Cap. 08** (`:229`) exige que a rodada só seja processada quando
  **todas** as partidas dela estiverem resolvidas (validadas ou W.O.), e
  **"sempre na ordem: 1ª rodada primeiro, 2ª rodada depois"**.
  ⚠️ **CORREÇÃO DE 20/11/2026, medida pelo Guardião de Regulamento: esta linha
  dizia "e o vB-01 Cap. 08", e isso é FALSO.** O `grep "resolvid"` no
  `docs/REGULAMENTO_vB-01.md` devolve só a linha de casos omissos (Cap. 13); o
  **Cap. 08** dele tem três frases e **não tem pré-condição nem ordem**.
  ⚠️ **E a redação importa, para não virar a terceira versão do mesmo erro** —
  ressalva do Supervisor de Regulamento: diga **"o Cap. 08 não tem pré-condição
  nem ordem"**, nunca *"o vB-01 não fala de ordem"*. O **Cap. 03** (a seção do
  bye, linha 45) fala de sequência: *"os dois confrontos do mês são fotografados
  no início do mês (antes de processar a 1ª rodada)"*. Aquilo **não** é obrigação
  de ordem (é congelamento de pareamento), então a conclusão se mantém — mas a
  frase larga seria desmentida pelo Cap. 03. Logo:
  a obrigação de ordem é **textualmente só do Sistema A**, e no Sistema B o
  assunto é **caso omisso (vB-01 Cap. 13)** — a tela e o motor são *compatíveis*
  com o texto do B, não contrários a ele.
  ⚠️ **E o circuito que está no ar é NUMERICAMENTE IMUNE.** Medido rodando o
  motor, com vencedores diferentes: no **Sistema A** processar a r3 antes da r2 dá
  `A1 0 · A2 4` na ordem certa e `A1 1 · A2 3` na trocada (**muda**); no
  **Sistema B** as duas ordens dão **números idênticos** (`A1 3 V1 D1 · A2 3 V1
  D1`). O `bh2` é B. Isso não torna o furo aceitável — torna-o **não urgente**.
  ⚠️ **E A IMUNIDADE DO B TEM MECANISMO, não só observação** — reforço do
  Supervisor de Regulamento, e isto envelhece melhor do que "medido em um par":
  o `gerarPareamentoB` monta a **rodada 1 e a rodada 2 do par na mesma chamada**,
  as duas a partir do **mesmo array `athletes`** (`parearRodadaB(athletes, …)`
  duas vezes, `admin-action:1010` e `:1015` — conferido). Então o modo "grupos por
  faixa", que pareia pela tabela de pontos e seria o único candidato a depender da
  ordem, **não consegue** usar uma tabela do meio do mês. Isso fecha a única porta
  pela qual o B poderia ser sensível à ordem — e é o app **cumprindo** o vB-01
  Cap. 03 por construção.
  *(E a guarda de rodada par **não ramifica por sistema**: 409 nos dois. O motor
  impõe no B uma ordem que o vB-01 não exige — legítimo como caso omisso, e é o
  lado estrito.)*
  **O que a guarda do motor faz** (`admin-action`, no `PROCESSAR_RODADA`): conta
  as partidas da rodada anterior que estão **validadas e não calculadas**, ou
  que **têm `wo_tipo`**. Ela nunca vê partida **não resolvida** — sem placar e
  sem W.O. Então:
  - r1 com uma partida em aberto + r2 validada → **processar r2 devolve 200**.
    Medido, e **o furo é anterior à onda**: acontece sem desfazer nenhum.
  - o desfazer **acrescenta uma porta** — ele converte um estado que a guarda
    barrava (W.O. na r1) num estado que ela deixa passar (r1 em aberto). É a
    porta que o organizador vai usar como rotina.
  - **no Sistema A isso muda números**, porque o rating é sequencial: processar
    a r2 antes e a r1 depois calcula a r1 com ratings pós-r2.
    **MEDIDO em 20/11/2026**, com `A1 = 500`, `A2 = 480`, r2 = A1 vence 3×1,
    r3 = A2 vence 3×1:
    `ordem certa (r2→r3)` → **A1 500 · A2 484** · `ordem trocada (r3→r2)` →
    **A1 501 · A2 483**. A causa é a tabela CBTM ser em **faixas** de diferença
    (`CBTM_FAVORITO`/`CBTM_AZARAO`, lidas por `calcRatingCBTM` com `diff <= f.max`):
    a faixa em que a 2ª partida cai depende do resultado da 1ª. Um ponto por
    atleta num par de partidas, e acumula ao longo da temporada.
    ⚠️ **E o aviso que economiza o tempo de quem for consertar: o efeito NÃO
    aparece em fixture simétrica.** Quem montar as duas partidas com o mesmo
    vencedor vai medir empate nas duas ordens e concluir que não há efeito — foi
    o que aconteceu nas duas primeiras tentativas do supervisor. O fixture
    precisa de vencedores diferentes.
  ⚠️ **E a segunda metade, MEDIDA em 20/11/2026 pelo Supervisor de Regulamento:**
  a guarda está dentro de `if (round % 2 === 0 && ...)`, ou seja **só é
  consultada em rodada par**. Rodando:
  `r1 com W.O. em aberto → processar r2 = 409` (certo) ·
  `r2 com W.O. em aberto → processar r3 = 200` ·
  `r2 com placar validado e não calculado → processar r3 = 200`.
  A r3 com a r2 em aberto **não é checada por nada**, nem pelo W.O. nem pelo
  placar.
  **Conserto, para quando for:** a guarda contar também as partidas da rodada
  anterior que não estão validadas, nem com W.O., nem rejeitadas — isto é,
  igualar a guarda do servidor ao `naoResolvidos` da tela (`App.jsx:11643`) — e
  tirar o `round % 2`.
  **NÃO consertar junto do desfazer:** apertar essa guarda é mudança de
  comportamento do `PROCESSAR_RODADA` com o `bh2` no meio da temporada, e não
  passou por guardião. Onda própria.

- **1.3q — 🟡 A TELA NÃO SABE QUE O MOTOR VAI RECUSAR: "Processar Rodada" com
  W.O. pendente na rodada anterior é CLIQUE MORTO.** Medido pelos dois lados pelo
  Guardião de Regulamento em 20/11/2026, na onda das telas.
  O `bloqueado` de rodada par conta só as partidas `validated && !calculado` da
  rodada anterior. A guarda do motor conta **também as que têm `wo_tipo`**
  (`admin-action:1342-1344`, duas consultas).
  ⚠️ **E SÃO TRÊS CÓPIAS, não uma — localizadas em 21/11/2026** (a linha citada
  aqui antes, `:11683`, já tinha envelhecido). Todas com a MESMA forma literal
  `m.round === round - 1 && m.validated && !m.calculado && !m.rejeitado`:
  **`App.jsx:1455`** (o redutor local, a trava de sequência do Cap. 05/08),
  **`:11854`** (o `bloqueado` do resumo "Precisa de você") e **`:12166`** (o
  `bloqueado` do card de processar). **O conserto é uma função só** — as três
  trocadas por `faltaCalcular(m)`, que é exatamente o par de consultas do motor —
  mais a frase que explica o bloqueio. Reproduza antes de acreditar:
  `grep -n "m.round === round - 1 && m.validated" src/App.jsx` Resultado medido: com um W.O. não
  processado na r1, a tela **não** considera a r2 bloqueada e oferece "Processar
  Rodada 2"; o motor responde **409 "A rodada anterior ainda tem resultados sem
  calcular"**. **Nenhum número errado** — é botão que não funciona, e o
  organizador não descobre por quê.
  **Não entrou na onda das telas** porque alinhar a tela ao motor significa
  esconder o botão e escrever a frase que explica o porquê — é mudança de fluxo do
  admin, não de rótulo, e pede a dupla de admin. **Conserto:** a conta da tela
  passar a contar o W.O. não calculado da rodada anterior, com o aviso em texto.
  *(É parente do 1.3p: as duas são a guarda da tela e a do motor discordando sobre
  o que é "rodada anterior resolvida".)*
  ⚠️ **E ELE TEM UM GÊMEO, QUE A ONDA DAS TELAS CONSERTOU — leia os dois como UM
  enunciado**, porque foi essa junção que fez a varredura acontecer em vez de o
  conserto ser um de cada vez:
  **a tela e o motor discordam sobre o que é "rodada resolvida", NAS DUAS
  DIREÇÕES.** O 1.3q é a tela **oferecendo** um clique que o motor recusa. O gêmeo
  era a tela **não oferecendo** o clique que o motor aceita: o botão "Processar
  Rodada" desaparecia quando o único pendente da rodada era um W.O., então o W.O.
  nunca ficava `calculado` e o par mensal travava — pela porta oposta à do
  `todasResolvidas`. Medido pelo Supervisor de Regulamento em 20/11/2026 e
  consertado na mesma onda, com asserção e mutação.

- **1.3r — 📊 A LISTA DE TIPOS DE W.O. AINDA TEM UMA CÓPIA FORA DO `App.jsx`.**
  Medido pelo Guardião de Regulamento em 20/11/2026. A onda das telas unificou a
  regra **dentro** do `App.jsx` (de duas cópias para uma, a `temWo`), e o
  comentário que eu escrevi lá chegou a afirmar que a partir dali "muda esta linha
  e pronto" — **falso no repositório**: `supabase/functions/despachos-do-dia/index.ts`
  (`:147`, `:160`, `:171`) guarda a lista **antiga, de três tipos, sem
  `duplo_culposo`**. O comentário já foi corrigido para dizer isso.
  É o mesmo defeito que o **1.3f** registra (o painel de despachos subconta rodada
  com W.O. duplo); fica anotado aqui também porque agora tem nome: é a **última
  cópia** da regra.
  ⚠️ **E O QUE MUDA A PRIORIDADE, apontado pelo Supervisor de Regulamento: o
  `despachos-do-dia` é uma OITAVA Edge Function, e a bateria NÃO a carrega.** As
  sete carregadas são `admin-action` (o default do `montarMotor`),
  `athlete-action`, `login-atleta`, `comprovante-url`, `circuito-dados`,
  `anonimizar-atleta` e `backup-clube-tenis-mesa`. Logo este item **não pode**
  ganhar asserção sem antes tornar a função carregável — é trabalho de infra de
  teste, não de conserto. O Curador precisa saber: o acervo fala em "sete
  funções"; existe uma **oitava**, sem cobertura nenhuma.
  *(As três cópias são `despachos-do-dia/index.ts:147`, `:160` e `:171`; o `:153`
  usa `.is("wo_tipo", null)` e é imune.)*

- **1.3aa — 🟡 TRÊS CONTAS DO PAINEL QUE NÃO USAM A REGRA "EM ABERTO"**, achadas pelo
  Guardião de Regulamento em 25/12/2026 na revisão da `partidaEmAberto` (CHANGELOG
  25/12 (b)). Todas antigas, nenhuma toca ponto, ranking ou os portões de processar
  e gerar rodada (esses usam a função e estão provados). **Mudam tela — onda própria.**
  - ✅ **CONSERTADO em 26/12/2026 (`6dbec34`)** na `saudeDasPartidas` — executado na
    bateria (validada/anulada vencida → 0, em aberto vencida → 1) e mutado (N1–N3 do
    autor, A do guardião, M1 do supervisor: todas vermelhas). Registro original:
  - **`emRisco`** (`saudeDaRodada`, desde `c0b2020`, 03/08/2026): exclui só o W.O.;
    partida **validada ou anulada** com prazo vencido conta como "🔥 em risco"
    **para sempre**, contradizendo o `partidasEmRisco` do mesmo painel. Conserto:
    `partidaEmAberto(m) && …urgent`. Asserções exigidas pelo Supervisor de
    Regulamento: validada vencida → 0, anulada vencida → 0, em aberto vencida → 1,
    com "hoje" fixo; mutação voltando ao `if (temWo(m))`. Corrigir junto o comentário
    da `partidaEmAberto`, que hoje chama o `emRisco` de "outra pergunta".
  - **`val`** da barra do `saudeDaRodada`: não conta a anulada — trava abaixo de
    100% com W.O. justificado no Sistema A. ✅ **Decidido em 26/12/2026: a anulada
    conta como resolvida.** Consertado junto com o `emRisco` (`saudeDasPartidas`).
  - **`pctValidado`**: conta só `validated` — mas é **código morto** (ver 1.3t), então
    hoje não aparece em tela. Resolver junto com o 1.3t (remover ou ligar).
  - **Lacuna:** ninguém comparou o portão do front (`naoResolvidos`/
    `allCurrentValidated`) com a guarda do motor no `PROCESSAR_RODADA`/`AVANCAR_RODADA`.
- **1.3ab — ⛔ O "❌ REJEITAR" DO PLACAR MATA A PARTIDA PARA SEMPRE, E OS DOIS
  REGULAMENTOS NÃO PREVEEM ISSO.** Achado na revisão do `6dbec34` (26/12/2026):
  Guardião de Regulamento + Experiência Admin, pela leitura do código; **medido no
  banco no mesmo dia: ZERO partidas rejeitadas por placar** (as 7 `rejeitado` são
  todas W.O. justificado do BH) — defeito latente, ainda não atingiu atleta.
  - `VALIDATE_RESULT approved:false` (`admin-action` ~1749) grava `rejeitado: true`;
    o atleta é recusado ao reenviar (`athlete-action` ~495, "Esta partida já foi
    encerrada"); o `PROCESSAR_RODADA` filtra `rejeitado = false`; o `DESFAZER_WO`
    só reabre o `justificado`. **Nada reabre o placar rejeitado.**
  - **Pior, por leitura (não executado):** `ADMIN_IMPUTAR_RESULTADO` numa partida
    já rejeitada grava `validado: true` sem limpar `rejeitado` — o resultado nunca
    entra no ranking, e ninguém é avisado.
  - **Um toque, sem confirmação**, e aparece até com os dois placares IDÊNTICOS. A
    ajuda da tela diz "se estiver errado, Rejeitar (com o motivo)", o que sugere
    que os atletas vão reenviar.
  - **O regulamento:** v03-13 `:211` e `:231` e vB-01 Cap. 08 dizem que na
    divergência **o administrador decide** / registra o resultado. Nenhum prevê
    anular partida jogada por placar errado.
  - ✅ **Decidido pelo Juliano em 28/12/2026: (b), o "Rejeitar" SAI DA TELA** e a
    divergência se resolve só pelo "Imputar resultado". **1ª etapa (app), 28/12:**
    botão, caixa de motivo e função removidos; ajuda do cartão e do Imputar
    reescritas; rótulo da barra volta a "(validadas, W.O. ou anuladas)".
    ✅ **2ª etapa (motor): NO AR em 30/12/2026** — `admin-action` v69 → **v70**, do
    fonte `afc361d` (corpo no ar conferido byte a byte), com o de acordo do Juliano;
    o app já estava no ar desde 28/12. O que estava pendente era: o `VALIDATE_RESULT` ainda ACEITA
    `approved:false` — uma aba com o app velho ainda anularia. O motor passa a
    exigir mais ⇒ sobe DEPOIS do app. Os 3 cenários de `segundo-circuito.mjs` que
    usam `approved:false` para montar "placar recusado" passam a montar o estado
    direto no banco em memória. Rito completo (motor). Junto: o `ADMIN_IMPUTAR`
    em partida `rejeitado` (só o W.O. justificado A, depois disso) — decidir e
    provar EXECUTANDO.
  - ⛔ **E A 2ª ETAPA GANHOU UMA GUARDA DE CONTABILIDADE** — medida EXECUTANDO o
    motor pelo Guardião de Regulamento (NO-GO do `ba21c22`, 28/12/2026): o
    `VALIDATE_RESULT approved:true` e o `ADMIN_IMPUTAR_RESULTADO` NÃO recusam
    partida já processada e regravam `calculado:false`. Num circuito B com uma
    partida 3×1: processa → A1 2 pts/1 V, A2 1 pt/1 D (certo); imputar ou validar
    DE NOVO e reprocessar → **A1 4 pts/2 V, A2 2 pts/2 D — pontos do nada**. A
    tela não chega lá (o Imputar só aparece em partida aberta), mas o motor é a
    autoridade. Mesma classe da guarda que o `APLICAR_WO` ganhou em 15/11.
    Exigido: recusar `calculado` nas duas ações (409); no `ADMIN_IMPUTAR` recusar
    também `rejeitado` e partida com `wo_tipo`; cada guarda com cenário executado
    e mutação.
  - ✅ **RESPONDIDO pelo Juliano em 28/12/2026: "acabou o prazo não tem tolerância".**
    No **Sistema B** já é assim (vB-01 :80, "não registrada no prazo", sem tolerância)
    e o app já marca `fora_do_prazo` assim que a data passa. No **Sistema A** o texto
    ACEITO (v03-13 :194) diz "após 24h" — e texto aceito não se reescreve (CLAUDE.md,
    regra 7). ⇒ **A decisão entra na v03-14** (remover o "(após 24h)", com aviso e
    re-aceite), a criar quando abrir um circuito novo do Sistema A; nenhum circuito A
    roda hoje (o BH encerrou). Até lá a tela do A segue fiel à v03-13. Junto, na
    v03-14: tirar da tela a exceção "dentro das 24h".
    Registro da pergunta original:
  - **Pergunta ao Juliano (Supervisor de Regulamento, 28/12/2026):** o v03-13 :194
    diz "Registro fora do prazo (após 24h) → RESULTADO INVÁLIDO", mas não diz **24h
    contadas de quê**. E o app marca `fora_do_prazo` assim que a data passa do
    prazo (`athlete-action` ~512), sem as 24h, e basta UM atleta atrasar. A tela do
    Sistema A cita "tolerância de 24h" sem dizer o ponto de partida — não cabe ao
    agente interpretar. Só afeta circuito do Sistema A (hoje só o BH, encerrado).
  - **Baixa severidade (Supervisor Admin):** a mensagem de WhatsApp da partida
    imputada diz "Resultado Confirmado" (`case "resultados"`) sem ramificar por
    `imputadoPeloAdmin` — usar "Placar definido pela organização". E o Imputar não
    mostra o resumo "Fulano 3 × 1 Ciclano" antes de confirmar (inversão de lados;
    reversível pelo Desfazer).
  - **2ª etapa — virar asserção:** a sonda do Supervisor de Regulamento (W.O. sobre
    partida com os dois placares enviados e `fora_do_prazo`: B duplo → 0/0 e 1 W.O.
    injustificado cada; A justificado → anulada, rating intacto) deve entrar na
    bateria com mutação.
  - **1ª etapa, 2ª versão** (mesmo NO-GO): o "não vale" do Cap. 07 (placar fora
    do prazo; resultado falso) ficava SEM BOTÃO e travava a rodada — o
    "Registrar W.O." passou a aparecer também no cartão "Aguardando Validação";
    o aviso de fora do prazo aponta o caminho por sistema; os três textos que
    ainda prometiam "validar ou rejeitar" foram reescritos. B3 da Experiência
    Admin (destacar o Imputar quando os placares divergem) fica como sugestão. As duas mexem
    no motor: rito completo. A barra da rodada (`saudeDasPartidas`) acompanha
    sozinha, porque pergunta à `partidaEmAberto`.
  - Junto, do mesmo parecer (Experiência Admin): com `pct === 100` e ainda há
    rodada **a processar**, o cartão diz "✅ Nenhum ponto de atenção" — trocar por
    "100% resolvidas — falta processar a rodada" (`calculoPendente` já existe).
  - Lacuna menor (Regulamento): o `pct` e a rodada vazia (`total = 0`) ficaram
    fora do recorte executado da `saudeDasPartidas`.
  - ✅ **O QUE A v70 FEZ (fonte, 29/12/2026), revisada pelas 8 duplas sobre `917c043`:**
    `motivoPartidaFechada` — Validar e Imputar recusam (409) partida processada, com
    W.O. ou anulada, e a GRAVAÇÃO repete a pergunta (corrida com o PROCESSAR); o
    Validar só aceita `approved: true` literal; e a **TERCEIRA PORTA**, achada pelo
    Guardião de Regulamento e escalada pelo Supervisor: o `RESPONDER_WO` regravava
    `calculado:false` em partida processada (aprovar justificativa depois de
    processar = 4 pontos/2 V de uma partida), não conferia se o pedido estava
    pendente, gravava o status antes de conferir, e confiava no `matchId`/
    `adversario_id` do pedido — que nasce num `SOLICITAR_WO` SEM SESSÃO (0.7.1):
    um pedido forjado, aprovado, criava o ponto. Agora: pedido lido no circuito,
    só pendente, partida = a do pedido, faltoso tem de jogar a partida,
    beneficiário derivado da partida, aprovar recusa partida processada (recusar
    segue livre), status gravado condicional ao pendente e DEVOLVIDO a pendente se a
    partida não for gravada (corrida com o PROCESSAR; se a devolução também falhar, o
    organizador é avisado e o id vai ao log — Supervisores Admin, Jurídico e
    Confiabilidade, 2ª rodada). Decisão do Juliano
    (29/12, "pode") de incluir na mesma subida. Cada camada com mutação própria.
  - **Pendências que a revisão da v70 deixou (nenhuma bloqueia):**
    - **`SOLICITAR_WO` sem sessão** (é o 0.7.1): com a v70 o pedido forjado não
      cria mais ponto, mas ainda aparece na fila do organizador. E ele aceita pedido
      para partida já processada (Guardião de Regulamento) — recusar no
      `athlete-action` pede publicar aquela função.
    - **`ENVIAR_PLACAR`** (`athlete-action` ~495) recusa só `validado || rejeitado`:
      uma aba velha grava `p*_placar` numa partida com W.O. do Sistema B; inerte,
      mas reaparece se o W.O. for desfeito. Conserto: incluir `wo_tipo` (e
      `.eq("calculado", false)` na auto-validação, defesa em profundidade).
    - **"Recusado → aprovado" (mudei de ideia)** deixou de existir no
      `RESPONDER_WO`; o caminho é o `APLICAR_WO` justificado.
    - **Pergunta de regra (Supervisor de Regulamento):** no Sistema B, aprovar a
      justificativa sobre placar validado e AINDA NÃO processado faz o W.O. passar
      por cima da partida jogada (igual ao `APLICAR_WO`). Não é defeito; é decisão.
    - **As 7 partidas anuladas do BH** (W.O. justificado do Sistema A gravado antes
      de 15/11, sem `wo_tipo`; sem placar de atleta — não vieram do "Recusar")
      ficam sem saída pela tela. BH encerrado; registro, não conserto (ver 1.3o).
    - **O ramo `!approved` do reducer** (`App.jsx` ~1248) é código morto: limpar na
      próxima subida do app.
    - **`ImputarResultadoForm` apaga o placar digitado antes da resposta**
      (`App.jsx` ~11656): numa recusa o organizador redigita (Experiência Admin).
    - **A barra de erro** (`AcaoErroBar`) usa um vermelho fora da paleta e letra
      11px (Designer Visual; anterior a esta onda).
    - **Justificativa legítima que chega DEPOIS do processamento** (Experiência
      Admin e Atleta, 2ª rodada): o "Aprovar" é recusado (certo — contaria a partida
      de novo) e a única saída é "Recusar". A mensagem do motor (v70) orienta a
      recusar com o motivo real e avisar o atleta; mas o **WhatsApp da recusa**
      (`App.jsx` ~12124, "ainda precisa jogar e registrar o placar") e o **motivo
      padrão** "Justificativa insuficiente" (~11968) ficam injustos nesse caso.
      Próxima subida do app: exigir motivo escrito ou esconder o "Aprovar" quando a
      partida já está processada. E **decisão de regulamento do Juliano** (versão
      nova, regra 7): até quando o organizador pode aprovar uma justificativa, e o
      que acontece com o pedido que sobrevive ao processamento ("expirado"?). O
      pedido fica pendente na fila até alguém recusar; o atleta não o vê, porque a
      partida sai de "em aberto" (Supervisor Atleta).
    - **"Mudei de ideia" pelo `APLICAR_WO` justificado** deixa o pedido como
      "recusado" e a mensagem ao atleta como "não aprovada"; o organizador avisa à
      mão, e nenhuma tela lhe diz que esse é o caminho.
    - ⚠️ **W.O. DUPLO seguido de justificativa aprovada dá vitória a quem faltou**
      (Supervisor de Regulamento, 29/12/2026, medido rodando o motor, Sistema B):
      `APLICAR_WO duplo_culposo` → um dos dois pede justificativa → aprovar →
      processar = o OUTRO faltoso fica com **2 pontos e 1 vitória sem ter jogado**,
      e o injustificado dele some da contagem. **Já existia antes da v70** (o
      beneficiário vinha do `adversario_id` do pedido, com o mesmo efeito); é da
      família do **1.3h** ("ambos justificados"), que não cobre o duplo. Conserto
      barato: o `RESPONDER_WO` recusar aprovar quando a partida já tem
      `duplo_culposo`, ou `justificado` com o outro atleta como faltoso. E o
      **vB-01 não tem a linha** "os dois faltaram, um justificou" no Cap. 07 —
      ela vai no **vB-02** (regra 7). ✅ **Decisão do Juliano em 30/12/2026: fechar
      já na v70** — o `RESPONDER_WO` recusa (409) aprovar em partida com
      `duplo_culposo` ou com `justificado` de OUTRO faltoso. O que o regulamento
      deve dizer nesse caso continua aberto para o **vB-02**.
    - **Sistema A, texto impreciso** (Guardião e Supervisor de Regulamento, 30/12):
      culposo(F1) → "Justificado (anula)" ou aprovação → o pedido de F2 recebe 409
      "já tem a justificativa do outro atleta", porque o `wo_faltoso_id` antigo fica
      gravado; no A a partida está anulada e ninguém ganha. Nenhum ponto se move.
      Conserto: valer as duas guardas novas só no B, ou trocar o texto no A.
    - Em B, aprovar pedido sobre partida **anulada** (`rejeitado`) grava `wo_tipo`
      sem efeito (o processamento ignora anuladas). Quase inalcançável desde que o
      "Recusar" do Validar saiu; registro.
    - **`APLICAR_WO` sem gravação condicional** (Guardião de Regulamento, 2ª rodada):
      tem a guarda `calculado` → 409, mas o `update` não repete a pergunta — a mesma
      janela de milissegundos que a v70 fechou no Validar, Imputar e `RESPONDER_WO`.
      Não alcançável pela tela; residual.
    - **`.select("id")` depois de `update` e `.is()` no `update`** só foram
      exercitados no banco em memória: o primeiro uso real será a primeira
      justificativa aprovada (ou validação) depois da v70 — conferir na tela.
    - **Decisão de política para o Juliano (Supervisor Jurídico):**
      `atletas.motivo_reprovacao` e `circuito_atletas.motivo_reprovacao` são texto
      livre digitado pelo organizador ao recusar INSCRIÇÃO e têm SELECT para o
      visitante anônimo — a mesma classe do `motivo_rejeicao` que a v70 fechou.
      Opções: tirar a coluna do SELECT do `anon`, trocar por motivo padronizado,
      ou apagar na anonimização.
- **1.3s — 📐 LIMITE CONHECIDO DAS ASSERÇÕES DE FONTE: elas prendem a linha que
  CALCULA, não a que CONSOME.** Apontado pelo Supervisor de Confiabilidade em
  20/11/2026, na onda das telas, com medição.
  As asserções do `App.jsx` são checagens no texto fonte (o arquivo não é
  executado por teste, fora os quatro recortes puros — ver `CLAUDE.md`). Uma
  asserção por ponto prova que *aquela linha faz a pergunta certa*; ela **não**
  prova que alguém usa o resultado. Medido: desligar o consumo deixava a bateria
  verde em três casos — `hasNextRound = false && …`, o `pct` deixando de usar o
  `val`, e o `semSub` esvaziado.
  **Dois foram fechados nesta onda** (o `pct` ganhou asserção própria, porque é a
  barra que o organizador olha; o `naoResolvidos` do botão idem). **Ficam
  abertos** o `hasNextRound` e o `semSub`: neutralizar o CONSUMO deles passa
  verde.
  **Não há conserto barato** — o conserto de verdade é executar o componente, que
  é precisamente o que a casa decidiu não fazer no `App.jsx`. O que vale é saber:
  **"tem asserção" significa "a conta está certa", não "a tela mostra".** Quem
  mexer nesses pontos confere na tela, não só na bateria.

  **E os TRÊS pontos que ainda fazem a pergunta pela metade**, varridos pelo
  Supervisor de Confiabilidade em 20/11/2026 para a próxima onda não os
  redescobrir — ✅ **os três RESOLVIDOS em 21/11/2026** *(no fonte; **publicados só em
  25/12/2026**, `100121a` — a árvore revisada ficou 34 dias sem commit)*, na onda do "tem
  resultado?", e os dois primeiros eram defeito de verdade:
  - ✅ **`App.jsx:7441`, o `pendencias:`** — contava `p1Submitted && p2Submitted
    && !validated && !rejeitado`, sem perguntar pelo W.O. **Consertado** com
    `&& !temWo(m)`, asserção e mutação (M15). É um NÚMERO que o organizador lê:
    a aba "Pend." pedia atenção para um jogo decidido e a página aberta não
    tinha o que mostrar, porque ela já perguntava desde 20/11.
  - ✅ **`App.jsx:11268`, a lista de partidas com prazo por chave** — era a
    `AdminEtapa`, e **foi a tela em que o Juliano viu o defeito em 21/11/2026**:
    o título dela é uma promessa de prazo ("Rodada 1 — Partida: até 15/11") com
    o jogo de W.O. dentro. **Consertada** com `&& !temWo(m)` (M1).
  - ✅ **`App.jsx:9927`, o `pctValidado` do painel** — a pergunta "decidir se
    conta W.O." **não existe: ele é CÓDIGO MORTO.** Medido em 21/11/2026:
    `grep -c pctValidado src/App.jsx` devolve **1** — a declaração, e nenhum
    consumo. A barra que o organizador vê é a do `val`/`pct`, consertada em
    20/11. **Nada a decidir; fica a dívida de REMOVER**, que é o conserto certo:
    conta morta com nome de conta viva é o que faz a próxima pessoa concluir que
    a barra está quebrada. Não removi na onda do dia porque remoção sem asserção
    que prenda a ausência é mudança que ninguém guarda — vai com a próxima que
    tocar o painel.

- **1.3t — 🟡 `pctValidado` É CÓDIGO MORTO NO PAINEL (`App.jsx:10020`).**
  Nascido do fechamento do 1.3s em 21/11/2026, e aqui para não se perder no corpo
  daquele item. Uma declaração, zero consumo, e o nome dela promete exatamente a
  conta que o organizador olha. **Conserto:** apagar as três linhas, com asserção
  que prenda a ausência (`!/pctValidado/`), para não voltar.

- **1.3u — ✅ DECIDIDO NÃO FAZER: o W.O. NÃO entra no feed da Comunidade nem na
  mensagem de "resultados".** Varrido em 21/11/2026, na onda do "tem resultado?".
  `App.jsx:13677` (feed) e `:4647` (categoria "resultados" do WhatsApp) filtram
  `m.validated` e portanto não mostram W.O. **Não é defeito, é decisão**, e ela
  não é minha de tomar sozinho em silêncio: o feed e a mensagem coletiva SAEM
  para o grupo, e anunciar "Fabio venceu por W.O." expõe publicamente quem não
  compareceu. O vB-01 Cap. 07 prevê aviso **formal e individual** no 1º
  injustificado — não divulgação ao grupo. Se o Juliano quiser anunciar, é
  decisão dele e vale escrever a frase com cuidado. **Registrado como decidido
  para a próxima varredura não "consertar" por simetria.**

- **1.3z — ⛔ DEFEITO DE MOTOR: O MOTOR SE CONTRADIZ SOZINHO NO DESEMPATE DE
  CONFRONTO DIRETO QUANDO A PARTIDA TEM PLACAR *E* W.O.** Achado pelo Supervisor
  de Regulamento em 21/11/2026, e **este é o único item desta rodada que NÃO é de
  tela** — por isso fica registrado em vez de consertado numa onda só de front.
  **A cadeia, e eu a reconferi abrindo o arquivo:**
  - o `PROCESSAR_RODADA` **filtra** `.is("wo_tipo", null)` na varredura de placar
    (`admin-action:1378`) e paga o W.O. pela varredura própria (`:1382`) ⇒ nos
    **pontos**, o W.O. tem precedência, e está certo;
  - mas o `confrontoDiretoDB` (`:549`) e o `saldoSetsB` (`:578`) filtram só
    `rejeitado`, `!validado` e placar nulo — **nenhum dos dois olha `wo_tipo`**;
  - e o `APLICAR_WO` **não limpa** `placar1/placar2/validado` ao gravar o W.O.
    (medido na onda de 20/11), então **o placar sobrevive na linha**.
  **Resultado medido por ele:** placar 1×3 para o Molina + W.O. culposo a favor do
  Fabio → **o motor paga o Fabio** (saldo 2, V 1) e **o confronto direto credita o
  Molina** (−1). O confronto direto é o **3º critério** de desempate nos **dois**
  sistemas (vB-01 Cap. 09 e `cmpRankingDB` do A) ⇒ é critério que **reordena
  ranking**, não cosmética.
  **Não está vivo** (exige o estado `validado` + `wo_tipo`, que hoje não existe em
  produção), e **não bloqueava a onda de tela** — mas desempate é a primeira linha
  do mandato do Guardião de Regulamento e **isto não estava em item nenhum**: o
  `ROADMAP:1939` fala de **cobertura de asserção** do desempate, não disto.
  **Conserto, escolher um:** (a) o `APLICAR_WO` limpa `placar1/placar2/validado` ao
  gravar `wo_tipo` — mais limpo, porque remove o estado ambíguo da origem, mas
  **apaga dado que o organizador lançou**; ou (b) os dois desempates passam a
  ignorar partida com `wo_tipo` — mais conservador, e espelha o que o
  `PROCESSAR_RODADA` já faz. **Pede asserção com cenário de `validado`+W.O.
  discordantes, exigindo que a ordem do ranking concorde com quem RECEBEU os
  pontos, e mutação.** É mudança de MOTOR: as 8 duplas completas.

- **1.3y — ⛔ O BANCO EM MEMÓRIA DISCORDA DO POSTGRES NO RAMO DE *UPDATE* DO
  UPSERT — e isso FALSEIA cenário de bye e de fila.** Achado pelo Guardião de
  Regulamento em 21/11/2026 enquanto perseguia a invariante do Cap. 05 numa
  temporada completa. **Não é defeito do motor** — ele investigou até o fim e
  provou que é artefato do INSTRUMENTO.
  **A cadeia:** o `mirrorSazonal` (`admin-action:70`) faz `upsert` em
  `circuito_atletas` **sem** `inscrito_em`. No Postgres o `ON CONFLICT DO UPDATE`
  **não toca** coluna ausente; o banco em memória (`testes/banco-falso.mjs:496`,
  `comPadroes` + `Object.assign`) aplica o DEFAULT **também no UPDATE**, e
  **re-estampa `inscrito_em` com `now()`**. Efeito medido: a partir da 2ª
  `PROCESSAR_RODADA` todo atleta parece "entrante tardio" diante do critério de
  bye (`inscrito_em <= criado_em da escala`, `admin-action:1582`) e **ninguém**
  fica elegível — a contabilidade fechava em 25 onde o Cap. 05 manda 26. Sonda
  dele, instalada e revertida:
  ```
  round=1  escaladaEm=…30.384Z  candidatos=[atl-06]  -> bye pago
  round=2  escaladaEm=…30.384Z  candidatos=[]        -> bye NÃO pago
  ```
  Reposto o `inscrito_em` original, fecha em **26** e o bye da rodada 2 é pago.
  **Por que isto é grave e não é só curiosidade:** hoje nada passa verde por
  engano, porque a bateria **não tem** asserção de bye em rodada par depois de a
  ímpar ter sido processada. Mas **qualquer asserção escrita ali mediria o cenário
  errado** — e contaminaria também o `order("inscrito_em")`, que é a fila do teto
  de 20 (`admin-action:1100` e `:1116`). É a mesma família do harness antigo de
  `harnesses/`: instrumento que discorda do real é pior que instrumento que falta.
  **Conserto:** o `upsert` do banco falso deixar de aplicar DEFAULT no ramo de
  UPDATE. É trabalho de infra de teste (Guardião de Confiabilidade / Curador), não
  desta onda.
  **A sonda, descrita aqui em vez de apontada** (o guardião a deixou em pasta de
  sessão, que morre e levaria a prova): monte uma temporada Sistema B com número
  ÍMPAR de atletas (9 bastam), rode `INICIAR_ETAPA`, imprima antes de cada
  `PROCESSAR_RODADA` o `inscrito_em` de cada `circuito_atletas` e o `criado_em` da
  escala, e compare. Na rodada 1 há candidato a bye; na 2, a lista vem **vazia**,
  porque o `inscrito_em` de todos foi re-estampado com `now()` pelo upsert do
  `mirrorSazonal`. Reponha o `inscrito_em` original antes de processar e a
  contabilidade fecha em 26.

- **1.3w — 🟡 DOIS ÚLTIMOS LUGARES DA PERGUNTA "TEM RESULTADO?", achados pelo
  Supervisor de Confiabilidade em 21/11/2026 depois de dois agentes varrerem o
  arquivo.** Nenhum dos dois afeta a temporada corrente; os dois são a mesma
  forma da queixa do Juliano.
  - **`App.jsx:4544`, o ARQUIVO DE TEMPORADAS ANTERIORES.** O filtro é
    `arquivo.filter(r => r.validado && !r.rejeitado && r.placar1 != null)` — e
    `placar1 != null` descarta **toda** partida decidida por W.O. Logo, virada a
    temporada, o W.O. **desaparece do histórico** em silêncio. ⚠️ **Antes de
    consertar há uma MEDIÇÃO a fazer**, e ela decide se dá: o registro arquivado
    traz `wo_tipo`? O supervisor não verificou, e eu não vou afirmar que traz.
    Conferir na tabela de histórico antes de escrever linha.
  - **`App.jsx:13011`, a EXPORTAÇÃO DE DADOS DO ATLETA.** Manda
    `validada: !!m.validated` com `placar: null`, ou seja declara `validada:false`
    para um jogo que **tem** resultado. Risco baixo (o campo é informativo), mas é
    a mesma forma, e é dado que sai do app.

- **1.3x — 🟢 RISCOS COSMÉTICOS ACEITOS EM 21/11/2026, com data, para não
  voltarem como descoberta.** Os três foram sabotados VERDES pelo Guardião de
  Confiabilidade e julgados não-bloqueantes pelo Supervisor; **dois dos três
  foram fechados na hora** porque custavam uma linha:
  - ✅ a **cor e o fundo** da etiqueta de W.O. na `TabelaView` ganharam asserção
    (mutações J e J2, vermelhas). Fechados porque **cor é mensagem**: texto
    dizendo "W.O." com fundo terracota, que é a cor de jogo ativo, ainda mente —
    e a cor é o que o Juliano viu.
  - 🟢 **aberto, aceito:** a **borda** do `MatchCard` no ramo de W.O.
    (`rgba(156,111,62,0.4)`) não tem asserção. Apagá-la não muda informação
    nenhuma, só o contorno.
  - 🟢 **aberto, aceito:** a troca de rótulo **"Decidido em" / "Validado em"** no
    `AdminHistorico` não tem asserção. Trocar um pelo outro erra uma palavra, não
    um dado.
  *(E um MUTANTE EQUIVALENTE, registrado para a próxima rodada não o caçar: no
  `seloDoAtleta`, trocar `meu > dele` por `>=` fica VERDE. Só difere em placar
  empatado, que não existe em partida validada de tênis de mesa. Verde correto,
  não furo.)*

- **1.3v — 🟡 AS ESTATÍSTICAS DO ATLETA NÃO CONTAM O W.O. NA FORMA NEM NA
  SEQUÊNCIA.** Medido em 21/11/2026. `App.jsx:8182`, `:8293`, `:8328`, `:8348` e
  `:8366` montam forma, sequência e confrontos com `m.validated && m.calculado`.
  O W.O. **conta** nos números do atleta (`vitorias`/`derrotas`/pontos, que o
  motor grava), mas **não aparece** na lista de jogos dessas telas — então
  "últimos 5" pode mostrar 4. **Nenhum número de competição errado**; é o retrato
  que fica incompleto. **Conserto:** decidir se uma vitória por W.O. entra na
  "forma" (eu diria que sim, com marca própria) e aplicar nos cinco pontos.

  ⚠️ **E A PERGUNTA QUE FICOU ABERTA NA REVISÃO ESTÁ MEDIDA: o caso É alcançável.**
  Eu e o supervisor deixamos em aberto se um W.O. pode coexistir com os dois
  placares já enviados. **Pode.** Medido lendo as quatro escritas do `APLICAR_WO`
  (`admin-action`): ele grava `wo_tipo`, `wo_faltoso_id`, `wo_beneficiario_id`,
  `admin_aprovado_em` e `calculado`, e **não toca** em `p1_placar*`,
  `p2_placar*`, `p1_enviado_em` nem `p2_enviado_em`. Logo a sequência "os dois
  atletas enviam o placar → o organizador aplica W.O." deixa a partida com W.O. e
  com os dois placares de pé. Isso torna o `:7441` um defeito **real**, não
  hipotético — e confirma que o conserto do `waitingVal` nesta onda não era zelo.

- **1.4 — ⚖️ "Não coletamos dados financeiros" é impreciso.** A tela de
  consentimento promete isso, e o app **guarda** `pagamentos.valor`,
  `pagamentos.metodo` (`pix`), `pagamentos.status`, `confirmado_em` e
  `pagamentos.observacao` (texto livre do organizador) — além de exibir a chave
  PIX. Não é dado de **cartão**, e a promessa provavelmente **quis** dizer isso;
  mas quem lê não tem como saber. **Esta é a mesma família do defeito que originou
  a onda** (a palavra "CPF" apagada da mesma frase quando o app passou a coletar
  CPF) — a frase lista dados e a lista envelhece com o produto.
  **Conserto já disponível e sem efeito jurídico:** o texto correto **já existe**
  em `docs/POLITICA_PRIVACIDADE.md` — ver 1.6. Entra em versão nova de
  `PRIVACIDADE_VERSAO` (hoje `privacidade-2026-10-v1`), não por edição no lugar.
  **Convenção que nasceu aqui e vale para tudo: o resumo pode prometer MENOS que
  a política, nunca MAIS.** *(Guardião Jurídico, 11/10/2026 — registrada em
  `docs/GOVERNANCA_AGENTES.md`.)*

- **1.5 — ⚖️ A anonimização não alcança a tabela `pagamentos` — e o buraco é maior
  que `observacao`.** Medido por mim no fonte da `anonimizar-atleta` em 12/10: ela
  toca `atleta_documento` (delete), `atleta_sessao` (delete), `mensagens_enviadas`,
  `solicitacoes_wo`, `circuito_atletas` e `atletas` — e **`pagamentos` não aparece
  nenhuma vez**. Sobrevivem à exclusão pedida pelo titular:
  - **`pagamentos.observacao`** — **texto livre digitado pelo organizador**
    (`App.jsx:8313`/`:8320`), **exibido na tela** (`:8454`). Texto livre sobre uma
    pessoa é o pior caso: ninguém sabe o que tem dentro;
  - **`pagamentos.comprovante_url`** — um comprovante de PIX carrega **nome
    completo e dados bancários** do pagador (ver 1.7).

  Agravantes: `LISTAR_PAGAMENTOS` faz **`select("*")`** (`admin-action:2667`), ou
  seja devolve as duas colunas inteiras; e o `backup-clube-tenis-mesa` copia
  `pagamentos` com **`colunas: "*"`** ⇒ o texto livre **também vai para o backup**,
  onde a anonimização não chega de jeito nenhum. **Decisão de conteúdo:** apagar,
  pseudonimizar, ou declarar retenção por obrigação fiscal/contábil (que é uma base
  legal legítima e **pode** justificar manter o registro financeiro — mas não o
  texto livre). **Guardião Jurídico + Segurança.**

- **1.6 — 📄 A `POLITICA_PRIVACIDADE.md` é MAIS CORRETA que a tela e não está
  servida em lugar nenhum do app.** Conferido por mim em 12/10:
  `grep -rn 'POLITICA_PRIVACIDADE\|politica-privacidade' src/ supabase/ index.html
  public/` devolve **zero**. O documento existe (`docs/POLITICA_PRIVACIDADE.md`,
  08/09/2026), é o texto que a Onda 4 manda revisar juridicamente, e **nenhum
  atleta tem como chegar nele** — o que o atleta lê é o **resumo** da tela de
  inscrição, que é justamente o texto impreciso do 1.4.
  **Situação a corrigir:** o app faz o atleta aceitar um resumo e **não oferece** a
  política inteira. Com a `PRIVACIDADE_VERSAO` nascendo agora, este é o momento de
  decidir **o que exatamente a versão versiona** — o resumo da tela, a política, ou
  os dois travados juntos. Se forem os dois, eles passam a **não poder divergir**,
  e isso é a única forma de a convenção do 1.4 ser verificável em vez de combinada.
  Pede decisão do Juliano + **Jurídico**.

- **1.7 — `pagamentos.comprovante_url` não tem tela de nenhum dos dois lados.**
  A coluna é **escrita** por `admin-action:2608` e `athlete-action:643`, e:
  - **o atleta não tem como enviar** o comprovante pelo app — as três telas
    mandam ele "fazer o PIX e mandar o comprovante **ao organizador**"
    (`App.jsx:3076`, `:4547`, `:10283`), ou seja por fora, no WhatsApp;
  - **o organizador não tem como ver** — o `ComprovanteBotao`/`JustificativaWo`
    (`:11079`/`:11105`) servem o comprovante de **W.O.**, não o de pagamento; e a
    função `comprovante-url`, que assina as URLs, **só** atende o bucket do W.O. e
    **só** autoriza contra `solicitacoes_wo` (`comprovante-url:175`).

  ⇒ a coluna é **inalcançável pelas duas pontas**. Consequência prática no piloto:
  a prova de pagamento vive no WhatsApp do organizador, fora do app e fora de
  qualquer controle de retenção — e é exatamente o dado que o 1.5 diz que a
  anonimização não alcança. Decidir: **construir as duas telas** (com o `comprovante
  -url` ganhando escopo de pagamento) **ou remover a coluna** e assumir que o
  comprovante é extra-app. Não deixar escrita sem leitura.

- **1.8 — O atleta não consegue reler o regulamento depois de aceitar.**
  ⚠️ **NÃO é item novo:** isto é o **`0.10.22`**, aberto desde 16/09/2026 — não o
  duplique. O que o piloto acrescenta é **urgência e um fato novo**: os **3 atletas
  do `bh2`** aceitaram o `vB-01` e, estando logados, **não têm porta nenhuma** para
  reler o texto; e como o `vB-01` agora está congelado (1.2), o único caminho que o
  `0.10.15(b)` abriu — o botão **dentro** do card de re-aceite — não serve, porque
  o card só aparece para quem está **fora** de dia. Quem está em dia precisa
  **deslogar** para ler o que aceitou. Ver `0.10.22` para os três pontos de entrada
  e os números de linha.

- **1.9 — A coluna `circuitos.meses_temporada` entrou em produção sem arquivo de
  migração.** Conferido por mim no banco em 12/10: a coluna **existe**, o `anon`
  **tem** SELECT nela (o grant de emergência das 20:58 de 03/10), e existe o CHECK
  `meses_temporada_valido` — **e não há nenhum `.sql` em `docs/migracoes/` sobre
  nada disso** (a pasta tem 3 arquivos: dado de saúde, preço por circuito, versão
  do consentimento). Quem reconstruir o banco do zero pelos arquivos **não terá a
  coluna**, e o CHECK e o grant não aparecem em diff nenhum.
  ⚠️ **E o CHECK não faz o que o commit promete.** `9da18e4` afirma: *"recusa …
  mês repetido … O banco tem a mesma guarda em CHECK"*. O CHECK real, lido por mim,
  valida **só** `array_length = 3` e cada mês em `1..12` — **não há nada sobre
  repetição**. `[3,3,3]` passa pelo banco. A guarda de repetição existe **só na
  aplicação** (o motor, no fonte não publicado). É afirmação de documento sem a
  linha que a sustenta (regra 6); escrever o `.sql` é a hora de decidir se o CHECK
  ganha o `cardinality(distinct)` ou se a frase do commit é corrigida.

- **1.10 — Nasce o carimbo de privacidade, mas ninguém pede o re-aceite dos 15 —
  e o campo é lido em lugar nenhum.** Medido por mim no fonte em 12/10:
  `privacidadeVersao` entra no estado do app em `App.jsx:456`
  (`mapAtletaFromDb`) e **não é lido em nenhum outro ponto do arquivo**. Não existe
  card de re-aceite de privacidade, nem ação `ACEITAR_PRIVACIDADE` em motor nenhum.
  A migração `2026-10-11-versao-do-consentimento.sql` **promete** este laço nas
  próprias palavras — *"é o que permite o app pedir o re-aceite de quem está sem
  carimbo, em vez de presumir que está em dia"* — e ele **não está construído**.
  ⇒ Depois desta onda: **15 pessoas com `privacidade_versao = NULL`**, segurando um
  recibo sem versão, enquanto o texto **acabou de mudar outra vez** (ganhou *"não
  são vendidos nem compartilhados com terceiros"* e virou acordeão). A infraestrutura
  do recibo nasce certa; o **laço que a torna útil** fica aberto. Sem ele, o
  `privacidade_versao` é um carimbo que ninguém confere — exatamente o que o
  comentário do motor diz que não quer ("a versão viraria enfeite em vez de
  recibo"). **Gatilho: junto com 1.4/1.6**, que são as mudanças de texto que
  tornariam o re-aceite necessário de qualquer forma. **Jurídico + Atleta.**

## Onda 2 — Pagamento (o que destrava a venda)

Hoje o financeiro é Pix manual: o atleta paga por fora e o admin confirma na
mão. Enquanto não confirmado, o atleta não é pareado.

- **2.1 — Decidir o modelo.** `PLANO_PAGAMENTOS.md` é o documento de decisão, e
  ainda não foi decidido. Quem paga: o organizador, o atleta, os dois?
- **2.2 — Integração Asaas.** Desenhada em `PLANO_PAGAMENTOS_FATIA5_INTEGRACAO.md`,
  **nada implementado**. As tabelas `cobrancas` e `circuito_cobranca` já existem
  no banco, vazias. Pré-requisitos que bloqueiam o go-live estão listados lá —
  entre eles conta Asaas com KYC concluído e revisão jurídica das minutas.
- É a única frente onde **dinheiro se move**. Guardião de Segurança obrigatório
  em cada passo, e nunca guardar cartão — tokeniza no gateway.

## Onda 3 — Onboarding do organizador

Hoje só o super-admin cria circuito. Para escalar, o organizador precisa criar o
próprio, sozinho, com os limites do plano dele. Inclui cadastro de organizador e
aceite dos termos.

## Onda 4 — Legal e marca

- Revisão jurídica de `TERMOS_ORGANIZADOR.md` e `POLITICA_PRIVACIDADE.md`
  (também bloqueiam a Onda 2).
- Confirmar o nome legal do controlador e o canal de exercício de direitos.
- Registro da marca no INPI — o símbolo gráfico é o ativo protegível; o nome é
  descritivo.
- Domínio neutro: o site segue em `clubedotenisdemesabh.com.br` (com "bh"),
  enquanto a plataforma é nacional. Decisão de negócio, não técnica — troca de
  domínio junto com a Onda 4. *(O nome do app já foi resolvido em 08/09/2026:
  "Clube do Tênis de Mesa", sem "BH" — ver `docs/curadoria-log.md`. Só o
  domínio ficou pendente.)*

## Onda 5 — Operar em escala

Painel de números com cuidado de LGPD, monitoramento e alertas, backups
verificados, plano de incidente, suporte e documentação para organizadores.
Revisar limites (quantos circuitos e atletas aguentam) e um passe de segurança
geral antes de abrir cadastro para terceiros.

---

## Decisões ainda em aberto

- **✅ RESOLVIDA em 29/09/2026 (noite) — o 2º desempate do Cap. 09 em circuito PÚBLICO.**
  O Juliano decidiu que *"pode nascer de qualquer uma das formas, o admin decide quando
  abrir"* — ou seja, **público e privado têm de funcionar igual**, o que derrubou a solução
  anterior (só cobria o privado). Foi pelo **caminho 2** da lista abaixo: a leitura de
  circuito não-BH passa pelo **porteiro** (`circuito-dados`), que roda com service role e já
  pedia e devolvia `wo_culposos_temporada`; para circuito público ele serve qualquer um sem
  credencial, então o caminho anônimo deixou de ser necessário. **A decisão da fase 4C não
  foi revertida** — a coluna continua sem grant ao `anon`. O BH segue no caminho de sempre.
  O porteiro ganhou também o caminho do **PIN do super-admin**, que faltava (num circuito
  privado ele levava 403, o app caía em silêncio na leitura anônima e lia zero — a correção
  do Bloco 2 era inerte justamente para o dono da plataforma), com o **mesmo freio de
  tentativas** do `admin-action`. ⛔ **No fonte, não no ar** — `circuito-dados` é a **1ª**
  peça da ordem de subida. O texto original fica abaixo como registro do porquê.
  <details><summary>o registro</summary>

- **~~⚠️ O 2º desempate do Cap. 09 continua MORTO em circuito PÚBLICO.~~** *(29/09/2026,
  registrado pelo Curador; achado declarado pelo autor no commit `6266f11`.)*
  O item 0.10.34 consertou o **caminho do porteiro** (circuito privado, via
  `circuito-dados`): o campo `wo_culposos_temporada` agora atravessa os dois adaptadores
  do app. **Mas em circuito público o app lê `circuito_atletas` direto**, e essa coluna
  **não tem grant de leitura para o visitante anônimo** — ela foi **excluída de
  propósito** na fase 4C, junto com `desconto_pct` e `isento`, por decisão do Guardião de
  Segurança (`fase4c_reabrir_leitura.sql`, comentário *"23 colunas seguras; EXCLUI
  desconto_pct, isento, wo_culposos_temporada"*, com teste anon obrigatório exigindo
  **401** naquela coluna).
  **Consequência de hoje:** num circuito **público** de Sistema B, o app lê zero para
  todo mundo, e o 2º critério de desempate do Cap. 09 (*"menos W.O. injustificados"*)
  **nunca decide nada** — o ranking cai direto para o 3º critério, silenciosamente. O
  Cap. 07 (painel de suspensão por 2 culposos) tem o mesmo buraco no caminho público.
  **A decisão é do Juliano, e é de privacidade, não técnica:** o número de faltas
  injustificadas de um atleta passa a ser **legível por qualquer visitante da internet**
  se a coluna for liberada. Os três caminhos possíveis:
  1. **Liberar a coluna ao `anon`** (uma linha de `grant select`) — resolve, e torna o
     dado público. ⚠️ Passa pelo Guardião de Segurança **e** pelo Jurídico, e pela regra
     4 do `CLAUDE.md` (grant na mesma migração).
  2. **Expor o número pelo porteiro também no circuito público** — mantém o dado fora do
     alcance direto, custa uma mudança de leitura no app.
  3. **Não fazer nada e dizer isso no regulamento** — o Cap. 09 passaria a descrever um
     desempate que só vale em circuito privado, o que é pior.
  **Enquanto não for decidido, o Cap. 09 promete o que o app não cumpre em circuito
  público** — é a regra 6 do `CLAUDE.md` em aberto, com data.
  </details>

- **✅ RESOLVIDA em 29/09/2026 (noite) — o pareamento do Sistema B no sorteio.** O Juliano
  decidiu: *"não pode ter repetição de atleta"*. Entrou o **rodízio pelo método do círculo**
  (`escalaCirculo`), que fixa um atleta e gira os demais montando a temporada **inteira de
  uma vez** — para n atletas dá n-1 rodadas sem nenhuma repetição. Medição refeita nas
  mesmas 120 temporadas completas por configuração: **8/sorteio foi de 13/120 para 0/120**;
  as outras já eram 0/120. A ordem do rodízio é sorteada **uma vez por temporada**, derivada
  de um hash de (atleta + temporada/ano) — estável entre o `INICIAR` (rodadas 1-2) e os
  `AVANCAR` (3-4, 5-6), e muda sozinha na virada, **sem coluna nova**. Rede de segurança: se
  o rodízio produzir um confronto já jogado (só acontece quando o grupo muda no meio da
  temporada), cai no pareamento antigo — e há medição de que ela importa (12 atletas com 4
  saindo: **com** a rede 0 repetições, **sem** a rede 3 em todas as 40).
  ⚠️ **O modo GRUPOS fica de propósito no pareamento dinâmico**, e aqui está a parte que
  custou um **NO-GO**: aplicar o círculo ao grupos zeraria a repetição (medido 0/400) mas
  **destruiria a regra que o próprio Cap. 03 promete na mesma frase** — ele pareia por
  proximidade na tabela de pontos. Então a garantia do **sorteio é ESTRUTURAL** e a do
  **grupos é ESTATÍSTICA**, e o texto passou a dizer as duas separadas. A taxa medida do
  grupos com o método certo (vencedor sorteado e rodadas processadas) é de **198 em 2000
  temporadas, 9,9%**, com 8 atletas e elenco completo — e o **número não vai para o
  regulamento**, só o teto invariante: ver a REGRA NOVA de 29/09 em
  `docs/GOVERNANCA_AGENTES.md`, corolário 2.
  ⛔ **No fonte, não no ar.** O texto original fica abaixo como registro.
  <details><summary>o registro</summary>

- **~~⚠️ O pareamento do Sistema B REPETE adversário com exatamente 8 atletas no sorteio.~~**
  *(29/09/2026, medido, não estimado.)* Em **120 temporadas completas** por configuração:
  **8 atletas / sorteio → 13 em 120** temporadas com **uma** repetição de confronto;
  8/grupos → 0 em 120; 9, 10 e 12 / sorteio → 0 em 120.
  **A causa:** com 8 atletas cada um tem **7** adversários possíveis e a temporada usa
  **6** — quase o rodízio completo. O motor escolhe a melhor solução **de cada rodada**,
  sem olhar as seguintes; uma escolha boa na rodada 3 pode deixar a rodada 6 sem saída.
  E **8 é o mínimo de atletas**, ou seja, é a configuração mais provável do 2º circuito.
  **O texto já foi alinhado ao motor** (*"evitando repetir"*, com a explicação) — então
  ninguém está sendo enganado hoje. O que fica em aberto é o contrário: **alinhar o motor
  ao que seria melhor.** Existe algoritmo que evita sempre (rodízio pelo método do
  círculo), mas **trocar o algoritmo de pareamento é mudança de MOTOR** — toca a regra da
  competição, exige as 8 duplas, e mudaria o pareamento de qualquer circuito B futuro.
  **Não é decisão de agente.** A asserção da bateria afirma hoje o limite medido
  (no máximo 1 repetição, ninguém enfrenta o mesmo três vezes): se alguém melhorar o
  pareamento ela continua verde; se alguém piorar, fica vermelha.
  </details>

- **⚠️ DADO DE SAÚDE LEGÍVEL PELO VISITANTE ANÔNIMO — e 5 linhas de produção a sanear.**
  *(29/09/2026, condição BLOQUEANTE da 4ª rodada de guardiões. Achado do Guardião Jurídico,
  medido e ampliado pelo autor em `434b16d`.)* A parte de código **está feita**: o
  `RESPONDER_WO` copiava o **texto inteiro** da justificativa de W.O. — campo livre onde cabe
  atestado médico — para `partidas.motivo_rejeicao`, e hoje grava só o rótulo. **O que fica
  aberto é a permissão e o passivo:**
  - `partidas.motivo_rejeicao` tem `SELECT` para `anon`, a política
    `leitura_publica_partidas` libera qualquer partida de circuito **público**, e **o BH é
    público**;
  - **5 das 34 partidas já carregam `W.O. Justificado — <texto>`** — dado de saúde de cinco
    pessoas reais, publicamente legível **hoje**;
  - `solicitacoes_wo` expõe ao `anon` a `justificativa`, o `comprovante_url` e os **dois
    nomes**, pela política gêmea;
  - a anonimização nunca tocava `partidas`, e essa tabela sobrevive ao projeto.
  **Não foi introduzido por esta onda** — mas é ela que promete o contrário ao titular.
  **Por que não foi consertado junto:** o app lê a tabela com `select *`, e tirar o grant de
  uma coluna **quebraria a leitura inteira** — é exatamente a **armadilha que já derrubou o
  app** em 07/09 (regra 4 do `CLAUDE.md`). O conserto certo é **passar pelo porteiro**, com
  **migração**, em rodada própria. Passa pelo Guardião de Segurança **e** pelo Jurídico.
  **Ação separada e imediata:** sanear as 5 linhas em produção não depende da migração.

- **⚠️ As 10 fotos órfãs num bucket PÚBLICO — o conserto está no fonte, a limpeza não.**
  *(29/09/2026, `60ccc86`.)* Medido: **23 arquivos para 13 atletas**, um deles com **seis**
  fotos antigas. Cada troca de foto deixava a anterior servindo o rosto, e o bucket é
  público — são **10 rostos publicamente acessíveis que nenhuma linha do banco aponta**. Não
  é defeito de exclusão (o apagamento por prefixo pega todas): é de **minimização** (art. 6º,
  III) — só a foto atual tem finalidade, e quem trocou a foto tomou uma decisão sobre a
  própria imagem que o app não respeitou. O `uploadFotoAtleta` **já** apaga as anteriores
  (best-effort de propósito: falhar ali não pode impedir o atleta de trocar a foto). **A
  limpeza dos 10 que já existem precisa da chave de serviço e vai por comando, autorizada
  por ele.**

- **⚠️ O freio anti-força-bruta do PIN de admin NÃO TEM ESCOPO POR IP — é um contador
  global.** *(29/09/2026, dívida que a onda tornou mais larga.)* O `pinValido` do
  `admin-action` conta **todas** as tentativas falhas da janela sem filtro nenhum:
  `.gte("tentativa_em", desde).eq("sucesso", false)`, e o `insert` não grava IP nem
  identifica quem tentou. Consequência: **5 erros de qualquer pessoa, de qualquer lugar,
  trancam o painel para todo mundo, inclusive para o Juliano** — é uma negação de serviço de
  custo zero para quem ataca. E o `circuito-dados` **reusa a mesma tabela e a mesma
  contagem** (comentário próprio: *"é o MESMO freio do `admin-action`"*), então a onda de
  29/09 **duplicou a superfície** desse efeito ao dar ao porteiro o caminho do PIN do
  super-admin. O `login-atleta` não sofre disto — o freio dele é **por atleta**
  (`pin_tentativas`/`pin_bloqueado_ate` na linha). Conserto pede coluna de IP (ou de
  identificador de origem) e decisão de qual janela vale por IP e qual vale global — **as
  duas juntas**, porque só por IP um atacante distribuído passa. Liga-se à dívida **0.3**
  (essas tabelas de tentativa não têm limpeza e só crescem).

- **⚠️ O `APLICAR_WO` NÃO VALIDA que o faltoso e o beneficiário são os atletas DA PARTIDA.**
  *(29/09/2026.)* `faltosoId` e `beneficiarioId` vêm do **payload** e o motor nunca confere
  contra `partidas.atleta1_id`/`atleta2_id`. O único momento em que ele lê os dois atletas da
  partida é para **derivar** o faltoso no `tipo: "a_favor"` — nunca para **validar**. Ou seja:
  o organizador (ou o super-admin) pode lançar um W.O. injustificado contra um atleta **que
  não jogou aquela partida**, e o contador do Cap. 07 conta — o `recontarWoCulposos` é
  derivado das partidas, então o número **fica** errado de forma consistente. O escopo por
  recurso de 29/09 fechou "a partida é deste circuito?"; **não** fechou "essas pessoas são
  desta partida?". Os ids de atleta são **públicos no ranking**, e o Cap. 07 suspende com
  duas faltas. Conserto barato (uma comparação, a partida já é lida ali) + asserção.

- **⚠️ O organizador NÃO-SUPER no BH cairia na guarda de membro e levaria 403.**
  *(29/09/2026, dívida inerte hoje, declarada.)* O fallback que o Guardião de Segurança
  propôs — *no BH, quem tem vínculo com algum circuito e não tem com o BH não é do BH; quem
  não tem vínculo nenhum é roster legado puro e passa* — está escrito
  `if (!mm && ehSuper && circuitoId === bhIdEscopo)`. **Só vale para o super-admin.** Um
  organizador não-super do BH cai no `recusar = !mm` e recebe 403 ao tentar arquivar,
  desarquivar, validar inscrição ou registrar pagamento de **qualquer** atleta do roster
  legado sem linha em `circuito_atletas`. **Inerte hoje** porque ninguém ocupa esse papel no
  BH — e o BH era de teste e encerrou. **Morde no dia em que alguém for nomeado**, e é o
  caso em que a pessoa nova não vai saber que o erro é da guarda e não dela. Decidir:
  estender o fallback ao organizador, ou registrar que o papel não existe no BH por decisão.

- **⚠️ A asserção da exclusão de dados só vê UM circuito — a de dois está improvada.**
  *(29/09/2026, dívida da própria onda.)* A `anonimizar-atleta` arquiva o vínculo com
  `.eq("atleta_id", id)` **sem filtro de circuito**, que é o comportamento certo (a exclusão
  é global). Mas o cenário do teste dá ao titular vínculo com **um** circuito só, então
  acrescentar um `.eq("circuito_id", ...)` — a regressão exata que deixaria o titular
  excluído num circuito e ativo no outro — **ficaria verde**. É a mesma família do
  `select("id, telefone")`: a asserção existe, o instrumento não a exercita. Conserto: dar ao
  alvo vínculo em dois circuitos no cenário e afirmar os dois. Barato.

- **⚠️ Três caminhos da projeção do banco falso continuam abertos — e UM deles VAZA.**
  *(29/09/2026, enumerados no próprio `testes/banco-falso.mjs` por exigência do Guardião de
  Segurança, que pediu que "vaza" e "só dá falso vermelho" parassem de ser misturados.)*
  - **VAZA** (instrumento mais generoso que a produção ⇒ regressão passa **verde**):
    `upsert(...).select(...)` **não projeta** — devolve a linha inteira. É o mesmo furo do
    `select("*")` de `LISTAR_TELEFONES` e do `insert(...).select(...)` do `CRIAR_CIRCUITO`,
    no **terceiro** caminho, que o conserto de cada vez não cobriu. Perigoso, e é o que
    sobrou.
  - **Só dão falso vermelho** (instrumento mais pobre: dão trabalho, não carimbam
    regressão): `!left` (o `aplicarJuncao` só conhece `!inner`); e
    `single()`/`maybeSingle()`, que trocam o erro injetado por `PGRST116` e por isso deixam
    o ramo `telefone_duplicado` do `INSCREVER` **intestável**.
  **Contexto que dá o tamanho:** em 29/09 o `projetar` passou a **lançar erro** em forma de
  select que não modela (proposta do Guardião de Segurança, e melhor que a do autor:
  fail-closed fecha a **classe**, não o caminho). Isso resolveu o apelido do PostgREST — que
  era o único dos cinco que **vazava a linha inteira com `pin_hash`** — e o embed aninhado.
  Os três acima ficaram **fora** do portão. Restrições de coluna: `NOT NULL` é modelado (28
  colunas), `UNIQUE` é parcial, e **tipo errado, `CHECK` e chave estrangeira continuam sem
  modelo**.

- **⚠️ Quatro guardas do motor continuam INALCANÇÁVEIS pela bateria, e estão declaradas.**
  *(29/09/2026, `testes/segundo-circuito.mjs`, seção "Guardas que a bateria NÃO alcança".)*
  Não são dívida de asserção — são dívida de **instrumento**, e a regra da casa é que guarda
  inalcançável ou ganha asserção de **fonte** com o motivo declarado, ou alguém a cita um dia
  como se estivesse protegida. São: (1) o `if (eChave) throw eChave` do `INICIAR_ETAPA` (o
  banco em memória nunca faz esse `insert` falhar); (2) o `embaralhar`, que o Guardião de
  Confiabilidade instrumentou e mediu **zero chamadas** em toda a bateria — não é código
  morto, é a rede de segurança do rodízio, o único ramo não-determinístico que sobrou;
  (3) **27 das 28** colunas de `COLUNAS_NAO_NULAS` (só `solicitacoes_wo.justificativa` é
  portão provado — as outras são rede para o futuro, e a interseção entre as 57 colunas NOT
  NULL reais e toda ocorrência de `coluna: null` nas 9 Edge Functions é **vazia**); e a
  `!!ADMIN_PIN` do `circuito-dados`, que é fail-closed de verdade mas o `carrega-motor.mjs`
  **fixa** `ADMIN_PIN: "1234"`, então sabotá-la fica verde; (4) o `await bhId()` do bloco de
  escopo, que roda **fora** do `try/catch` — memoizado, mas numa instância fria uma falha
  transitória vira 500 **sem cabeçalho de CORS**, e na tela do organizador isso aparece como
  "erro de conexão" em vez de mensagem. A (4) está **registrada e não consertada** de
  propósito: mover o bloco para dentro do `try` muda a ordem das guardas de autorização, e
  isso pede rodada própria.

- **⚠️ O `vA-nc-01` continua SEM documento gerado, e o gerador tem um campo sem
  proteção.** *(29/09/2026, dívida nova, apontada pelo Curador.)* Duas coisas, e as duas
  são do item 0.10.3:
  1. **`scripts/gerar-regulamento.mjs` anuncia no cabeçalho um uso que não existe.** O
     comentário diz `node scripts/gerar-regulamento.mjs A-nc > docs/REGULAMENTO_vA-nc-01.md`,
     mas o objeto `ALVOS` tem **só a chave `"B"`**. Rodar com `A-nc` cai no
     `console.error("uso: ... B")` e sai com código 2. **Não existe
     `docs/REGULAMENTO_vA-nc-01.md`** — o texto do regulamento de rating dos circuitos
     novos continua só dentro do `App.jsx` e no trecho compartilhado de
     `REGULAMENTOS_NOVOS_CIRCUITOS.md`. **Dimensão:** acrescentar a chave `"A-nc"`
     (`fn: "ConteudoCap"`/`caps:` do ramo de rating) mais uma asserção igual à do `"B"`.
     O gatilho continua sendo o 1º circuito de rating que não seja o BH.
  2. **O campo `resumo` de cada alvo é escrito À MÃO dentro do gerador, e nada o
     protege.** A asserção da bateria compara o arquivo do repositório com a **saída do
     próprio script** — e o `resumo` está nos dois lados, porque o script o produz. Logo,
     **mudar o texto na tela não invalida o `resumo`**: ele é a única frase do documento
     que pode divergir do app sem a bateria acusar, e é a **primeira** que o atleta lê.
     Ele afirma hoje três regras de conteúdo (V=2/D=1/bye=1, ranking que zera na virada,
     e *"não há torneio de encerramento nem certificado"*). É exatamente o defeito que o
     próprio cabeçalho do script diz estar evitando — *"transcrever cria a segunda cópia
     da mesma regra"* — sobrevivendo dentro do gerador. **Conserto possível:** derivar o
     resumo do fonte, ou (mais barato) uma asserção que exija cada afirmação do `resumo`
     no texto gerado dos capítulos.

- **⚠️ A v03-13 ganhou um capítulo novo e AINDA NÃO FOI CARIMBADA.** *(29/09/2026.)*
  O capítulo do **bye** (número ímpar de atletas) entrou na `v03-13` e na
  `vA-nc-01` — e **não** na `v03-12`, que tem aceite gravado. Isso quer dizer que,
  até o carimbo, **os 15 atletas do BH jogam sob uma regra que o texto deles não
  descreve**: a rotação do bye já está no motor, e o regulamento que eles aceitaram
  continua calado sobre ímpar.
  Não é regressão — era assim antes, e agora é assim com o texto pronto do outro
  lado. Mas o carimbo da v03-13 passou a resolver **três** coisas de uma vez: o
  desconto de 80% que o texto promete e o motor não dá, os recibos apontando para
  textos que nunca existiram (0.10.11), e agora o bye.
  **Isto reforça a recomendação de carimbar a v03-13 antes de criar o 2º circuito.**

- **Rating nacional × rating por circuito.** Hoje o rating é global: o atleta
  leva o dele para qualquer circuito. Faz sentido quando os circuitos jogam
  entre si; é discutível quando são independentes. Não decidido.
- **Aposentar o PIN global do super-admin** (Fatia 4 de `historico/PLANO_PAPEIS.md`).
  A autorização por organizador já funciona ao lado dele. Nunca foi feito, de
  propósito: o Juliano não pode perder acesso durante a transição.
- **O que pode ser anunciado como pronto.** O índice do projeto diz para não
  anunciar o Sistema B nem a plataforma como prontos; na prática estão no ar,
  sem piloto. Só o Juliano decide o que comunicar.

## Fora do escopo — decidido não fazer

- **Trocar a versão do regulamento de um circuito pelo card de configuração.**
  *(28/09/2026 — ver 0.10.7, terceira ponta.)* Não se faz por configuração. Trocar
  uma versão já aceita faria o aceite de cada atleta **apontar para um texto que ele
  nunca leu** — o recibo aponta para uma *string*, e a tela renderiza o texto de
  hoje para aquela string. O caminho legítimo **existe** e é outro:
  `DEFINIR_REGULAMENTO_VERSAO`, só super-admin, com confirmação pelo nome do
  circuito, no card **📋 Regulamento deste circuito** — e com aviso prévio e
  re-aceite, como a v03-12 → v03-13 vai usar. É a regra 7 do `CLAUDE.md`.

Registrado para não voltar à mesa a cada conversa. Cada item tem o porquê.

- **Push nativo no celular** para os despachos do dia. O lembrete diário
  agendado já resolve; push nativo exige app empacotado nas lojas.
- **Escolher o número de rodadas por temporada.** Fixo em 6 (Cap. 13 do
  regulamento). A ação `DEFINIR_RODADAS` continua existindo, mas só devolve
  erro — a escolha foi removida do app de propósito.
- **Região como trava de inscrição.** O aviso de cidade/UF é informativo; quem
  aprova ou recusa é o organizador. Trava automática rejeitaria atleta legítimo
  que joga fora da cidade.
- **Guardar dados de cartão.** Nunca. Tokeniza no gateway, sempre.
- **Reverter uma partida isolada no Sistema A.** Impossível por construção: o
  rating depende da ordem dos jogos. Desfazer é sempre recalcular a temporada do
  zero — ver `PLANO_DESFAZER_PROCESSAMENTO.md`, com a prova de que o recálculo
  reproduz o estado exato (240/240 cenários).
- **Dividir o `App.jsx` em módulos.** Não há build que justifique, e o arquivo
  único é o que o projeto sabe operar.

## O que está ativo em `docs/`

| Documento | É |
|---|---|
| `ROADMAP.md` | este arquivo — o que fazer a seguir |
| `PLANO_PAGAMENTOS.md` | decisão de modelo, **não decidida** |
| `PLANO_PAGAMENTOS_FATIA5_INTEGRACAO.md` | desenho da integração Asaas, **não implementada** |
| `PLANO_DESFAZER_PROCESSAMENTO.md` | design provado (240/240), **não implementado** |
| `GOVERNANCA_AGENTES.md` | quem revisa o quê + histórico de vereditos |
| `CHANGELOG.md` | o que foi ao ar, com a versão de cada função |
| `ESTADO-DEV-app-tenis-de-mesa.md` | retrato do desenvolvimento |
| `REGULAMENTO_*` | as regras da competição — A: v03-12 (BH, vigente) + v03-13 (BH, próxima temporada, ver 0.10.15); **B: `REGULAMENTO_vB-01.md`, canônico e GERADO** do app desde 29/09/2026 — **não edite à mão**, edite a tela e rode `scripts/gerar-regulamento.mjs B` (a bateria recusa divergência); `vA-nc-01` ainda **sem `.md` próprio**, mora em `REGULAMENTOS_NOVOS_CIRCUITOS.md` (ver 0.10.3). `REGULAMENTO_SISTEMA_B.md` é **nota de projeto**, não regulamento |
| `TERMOS_ORGANIZADOR.md`, `POLITICA_PRIVACIDADE.md` | minutas, **sem revisão jurídica** |
| `ESPEC_CPF_SEGURANCA.md`, `SEGURANCA_RPC_AUDIT.md` | como o CPF é blindado |
| `historico/` | planos concluídos, guardados pelo porquê |
