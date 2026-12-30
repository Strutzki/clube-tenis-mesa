> **Consolidado em 10/09/2026, por decisão do Juliano:** `docs/` é o registro
> ÚNICO do curador. A pasta `claude/` (que tinha um par índice+log congelado
> desde 05/09) foi removida e a entrada dela de 08/09 foi trazida para cá. O
> follow-up aberto em 06/09 — "alinhar referências a `claude/`" — fica assim
> encerrado. O histórico do que foi removido continua no git.
>
> **Auto-correção, mesma data:** a primeira versão desta consolidação colou o
> "2026-09-05 — Bootstrap" e o "Antes de 2026-09-05" de `claude/curadoria-log.md`
> logo abaixo da entrada de 08/09 — sem notar que esse mesmo conteúdo, byte a
> byte, já vivia mais abaixo neste arquivo (era o par congelado desde 05/09,
> idêntico nos dois lados). Resultado: as duas entradas apareciam duplicadas.
> Achado na auditoria do Curador do Projeto e removida a cópia recém-colada;
> a cópia original (mais abaixo, sob "2026-09-05 — Bootstrap da curadoria...")
> é a que fica.

## 2026-12-30 — v70 no ar: acervo acompanhou a subida

Versões medidas com `motor:listar` em 30/12/2026: `admin-action` **v70** (corpo idêntico ao
`afc361d`). README, ESTADO-DEV, índice da curadoria e ROADMAP 1.3ab atualizados; entrada no
CHANGELOG. Contagem da bateria: 2520 / 18 seções. Achado da rodada: a contagem nos docs
venceu **três vezes no mesmo dia** (2465 → 2481 → 2491 → 2510 → 2520) porque cada rodada de
guardiões acrescentou testes — conte no fim, não no meio.

## 2026-10-12 — A onda da INSCRIÇÃO (piloto real do `bh2`), e o buraco de 13 dias no acervo

**Árvore:** `HEAD 0cdb524` + 6 modificados + 2 migrações novas. **Os 8 hashes md5
batem** com a lista do coordenador, conferidos no início e **reconferidos no fim**.
**Editei apenas `docs/` e `CLAUDE.md`** — `src/`, `supabase/` e `testes/` estavam
congelados como prova da rodada e **não foram tocados** (`git status` no fim confirma).

**Medido por mim, não citado:** bateria **1930 asserções / 0 falhas / 18 seções /
saída 0**, somando seção a seção (8+57+27+45+35+24+11+16+24+559+36+210+658+31+36+63
+59+31). `npm run build` ✓. Versões no ar por `npm run motor:listar`. Corpo da
`admin-action` **no ar** lido por `get_edge_function`. Aceites, colunas, grants,
CHECK e `meses_temporada` lidos do banco.

### ⛔ O buraco: a curadoria parou em 29/09 e o projeto não

A entrada anterior deste log é de **29/09**. Entre ela e hoje: a onda de 01/10, **a
publicação de 03/10** (7 passos, **foram ao ar**), **uma queda de produção de 9
minutos**, quatro commits de app **empurrados** e a onda da inscrição. **Nada disso
estava no acervo.** O efeito prático é o pior possível para um índice: o
`CHANGELOG.md` tinha no **topo** um bloco afirmando *"⛔ NADA DISTO ESTÁ NO AR …
admin-action v64, athlete-action v22, circuito-dados v4, anonimizar-atleta v2"* —
**nove dias depois de tudo isso ter subido**. Quem consultasse para investigar um
bug do motor começaria pela versão errada, que é exatamente o que a armadilha "o
fonte pode não ser o que está no ar" exige evitar.

**Causa, e ela não é esquecimento:** a publicação de 03/10 **foi** registrada — na
**mensagem do commit `cdf8372`** e no `docs/ROTEIRO-PUBLICAR-onda-2o-circuito.md`.
Só não foi para o `CHANGELOG.md`, que é o lugar que a regra 5 do `CLAUDE.md` nomeia.
Registro em mensagem de commit **não é** registro no acervo: ninguém abre `git log`
para saber o que está no ar.

### Drift corrigido (rotina de baixo risco — feito)

| # | O que estava escrito | A verdade de hoje | Onde |
|---|---|---|---|
| 1 | "NADA ESTÁ NO AR: v64/v22/v4/v2/v6" (topo do CHANGELOG) | **subiu tudo em 03/10**; v65/v23/v5/v3/v7 | `CHANGELOG.md` (entrada nova + aviso no bloco de 29/09) |
| 2 | *nenhuma entrada* para a publicação de 03/10 | 7 passos no ar + **queda de 9 min** | `CHANGELOG.md` (entrada retroativa) |
| 3 | "admin-action v64 … circuito-dados v4" | 8 funções reconferidas ao vivo, com `updated_at` | índice §2 |
| 4 | "o `vB-01` tem **ZERO** aceites ⇒ pode editar **no lugar**" | **3 aceites reais** ⇒ CONGELADO | índice, `CLAUDE.md` regra 7, ROADMAP 1.2 |
| 5 | "a v03-13 **ainda não é** a versão do BH" | **é**, com 4 aceites | índice |
| 6 | bateria "1357, **13** seções" | **1930, 18** seções | `CLAUDE.md`, índice, ROADMAP 0.1 |
| 7 | "**SEIS** Edge Functions" | **SETE** (faltava `backup-clube-tenis-mesa`) | `CLAUDE.md`, índice |
| 8 | "**DUAS** funções puras do app" | **três recortes** (`new Function` ×3) | `CLAUDE.md`, índice |
| 9 | "São **46** ações no `switch`" | **47** — a nova é `LER_JUSTIFICATIVA_WO` | `CLAUDE.md` |
| 10 | "nenhum 2º circuito real rodou; 1 circuito no banco" | **2 circuitos**, `bh2` com 3 atletas reais | ROADMAP "Onde estamos" |
| 11 | `docs/migracoes/` fora do inventário | 3 arquivos, **1 aplicada / 2 não** | índice |
| 12 | `POLITICA_PRIVACIDADE.md` listada como referência viva | existe e **não é servida pelo app** | índice, ROADMAP 1.6 |
| 13 | `files.zip` "sinalizado 3ª vez" | **4ª vez**, e está **versionado** no git | índice |

### ⛔ Drift que eu NÃO podia corrigir — `testes/README.md`

**Fui incumbido de conferir a contagem E a tabela, que são duas verificações — e as
duas falharam.** Não apliquei o conserto: o arquivo está em `testes/`, fora do meu
mandato nesta rodada. **Texto pronto para quem puder aplicar:**

1. **A tabela lista 17 arquivos; existem 23.** Fora dela: `ataques.mjs`,
   `ataques2.mjs`, `ataques3.mjs`, `ataques4.mjs`, `backup.mjs`, `mutar.mjs`.
   Reproduza com:
   `for f in testes/*.mjs; do grep -q "\`$(basename $f)\`" testes/README.md || echo "FORA: $f"; done`
   Os cinco primeiros valem **189 + 31 = 220 asserções** — as quatro seções de
   ataque dos Guardiões de Segurança **e** a sétima Edge Function
   (`backup-clube-tenis-mesa`, a que **apaga arquivos**). O `mutar.mjs` é o
   **aferidor de mutação**: a ferramenta de que depende a regra "todo teste novo
   nasce com teste de mutação" está **indocumentada**.
   **Linhas a acrescentar:**
   - `` | `ataques.mjs` … `ataques4.mjs` | As quatro rodadas de ataque dos Guardiões de Segurança (36 + 63 + 59 + 31 = 189 asserções): escopo de circuito na escrita e na leitura, o `DELETE` do `INSCREVER`, `APLICAR_WO` com `faltosoId` arbitrário, a projeção de colunas, a ordem e o escopo da anonimização, e o escopo do `remove` do bucket | ``
   - `` | `backup.mjs` | A **sétima** Edge Function: `backup-clube-tenis-mesa` rodando de verdade (31 asserções) — cobertura do Modelo B e a retenção de 6 meses. É a função que **apaga arquivos** | ``
   - `` | `mutar.mjs` | O **aferidor de mutação**: sabota uma linha, roda a bateria e exige vermelho. Três portões (ambiguidade, barra-n, mostrar o diff) e — desde 28/09 — **saída ≠ 0 conta como vermelho**, porque contar linhas de falha dava "0" para arquivo que abortava | ``
2. **O cabeçalho diz "1357 asserções … 13 seções".** São **1930** e **18**.
3. **"SEIS" Edge Functions → SETE.** O commit `5d19c6e` (01/10) chamou a
   `backup-clube-tenis-mesa` de *"a sexta função"* — contando as da onda, não as da
   bateria. O README copiou a contagem antiga e nunca ganhou a sétima.
4. **Os números DENTRO da tabela venceram, e a ordem se inverteu.** A linha do
   `segundo-circuito.mjs` diz **426** asserções e o chama de *"a 2ª maior seção"*;
   são **658**, e ele é **a maior**. O `regulamento-por-circuito.mjs`, descrito como
   *"a maior seção da bateria"*, tem **559**. **Os dois trocaram de lugar.** ⚠️ É
   exatamente o aviso que o próprio README dá sobre si mesmo — *"conferir a tabela
   não é conferir os números dentro dela"* — aplicado a ele uma segunda vez.

### Drift que precisa do Juliano (conteúdo com efeito real — sinalizado, não aplicado)

Abri **10 itens** no ROADMAP (**1.1–1.10**, numeração livre de colisão — conferi que
nenhum `1.x` existia, lição da colisão de 19/09). Os de maior consequência:

- **1.3 — defeito ATIVO em produção**, e o único que corre contra uma data
  (01/11/2026): a tela dos meses no ar + motor v65 que **não conhece o campo** +
  `catch` que é **código morto** ⇒ **"✓ Meses salvos" sem salvar**. `meses_temporada`
  do `bh2` está `null` e o Juliano acredita tê-lo configurado. Prova direta: o corpo
  da função no ar tem **zero** ocorrências de `meses_temporada`.
- **1.1 — reembolso (CDC art. 49)**: 7 dias, com gente pagando. E o conserto **não é
  editar o `vB-01`** (regra 7) — vai em `vB-02`.
- **1.2 — a trava da regra 7** no `vB-01`. Não é tarefa, é um portão.
- **1.4 / 1.6 / 1.10** — o trio da privacidade: a promessa imprecisa, a política não
  servida, e **ninguém pedindo o re-aceite dos 15**.
- **1.5** — a anonimização não alcança `pagamentos` (e o buraco é maior que
  `observacao`: `comprovante_url` também, e o **backup** copia as duas).
- **1.7** — `pagamentos.comprovante_url` escrito pelos dois motores e **inalcançável
  pelas duas pontas**.
- **1.8** — ⚠️ **era duplicata.** Fui incumbido de "abrir" o item do atleta que não
  consegue reler o regulamento; ele **já existe** como **`0.10.22`**, aberto desde
  16/09. **Não criei número novo** — agravei o existente com o fato novo (os 3
  atletas do `bh2`) e deixei `1.8` apontando para ele. Criar um item novo teria
  produzido o drift que eu existo para evitar.
- **1.9** — schema em produção sem arquivo de migração, **e** o CHECK que não valida
  o que o commit `9da18e4` afirma validar (mês repetido: `[3,3,3]` passa).

### Lições de método registradas em `GOVERNANCA_AGENTES.md`

Seis, sob "REGRAS NOVAS, 11-12/10/2026": **(a)** janela que abrange o texto duas
vezes passa pelo motivo errado — **sétimo** episódio da família, e só a mutação pega;
**(b)** mover guarda de passo exige asserção de **ordem**, não de presença;
**(c)** o veredito de mutação é o **código de saída** — **terceira** vez que esta
regra é registrada, e irmã do `curl` sem `-L` e do `revoke` que reportou sucesso sem
efeito; **(d)** *o resumo pode prometer MENOS que a política, nunca MAIS* (Jurídico);
**(e)** *"não consegui demonstrar" mede a sonda, não a ausência do defeito* — a frase
exata que precedeu a queda de produção de 03/10 por quatro dias; **(f)** asserção de
**paridade** app↔motor prova fonte-fonte e **não sabe qual versão está no ar** — foi
o que deixou as 14 asserções de `0cdb524` verdes sobre um defeito ativo.

### ✅ Prova que fechou a lacuna principal: o app no ar É o `0cdb524`

Na 1ª versão desta entrada eu declarei **não ter confirmado** que o pacote no ar
corresponde a `0cdb524` — tinha só a inferência `origin/main` = `HEAD`. **Fechei por
identidade de conteúdo**, que é o padrão que `cdf8372` estabeleceu: criei um
*worktree* separado em `0cdb524` (sem tocar a árvore congelada), buildei e comparei
com o que a produção serve.

| | nome do pacote | bytes | md5 |
|---|---|---|---|
| build de `0cdb524` | `index-CYNqh9Jp.js` | 743.946 | `f2f3285b7d5a922dd561951c2711a116` |
| servido em produção | `index-CYNqh9Jp.js` | 743.946 | `f2f3285b7d5a922dd561951c2711a116` |

**Idênticos.** E, dentro do pacote **baixado do ar**: `mesesTemporada` aparece **2×**
e `Meses salvos` **1×**. ⇒ **a tela dos meses está em produção**, provada pelo
artefato servido, não pelo git. Isso eleva o item **1.3** de "provável" a **medido nas
duas pontas**: o app no ar **tem** a tela; o motor no ar (v65) **não tem** o campo.
*(Usei `curl -sL` — com o `-L` que o `CLAUDE.md` exige, porque o domínio responde 308
para o `www` e um `curl` sem `-L` devolve string vazia.)*

### Honestidade — o que eu NÃO confirmei

*(Seção ampliada depois do **REVISAR** do Supervisor de Curadoria, que pegou um drift
real: eu havia **perdido o `README.md`** — a porta de entrada do projeto — e ele não
estava nem entre os revisados nem entre os declarados não-revisados. A omissão
**parecia cobertura**. Corrigido, e a lista abaixo agora nomeia **todos** os
documentos.)*

**Revisei e corrigi:** `CHANGELOG.md`, `ROADMAP.md`, `GOVERNANCA_AGENTES.md`,
`curadoria-indice-*.md`, `curadoria-log.md`, `ESTADO-DEV-*.md`, **`README.md`**,
`PLANO_PAGAMENTOS.md`, `CLAUDE.md`.

**Varredura por PADRÃO, não leitura** — rodei `grep -cE 'v5[0-9]|v6[0-9]|1357|1149|46
ações|SEIS|v03-12'` nestes seis e deu **zero** em todos:
`ESPEC_CPF_SEGURANCA.md`, `TERMOS_ORGANIZADOR.md`, `LEIA-ME.md`,
`PLANO_DESFAZER_PROCESSAMENTO.md`, `PLANO_PAGAMENTOS_FATIA5_INTEGRACAO.md`,
`SEGURANCA_RPC_AUDIT.md`.
⚠️ **Zero hit NÃO quer dizer "limpos".** Eu procurei **esses** padrões; **não li** os
documentos. É a mesma distinção que este projeto aprendeu do jeito caro: *regex
registra que um trecho está lá, não que a regra vale* — e "não achei" mede a sonda,
não a ausência do defeito (`GOVERNANCA_AGENTES.md`, regra (e)). O retrato deles segue
o de datas anteriores.

**Encontrado na varredura e tratado:**
- `PLANO_PAGAMENTOS.md:154` — *"Edge a deployar (v55) quando houver o 1º circuito
  vendido"*: **TODO resolvido lido como aberto**. **Corrigido**, e verifiquei no
  **corpo da v65 em produção** (não inferi da versão) que
  `LER_COBRANCA_PLATAFORMA` e `DEFINIR_COBRANCA_PLATAFORMA` **já estão no ar**.
- `ORGANIZADOR_ACESSO_COMPARATIVO.md:41` — *"no ar na v62"*: **correto como carimbo
  de data** (o `DESARQUIVAR_ATLETA` de fato entrou na v62), mas envelhece se lido
  como estado atual. **Não alterei** — é registro datado, não afirmação de presente.
  Prioridade baixa.

**Não confirmei / não fiz:**
- **As 3 pendências de pagamento** da temporada 1/2026 (item antigo 0.10.15(b2)) —
  não reverificadas.
- **A função `arte` v1**, órfã no projeto desde 29/09 — **sinalizada pela 2ª vez**
  (agora também no `README.md`), **não investigada**. Não sei de quem é.
- **`docs/historico/`** — não auditei. É registro de fase concluída por definição,
  mas não verifiquei se algum arquivo ativo foi parar lá, ou o contrário.
- **Não revisei** o texto dos regulamentos em si quanto a conteúdo — só o **status**
  deles (quais estão congelados por aceite). Conteúdo é mandato do Guardião de
  Regulamento.
- **Não apliquei** nada em `testes/README.md` (fora do mandato nesta rodada); o texto
  pronto está acima.
- **Não toquei** `src/`, `supabase/` nem `testes/` — os 8 hashes congelados foram
  reconferidos no fim e **batem**.

### ⚖️ Procedência das medições — quem mediu o quê

*(Acrescentado a pedido do Supervisor de Curadoria, e é a observação
metodologicamente mais importante do parecer dele.)*

O supervisor **não refez** as minhas medições. Ele conferiu a árvore
(`git status`, `git diff --stat`) e fez `grep` em pontos específicos; o que pôde
confirmar bateu com o que eu relatei. Logo, **as medições abaixo são MINHAS,
reportadas e não reconferidas por ele** — quem for citá-las como prova deve
**rodar de novo**, não copiar deste log:

- bateria **1930 asserções / 18 seções / saída 0** e `npm run build` ✓;
- as versões no ar (**v65 / v23 / v11 / v3 / v5 / v3 / v7 / v6**) e os `updated_at`;
- as **47** ações do `switch` e a identificação de `LER_JUSTIFICATIVA_WO` como a nova;
- o corpo da `admin-action` **no ar** sem `meses_temporada` (via `get_edge_function`);
- as leituras de banco (3 aceites do `vB-01`, 4 da `v03-13`, `privacidade_versao`
  inexistente, 1 assinatura de `preco_temporada_atleta`, `meses_temporada` nulo,
  colunas de `pagamentos`, grant e CHECK);
- o **md5 do pacote** (`f2f3285b7d5a922dd561951c2711a116`, 743.946 bytes) igual nos
  dois lados, e o `mesesTemporada` dentro do pacote baixado do ar;
- a leitura do corpo da v65 que sustenta a correção do `PLANO_PAGAMENTOS.md`.

⚠️ **E isto é a regra (f) da governança aplicada a mim mesmo:** quem lê um parecer
precisa saber **qual metade foi medida por quem**. Veredito que absorve as medições
do auditado como se fossem próprias é a mesma família de verde vazio que esta onda
perseguiu — a diferença entre "está provado" e "foi afirmado por quem fez".

## 2026-09-29 (noite) — SUPERVISÃO da curadoria de `707c40f`: boa, e vencida em horas

**Quem escreve:** `supervisor-curador`, não o curador. Esta entrada **julga** a de baixo e
**corrige** o que ela deixou envelhecer, usando o mandato do curador que ela supervisiona.

**Árvore: `60ccc86`.** A curadoria de baixo foi feita em `707c40f`, que hoje está **oito
commits atrás** — não seis, como chegou a ser dito na abertura desta revisão; `git rev-list
--count 707c40f..HEAD` = **8**.

### VEREDITO sobre o trabalho do Curador: **bom, e o método foi o certo**

O que ele fez bem, e merece ficar escrito porque é o comportamento a repetir:
- **mediu em vez de citar.** 1149 somado das 13 seções ao vivo, `switch` recontado por `grep`,
  versões do ar por `npm run motor:listar`. Nada de memória;
- **congelou a árvore e reconferiu no fim** (não andou);
- **não inventou.** A linha de mutações da auditoria multi-circuito ficou registrada como
  **débito explícito** — *"eu não vou inventar o número de vermelhas de cada uma"* — em vez de
  uma tabela plausível. É o oposto do erro que este projeto mais pune;
- e **achou o achado de processo da rodada**: a frase do `CLAUDE.md` que garantia a completude
  da tabela do `testes/README.md` **citando a si mesma como prova**, e que já tinha nascido
  velha uma vez.

### O QUE JÁ ESTAVA VELHO DE NOVO — e o padrão vale mais que a lista

**O número envelheceu antes de a tinta secar.** 1149 quando ele mediu; **1357** agora. As
quatro rodadas de guardiões que rodaram na mesma noite acrescentaram **208** asserções em sete
levas (1192 → 1196 → 1220 → 1240 → 1320 → 1345 → 1357), e as três linhas que ele acabara de
corrigir (`CLAUDE.md`, `testes/README.md`, `README.md`) voltaram a mentir.

⚠️ **E aqui está o achado desta passagem, que é irmão do dele:** o parágrafo do `CLAUDE.md`
sobre o `testes/README.md` **nasceu velho uma TERCEIRA vez** — mas por um motivo **diferente**
das duas primeiras, e é isso que importa. Nas duas primeiras a **tabela** estava incompleta.
Nesta, a tabela estava **completa e certa**, e o que apodreceu foram os **números dentro
dela**: a linha do `segundo-circuito.mjs` seguia dizendo "231 asserções" depois de o arquivo
chegar a **426**. Ou seja: o Curador conferiu exatamente o que a frase mandava conferir
(*"confira com `ls testes/*.mjs`, não pelo número"*) e **a frase estava mandando conferir
metade do problema**. Conferir a tabela e conferir os números dentro dela são **duas
verificações, não uma** — está escrito nos dois arquivos agora.

**A contagem de Edge Functions ficou meio corrigida.** O Juliano corrigiu "quatro" → **SEIS**
no `CLAUDE.md` e no mandato do `guardiao-confiabilidade`. Mas o `testes/README.md` — o arquivo
que o próprio `CLAUDE.md` aponta como o detalhe — **continuava dizendo "quatro"**, e o
`README.md` também. Verificado por contagem, não por leitura: `admin-action` (default do
`montarMotor`), `athlete-action`, `login-atleta`, `comprovante-url`, `circuito-dados` e
`anonimizar-atleta` — **seis**, mais **duas** funções puras extraídas do `App.jsx`
(`janelaRenovacao` e `circuitoTemTorneio`, as únicas duas ocorrências de `new Function(` na
bateria).

**O `CHANGELOG.md` não cobria nenhum dos oito commits**, e a falha não era só de ausência: a
entrada de `707c40f` deixava no ar uma **ordem de subida SUPERSEDIDA** (*"app primeiro, motor
depois"*, duas funções) quando a ordem em vigor tem **cinco** peças e o app em **último**.
Documento que registra a ordem errada de publicar é pior que documento silencioso — foi
marcado como superseado no lugar, com ponteiro para a ordem nova.

**A tabela de vereditos das 8 duplas tinha SETE linhas "(a preencher)"** — e o aviso ⚠️ no fim
dela, escrito pelo próprio Curador, diz que *"enquanto esta tabela tiver linha '(a preencher)'
o resumo do de acordo não pode ser levado ao Juliano"*. Ficou aberto por **quatro rodadas
inteiras**, com dois NO-GO e uma condição bloqueante por cima. **Os vereditos existiam** — nas
mensagens de commit, com nome de guardião e medição; o que não aconteceu foi a transcrição
para o único registro que sobrevive à conversa. **Um portão que ninguém lê não protege nada, e
este estava escrito no próprio arquivo que o define.**

### O QUE ESTA PASSAGEM CORRIGIU

| Arquivo | O quê |
|---|---|
| `CLAUDE.md` | 1149 → **1357**; commit `707c40f` → `60ccc86`; histórico das sete levas; a **terceira** vez que a frase da tabela nasceu velha, com o motivo novo; o `switch` reconferido em **46** |
| `testes/README.md` | 1149 → **1357**; *"quatro Edge Functions"* → **SEIS**, com o comando de contagem; a linha do `segundo-circuito.mjs` de 231 → **426**; o que ele passou a cobrir nas quatro rodadas; `circuito-dados` e `anonimizar-atleta` saindo de "o que ainda não é testado" (com as dívidas que ficaram); bloco novo na tabela de mutações, como **débito declarado** e não como números inventados |
| `README.md` | 1149 → **1357** em dois lugares; 4 → **6** funções |
| `docs/CHANGELOG.md` | entrada nova das quatro rodadas, marcada **⛔ não no ar**, com os dois NO-GO, a condição bloqueante, as quatro decisões do Juliano e a ordem de subida confirmada; e a **ordem superseada** marcada na entrada anterior |
| `docs/ROADMAP.md` | bateria; **duas** decisões pendentes marcadas **resolvidas** (o desempate do Cap. 09, pelo porteiro; o pareamento do Sistema B, pelo rodízio) com o texto antigo preservado em `<details>`; **oito** pendências novas; o item **0.3** ligado ao freio sem escopo por IP |
| `docs/GOVERNANCA_AGENTES.md` | seção nova fechando a rodada; as **sete** linhas "(a preencher)" preenchidas a partir dos commits; **duas REGRAS NOVAS** (sabotagem "benigna" pede medição; portão de instrumento é fail-closed) |
| `docs/ESTADO-DEV` | "quatro defeitos" → o retrato real; a linha do 13/120 que virou 0/120 **e** a ressalva do modo grupos; as cinco peças e a ordem; pendências novas |
| `docs/ESPEC_CPF_SEGURANCA.md` | **nunca havia sido olhado** por curadoria nenhuma. Seção nova de topo: o `cpf_hash` passou a ser **apagado** e o preço disso (dedup e banimento por fraude); a §5 atualizada com a retenção de 6 meses e com o **dado sensível que esta spec não cobre**; o "Participar" que já existe |
| `docs/curadoria-indice-*` | estado e ponteiros |

### O QUE FICA ABERTO, e não é meu para fechar

1. **A dupla Marca/Visual não tem veredito atribuído em registro nenhum.** Não inventei um. A
   mudança tocou motor, banco e dado pessoal ⇒ exige **as 8 completas**. **Se ela não rodou, o
   passo 3 do rito não está cumprido**, e o aviso da tabela continua valendo para ela.
2. **As versões do ar não foram reconferidas ao vivo nesta passagem** — o que há é a declaração
   *"nada no ar"* nos oito commits. Quem for agir: `npm run motor:listar` primeiro.
3. **`.claude/agents/`: QUINZE dos DEZESSEIS mandatos ainda dizem "quatro Edge Functions"**
   (contado: só o `guardiao-confiabilidade.md`, que o Juliano corrigiu, está certo), e um dos
   quinze é o do
   **supervisor de curadoria** que escreve esta entrada. Estão **fora** do escopo editável
   desta passagem (o mandato do curador cobre `CLAUDE.md`, `docs/*.md`, `README.md` e
   `testes/README.md`). É a dívida **0.5** do ROADMAP com cara nova: mandato é documento, e
   este é o documento cuja função é justamente **não** subestimar a cobertura.
4. **O débito de tabulação das mutações** das quatro rodadas continua débito, agora declarado
   no `testes/README.md`. Quem for citar uma como prova: leia o `git log`, não a tabela.

## 2026-09-29 (tarde) — A auditoria multi-circuito: o acervo depois de 4 commits, e a dívida que a onda contraiu

**Árvore congelada em `707c40f`** (conferido no início e no fim da curadoria; não
andou). Escopo: `16cdf58`, `f1cd61c`, `6266f11`, `707c40f`. **Nada no ar** —
`admin-action` v64 e `athlete-action` v22 seguem sendo o que os atletas usam,
conferido ao vivo com `npm run motor:listar`.

**Números medidos, não citados.** `npm run teste` → **1149 asserções, 0 falhas**, 13
seções, saída 0. O `grep` do `switch` do `admin-action` → **46 ações**, inalterado: a
onda acrescentou cinco funções auxiliares (`idsNoRankingFinal`, `recontarWoCulposos`,
`promoverIdentidadeGlobal`, `byesDaTemporada`, `entradaPermitida`) e **nenhuma ação
nova**. Vale registrar que os dois números do `CLAUDE.md` estavam em estados opostos:
a contagem de asserções, **errada por 138**; a do `switch`, **certa** — e a linha que a
acompanha (*"conte em vez de citar"*) é a razão de a segunda ter sobrevivido.

**A lição desta rodada: a frase que se protege sozinha envelhece melhor que o número.**
O `CLAUDE.md` afirmava que *"desde 27/09/2026 a tabela de arquivos do `testes/README.md`
está completa (todos os que existem — confira com `ls testes/*.mjs`, não pelo número:
esta frase já nasceu velha uma vez)"*. Ela nasceu velha **uma segunda vez**: o
`segundo-circuito.mjs` — hoje 231 asserções, o 2º maior arquivo da bateria — **nunca
entrou na tabela**, e o parágrafo que garantia a completude passou dias sendo falso
enquanto se citava a si mesmo como prova. Corrigido nos dois lados: a tabela ganhou a
linha, e o `testes/README.md` ganhou o aviso de que **arquivo novo entra na mesma
mudança que o cria**. O padrão é o mesmo do `placar()` sem `process.exit`: o que parece
proteção e não é custa mais que a ausência dela.

**Drift corrigido (rotina, sem efeito de conteúdo):**
- `CLAUDE.md` — 1011 → **1149**; `switch` reconferido em 46; e **três afirmações que a
  onda tornou falsas**: *"uma única função do app"* é executada (são **duas**:
  `janelaRenovacao` e `circuitoTemTorneio`, esta última já executada antes desta onda e
  nunca trazida para cá), *"o `LOGIN` e o `SESSAO` seguem sem asserção"* (o `SESSAO`
  passou a ser executado), e o `athlete-action` carregado só em dois arquivos.
- `testes/README.md` — contagem, a linha do `segundo-circuito.mjs`, e o *"o que ainda
  não é testado"*, que listava **pareamento** e **desempates** como descobertos depois
  de a onda cobrir os dois no Sistema B.
- `README.md` — dizia **627 asserções** em dois lugares, e que o front *"não é executado
  por teste nenhum"*.
- `docs/ESTADO-DEV` — versões do motor conferidas ao vivo (v62/v21/v9 → **v64/v22/v11**,
  três deploys atrás), o aviso de que o fonte está à frente do ar, e o `vB-01` com
  documento canônico.
- `docs/CHANGELOG.md` — entrada da onda, marcada em vermelho como **NÃO no ar**, com a
  ordem de subida (**app primeiro**: o servidor passou a exigir mais).
- `docs/ROADMAP.md` — **0.10.33, 0.10.34 e 0.10.35** (os três blocos), o 0.1 com o
  "falta cobrir" atualizado, o 0.10.3 com as duas ressalvas do gerador, e a tabela "o que
  está ativo em `docs/`" que ainda dizia que o `vB-01` não tinha `.md` próprio.
- **Três cópias de "sem repetir adversário" sobreviveram fora do regulamento gerado** e
  foram alinhadas: `REGULAMENTOS_NOVOS_CIRCUITOS.md`, `ROTEIRO_TESTE_SISTEMA_B.md` (onde
  a promessa virava um **falso negativo de teste manual** ~1 vez em 8) e a nota de
  projeto `REGULAMENTO_SISTEMA_B.md`. **A trava do gerador só protege o arquivo que ele
  gera** — as cópias em prosa de outros documentos continuam sem proteção nenhuma, e é
  por isso que elas sobreviveram à correção do próprio regulamento.
- `docs/GOVERNANCA_AGENTES.md` — aberta a entrada desta rodada, com a tabela das **8
  duplas** a preencher e o veredito do Curador já dentro.

**Dívida nova, levada a "Decisões ainda em aberto" do ROADMAP (é do Juliano, não minha):**
1. **`wo_culposos_temporada` sem grant para o `anon`.** O bloco 2 consertou o caminho do
   porteiro; em circuito **público** o app lê `circuito_atletas` direto e a coluna foi
   **excluída de propósito** na fase 4C (`fase4c_reabrir_leitura.sql` a exclui por nome e
   o teste anon obrigatório exige **401** nela). Logo, **o 2º critério de desempate do
   Cap. 09 do Sistema B continua morto em circuito público** — e o Sistema B é o dos
   circuitos não-BH. Liberar a coluna torna o número de faltas de um atleta legível por
   qualquer visitante: é decisão de **privacidade**, não técnica.
2. **O pareamento repete adversário com exatamente 8 atletas no sorteio** — 13 em 120
   temporadas medidas, e **8 é o mínimo**, ou seja a configuração mais provável do 2º
   circuito. O texto já foi alinhado ao motor; alinhar o motor ao texto é **mudança de
   motor**.
3. **O `vA-nc-01` continua sem documento gerado** — o cabeçalho de
   `scripts/gerar-regulamento.mjs` anuncia o alvo `A-nc`, o `ALVOS` só tem `"B"`, e rodar
   com `A-nc` sai com código 2. **E o campo `resumo` é escrito à mão dentro do gerador**:
   a asserção compara o arquivo com a saída do próprio script, e o `resumo` está nos dois
   lados — então **mudar o texto na tela não o invalida**. É a primeira frase que o atleta
   lê e a única do documento que pode divergir do app sem a bateria acusar. O defeito que
   o cabeçalho do script diz estar evitando, sobrevivendo dentro do script.

**Sinalizado, não tocado:** apareceu no projeto Supabase uma Edge Function **`arte` v1**
(criada 29/09/2026, 11h52 BRT) **sem pasta neste repositório e sem registro em documento
nenhum**. Presumivelmente de outro produto na mesma conta; confirmar dono antes de
qualquer `--prune`. E `circuito-dados`/`despachos-do-dia` **continuam** com
`entrypoint_path` numa pasta de rascunho do projeto de torneios — achado de 19/09,
reconferido ao vivo hoje, ainda aberto.

## 2026-09-29 (madrugada) — 0.10.9 + 0.10.7: o caminho do 2º circuito, e o terceiro furo de instrumento em 48h

**Fatia ainda NÃO publicada.** Commit congelado `f229432`, revisado pelas **8 duplas**
(mexe no motor e escreve no banco). **Oito GO, sete com condições**, todas aplicadas
na madrugada de 29/09 — a revisão atravessou a virada do dia.

**Números reconferidos pelo Curador, e pela primeira vez em três rodadas todos
certos na origem:** 813 → **845** com as condições; o arquivo novo
`testes/segundo-circuito.mjs` tinha 37 e foi para 61; a divisão 16 (0.10.9) / 11
(0.10.7) foi reproduzida asserção por asserção, sem dupla contagem. O método que
funcionou foi trivial e vale registrar: **contar antes de escrever**, seção a seção,
em vez de estimar.

**Três coisas desta rodada só existem se forem escritas:**

**1. O terceiro furo de instrumento em 48 horas, e o que ele generaliza.** O banco
falso recortava colunas no `select` e **não** na escrita, então tirar
`regulamento_versao` do `select` do `CRIAR_CIRCUITO` ficava verde. É o **mesmo
defeito de 27/09, no caminho que aquele conserto não cobriu** — e ele escondia um bug
que já estava em produção. Virou REGRA no `GOVERNANCA_AGENTES.md`: *conserto de
instrumento é conserto de um caminho; enumere os caminhos antes de declarar
resolvido*. Com duas precisões que vieram dos guardiões: os dois furos do banco falso
apontam para lados **diferentes** (confidencialidade vs. correção), e o portão do
instrumento tem **2 dentes, não 4** — as outras duas asserções são companhia.

**2. Uma correção retroativa de acervo, e a distinção que a justifica.** O
`testes/README.md` e o `GOVERNANCA_AGENTES.md` registravam o furo de 27/09 como
*resolvido*. Ele estava resolvido **em metade do caminho**. A distinção que decide:
o `CHANGELOG` é **histórico append-only** e ficou como estava (descreve o que se
acreditava naquele dia); os outros dois são **declarações de estado atual**, e dizer
"resolvido" ali era afirmação falsa **hoje**.

**3. O índice canônico registrava como decisão fechada do Juliano o contrário do
código.** `curadoria-indice:254` dizia, riscado como resolvido, que `max_atletas`
*"deixou de ser configurável por circuito"* — decisão de 10/09. As duas metades da
premissa caíram: é configurável (na criação, e agora editável na tela) e o texto
deixou de ser o "teto de 20" fixo. **Reaberto, com a pergunta explícita ao Juliano**,
porque revogar uma decisão dele não é minha.

**O padrão desta rodada, que é o mesmo da anterior em outro eixo:** cinco das oito
duplas pegaram a **meia-correção** — a conta certa e a prosa em volta errada — e
desta vez o que sobrou foi **uma frase falsa sobre dado gravado**, na tela do BH.
Três vezes no mesmo dia uma asserção minha se afogou no comentário que **explicava**
a armadilha que ela deveria proibir; virou convenção no arquivo de teste (`fonte`
para exigir presença, `fonteSemComentario` para exigir ausência).

**E um fato do Jurídico que não é desta fatia e é o mais sério do dia:** os textos
`v03-3`, `v03-5`, `v03-8` e `v03-11` — que 14 dos 15 atletas do BH aceitaram —
**nunca existiram**, em ponto nenhum do histórico do repositório. Para essas pessoas
o recibo aponta para uma etiqueta cujo conteúdo ninguém consegue exibir. A cura já
está construída e no ar (o re-aceite dispara na divergência), e ela é argumento para
**carimbar a v03-13 antes de criar o 2º circuito**, não depois.

**E o desfecho, que veio depois da revisão:** perguntei ao Juliano se a decisão dele
de 10/09 — *o teto é regra da plataforma, 20 para todos* — ficava revogada pelo
código. **Ela fica de pé**, e **metade da fatia foi desfeita antes de subir.** O
0.10.9 deixa de existir como item: não havia campo porque **não deve haver campo**.
Eu tinha lido a divergência entre código e decisão como defeito do código, e em 27/09
alinhei o lado errado — mudei o *regulamento* em vez do *motor*.
E desfazer **consertou um desvio da regra 7 que eu não tinha registrado**: a linha do
teto é conteúdo compartilhado do Sistema A, então a troca de 27/09 alterou o texto que
o recibo do **v03-12** aponta, sem re-aceite. Restaurar a frase original devolve o
texto ao que era quando os aceites foram colhidos.
**A lição de acervo:** quando o código e uma decisão registrada divergem, a pergunta
*"qual dos dois está errado?"* precisa ir ao Juliano **antes** de eu alinhar um ao
outro. Em 27/09 eu decidi sozinho, e decidi para o lado errado; o índice canônico
estava certo o tempo todo e eu o tratei como desatualizado.

**Segue aberto, e é decisão do Juliano:** os 16 `.claude/agents/*.md` dizem "82
asserções". **Quinta rodada** que o Curador aponta, e ele sugere tratá-lo como
bloqueante na próxima.

---

## 2026-09-28 — 0.6.24 + 0.6.15: a porta da frente, a janela invertida, e duas lições de método

**Fatia ainda NÃO publicada** quando esta entrada foi escrita. Commit congelado
`9c7fbf6`, revisado pelas **8 duplas** (a mudança toca dado de menor de idade **e**
regra de competição). Resultado: **8 GO, 7 com condições**, todas aplicadas.

**O que a fatia fechou:** o `INSCREVER` — a porta da frente, por onde entra todo
atleta novo e o único caminho para o BH — não tinha guarda de menor de idade
**nenhuma**, enquanto a porta de serviço (`PARTICIPAR`) tinha acabado de ganhar a
dela. E a janela de renovação estava **invertida**: o Cap. 13 dá 7 dias de prioridade
ao atleta, de `início−7` até o início, e o app tratava `início−7` como o **fim** —
em três contas separadas, que eram três justamente porque nada as obrigava a
concordar. O atleta recebia **zero** desses 7 dias.

**Duas coisas desta rodada só existem se forem escritas, e é por isso que esta
entrada é própria:**

**1. A bateria passou a EXECUTAR um pedaço do `App.jsx`, e isso tem contrato.**
`janelaRenovacao` é uma função **pura**; a bateria a extrai do fonte e a executa com
datas reais. É a primeira vez, e é **deliberadamente única**. O `CLAUDE.md` afirmava,
em dois lugares, que nada do app é executado por teste — passou a trazer a ressalva
**e o critério de quando repetir** (função pura, sem fechar sobre nada, âncoras que
são declarações de topo, e *se precisar estubar um global, pare*). Sem o critério
escrito, a próxima sessão copia a técnica pelo **precedente** em vez do **motivo** —
e vira o harness antigo de `harnesses/`, que ficava verde com o motor quebrado.
O que justifica a exceção não é "dá para executar": é que **conta de data não se
protege de outro jeito**.

**2. O meu aferidor de mutação estava errado, e isso invalida evidência, não código.**
Ele só chamava de vermelho a sabotagem que imprimia falha **e** saía com código ≠ 0 —
então classificava como **verde** a sabotagem que **quebra o arquivo** antes de
imprimir qualquer coisa. Falso conforto no caso pior. Virou **REGRA NOVA** no
`GOVERNANCA_AGENTES.md`, com a ressalva retroativa escrita no cabeçalho da tabela de
mutações: as 39 linhas anteriores a 28/09 foram medidas com a régua velha e **não**
foram refeitas. A frase que resume a família das quatro lições: *todo portão novo
precisa ser testado contra si mesmo — sabote-o e exija que ele acuse.*

**Números corrigidos no acervo** (achados pelo Curador, conferidos por mim contando
as seções): a janela tem **29** asserções, não 26; a base da bateria era **707**, não
728 — número que não existia em nenhum outro documento. E as duas linhas cujo
propósito é dizer **quando** o número foi conferido ao vivo estavam datadas de 27/09
carregando trabalho de 28/09.

**Meia-correção, e é o padrão desta rodada.** Cinco das oito duplas pegaram a **mesma
linha**: eu consertei a conta da janela e deixei a **prosa em volta dela** apontando
para o modelo velho. O card glosava a data do início como "(7 dias antes do início)",
e o ternário de dois galhos anunciava "Janela aberta" durante as semanas **antes** de
ela abrir. As asserções provavam a conta e provavam a ligação; **nenhuma olhava para
a frase**. Foi por aí que passou.

**Segue aberto, e é decisão do Juliano:** os 16 arquivos `.claude/agents/*.md` dizem
"82 asserções que carregam o `admin-action` real" — hoje são 776 e quatro Edge
Functions mais uma função do app. É a linha que **todo guardião lê antes de emitir
parecer**. Quarta rodada em que o Curador aponta; continua sendo configuração de
agente, e o pedido vem de um agente, então é chamada do Juliano.

---

## 2026-09-27 — 0.6.21: ciência do regulamento ao entrar num 2º circuito

**Publicado?** Não. Commitado e **aguardando o de acordo do Juliano**. `login-atleta`
segue na v9.

**Entrada própria, e não dentro da da Onda 0.6, por três razões** (decisão do Curador
nesta rodada): aquela fatia **foi publicada** e esta está a subir — fundi-las tiraria
do log a única coisa que ele faz melhor que o CHANGELOG, que é dizer o que estava no
ar e quando; o achado é **do Juliano**, não de guardião nem meu; e esta fatia traz
duas lições de método próprias.

**Como o defeito foi achado, e isto é o registro mais importante desta entrada.** O
Juliano estava **usando o app**, testando uma inscrição, e perguntou: *"aparece um
regulamento, mas como vou saber se é o regulamento correto?"*. Daí saiu que o fluxo
"Participar de outro circuito" tinha três telas — identificação, CPF, pronto — e
**nenhuma mencionava regulamento**, enquanto o servidor gravava `aceite_regulamento:
true` com a versão do circuito. Recibo de consentimento apontando para um texto que o
atleta nunca abriu. **Nenhuma bateria acha isso e nenhum guardião tinha achado em três
rodadas.** O item já existia no ROADMAP como 0.10.10, escrito pelo Jurídico, e estava
parado na seção "antes do 1º circuito de terceiro".

**Ficou urgente por outra decisão dele, no mesmo dia:** o 2º circuito será de
**PONTOS** (ROADMAP 0.6.22). Um atleta do BH entraria registrado como tendo aceitado
um regulamento com pontuação, pareamento e encerramento diferentes.

**Números, somados seção a seção:** `npm run teste` = **648 asserções, 0 falhas**, em
12 seções, com código de saída 0. A seção nova imprime 65. Build OK. **12 testes de
mutação, 12 vermelhos.** A bateria passou a executar **quatro** Edge Functions: o
`login-atleta` é executado pela primeira vez.

**O que a rodada dos 8 guardiões mudou depois do primeiro commit** — e três coisas
passavam **verdes**: a guarda do menor era **fail-open** (bastava omitir a data de
nascimento); o **segundo caminho** do fluxo — o principal — não recebia o circuito e
nascia bloqueado acusando o organizador; a **fronteira dos 18 anos** não estava
coberta (os cenários eram 15 e 36; `idade < 17` passava verde); a **guarda do BH**
passava pelo motivo errado; e quem já tinha documento nunca tinha a idade conferida.
Detalhe no `docs/CHANGELOG.md`.

**Vereditos:** Atleta, Jurídico, Regulamento, Segurança, Confiabilidade, Admin e
Curador em GO-com-condições; **Designer Visual em NO-GO**, pelo segundo caminho do
fluxo — e foi ele quem achou. Todas as condições atendidas neste commit.

**Duas lições de método, e a diferença entre elas é o que vale:**
1. Asserção de fonte com janela de **tamanho fixo** mira fora quando o arquivo cresce.
   Esta falhou para o lado **seguro** (ficou vermelha e foi vista), ao contrário da
   lição das regex de 19/09, em que a bateria ficava **verde**. Sem essa distinção,
   alguém "conserta" a próxima aumentando o número — e é a correção errada.
2. Janela ancorada na função é fiel ao **corpo** e **cega para quem invoca**. Padrão
   novo no `CLAUDE.md`: quando uma prop é o que faz a tela funcionar, conte os pontos
   de chamada e exija a prop em **todos**.

**E uma regra de operação que estava implícita e virou explícita:** a ordem de
publicar **não é fixa**. Sobe primeiro o lado que tolera a versão antiga do outro —
nesta fatia é o **app** (o motor novo recusa o que o app velho manda), o inverso da
Onda 0.6. Está escrita no `CLAUDE.md`.

**Acervo desta rodada, incluindo os itens que venceram porque a Onda 0.6 subiu:**
- **0.10.10 marcado ✅**, resolvido pelo 0.6.21 — o mesmo defeito estava ✅ num item e
  **aberto** em outro, 500 linhas de distância, e o aberto ficava na seção onde se
  procura trabalho a fazer.
- **`README.md`**: dizia "82 asserções" e que "o `athlete-action` e o `login-atleta`
  seguem sem teste" — na porta de entrada do repositório, no dia em que o
  `login-atleta` ganhou asserção. E a tabela de versões estava **seis deploys atrás**.
- **`docs/curadoria-indice`**: dizia "executa duas funções"; e a linha que o
  `ESTADO-DEV` aponta como fonte de verdade das versões estava dois deploys atrás.
- **`docs/ESTADO-DEV`**: versões atualizadas, com o registro de que este número
  apodrece e a instrução de rodar `motor:listar` em vez de citar dali.
- **Cinco notas de fechamento** do follow-up do `LISTAR_TELEFONES`
  (`GOVERNANCA_AGENTES`, `historico/PLANO_PAPEIS` ×1, `PLANO_FASE_A`, `PLANO_FASE_A2`)
  e o ✅ de `ORGANIZADOR_ACESSO_COMPARATIVO`, que era **falso** e agora está confirmado.
- **`supabase/config.toml`**: o comentário classificava o `comprovante-url` como "não
  chamada pelo app anônimo" — falso desde antes, e mais falso agora que quem a chama
  é o organizador. Reescrito para dizer que o `verify_jwt` ali **não** é a
  autenticação.

**Fica para o Juliano, e é dele com advogado:** o 0.6.7 segue aberto e ficou mais
visível. O Jurídico retirou, com argumento melhor que o meu, a condição de corrigir a
frase do consentimento — porque **não existe controle de versão para o texto de
privacidade** (só para o regulamento e para o CPF), então editar a frase hoje
destruiria o valor probatório dos aceites já colhidos sem produzir um novo. O conserto
certo é **criar o aceite versionado de privacidade e colher re-aceite**, no molde do
`ACEITAR_REGULAMENTO`. Registrado no 0.6.7.

**Quatro itens novos abertos por esta rodada:** 0.6.23 (o `vB-01` mente em dois pontos
e cala em três — ⛔ portão da abertura do circuito de pontos), 0.6.24 (o `INSCREVER`
não tem guarda de menor nenhuma — a porta de serviço ficou mais rígida que a porta da
frente), 0.6.25 (seis ações do `login-atleta` sem asserção, `SESSAO` à frente),
0.6.26 (`INSCRICAO_VALIDAR` escreve `rating_inicial` global mesmo em circuito de
pontos).

**Pendência que eu NÃO fiz e que aponto pela quarta vez:** os 16 arquivos de
`.claude/agents/*.md` dizem *"`npm run teste` — 82 asserções que carregam o
`admin-action` real"*. O número real é 648 e são quatro funções. É o texto que **todo
guardião lê antes de emitir parecer** — quem confiar nele subestima a cobertura por
quase 8×. Não mexi porque são arquivos de **configuração dos agentes**, e a correção
foi pedida por um agente: levo ao Juliano em vez de editar por conta.

## 2026-09-27 — Onda 0.6, fatia "o organizador consegue trabalhar"

**Publicado?** Não. Commitado e **aguardando o de acordo do Juliano**. O motor
segue na v61 e o `comprovante-url` na v2.

**Números somados por mim, seção a seção** (não do relato do coordenador):
`npm run teste` = **583 asserções, 0 falhas** nas 11 seções. Build OK.
Aritmética: 535 − 1 + 9 + 2 + 36 + 2 = 583. Versões no ar conferidas por
`motor:listar`: `admin-action` v61, `athlete-action` v21, `login-atleta` v9,
`comprovante-url` v2.

**Fechados (no fonte):** 0.6.2 (telefones escopados por circuito + o erro deixando
de morrer no console), 0.6.3 (`DESARQUIVAR_ATLETA`, com as duas guardas de LGPD),
0.6.4 (comprovante de W.O. para o organizador, com escopo por circuito), 0.6.13
(leitura da cobrança recusando o BH), 0.6.14 (desempacotamento duplo do card da
cobrança — e os três defeitos que consertá-lo acendeu).

**Abertos que esta rodada CRIOU** — é o dado mais importante desta entrada, porque
significa que o ⛔ da Onda 0.6 ficou **mais longe**, não mais perto: 0.6.15 (janela
dos 7 dias invertida em relação ao Cap. 13), 0.6.16 (o atleta em backlog não sabe
que está), 0.6.17 (o escopo do comprovante é derrotável — bloqueia nomear),
0.6.18 (`writeAtleta` respondendo sucesso com a escrita falhada), 0.6.19
(numeração de capítulo em circuito não-BH, e o "proximidade de rating" falso para
Sistema B), 0.6.20 (`autenticarOrganizador` virou cópia em dois lugares). Mais o
0.6.11 de volta à lista. **Isso não é retrocesso: é a primeira vez nesta onda em
que o acervo registra o preço real de nomear um organizador.**

**O rito funcionou, e é o registro que justifica ele existir.** Primeira rodada:
**6 dos 8 guardiões deram NO-GO**, todos pela mesma raiz — o motor gravava
`"ativo_backlog"`, que é rótulo de tela e não valor de banco, com 37 asserções
verdes exigindo a string errada. Se tivesse subido, o atleta desarquivado
desapareceria de todas as listas e, no BH, **perderia o login**. Detalhe e a regra
nova em `docs/GOVERNANCA_AGENTES.md` ("REGRA NOVA, 27/09/2026").

**Dois ganhos de infraestrutura de teste, os dois com alcance maior que a fatia:**
1. O banco em memória passou a **projetar colunas**. Antes, `select("*")` no lugar
   de `select("id, telefone")` ficava verde devolvendo `pin_hash` e `isento` de todo
   atleta do circuito. Enquanto ele não projetava, **toda** asserção da forma "esta
   ação devolve só X" estava improvada. (Guardião Jurídico.)
2. O **portão do `atualizar.sh` estava cego para 68% da bateria**: quatro arquivos
   chamavam `placar(...)` sem `process.exit(...)` e saíam com código 0 mesmo com
   falha — 395 das 581 asserções, incluindo os 351 do regulamento. Corrigido e
   provado. (Guardião de Confiabilidade.)

**Sete achados de acervo desta reverificação, todos atendidos:** o CHANGELOG
dizia "No ar:" para o que não está no ar (virou "A SUBIR — ainda não publicado",
com "No ar continua: v61 / v2"); os cinco ✅ do ROADMAP ganharam "(no fonte)"; três
contagens de asserção por item estavam erradas (0.6.2 era 9 e não 7, 0.6.3 era 18 e
não 13, 0.6.4 era 16 e não 13); o `testes/README.md` passou a contradizer a própria
tabela depois de completá-la (resolvido); a frase do 0.6.5 reproduzia a inversão que
o 0.6.15 declara errada (anotada); o `CLAUDE.md` ganhou a convenção de que agora há
**dois** lugares de backup de motor, e o número de ações virou um comando em vez de
um número que apodrece.

**Correções de afirmação minhas, nesta rodada:** eu disse que não existia backup do
`comprovante-url` em lugar nenhum — existia, em `BACKUPS/motor-no-ar-2026-09-07/`,
e é byte-idêntico ao que está no ar; eu havia procurado só dentro do repositório.
E eu havia escrito um comentário no `comprovante-url` prometendo que ele "só assina
o comprovante deste circuito", garantia que o código não dá (item 0.6.17) —
corrigido, porque a regra 6 do `CLAUDE.md` vale para comentário também.

**Fica para depois da subida, confirmado com o Curador:** `README.md` (versões e as
ações novas), `docs/curadoria-indice-app-tenis-de-mesa.md:18,144-145`,
`docs/ESTADO-DEV-app-tenis-de-mesa.md:17`, as cinco notas de fechamento dos
follow-ups de `LISTAR_TELEFONES` (em `GOVERNANCA_AGENTES.md` e em `docs/historico/`),
o ✅ de `ORGANIZADOR_ACESSO_COMPARATIVO.md`, e o comentário do `supabase/config.toml`
que classifica o `comprovante-url` como "não chamada pelo app anônimo" — falso
desde antes, e mais falso agora que quem chama é o organizador.

## 2026-09-19 (rodada final) — 3ª revisão do 0.10.15: colisão de numeração e quatro itens fantasma

Segunda passagem minha no mesmo dia, sobre a árvore da **rodada final**. A
entrada anterior (logo abaixo) continua válida para o que ela cobriu; esta
registra o que mudou depois dela.

**Congelamento conferido, não aceito de palavra.** Os **8 md5** que o
coordenador declarou batem com o que li: `src/App.jsx`, `admin-action`,
`athlete-action`, `regulamento-por-circuito.mjs`, `contador-mensagens.mjs`,
`ROADMAP.md`, `CLAUDE.md`, `testes/README.md`. Editei `docs/**` e `CLAUDE.md`
(mandato); **não toquei** em `src/`, `supabase/` nem `testes/`.

**Bateria somada por mim, seção a seção** — 4 + 38 + 20 + 24 + 25 + 24 + 11 + 16
+ 22 + 351 = **535, 0 falhas**. Confere com o número que o coordenador já tinha
posto no `CLAUDE.md` e no `testes/README.md`. Build não rerrodei: a árvore de
código está intocada desde a verificação dele.

### O achado da rodada: o ROADMAP tinha quatro itens e dois números

Os dois itens criados nesta rodada nasceram `0.10.23` e `0.10.24` — **ocupados
desde 15/09** por outros dois. Renumerei os **novos** (os antigos já estavam
citados neste log e em pareceres): marca no cabeçalho da `RegulamentoView` →
**0.10.25**; link do card do admin → **0.10.26**. Cada um levou nota de
procedência, para quem procurar o número antigo num parecer de hoje.

Vale como lição de curadoria, não só como conserto: **numerar item novo sem
varrer os números já usados** é barato de fazer e caro de achar depois — dois
pareceres podem citar "0.10.23" querendo dizer coisas opostas. Um `grep` de dez
segundos evita.

### O padrão que se repetiu: "feito no bloco de status, aberto na entrada-mãe"

O coordenador me avisou de **um** caso (0.10.20) e pediu que eu conferisse os
demais. Eram **quatro**, todos com a mesma forma — o bloco de status do 0.10.15
registrava o feito, e a entrada-mãe do item seguia no texto original, lendo como
trabalho pendente:

| Item | Como lia | Verdade em 19/09 |
|---|---|---|
| 0.10.20 | "a virada não pede confirmação-com-nome" | FEITO no fonte |
| 0.10.18 | "grava aceite sem saber a versão" + "por que não foi corrigido" | FEITO (`login-atleta:266-276`, 409) |
| 0.10.19 | "o arquivo **não foi tocado** nesta onda" | **falso** — foi tocado; item SUPERADO |
| 0.10.6 | "o repo difere do ar em **uma coisa**: `org_ve_financeiro`" | **invertido** — esse trecho saiu do repo |

O 0.10.19 e o 0.10.6 são os graves, porque não são "status atrasado": são
**afirmações que o código contradiz**. O `login-atleta` recebeu a guarda do
0.10.18 e perdeu o `veFinanceiro`; com isso ele **volta para dentro do pacote**
(v8 → v9) e a razão pela qual estava fora deixou de existir. Quem publicasse
lendo só o 0.10.19 concluiria que o `login-atleta` não sobe.

### 0.10.22: premissa corrigida, item segue aberto

Dizia "só existem **dois** pontos de entrada da `RegulamentoView`". São três
(`App.jsx:1595`, `:1690`, `:9897`) — o terceiro nasceu do 0.10.15(b). Não fecha
o item: é **condicional**, só renderiza para quem diverge da versão vigente.
Quem está em dia — todo mundo, depois do primeiro re-aceite — continua sem
porta. Reescrevi mantendo o item aberto e dizendo por quê.

### CLAUDE.md: três correções

1. "A bateria cobre o motor, não o app" ficou imprecisa de novo. Hoje a bateria
   **executa** `admin-action` e `athlete-action` (esta com **8 cenários**, não
   só a guarda do `INSCREVER`) e **nada do app**. Reescrita com a distinção que
   importa: o que é executado × o que é lido por regex.
2. O texto citava `carregarMotor`. **Essa função não existe** — é
   `carregarFuncao` (`testes/carrega-motor.mjs:31`), conferido por `grep`, e é
   chamada para exatamente duas funções. Um nome errado num documento que
   instrui sessões futuras manda a próxima pessoa procurar o que não há.
3. A convenção de confirmação-com-nome dizia "padrão já adotado nas ações que
   apagam" — a virada era a exceção silenciosa, e deixou de ser. Passou a
   nomear os três pontos e a pedir registro de qualquer exceção nova.

### Governança: três lições registradas

(a) **Asserção por regex fica verde com a regra quebrada** — com a tabela das 3
mutações nomeadas que provaram isso no re-aceite. (b) **Duas guardas
fail-closed cercando o mesmo estado = impasse** (nem carimbar nem virar), visto
só ao rodar a bateria; é a origem do procedimento obrigatório da virada.
(c) **`no-undef` não pega propriedade inexistente** em objeto que existe.
Conferi (c) antes de registrar: `state.circuitoSlug` e `state.sistema` de fato
não existem (o `state` está em `App.jsx:755`) **e não chegaram à árvore
congelada** — registrei como lição de portão, explicitamente **não** como
defeito no ar, para o documento não acusar um bug que não existe.

### CHANGELOG: rascunho, não histórico

Escrevi a entrada da publicação **no topo, marcada ⏳ RASCUNHO — NÃO
PUBLICADO**, com aviso em citação para quem abrir o arquivo querendo saber o
que está no ar. Traz versões (`admin-action` v60→v61, `athlete-action` v20→v21,
`login-atleta` v8→v9), a **ordem** (as três funções primeiro, app depois, com o
porquê), o procedimento obrigatório da virada, as fontes de rollback (a pasta
`BACKUPS/`, **não** o git, para o `login-atleta`) e uma **linha em branco para
o registro datado do carimbo** — o passo (e), que enquanto o J5 não existir no
banco é a única prova de quando o contrato mudou. No dia: datar e mover.

**Nada foi publicado.** O histórico real continua terminando em 16/09, e
conferi que a entrada de 16/09 descreve só o que de fato foi ao ar.

### 0.10.27: o achado sem número ganhou número

O `entrypoint_path` de `circuito-dados` (v4) e `despachos-do-dia` (v6)
apontando para pasta de rascunho do projeto de torneios — achado meu na rodada
anterior — vivia **só neste índice**. Virou o ROADMAP **0.10.27**, porque quem
procura trabalho a fazer olha o ROADMAP, não o log do curador. Sinalizado, não
corrigido: deploy não é mandato do Curador.

### Varredura além do pacote: três docs que ninguém citou nesta onda

Fui olhar o que a onda não tocou, e é onde estava o drift mais silencioso.

**`ESTADO-DEV-app-tenis-de-mesa.md` — o pior caso do dia.** É o documento que o
`CLAUDE.md` manda ler primeiro ("Comece por ele") e listava as Edge Functions
**seis deploys atrasadas** (admin-action v54, athlete-action v17, login-atleta
v5, circuito-dados v2, sem `despachos-do-dia`). Um doc de entrada errado é pior
que um doc de canto errado: ele calibra tudo que a pessoa lê depois. Corrigido,
com aviso de que a linha envelhece a cada deploy e ponteiro para
`npm run motor:listar` — porque a correção de hoje também envelhece. Marquei o
resto do documento como não-revisado (segue sendo o retrato de 05/set), para a
correção pontual não dar ao arquivo inteiro uma aparência de atualidade que ele
não tem.

**Referências órfãs a `INDICE_PROJETO.md`.** O arquivo foi removido em
06/09/2026; o próprio `curadoria-log.md` abriu o "alinhar referências" como
follow-up opcional naquele dia e **ninguém fechou em duas semanas**. Corrigi em
`docs/agente-curador-projeto.md` e `docs/GOVERNANCA_AGENTES.md`.

⚠️ **Deixei duas de propósito, e elas são as que mais doem:**
`.claude/agents/curador-projeto.md:55` e `.claude/agents/supervisor-curador.md:27`
mandam manter/consultar `INDICE_PROJETO.md`. Isso é **configuração de agente**,
não acervo — fora do meu mandato, e não é coisa que eu mude por conta própria
nem a pedido de outro agente. O efeito prático é concreto: todo Curador e todo
Supervisor-Curador que nascer vai procurar um arquivo inexistente e pode
concluir que o índice "sumiu". **Precisa do OK do Juliano** — é uma troca de
nome em duas linhas.

**`LEIA-ME.md`** dizia "40 documentos"; contei: são 37 + o LEIA-ME, mais 12 em
`historico/`. Era a outra metade da mesma pendência de 06/09. Fechada.

**VEREDITO: Curador GO (curadoria) — supervisor-curador APROVADO na 2ª
iteração.** A 1ª devolveu REVISAR com dois itens (a contradição 12×14 e uma
órfã que eu tinha deixado passar); ambos fechados, detalhe abaixo.

### Devolvido pelo supervisor (REVISAR) — e ele estava certo

**"12" × "14" atletas ativos do BH, na mesma entrada do rascunho.** Eu propaguei
"14 ativos" para o CHANGELOG copiando a frase do ROADMAP **sem conferir**, e a
entrada ficou se contradizendo a duas dezenas de linhas de distância. É
exatamente a falha que a regra da casa proíbe: número por impressão.

**Fui ao banco** (leitura, `select` em `circuito_atletas` do BH, 19/09/2026). Os
dois números estavam **certos** — mediam coisas diferentes, e nenhum documento
dizia qual. São **três**:

| Nº | O que é | Onde vale |
|---|---|---|
| **12** | `status='ativo'` **e** `pendente_circuito=false` | o **roster** — o que o motor pareia (`getAtivosNoCircuito`, `admin-action:177`, que filtra `pendente_circuito=false`) e o que o painel conta |
| **14** | `status='ativo'`, incluindo os **2 pendentes de inclusão** (v03-11, v03-8) | quem **vê** a pergunta do re-aceite no app — a origem do bug "o painel dizia ✓ todos aceitaram" da 2ª rodada |
| **15** | **todas** as linhas do BH, incluindo **1 suspenso** (v03-3) | o escopo certo do **snapshot do J2** |

Consequência que só apareceu por causa disso: **o snapshot do J2 que eu tinha
escrito estava com o escopo errado.** Eu dizia "os 14 ativos"; o certo é copiar
as **15 linhas, sem filtrar por status** — pendente e suspenso também carregam
versão antiga e também conseguem logar, logo também podem sobrescrever o campo.
Um snapshot filtrado teria perdido exatamente as 3 pessoas mais fáceis de
esquecer. Corrigido no ROADMAP e no CHANGELOG, com a tabela acima embutida no
rascunho para o choque não voltar.

Verifiquei também todas as outras ocorrências de 12/14/15 nos documentos: são
consistentes com esse modelo (o "14 atletas ativos" do CHANGELOG de 10/09 é
`status='ativo'` e segue correto como registro histórico).

**Erro meu, achado na mesma varredura:** escrevi "a tabela do `testes/README.md`
lista 7 de **15** arquivos". São **14** (`ls testes/*.mjs`). Contei e corrigi no
índice e no `CLAUDE.md`. Eu tinha acabado de criticar contagem não conferida e
cometi uma na mesma página.

**Órfã que eu deixei passar:** o supervisor apontou que corrigi
`docs/agente-curador-projeto.md` e esqueci `docs/agente-supervisor-curador.md:10`
— o espelho do mandato dele, com a mesma referência a `INDICE_PROJETO.md`, e
dentro de `docs/`, ou seja, do meu mandato. Corrigido. Ele concordou com o
limite que tracei em `.claude/agents/` (configuração, não acervo).

### O que precisa do OK do Juliano (não fiz)

Nada de conteúdo com efeito real foi alterado por mim: não toquei em texto de
regulamento, política, marca nem código. Tudo acima é acervo — status, números,
numeração, procedência e registro de lição.

Depende dele: **(1)** a publicação em si; **(2)** o preenchimento do carimbo
datado no dia; **(3)** o **snapshot do J2 antes do push**, que é o único aberto
irreversível; e **(4)** trocar `INDICE_PROJETO.md` pelo nome real do índice nas
duas linhas de `.claude/agents/` — configuração, que eu não mexo.

## 2026-09-19 — Curadoria do 0.10.15 (a)+(b)+(c): construído, nada publicado

**Árvore congelada, provada por hash (md5, duas leituras idênticas), antes e
depois desta rodada:** `src/App.jsx`, `admin-action`, `athlete-action`,
`login-atleta`, `testes/regulamento-por-circuito.mjs`, `testes/erros-na-
tela.mjs` — nenhum tocado por mim. `docs/ROADMAP.md` também estava na lista
de hashes congelados (para prova de proveniência dos guardiões), mas é
acervo — editei, como o meu mandato permite e esta rodada pediu.

**Números conferidos ao vivo, não só lidos:** `npm run teste` → **474
asserções, 0 falhas** (soma das 10 suítes, batendo com o número que me foi
passado). `npm run build` → OK.

**Corrigido (rotina, baixo risco):**
- `CLAUDE.md`: contagem de asserções "385" → **474**. A justificativa do
  guard-rail de `motor:publicar` ("~178 linhas do financeiro do organizador
  ainda não liberadas") estava **vencida** — o financeiro foi ao ar na
  v57→v58 (08/09/2026, ver `CHANGELOG.md`) — troquei por uma razão que não
  expira a cada deploy: o fonte fica rotineiramente à frente do ar pelo
  próprio rito de subida (bateria/guardiões/resumo/OK antes de publicar).
  Também corrigi a afirmação "`athlete-action` e `login-atleta` ainda não
  têm asserção nenhuma": `testes/regulamento-por-circuito.mjs` passou a
  rodar o `athlete-action` de verdade (`carregarMotor`) para a guarda do
  `INSCREVER` — só o `App.jsx` e o `login-atleta` seguem sem execução real,
  só checagem por regex no texto fonte.
- `CLAUDE.md`, Armadilhas: estendida a entrada "o fonte pode não ser o que
  está no ar" com o achado do Guardião de Segurança — o `login-atleta` que
  está no ar não corresponde a nenhum commit deste repositório (publicado de
  uma pasta de rascunho do **projeto de torneios**, HEAD deste repo já dois
  commits à frente). Cópia salva em `JULIANO/CLUBE DO TÊNIS DE MESA/BACKUPS/
  motor-no-ar-2026-09-19/ar-login-atleta-v8.ts` — confirmei que o arquivo
  existe nesse caminho antes de escrever a referência.
- `docs/curadoria-indice-app-tenis-de-mesa.md`: versões de edge corrigidas
  para as reais (`list_edge_functions` ao vivo no projeto
  `eultwfzzlgcmcikobmmy`, não `npm run motor:listar` — mesmo efeito, outra
  ferramenta): admin-action **v60**, athlete-action **v20** (o índice estava
  em v58/v19, atrás da Onda 0.10 que foi ao ar em 16/09). "Estado" e o
  parágrafo do Regulamento A atualizados para 19/09.

**Achado meu, além do que foi pedido — confirmado ao vivo, não inferido:**
lendo o `entrypoint_path` de cada função no `list_edge_functions`, o mesmo
padrão do `login-atleta` (achado do Guardião de Segurança) também vale para
**`circuito-dados`** e **`despachos-do-dia`** — as três com `updated_at` de
08/09/2026 e `entrypoint_path` apontando para a mesma pasta de rascunho do
projeto de torneios (`.../JULIANO-APP-TORNEIO/.../scratchpad/publicar-so-
cors/...`). `admin-action` e `athlete-action`, redeployados em 17/09, já
apontam corretamente para `/Users/strutzki/clube-tenis-mesa-v2/...`. Não fiz
cópia de segurança de `circuito-dados`/`despachos-do-dia` equivalente à do
`login-atleta` — sinalizado em `docs/curadoria-indice-app-tenis-de-mesa.md`,
não corrigido: mexer em deploy/backup de motor não é rotina do meu mandato.

**Registrado em `docs/ROADMAP.md`, item 0.10.15** (não é rotina — é decisão e
progresso de conteúdo, mas registrar o que já foi decidido/construído está
dentro do meu mandato, diferente de decidir por conta própria):
- Bloco de status "construído, não publicado" para (a) `DEFINIR_REGULAMENTO_
  VERSAO`, (b) `ACEITAR_REGULAMENTO` e (c) o aviso prévio (dois modos),
  verificado por leitura direta do diff de cada arquivo contra `HEAD`
  (`git diff HEAD -- src/App.jsx supabase/functions/**`), não por relato.
- A decisão do Juliano de 19/09 ("segue") e as três decisões tomadas em nome
  dele, com o motivo de cada uma — igual ao formato já usado para a decisão
  de 18/09 ("não tira do pareamento").
- Os itens abertos nomeados como o que ficaram: **J5** (registro da data do
  carimbo — confirmei por leitura do diff do `admin-action` que
  `DEFINIR_REGULAMENTO_VERSAO` só grava `regulamento_versao`, nenhuma
  coluna de data), **J2** (snapshot dos aceites de hoje — não achei nada no
  diff que grave um snapshot antes do primeiro re-aceite), **(b2)** (não
  reverificado nesta rodada — só sinalizado que precisa ser conferido antes
  do carimbo), e **0.10.22** — conferi que o botão "Ler o regulamento"
  construído nesta rodada só existe **dentro do card de re-aceite**
  (aparece só quando a versão do atleta diverge da vigente); quem já está em
  dia não ganhou entrada nenhuma para o regulamento estando logado. Registrei
  isso como o item continuando aberto, não fechado por engano.

**Não escrevi no `CHANGELOG.md`** — confirmado que é a decisão certa: a
última entrada (16/09) descreve só o que foi ao ar (`athlete-action`
v19→v20, `admin-action` v59→v60), e o trabalho desta rodada (0.10.15
(a)+(b)+(c)) não subiu. Escrever agora anteciparia uma entrada de publicação
sem publicação — contra o rito.

**Não escrevi vereditos de guardião** — não é meu mandato; a tabela "J1..J5"
citada nesta rodada veio de achados do Guardião Jurídico/Segurança ainda não
formalizados em `docs/GOVERNANCA_AGENTES.md` (não encontrei essas siglas lá
nem em nenhum outro doc — vieram só da conversa desta sessão). Sinalizo que,
quando a rodada de revisão fechar, a entrada de veredito da Onda 0.10.15
nesse arquivo é o lugar certo para formalizá-las — não escrevi por conta
própria porque não sou eu quem redige veredito de guardião.

**Verificação final:** reconferi os mesmos 6 hashes congelados ao terminar —
idênticos aos do início. Só `docs/` foi editado (`CLAUDE.md`,
`docs/ROADMAP.md`, `docs/curadoria-indice-app-tenis-de-mesa.md`, este log).

## 2026-09-15 — Supervisão do parecer R1+R2: pendência de R3 antes de seguir

**Não sou o curador-projeto — sou o Supervisor de Curadoria, registrando aqui
porque não fazer isso repetiria exatamente o erro que este arquivo descreve
abaixo (mover a árvore sem registrar).** Avaliei as duas rodadas de 13/09 e
14/09 (Onda 0.10) contra o estado do repositório **nesta manhã, 15/09**.
Vereditos: **R1 e R2, como entregues, são fiéis e corretamente delimitadas** —
o índice bate com o que os md5 e a bateria mostram no momento em que cada
rodada rodou, os itens fora de mandato (`testes/**`) foram corretamente
sinalizados e não tocados, e a entrada nova do `GOVERNANCA_AGENTES.md` não
ameniza nada (achei o oposto: ela é autocrítica a ponto de admitir uma
reincidência que nenhum dos outros sete guardiões notou).

**Mas a árvore andou de novo depois da R2, sem uma R3 para reconferir:**
- `src/App.jsx` mudou uma **terceira vez** desde a R2. R2 congelou em
  `8a9b2f2e7b459c808256ecaae5314eb1`; a entrada nova do `GOVERNANCA_AGENTES.md`
  documenta uma reincidência movendo para `7bdd826c8c809eddbc85a27295c082ec`
  (a correção da tela branca). O hash de agora é **nenhum dos dois**:
  `9b3966d91e7e8867fc2894aed59e54a4` (`md5 -q`, conferido ao vivo). Pelo
  conteúdo (grep em `resultado_comunicado`/`matchId` e o novo item 0.9.5 do
  `ROADMAP.md`), a mudança adicional parece ser o conserto do "defeito irmão"
  que o 0.9.5 credita a 14/09 — mas isso é inferência por contexto, não
  confirmação por diff, porque não há hash intermediário registrado em lugar
  nenhum para comparar.
- A bateria real subiu de 326 (hash da R2) para **341** (rodei `npm run teste`
  ao vivo: 341 OK, 0 falharam). `CLAUDE.md` ainda dizia 326 — **corrigido nesta
  supervisão** para 341, é rotina de baixo risco. `testes/README.md` também diz
  326 e segue fora do alcance desta sessão (congelado para quem mexe em
  `testes/**`) — mas registre-se: quando descongelar, o número certo a colocar
  é 341, não 326 (o card antigo já estava desatualizado quando a R2 fechou o
  parecer; ficou mais desatualizado ainda depois).

**Não é acusação contra a R2** — a árvore que ela auditou era essa outra,
mais antiga, e ela mesma registrou os hashes que congelou. É um apontamento de
que **o presente momento** (o que vai para os guardiões e depois para o
Juliano) precisa de uma rodada nova do curador batendo o índice/log contra o
estado de agora, não contra o de ontem à noite — nominalmente para: (a)
confirmar que a 3ª mudança do `src/App.jsx` é mesmo só o conserto do 0.9.5 e
nada mais escapou sem asserção; (b) atualizar a contagem da bateria nos
lugares que ainda citam 326 (fora de `testes/**`); (c) decidir, junto com quem
tem alçada em `testes/**`, se a tabela e a frase falsa do `testes/README.md`
sobem junto ou ficam para depois — não é bloqueio técnico, é higiene, e o
próprio `curador-projeto` já deixou a recomendação pronta.

## 2026-09-16 — Supervisão da R3: fecha o que foi devolvido

**Supervisor de Curadoria, não o curador.** A R3 (abaixo) fechou exatamente o
que eu tinha pedido: reconferiu a v03-13 por `diff -u` completo (continua
cópia fiel fora do valor), atualizou índice e log para 16/09, escreveu a
entrada que faltava no `GOVERNANCA_AGENTES.md` sobre as duas passagens não
registradas do `App.jsx`, e corrigiu o `CLAUDE.md` (341→370). Reconferi a
árvore #4 (a que veio depois da R3, já com `regulamento-por-circuito.mjs` e
`erros-na-tela.mjs` crescendo mais uma vez) e os sete hashes batem com o que
o pedido trouxe; a bateria real hoje é **385** (rodei `npm run teste` ao
vivo), 15 acima do que a R3 tinha fechado — de novo, a árvore andou depois
do parecer, desta vez por um motivo concreto e nomeado (critério de
desempate nível a nível, virada do Sistema B, reset de
`pagamento_proxima_confirmado`), não por reincidência silenciosa.

**A pergunta que a R3 devolveu tem resposta agora, e não era "exatamente os
dois achados"**: veio uma lista de cinco mudanças reais (modal que fechava
na recusa, mensagem do passo 3, bloco de transição do Cap. 12, tabela de
valores desatualizada, roteamento de `regulamentoVersao`). Escrevi essa
lista no `GOVERNANCA_AGENTES.md`, na seção que a R3 já tinha aberto para
isso, em vez de deixá-la só na conversa — é o mesmo princípio que motivou a
R3 inteira: resposta dada fora do documento é resposta que se perde na
próxima rodada.

**`docs/CHANGELOG.md` — a entrada nova do `admin-action` v58→v59 é
verificada, não só citada.** Conferi ao vivo via Supabase (`list_edge_functions`,
projeto `eultwfzzlgcmcikobmmy`): `admin-action` está em produção na
**versão 59** agora. A entrada não é uma inferência a partir do commit
`c43f327` — está confirmada contra o que está no ar, que é o padrão mais
alto que este projeto reconhece. Honesta sobre o atraso (diz "seis dias
errado" e não apaga as três menções antigas a "v58" nos itens de datas
anteriores, porque elas descreviam a verdade do dia em que foram escritas).

**Números:** `CLAUDE.md` ficou em 370 quando a real já é 385 — corrijo isto
aqui. `testes/README.md` segue em 326, congelado, cada vez mais atrás (agora
59 asserções). Nenhum dos dois bloqueia publicação: nenhum superestima
proteção que não existe (a regra 6 do `CLAUDE.md` proíbe a direção perigosa,
não esta), então é higiene a fechar antes do resumo final, não portão.

## 2026-09-16 — Onda 0.10, REVISÃO 3: a árvore andou de novo, sem registro

**Motivo da rodada:** o supervisor do Curador aprovou a R1 e a R2 como fiéis
e rigorosas, mas devolveu — a árvore andou de novo depois da R2, e ninguém
tinha reconferido. Ele tem razão: `src/App.jsx` mudou **mais duas vezes**
desde o parecer dele, as duas com conhecimento de quem editava, nenhuma
registrada quando aconteceu.

**Árvore congelada #3 revisada** (conferidos por `md5 -q`, não copiados do
pedido): `src/App.jsx` `f2bed23474699149ef93298523d35fad`, `admin-action/index.ts`
`dda8ea977570b25b573eeb6857981cde` (idêntico à R2 — não mudou), `athlete-action/index.ts`
`a58fcebdde7dcaec187b8af7b5c0bcac` (idêntico à R2), `testes/regulamento-por-circuito.mjs`
`7552da99569aa3315a48481a9f374ee3`, `testes/erros-na-tela.mjs`
`b799e394746341088048d4c6e3c5d149`, `testes/nomes-que-nao-existem.mjs`
(novo) `8defb12c016ec2835287d693ca524f06`, `REGULAMENTO_TENIS_DE_MESA_v03-13.md`
`f08c04655bc80bb6368b7804210b8e21`, `ROADMAP.md` `af53cd1d8f91179b7c76a0f9525ed030`.
Bateria rodada ao vivo: **370 asserções, 0 falhas**. Build rodado ao vivo:
**OK**. Não toquei `src/App.jsx`, `supabase/functions/**` nem `testes/**`.

### O achado da R2, reconfirmado
`admin-action` e `athlete-action` **não mudaram** desde a R2 — mesmos md5.
Só `App.jsx` e os arquivos de teste andaram.

### 1. A v03-13 contra a v03-12, mais uma vez
Mudou três vezes desde a R2: citação de capítulo (Cap. 11 → **Cap. 12**,
correção real — é o 12 que tem "valor único... sem mensalidade nem
parcelamento"); a cláusula de não-retroatividade parou de nomear "v03-12" e
passou a proteger por **data de ingresso** (achado real registrado no
próprio teste: a redação antiga, ao pé da letra, não protegia nenhum dos 15
atletas do BH — nenhum tem `v03-12` gravado); a tabela de valores perdeu uma
linha redundante. `diff -u` completo contra a v03-12: **continua cópia fiel
fora da cláusula de valor** — nada no Cap. 10 (torneio) nem no resto dos 13
capítulos diverge. Detalhe completo no índice.

### 2. Índice e log atualizados para o estado de agora
`docs/curadoria-indice-app-tenis-de-mesa.md`: data → 16/09; aviso novo sobre
`App.jsx` se mover entre rodadas; os quatro itens novos do ROADMAP
(0.10.20-23) e o (b2)/(e) do 0.10.15 resumidos; `testes/README.md` marcado
como "não resolvido, piorou" (326 contra uma real de 370); `CLAUDE.md`
corrigido (341 → 370, é o único dos dois fora de `testes/**`).

### 3. `GOVERNANCA_AGENTES.md` — registrada a reincidência não registrada
Escrevi a entrada que falta: a árvore andou mais duas vezes depois do hash
que a reincidência da R2 tinha capturado como "final"
(`7bdd826c…` → `f2bed234…`), as duas com conhecimento de quem editava,
nenhuma registrada no momento. Não tenho os hashes intermediários — só o
inicial e o final desta janela — porque ninguém parou para registrar cada
passagem; disse isso no texto em vez de fingir precisão que não tenho. Não é
uma reconstrução meiga: registrei que a lição da R2 ("recongelar antes de
mexer de novo") **não foi seguida** da segunda vez.

### 4. Números
`CLAUDE.md`: corrigido (341 → 370, conferido rodando a bateria, não só
lendo). `testes/README.md`: **ainda 326** — na R2 esse número estava certo
(a bateria era 326 naquele momento); hoje está 44 asserções atrás da
realidade (370), porque o arquivo não acompanhou as duas rodadas que se
passaram. Não corrigi — `testes/**` congelado nesta árvore também.

### 5. Descompasso doc × app encontrado
Conferi 3 citações de linha do ROADMAP (`App.jsx:7313-7398`, `:4953-4963`,
`:6604`, `:6646`) contra o arquivo atual. A **substância** de todas bate
(confirmação-com-nome existe em `CancelarCircuitoCard`; `trocarCircuito` de
fato seta o circuito antes do `await`) — mas os **números de linha** estão
levemente defasados em alguns pontos (a UI de confirmação-com-nome fica em
~7404-7419, não 7313-7398; `AdminFinanceiro key=` está em `:6608`, não
`:6604`). Não é erro de conteúdo, é `App.jsx` se movendo enquanto o ROADMAP
era escrito — mesma causa-raiz do item 3. Não é rotina reescrever número de
linha a cada movimento do arquivo; registrei o padrão no índice, não cada
ocorrência, e recomendo ao ROADMAP não prometer precisão de linha num
arquivo que está mudando de hash a cada rodada.

**Não fiz e fica para quem revisar este parecer:** confirmar se as duas
passagens não registradas do `App.jsx` correspondem exatamente aos dois
achados listados no `GOVERNANCA_AGENTES.md` (mutação da virada otimista;
`ReferenceError sistemaAtivo`) ou se houve uma terceira coisa no meio —
não tenho como provar isso só com hash de início e fim.

## 2026-09-14 — Onda 0.10, REVISÃO 2: reaudição pós-conserto do rodapé

**Árvore congelada #2 revisada** (vinculando a estes md5, conferidos por
`md5 -q` nesta rodada, não copiados do pedido):
`REGULAMENTO_TENIS_DE_MESA_v03-13.md` `b9d00a62818e536b9caa4f27a945a680`,
`REGULAMENTO_TENIS_DE_MESA_v03-12.md` `262cbd30aeffca9ac04cc020d634ae8e`
(intocado, confirmado), `ROADMAP.md` `e0372d01a0bff35f2f1d1bb6ef0db5c8`,
`GOVERNANCA_AGENTES.md` `9e1d97b58b0187b3dd0909c869201b42`, `CLAUDE.md`
`8e53fefc81fffa8327711277c45a9651`, `testes/README.md`
`85203914bbe5d868ef2cf6fc1032f26d`, `src/App.jsx`
`8a9b2f2e7b459c808256ecaae5314eb1`, `admin-action/index.ts`
`dda8ea977570b25b573eeb6857981cde`, `athlete-action/index.ts`
`a58fcebdde7dcaec187b8af7b5c0bcac`. Bateria rodada ao vivo: **326 asserções, 0
falhas**. Build rodado ao vivo: **OK**. Nada em `src/App.jsx`,
`supabase/functions/**` ou `testes/**` foi tocado — mandato desta rodada é só
o acervo (`docs/curadoria-indice-app-tenis-de-mesa.md` e este log).

### O item devolvido na rodada anterior — resolvido, conferido
O rodapé errado da v03-13 (dizia "v03-12") foi corrigido **no `.md` e na
lista `esperadas` do teste juntos**, como eu tinha indicado que era o jeito
certo. `diff -u` linha a linha confirma: o rodapé agora diz "Regulamento
v03-13", e fora do bloco de cabeçalho/intro + as duas linhas de valor + o
rodapé, **a v03-13 é cópia byte-idêntica da v03-12** — Cap. 10 (torneio) e
todo o resto dos 13 capítulos intactos. A nova justificativa não contradiz
mais o Cap. 11/12 (o Cap. 12 confirma "valor único... sem mensalidade nem
parcelamento"). O teste (linhas 484-487 de `testes/regulamento-por-circuito.mjs`)
registra a lição em comentário, creditada a mim — fiel.

### Achado e corrigido nesta sessão (rotina, baixo risco)
- Índice (`docs/curadoria-indice-app-tenis-de-mesa.md`): três achados da
  rodada anterior fechados com prova (rodapé v03-13, contagem da bateria,
  entrada nova do `GOVERNANCA_AGENTES.md`) — ver detalhe abaixo. "Estado" →
  14/09/2026.
- **Achado NOVO, e é sobre o próprio índice**: a seção "Clutter" ainda listava
  "dezenas" de `src/App.jsx HH.MM.SS` como pendentes de remoção — **removidos
  em 07/09/2026** segundo o próprio `CLAUDE.md` (seção Armadilhas), há uma
  semana. Conferi (`find` na raiz e em `src/`): zero arquivos desse padrão.
  O índice registrava um clutter que já não existia. Corrigido.
- `files.zip` (raiz, 194.897 bytes, conteúdo conferido: logos + manifest +
  index.html de 28/06/2026, anteriores à decisão de nome de 10/09) segue
  órfão — **3ª vez sinalizado** (05/09, 10/09, 14/09) sem remoção. Não
  removi (mudança de conteúdo do repo não é rotina de doc); recomendo
  executar desta vez, mediante OK — está claramente superado e sem teste
  dependendo dele.

### Achado NOVO, não corrigido (fora do meu mandato — `testes/**` congelado)
- **`testes/README.md` tem duas imprecisões que não são as da rodada
  passada.** (1) A tabela de arquivos lista só 7 dos 14 arquivos que
  `testes/` realmente tem — faltam `regulamento-por-circuito.mjs`,
  `permissoes.mjs`, `pacote.mjs`, `erros-na-tela.mjs`, `mensagens.mjs`,
  `contador-mensagens.mjs` (confirmei os 14 contra `package.json`, que roda
  todos os 9 arquivos de teste em `npm run teste`, e contra `git ls-files
  testes/`). (2) A seção "O que ainda não é testado" afirma **"O front
  (`src/App.jsx`) — nada dele passa por aqui"**, e isso hoje é **falso**:
  `regulamento-por-circuito.mjs` lê `src/App.jsx` inteiro como `fonte` (com
  `fs.readFileSync(...App.jsx...)`, linha 23) e testa comportamento dele por
  regex — versão do regulamento fail-closed, `ACOES_SEM_OTIMISMO`/
  `dispatchAndSync` da virada, ramificação da `RegulamentoView`. Quem ler o
  README hoje é levado a achar que o front não tem proteção nenhuma; tem,
  pontual. Não corrigi porque `testes/**` está congelado para os outros sete
  guardiões nesta rodada — fica para quando a árvore descongelar.

### Resposta às 6 perguntas de conteúdo (a sessão que revisa este parecer tem o detalhe completo na conversa; aqui fica o resumo que sobrevive à sessão)
1. **Entrada nova do `GOVERNANCA_AGENTES.md` — fiel**, conferida linha a
   linha contra o `ROADMAP.md` e os testes. A tabela de 11 achados bate com
   o texto de `0.10.15` (mesmo "era falso" sobre o RENOVAR); a lição sobre a
   asserção que lia texto sem saber o ramo é consistente com os testes que
   hoje rodam o motor (`montarMotor`/`comoAdmin`) nas seções "lista de
   PERMISSÃO" e "Campo de percentual vazio". **Não confirmei** — e não
   encontrei em nenhum artefato do repositório (git, sem commits desta
   rodada; testes; este log) — se a "mutação da virada otimista que ficou
   verde porque o conserto não tinha asserção" de fato aconteceu. A única
   nota desse formato (sabotagem → ficou verde → corrigido) que existe no
   repositório é a do rodapé, creditada a mim. Isso não é uma acusação de
   omissão: é que não tenho como confirmar nem descartar pelos artefatos, e
   meu mandato proíbe inventar. Recomendo, se aconteceu de fato, registrar
   com a mesma forma da nota do rodapé (o que foi sabotado, que ficou verde,
   por quê) — falta hoje, e sem isso o próximo leitor não aprende a lição.
2. **0.10.15 é rastreável.** Li a-f + 0.10.16 + 0.10.17 inteiros; cada item
   tem gatilho, o que fazer, por quê, e quem achou. Conferi contra o código
   que (a) `DEFINIR_REGULAMENTO_VERSAO` de fato não existe no
   `admin-action` hoje (grep, zero ocorrência) — o texto não promete algo já
   feito. Alguém lendo em 3 meses sabe o que fazer.
3. **v03-13 confirmada cópia fiel da v03-12 fora da cláusula de valor** —
   `diff -u` completo, ver acima.
4. **0.10.15(f) — registro justo com o meu argumento**, até onde consigo
   avaliar sem o texto exato que escrevi na sessão original (não tenho
   acesso a ela). É coerente com o precedente do próprio projeto: as versões
   PDF antigas (v03-4, v03-11) já são tratadas como substituídas só pela nota
   na versão NOVA, sem editar as antigas. Um reforço que sugiro (não fiz,
   por estar na árvore congelada #2): apontar explicitamente que a v03-13 já
   funciona como o aviso de substituição (ela diz "a temporada 1/2026 segue
   integralmente pela v03-12") — o que torna concreto o "o padrão é o texto
   novo declarar o que substitui" citado em (f).
5. **`REGULAMENTO_SISTEMA_B.md` não virou item no `ROADMAP.md`** (busquei,
   zero ocorrência) **nem foi movido** — mas também não se perdeu: continua
   sinalizado no índice, mesma recomendação de 13/09 (mover para
   `historico/`), "fica para o Juliano decidir". Não é irmão do 0.10.3 no
   ROADMAP ainda; poderia ser, é decisão de conteúdo, não fiz.
6. **CHANGELOG confirmado parado** — topo em 2026-09-10, nada sobre a v03-13
   / Onda 0.10 / permissões do organizador (que também não subiram: o
   último publicado registrado é o admin-action v58 de 08/09, que bate com
   `git log`). Correto ficar assim até publicar.

### Não é rotina — fica para o Juliano
- `files.zip` (acima) — 3º sinal, sem ação.
- `GOVERNANCA_AGENTES.md`, achado 1 acima — confirmar se a mutação da
  virada otimista aconteceu e, se sim, registrar como se registrou a do
  rodapé.
- `testes/README.md`, tabela de arquivos + frase sobre o front — corrigir
  quando `testes/**` descongelar.

## 2026-09-13 — Onda 0.10 (0.10.1+0.10.2+0.10.6): a v03-13 e o descompasso doc×app

**Árvore congelada revisada** (vinculando a estes md5): `src/App.jsx`
`8f171fb3…`, `admin-action/index.ts` `93af0a01…`, `testes/regulamento-por-circuito.mjs`
`b6ea5456…`, `REGULAMENTO_TENIS_DE_MESA_v03-13.md` `50bc6549…` (novo),
`REGULAMENTO_TENIS_DE_MESA_v03-12.md` `262cbd30…` (intocado), `REGULAMENTOS_NOVOS_CIRCUITOS.md`
`72ac906e…`, `PLANO_PAGAMENTOS.md` `f61a5005…`, `ROADMAP.md` `1657c7ae…`,
`CLAUDE.md` `52dfc1dd…`. Bateria conferida ao vivo: **271 asserções, 0 falhas**
(rodei `npm run teste`, não só li o número reportado). Nada em `src/App.jsx`,
`supabase/functions/**` ou `testes/**` foi tocado — mandato desta rodada é só
o acervo.

**Contexto:** o Juliano decidiu, em 13/09/2026, entre três opções que o
Guardião Jurídico formulou, "BH vai a 100%, com regulamento novo antes". A
sessão criou `docs/REGULAMENTO_TENIS_DE_MESA_v03-13.md` (cópia do v03-12 com
uma cláusula de valor alterada: tira o desconto de 80% na 2ª etapa) e uma
trava no motor que recusa a virada do BH enquanto ele declarar `v03-12`.

### Achado, corrigido (rotina, baixo risco)
- **`docs/curadoria-indice-app-tenis-de-mesa.md` citava dois arquivos que não
  existem mais** (`ROADMAP_MULTICIRCUITO.md`, `PLATAFORMA_BACKLOG.md` — hoje é
  só `docs/ROADMAP.md`) e descrevia `INDICE_PROJETO.md` como "virou ponteiro"
  quando na verdade foi **removido** em 06/09/2026 (a própria entrada de
  06/09 deste log já dizia isso — o índice não tinha sido corrigido para
  bater com o próprio log). Corrigido nas três referências.
- **O mesmo índice não mencionava a v03-13** nem a divisão nova de
  `VERSOES_COM_TORNEIO` / `VERSOES_COM_DESCONTO_ETAPA` no `App.jsx` (duas
  listas agora, não uma — a v03-13 é o primeiro caso em que elas divergem:
  tem torneio, não tem desconto). Reescrevi o parágrafo do Regulamento A na
  seção 2 e adicionei a v03-13 ao inventário da seção 3.
- **Dois itens de drift do índice estavam resolvidos e não tinham sido
  fechados**: "`vA-nc-01` ainda promete o torneio em 4 capítulos" (a bateria
  hoje varre e trava as 9 menções, 0 falhas) e "`max_atletas` configurável
  mas o Cap. 11 crava 20" (decisão do Juliano de 10/09 fixou 8..20 para
  todos, não é mais configurável). Marcados `~~resolvido~~` com a prova.
- **`REGULAMENTO_SISTEMA_B.md` estava listado como "Ativo" par a par com
  `REGULAMENTOS_NOVOS_CIRCUITOS.md`**, mas é o **rascunho** que originou o
  texto do B hoje publicado lá (a própria 1ª linha do arquivo diz "RASCUNHO
  v2"; a última diz "próximo passo: cabear no app", já feito). Dois
  documentos concorrentes descrevendo o mesmo `vB-01`. Sinalizado no índice
  como status ambíguo, com recomendação (mover a `historico/`) — **não
  movido**, é decisão de conteúdo, não rotina.
- `docs/ROADMAP.md`: a linha da tabela final sobre `REGULAMENTO_*` ainda
  dizia só "A v03-12, B vB-01" — atualizada para citar a v03-13 e a ausência
  de `.md` canônico do `vA-nc-01`.
- `README.md` (linhas ~131 e ~153) e `docs/ESTADO-DEV-app-tenis-de-mesa.md`
  (linha 6) só citavam v03-12, sem apontar que existe uma v03-13 e quando ela
  passa a valer. Adicionada a ponte, sem reescrever o resto (o `ESTADO-DEV`
  já se declara desatualizado desde 05/09 — não é escopo desta rodada
  reescrevê-lo inteiro).

### Achado, NÃO corrigido — bug real, mas a correção quebra a árvore congelada
- **`docs/REGULAMENTO_TENIS_DE_MESA_v03-13.md` termina com o rodapé errado**:
  `*Clube do Tênis de Mesa · Circuito BH · Regulamento v03-12*` (sobrou do
  copiar-e-colar; devia dizer v03-13). Tentei corrigir e **rodei a bateria**:
  quebrou — `testes/regulamento-por-circuito.mjs`, seção "O documento da
  v03-13 muda UMA cláusula, e só", faz um diff linha a linha entre os dois
  `.md` e a lista `esperadas` (as únicas linhas que podem ter sumido do v12)
  não previa o rodapé mudando, porque hoje as duas versões têm o MESMO
  rodapé errado por coincidência — a linha nunca "some" do v12 para o teste
  notar. Resultado com a correção: 1 falha (`nada além da cláusula de valor e
  do cabeçalho saiu da v03-12 — esperava [], veio [".../Regulamento v03-12*"]`).
  **Revertido** — hash conferido de volta a `50bc6549…`, bateria de volta a
  271/0. A correção certa mexe nos dois arquivos juntos (o `.md` e a lista
  `esperadas` do teste), e `testes/**` está fora do meu mandato enquanto a
  árvore estiver congelada para os outros sete guardiões.

### Achado, NÃO corrigido — fora do meu mandato nesta janela
- **`testes/README.md` diz "Hoje são 82 asserções"; a bateria real é 271.**
  Mesma razão do item acima: `testes/**` congelado.
- **`docs/GOVERNANCA_AGENTES.md`, seção "Vereditos já emitidos (histórico)",
  não ganha entrada desde 07/09/2026** — seis dias sem registro, apesar de o
  `ROADMAP.md` documentar rodadas inteiras de revisão supervisionada depois
  disso (0.6 com seis guardiões em 08/09; 0.8.5 com oito duplas em 10/09; e a
  decisão desta própria rodada, 12-13/09). A decisão "BH vai a 100%, com
  regulamento novo antes" é exatamente o tipo de entrada que esse arquivo
  registra historicamente (ex.: as entradas de CPF Fatia 3, "Decisões do
  Juliano: controlador..."). **Não escrevi essa entrada**: não tenho o texto
  original das três opções que o Jurídico formulou — não fez parte do que
  esta sessão recebeu, e inventar a redação de um veredito de guardião seria
  o tipo de coisa que este mandato proíbe explicitamente ("nunca inventa
  fato"). Recomendo à sessão que tem esse texto (ou ao Juliano) registrar em
  `GOVERNANCA_AGENTES.md`, e decidir também se esse arquivo continua sendo o
  lugar dos vereditos granulares ou se essa função migrou de fato para o
  `ROADMAP.md` (onde as ondas 0.5–0.10 já registram achado por achado, com
  guardião nomeado) — hoje os dois padrões coexistem sem que ninguém tenha
  dito qual vale.

### Não é rotina — fica para o Juliano (via a sessão que revisa este parecer)
- **0.10.3 do ROADMAP** ("`vA-nc-01` não tem texto canônico") ficou mais
  visível: agora o BH tem DOIS `.md` cuidados (v03-12, v03-13) enquanto o
  regulamento que serve todo circuito NOVO — o que de fato escala — não tem
  nenhum próprio, e ainda descobri que `vB-01` tem uma situação parecida
  (rascunho + texto final, dois arquivos). Meu parecer: vale subir a
  prioridade dentro do próprio gatilho ("antes de criar o 1º circuito A que
  não seja o BH") — não porque o gatilho mudou, mas porque agora existe um
  modelo pronto (o par v03-12/v03-13, com a asserção de diff linha a linha)
  para copiar, o que baixa o custo de fazer certo. Não fiz — é decisão de
  conteúdo/prioridade, não correção de índice.
- **0.10.12** ("regra texto mudou → versão nova, + asserção que compare
  documento com fonte") — a nova seção "O documento da v03-13 muda UMA
  cláusula, e só" atende **parte**: existe o `.md` de registro por versão
  (como o Jurídico pediu) e uma asserção que impede o `.md` novo de divergir
  do antigo em mais do que a cláusula combinada. Mas ela compara **um doc
  contra o outro**, não "o documento contra o fonte" (o `App.jsx`) — que era
  o pedido original. O que existe hoje para ligar doc↔fonte é amostragem de
  frases específicas (ex.: "não é cobrado retroativamente" é checada só no
  `.md`; os textos de valor são checados só no `fonte`) — funciona porque
  alguém escreveu as duas listas de propósito, não porque há um mecanismo
  genérico. E é só para o par BH; `vA-nc-01`/`vB-01` não têm proteção
  equivalente (nem `.md` canônico, como acima). Também não existe nada que
  impeça editar a v03-13 de novo sem criar uma v03-14 — a disciplina
  "versão nova = arquivo novo" é humana, não travada em código.
- **Registro da decisão de 13/09** ("BH vai a 100%, com regulamento novo
  antes", as três opções do Jurídico) — recomendo `docs/GOVERNANCA_AGENTES.md`
  como o lugar (é onde decisões desse formato — guardião formula opções,
  Juliano escolhe — já são registradas, ver seção "Honestidade/limites"
  acima), MAS por quem tem o texto original das opções, não por mim
  reconstruindo. Ver item logo acima.

## 2026-09-10 — Auditoria da árvore atual: consolidação `claude/`→`docs/`, correção do dia 27, e `vA-nc-01` no código

**Revisado (árvore de trabalho, não commitada):** os três pontos pedidos —
(1) a consolidação `claude/`→`docs/` (índice + log únicos, referências
repontadas); (2) a correção de `REGULAMENTOS_NOVOS_CIRCUITOS.md` que tirou "dia
27" da lista de mudanças dos circuitos novos; (3) `RegulamentoView` ramificando
por `circuitos.regulamento_versao` e `VERSOES_COM_TORNEIO` no `App.jsx`.

**Achado e corrigido nesta sessão (rotina, baixo risco):**
- Duplicação de conteúdo neste arquivo (achado acima, já corrigido).
- `docs/curadoria-indice-app-tenis-de-mesa.md`: versões de edge estavam
  anotadas v54/v17/v5/v2 — conferidas ao vivo (`npm run motor:listar`) como
  **v58/v19/v8/v4** (+ despachos-do-dia v6). Corrigido. `vA-nc-01` registrado no
  mapa rápido (não existia lá). "Estado" atualizado para 10/09/2026.

**Achado, sinalizado, NÃO corrigido (precisa de decisão de conteúdo):**
- **`vA-nc-01` só filtra o Cap. 10 — os Caps. 09, 11, 12 e 13 continuam
  mencionando o torneio presencial** (herdado do texto do BH, que `RegulamentoView`
  reusa por `id`, não por versão). Um atleta de um circuito de rating novo leria
  "elegível ao torneio... top 8" e "taxa do torneio presencial" num regulamento
  que, por definição (`REGULAMENTOS_NOVOS_CIRCUITOS.md`), não tem torneio.
  Detalhe e trechos exatos em `docs/curadoria-indice-app-tenis-de-mesa.md`
  (seção Drift). Isso é a MESMA lacuna que o `ROADMAP.md` item 0.8.5 descreve —
  **não foi fechada por esta rodada**, só o mecanismo de filtro do Cap. 10 e o
  carimbo de `vA-nc-01` no `CRIAR_CIRCUITO` foram implementados.
- Cap. 11 crava "teto de 20 atletas" enquanto `max_atletas` é coluna
  configurável por circuito — mesma família do TODO já registrado para
  "masculino adulto 18+" (ROADMAP 0.8.3).
- A correção do "dia 27" em `REGULAMENTOS_NOVOS_CIRCUITOS.md` foi **conferida e
  está certa**: `v03-12` linha 3, `REGULAMENTO_SISTEMA_B.md` linha 3, e o banco
  de produção (`partidas`, rodada 5 = prazo 2026-09-15, rodada 6 = prazo
  2026-09-27) concordam. As versões com dia 25 (v03-4, v03-11) são mesmo as
  desatualizadas.
- Nenhuma referência órfã a `claude/INDICE.md` / `claude/curadoria-log.md`
  sobrou fora de texto histórico (registros datados descrevendo o que era
  verdade naquele dia — preservados como estavam, por serem histórico, não
  instrução ativa).
- `files.zip` na raiz segue sem remover — clutter já sinalizado desde 05/09,
  ainda não resolvido (fora do escopo desta rodada).

**Não corrigido por não ser rotina (decisão de conteúdo/produção, fica para o
Juliano):** os dois achados de `vA-nc-01` acima, e se/quando marcar o ROADMAP
0.8.5 como resolvido (recomendação: só marcar depois de fechar a lacuna dos 4
capítulos, não com o mecanismo de filtro sozinho).

**Revisado:** a decisão de nome de 08/09/2026 (app = "Clube do Tênis de Mesa",
sem BH; circuito = "Circuito BH", sem número) contra o diff já feito em
`index.html`, `public/manifest.json`, `src/App.jsx`; contra o manual da marca;
contra `REGULAMENTOS_NOVOS_CIRCUITOS.md` / `REGULAMENTO_SISTEMA_B.md` (qual
regulamento é do BH e qual é genérico); contra o banco de produção (leitura:
`circuitos`, `configuracao`) e a bateria (154 asserções rodadas de novo, 0
falhas; build OK, confirmado nesta sessão, não só relatado).

**Achado principal (conteúdo, não rotina — fica para o Juliano decidir):** o
regulamento **v03-12 é o do BH especificamente** (com o torneio presencial,
"intacto" — `REGULAMENTO_SISTEMA_B.md` linha 12 e 68), não um "Sistema A
genérico". Novos circuitos Sistema A usam `vA-nc-01`, **sem** torneio. O rodapé
do app foi trocado de "Clube do Tênis de Mesa · Circuito BH · Regulamento
v03-12" para "Clube do Tênis de Mesa · Regulamento v03-12" — hoje inofensivo
(só existe o BH), mas o texto de `RegulamentoView` no `App.jsx` (torneio, Cap.
10) só está pronto para o BH; não há ramificação por circuito ainda
(`circuitos.regulamento_versao` existe na tabela mas o componente só lê
`sistema`). Ver relato completo na conversa; não decidido aqui.

**Corrigido (rotina, baixo risco — já aplicado):**
- `v03-11` → `v03-12` (regulamento vigente estava desatualizado em 4 arquivos:
  `.claude/agents/experiencia-atleta.md`, `.claude/agents/supervisor-atleta.md`
  e os gêmeos em `docs/agente-*.md`). Confirmado contra o banco
  (`circuitos.regulamento_versao = 'v03-12'` para o BH).
- `docs/ROADMAP.md`, Onda 4: separei "nome" (resolvido em 08/09, pendente só de
  publicar) de "domínio" (`clubedotenisdemesabh.com.br`, ainda com "bh" —
  decisão de negócio, segue pendente para a Onda 4, confirmado adequado assim).

**Pendente de decisão do Juliano (não é rotina):**
- Se o rodapé/aceite do regulamento devem voltar a nomear "Circuito BH" (dado
  que v03-12 é texto do BH, não do Sistema A em geral) — ou se a correção
  certa é a app-level branch por `regulamento_versao` antes de valer a pena
  generalizar o texto.
- A UPDATE em `circuitos.nome_exibicao`/`nome_circuito` e `configuracao.nome_circuito`
  para "Circuito BH" — redigida pela sessão, não aplicada (é o que troca de
  fato a tela de inscrição). Fora do meu mandato aplicar.
- `claude/` vs `docs/` como registro único (achado acima).

---

## 2026-09-07 — PONTO DE RETOMADA (parada do dia)
**Pendente de publicar (rodar `atualizar.sh`):** rótulos do modo organizador (front) + docs. O `atualizar.sh` agora testa o build antes de publicar (rede de segurança).
**Edge `admin-action` — fonte à frente do que está no ar:** tem a revisão de acesso do organizador (removidos EXCLUIR_ATLETA, ABRIR/CANCELAR próxima, DEFINIR_RODADAS da allowlist) + as ações de cobrança da plataforma (LER/DEFINIR_COBRANCA_PLATAFORMA). **Não deployado de propósito** — deploya junto com o 1º circuito vendido (inerte hoje, sem organizador em produção). Live segue na versão anterior.
**Já no ar e verificado hoje:** vazamento de preço fechado (login-atleta v6 + revoke anon), despachos v3/v4 (só ações do dia), cobranças/config inertes, remoção do circuito demo (BH byte-idêntico).

### Retomar por aqui (fatias mapeadas, footprint-zero, revisão dos Guardiões)
1. **Financeiro por circuito** — flag `org_ve_financeiro` (padrão OFF) + toggle do super-admin; torna condicionais os itens financeiros do organizador (config financeira, pagamentos) e esconde a aba "Pagam." quando OFF. Ref: `ORGANIZADOR_ACESSO_COMPARATIVO.md`.
2. **Desfazer processamento (C)** — desfazer o cálculo de uma rodada até a virada, recalculando; com harness provando reprodução exata do rating e BH byte-idêntico. Ref: mesmo doc.
3. **Pagamentos (Asaas) — backlog** — aguardando conta Sandbox + chave + revisão jurídica das minutas. Ref: `PLATAFORMA_BACKLOG.md`, `PLANO_PAGAMENTOS_FATIA5_INTEGRACAO.md`.

# curadoria-log — registro do Curador do Projeto

## 2026-09-06 — Consolidação da documentação (dedup raiz × docs/)
- **Problema:** ~20 `.md` estavam duplicados na raiz do repo E em `docs/` (a base canônica sincronizada com o projeto do Claude via GitHub). Risco de editar a cópia errada e divergir (aconteceu: `PLANO_INSCRICAO` mais novo na raiz; `CHANGELOG`/`GOVERNANCA`/`ROADMAP` mais novos em `docs/`).
- **Ação:** antes de remover, comparei cada par. Sincronizei o único que estava mais novo na raiz (`PLANO_INSCRICAO_POR_CIRCUITO.md` → `docs/`). Removi as 22 duplicatas da raiz (19 idênticas + CHANGELOG/GOVERNANCA/ROADMAP obsoletas na raiz) e o stub superado `INDICE_PROJETO.md`. Mantido só `README.md` na raiz (é o README do código Vite, não é doc de projeto).
- **Resultado:** raiz do repo sem docs de projeto soltos; `docs/` segue com os 42 `.md` canônicos + `docs/backups/`. Fonte única de verdade documental = `docs/` (→ projeto do Claude). Nada perdido.
- **Follow-up opcional:** algumas referências internas ainda citam caminhos antigos (`claude/INDICE.md`, `claude/curadoria-log.md`); alinhar aos nomes reais em `docs/` numa próxima passada. `LEIA-ME.md` diz "40 documentos" (hoje 42) — atualizar quando conveniente.

# Log de Curadoria

Registro do que o `curador-projeto` revisou, quando, e o que mudou em cada documento. Mais recente no topo. Antes de reescrever qualquer doc, consultar `claude/INDICE.md`.

## 2026-09-05 — Bootstrap da curadoria + convenção `claude/`
**Revisado:** estrutura do repositório (raiz, `src/`, `supabase/functions/`, `marca/`, `.claude/agents/`); versões de edge no ar; versões de regulamento e consentimento no `App.jsx`.

**Criado:**
- `claude/INDICE.md` — fonte canônica: hierarquia de fontes + inventário atual/superado. (Antes não existia; havia só `INDICE_PROJETO.md` na raiz.)
- `claude/curadoria-log.md` — este log.

**Alterado:**
- `INDICE_PROJETO.md` (raiz) → reduzido a **ponteiro** para `claude/INDICE.md` (evita dois índices competindo = drift).
- `.claude/agents/curador-projeto.md` → passou a apontar `claude/INDICE.md` (canônico) e `claude/curadoria-log.md`.

**Drift encontrado e sinalizado (não corrigido — precisa de decisão/OK):**
- Clutter no repositório: dezenas de `src/App.jsx HH.MM.SS`, `App.jsx 20.13.44` na raiz, `files.zip` órfão. Candidatos a remoção.
- RPC global `arquivar_partidas_temporada` virou código morto (substituído pelo escopado em admin-action v54) — dropar/restringir.
- Pendências jurídicas abertas (controlador, canal de direitos, política de privacidade, backfill de CPF) — registradas no índice.

**Verdade confirmada nesta data:** admin-action v54, athlete-action v17, login-atleta v5, circuito-dados v2; regulamento A=v03-12, B=vB-01; consentimento CPF=cpf-2026-08-v1; 8 duplas de agentes na governança.

## Antes de 2026-09-05 (curadoria retroativa, registrada agora)
- **Docs criados/atualizados nas sessões recentes** (detalhe no `CHANGELOG.md`): `GOVERNANCA_AGENTES.md` (vereditos da virada não-BH + check geral + registro dos guardiões novos), `ROADMAP_MULTICIRCUITO.md` (virada não-BH concluída + item Despachos do Dia), `CHANGELOG.md` (criado), `PLANO_VIRADA_NAOBH.md` (criado), `PLANO_DESPACHOS.md` (criado), 8 arquivos novos em `.claude/agents/` (Regulamento, Jurídico, Confiabilidade, Curador + supervisores).
- **Correção de drift já aplicada:** texto "Sistema B ainda não é operável" no formulário de novo circuito estava desatualizado → substituído (o motor B já funciona).
