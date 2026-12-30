# CHANGELOG — Clube do Tênis de Mesa

Histórico do que foi a produção. Mantido pelo agente `curador-projeto`. Mais recente no topo.
Formato: **data — o quê** (versão do edge/regulamento, notas).

---

### 2026-12-30 — Motor v70: as portas dos pontos do nada fechadas (ROADMAP 1.3ab, 2ª etapa)

**Motor só: `admin-action` v69 → v70**, do fonte `afc361d` (corpo baixado do ar e
comparado byte a byte: idêntico). **App não muda. Nenhuma migração.** `motor:conferir`:
9 funções, 0 divergências; `verify_jwt` false. De acordo do Juliano: "seguir", 30/12.
Backup do que estava no ar: `docs/backups/motor-no-ar-2026-12-28/ar-admin-action-v69.ts`.

- `VALIDATE_RESULT`: `approved:false` (o antigo Recusar) é recusado (400); `approved`
  só vale o literal `true`. Validar e Imputar recusam partida processada, com W.O. ou
  anulada (409), e gravam condicionalmente (`.eq calculado/rejeitado`, `.is wo_tipo null`).
- `RESPONDER_WO` reescrito (a 3ª porta dos pontos do nada): pedido lido por circuito e
  só pendente; partida do circuito; faltoso é um dos dois; beneficiário tirado da
  PARTIDA; recusa aprovar partida processada, W.O. duplo ou justificado de outro
  faltoso (decisão do Juliano, opção "b", 30/12); status gravado condicional e
  DEVOLVIDO a pendente se a partida não pega; reconta também o faltoso anterior.
- Bateria **18 seções / 2520 / 0**. Vereditos (8 duplas, cinco rodadas): Regulamento GO
  (sup. APROVADO em `afc361d`), Segurança GO em `afc361d` (sup. APROVADO em `e4d01a6`),
  Confiabilidade GO-c em `afc361d` (sup. APROVADO em `c19076c`), Admin (sup. APROVADO
  em `6303ce3`, ordem das guardas corrigida em `a7776ca`), Jurídico GO, Atleta GO-c,
  Visual GO (sups. APROVADO), Curador APROVADO.
- Risco declarado: `.select` após `update` e `.is` no `update` só exercitados no banco
  em memória — a 1ª validação/justificativa aprovada real é a confirmação.
- Volta atrás: `cp docs/backups/motor-no-ar-2026-12-28/ar-admin-action-v69.ts
  supabase/functions/admin-action/index.ts && npm run motor:publicar -- admin-action &&
  npm run motor:conferir`, depois `git checkout -- supabase/functions/admin-action/index.ts`.

### 2026-12-28 — O "❌ Rejeitar" placar sai da tela (ROADMAP 1.3ab, 1ª etapa)

**App só** (`ba21c22` + `56752b4` + `e852bd2` + `e8e5a62`). **Nenhuma Edge Function muda.**
**Nenhuma migração.** Pacote `index-NE7x9XWc.js` → **`index-CSNAHqIU.js`** (conferido com
`curl -sL`: 0× "❌ Rejeitar", 0× "Motivo de rejeição", textos novos presentes).

- **Decisão do Juliano, 28/12/2026:** o Rejeitar gravava `rejeitado: true` e a partida
  morria (atleta recusado ao reenviar, processamento a ignorava, nada a reabria). Os
  regulamentos (v03-13 e vB-01, Cap. 08): na divergência, **o administrador decide** —
  pelo **Imputar resultado**. Medido em 26/12: zero placares rejeitados no banco.
- **NO-GO do Guardião de Regulamento** sobre `ba21c22`: sem o Rejeitar, o "não vale" do
  Cap. 07 (placar fora do prazo, resultado falso) ficava sem botão e travava a rodada →
  o **🏳️ Registrar W.O.** passou a aparecer também no cartão "Aguardando Validação".
- **Aviso de fora do prazo, por sistema:** B (vB-01 :80) — com comprovação o resultado
  vale (Validar ou Imputar), sem comprovação "Os dois faltaram" 0 × 0; A (v03-13 :194) —
  a regra primeiro (após 24h não vale → "Justificado (anula)"), Validar só como exceção
  nomeada (REVISAR do Supervisor de Regulamento). ⚠️ **A tela assume "24h a partir do fim
  do prazo da rodada"** — o regulamento não diz de onde contam; pergunta ao Juliano no
  ROADMAP 1.3ab. Só afeta Sistema A (hoje só o BH, encerrado).
- Selo da imputada: "Placar definido pelo admin", cor de marca (era vermelho). Três textos
  "validar ou rejeitar" reescritos. Barra: "(validadas, W.O. ou anuladas)".
- Bateria **18 seções / 2361 / 0** (+16); 17 mutações do autor, todas vermelhas.
  Vereditos: Confiabilidade GO, Regulamento GO (após NO-GO e GO-com-condições),
  Experiência Admin GO-com-condições (atendidas); os três supervisores APROVADO em `e8e5a62`.
- **Smoke ao vivo (28/12):** bh2, Início e Pendências sem erro de console; nenhuma partida
  com os dois placares enviados hoje, então o cartão novo só se vê quando o primeiro par
  enviar. PIN cancelado, nada escrito.
- **⚠️ 2ª ETAPA PENDENTE — o fonte do motor NÃO mudou ainda, mas o ar aceita o que a tela
  não manda mais:** o `VALIDATE_RESULT` ainda aceita `approved:false` (uma aba velha
  ainda rejeita até recarregar). A 2ª etapa recusa isso **e** ganha a guarda de
  contabilidade (validar/imputar de novo partida processada **dobra pontos** — medido
  executando o motor). Ver ROADMAP 1.3ab.
- **Volta atrás:** `git revert --no-edit e8e5a62 e852bd2 56752b4 ba21c22 && git push origin main`.

---

### 2026-12-26 — As barras da rodada param de mentir (ROADMAP 1.3aa)

**App só** (`6dbec34` + `fca4457`; docs `6ae626d`, `de2582c`, `93a6e57`). **Nenhuma
Edge Function muda.** **Nenhuma migração.** Pacote `index-dL-lU6G5.js` →
**`index-NE7x9XWc.js`** (conferido com `curl -sL`, rótulo novo presente no pacote).

- **"N de M partidas resolvidas"** passa a contar a **anulada** — decisão do Juliano em
  26/12/2026. Antes, rodada do Sistema A com W.O. justificado travava abaixo de 100%.
  Rótulo: "(validadas, W.O. ou anuladas/rejeitadas)" — "rejeitadas" é a palavra do botão
  que o organizador conhece (Experiência Admin).
- **"🔥 em risco"** deixa de contar partida validada ou anulada — o vermelho eterno que
  existia desde `c0b2020` (03/08/2026).
- As duas contas moram em `saudeDasPartidas(ps, urgente)`, pura, executada pela bateria
  com o "hoje" injetado. Bateria **18 seções / 2338 asserções / 0 falhas**; mutações
  6 (autor) + 3 (Guardião de Regulamento) + 4 (Supervisor de Regulamento) + 1 (Supervisor
  de Confiabilidade), todas vermelhas.
- Vereditos: Confiabilidade GO, Regulamento GO, Experiência Admin GO-com-condições (rótulo,
  atendida) — os três supervisores APROVADO, sobre `fca4457`.
- **Smoke ao vivo (26/12):** Início do BH — Rodadas 5 e 6 "6 de 6", rótulo novo; Início do
  bh2 — Rodadas 3 e 4 "5 de 5", e o cartão "🧮 Rodada 4 validada, mas ainda não
  processada" aparece logo abaixo (o que atenua o item C). Console sem erro nos dois.
  O pedido de PIN do Início foi cancelado, nada escrito.
- **Fica aberto (ROADMAP 1.3ab):** o "❌ Rejeitar" placar é terminal, sem confirmação, e os
  regulamentos não preveem isso — **zero casos no banco** hoje; decisão do Juliano pendente.
- **Volta atrás:** `git revert --no-edit fca4457 6dbec34 && git push origin main`.

---

### 2026-12-25 (b) — A regra "partida em aberto" passa a existir uma vez só

**App só** (`9c987fb` + `01438d7`). **Nenhuma Edge Function muda.** **Nenhuma migração.**
**Nenhuma tela muda** — mudança inerte, provada.
Pacote: `index-TohX92k_.js` → **`index-dL-lU6G5.js`** (medido com `curl -sL`).

**O que era:** a regra `!m.validated && !m.rejeitado && !temWo(m)` estava copiada à
mão em **16** lugares do `App.jsx` — 13 na forma direta e **3 disfarçadas** (o
lembrete de prazo, com a regra partida em duas linhas; o portão de gerar a rodada
nova, `allCurrentValidated`, e a Tabela pública, `todasResolvidas`, na forma
negada). A onda do W.O. (15/11 a 21/11) precisou achar todas, e três varreduras
seguidas deixaram uma para trás. Agora todas chamam `partidaEmAberto(m)` /
`!partidaEmAberto(m)` (nasceu como `pendenteNaEtapa` na subida anterior).
⚠️ **A primeira versão (`9c987fb`) afirmava no comentário ser "a ÚNICA cópia" e não
era**: eu tinha buscado só a forma direta. O Guardião de Regulamento achou as 3
disfarçadas; `01438d7` as trocou e corrigiu o comentário.

**Prova de que nada mudou:** as 13 expressões diretas, extraídas do fonte antes e
depois, em **14.742** combinações de estado → **0 divergências** (o mesmo
verificador acusa 2.368 contra uma cópia sabotada); as 3 disfarçadas, **4.095**
casos → **0** (588 contra sabotada). Os scripts ficaram no scratchpad da sessão.
**Bateria:** 18 seções, **2315 asserções, 0 falhas**; build OK. Travas novas: a
forma direta aparece **1×** no app (na função) e a negada **0×**; 18 pontos de
chamada. **Mutação:** 12 sabotagens (8 minhas, 4 do Supervisor de Regulamento),
12 vermelhas — inclusive cópias à mão **corretas**, direta e negada.
**Vereditos:** `guardiao-confiabilidade` GO → `supervisor-confiabilidade`
**APROVADO** (em `9c987fb` e de novo em `01438d7`); `guardiao-regulamento`
GO-com-condições (as 3 cópias) → atendidas → GO → `supervisor-regulamento`
**APROVADO**. O guardião afirmou que o portão da rodada nova não tinha asserção —
tinha (N1), e ela ficou vermelha quando o texto mudou: medição desmentindo leitura.
**Smoke:** pacote trocado; app carrega (admin, BH), aba Etapa com o aviso, console
**0 erros**.
**Rollback:** `git revert --no-edit 01438d7 9c987fb && git push origin main`.

**Defeitos ANTIGOS achados nesta revisão, para a próxima onda (mudam tela):**
1. **`emRisco`** (`saudeDaRodada`, ~`App.jsx:10155`, desde `c0b2020`, 03/08/2026):
   exclui só o W.O.; partida **validada ou anulada** com prazo vencido conta como
   "🔥 em risco" **para sempre**, contradizendo o `partidasEmRisco` do mesmo painel.
   O comentário da `partidaEmAberto` hoje o chama de "outra pergunta" — corrigir
   junto. Asserções exigidas: validada vencida → 0, anulada vencida → 0, em aberto
   vencida → 1, com "hoje" fixo; mutação voltando ao `if (temWo(m))`.
2. **`pctValidado`** (~`:10106`): conta só `validated` — nunca 100% com W.O.
3. **`val`** da barra do `saudeDaRodada` (~`:10151`): não conta a anulada —
   trava abaixo de 100% com W.O. justificado no Sistema A. **Decisão do Juliano
   pendente:** a anulada sai do total ou conta como resolvida? As duas barras têm
   de dar a mesma resposta.
4. Lacuna: ninguém comparou o portão do front (`naoResolvidos`/`allCurrentValidated`)
   com a guarda do motor no `PROCESSAR_RODADA`/`AVANCAR_RODADA`.
**Observação, sem relação com esta subida:** abrir o Início do admin pede PIN logo
de cara — o cartão "Despachos do dia" se carrega sozinho (`App.jsx:9795`) por um
caminho que o app trata como escrita. Existe desde 05/09/2026.

---

### 2026-12-25 — A aba Etapa vazia passa a dizer que está vazia

**App só** (`3ccb8af` + `5a87b69`). **Nenhuma Edge Function muda.** **Nenhuma migração.**
Pacote: `index-D3HyBnsY.js` → **`index-TohX92k_.js`** (medido com `curl -sL`).

**O sintoma**, horas depois de subir o `100121a`: *"a aba etapa ficou sem nenhuma
informação"*. **Medido no banco:** bh2 com 20 partidas e **0 pendentes** pela regra
nova (eram 3 pela antiga — todas W.O. já decididos); bh com 34 e 0. Com o W.O. fora
da lista, nenhuma seção renderizava, e a `AdminEtapa` **não tinha texto para lista
vazia**: tela em branco, indistinguível de "não carregou". Nenhum dado afetado.

**O conserto:** a regra da lista subiu para `pendenteNaEtapa(m)`, lida pela lista
**e** pelo teste de vazio (derivar, não enumerar). Sem pendente, a aba diz *"Nenhuma
partida a jogar ou a validar…"*, quantas partidas aguardam processamento (pela
`faltaCalcular`, a mesma do Início) e aponta a aba Hist. Texto revisado pelo agente
de Experiência do Admin (o botão de processar só *aparece quando a rodada estiver
pronta*; o menu diz "Hist.", não "Histórico").

**Bateria:** 18 seções, **2312 asserções, 0 falhas** (+16); build OK. Uma asserção
antiga prendia a regra **escrita por extenso** e ficou vermelha com o conserto certo —
trocada pelo ponto de chamada; a exclusão do W.O. passou a ser **executada** nos 4
tipos. **Mutação:** 3 sabotagens, 3 vermelhas (5, 1 e 2 falhas).
**Vereditos:** `guardiao-confiabilidade` GO (3ccb8af, reconfirmado em 5a87b69) →
`supervisor-confiabilidade` **APROVADO**; `experiencia-admin` GO-com-condições → 3
ajustes de texto → GO em 5a87b69 → `supervisor-admin` **APROVADO**.
**Smoke:** pacote trocado; aba Etapa do **BH** mostra o aviso, console **0 erros**.
A do **bh2** (onde deve aparecer "5 partidas … aguardam processamento") **não foi
vista ao vivo** — fica para o Juliano.
**Dívida registrada:** a regra "pendente" segue enumerada à mão em outros 7 pontos
(lembrete coletivo, Pend., painel, visão por rodada, `waiting`/`incomplete`) — todos
corretos hoje. E se todas as partidas lançadas forem rejeitadas, "todas já têm
resultado" fica impreciso (raro).
**Rollback:** `git revert --no-edit 5a87b69 3ccb8af && git push origin main`.

---

### 2026-11-21 (b) — O jogo decidido por W.O. para de parecer jogo a disputar

> ⚠️ **PUBLICADO SÓ EM 25/12/2026**, commit `100121a` — **34 dias depois** da
> revisão abaixo. A árvore revisada ficou parada sem commit desde 21/11 07:12, e foi
> preciso uma **queixa de atleta real** (bh2, Rodada 3: Bellini x Renatão, W.O.
> justificado; Pedro Rocha x João Luiz, W.O. duplo — os dois **gravados e
> processados no banco desde 15/12**, pontos conferidos nos 11 atletas) para ela
> subir. O conserto estava pronto; a tela mentia por falta de `push`, não de código.
> **Lição: GO sem commit não é subida.**
> - App: `src/App.jsx` sha256 `6a0c85b1a8fdbc39…` = o mesmo do GO de 21/11.
> - Pacote: `index-FFMIzYlF.js` → **`index-D3HyBnsY.js`** (medido com `curl -sL`),
>   e a regra nova está nele: `temWo(m)||rejeitado ? "W.O." : "Em aberto"`.
> - Bateria: 18 seções, **2296 asserções, 0 falhas**; build OK. Mutação da etiqueta
>   da Tabela → vermelha (2 falhas), restaurada.
> - Reconferência no SHA congelado: `guardiao-confiabilidade` **GO** (condição:
>   smoke pós-push) → `supervisor-confiabilidade` **APROVADO**.
> - Smoke: pacote trocado; app carrega (sessão admin, BH) com **0 erros** no
>   console. A **aba Tabela do bh2 NÃO foi vista ao vivo** — é tela de atleta e
>   exige PIN; fica para o Juliano conferir.
> - Motor: nenhuma função muda.

**App só** (`src/App.jsx`). **Nenhuma Edge Function muda** — o diff não toca
`supabase/`. **Nenhuma migração.**
Versões no ar, **medidas com `npm run motor:listar` em 21/11/2026**, não citadas de
memória: `admin-action` **v69** · `athlete-action` v24 · `login-atleta` v13 ·
`backup-clube-tenis-mesa` v7 · `circuito-dados` v5 · `anonimizar-atleta` v3 ·
`comprovante-url` v3. *(Medir em vez de citar foi exigência do Supervisor de
Regulamento: o `CLAUDE.md` registra como armadilha ATIVA um descompasso de versão,
e é este arquivo que um futuro reverso vai ler para saber o que está no ar — citar
de memória aqui é a mesma família do "zero ocorrências" acima.)*

⛔ **ESTA ONDA EXISTE PORQUE A DE ALGUMAS HORAS ANTES NÃO BASTOU, e o erro de
método é a lição.** A onda (a) varreu **catorze** pontos da pergunta *"esta
partida está ATRASADA / PENDENTE?"*, subiu, e eu tratei o assunto como fechado.
No mesmo dia o Juliano olhou a tela e disse: *"deu certo, saiu a mensagem, mas o
jogo ainda aparece na tela como se fosse um jogo que ainda devesse acontecer, mas
o fábio ganhou de 3 x 0 pela regra do w.o. e deveria sair da tela de jogos que
estão por acontecer"*. Ele estava certo.
Havia uma **SEGUNDA pergunta**, feita em **outros** lugares, com exatamente a
mesma metade faltando: *"esta partida tem RESULTADO?"* — escrita `m.validated`
sozinho, e no Sistema B o W.O. **nunca** grava `validado`.
⚠️ **A regra que sai daqui: consertar catorze pontos de UMA pergunta não conserta
a OUTRA pergunta. O que fecha é varrer a FORMA (`m.validated` sozinho), não a
lista de telas** — e foi assim que os cinco pontos abaixo apareceram, não olhando
tela por tela.

**Os CINCO lugares**, medidos na produção com a partida `m_1793527652296_rp78`
(Fabio × Molina, `bh2`, `validado=false` · `rejeitado=false` · `calculado=true` ·
`wo_tipo=culposo` · placares **nulos**):
1. **`AdminEtapa`** — o título da seção é uma **promessa de prazo**, "Rodada 1 —
   Partida: até 15/11", e o jogo decidido estava dentro. **Era esta a tela dele.**
2. **`MatchCard`** — imprimia **"vs"** no meio do cartão, o símbolo de jogo por
   acontecer, logo abaixo de uma etiqueta que dizia "🏳️ W.O.". A etiqueta certa e
   o corpo do cartão contando a história contrária.
3. **`TabelaView`** — etiqueta **"Em aberto"**, em **terracota**, que é a cor de
   jogo ativo. E o cabeçalho da rodada, a dois centímetros, já dizia "Realizada".
4. **`AthleteGames`** — a partida não aparecia **nem** em aberto **nem** em
   disputados: desaparecia. O Fabio ganhou 2 pontos, a POSIÇÃO dele subiu no
   cabeçalho da mesma tela, e o jogo que explica a subida não existia em lugar
   nenhum. Some o jogo, fica o efeito do jogo.
5. **`AdminHistorico`** — ausente da lista **e dos três contadores do topo**. E o
   pior dos cinco: `p1venceu` era `m.score1 > m.score2`, com os dois placares
   **nulos** a conta dá **falso**, o ramo do p2 usava a **negação** dela, e a tela
   **coroava o atleta que FALTOU**. Saía certo na aritmética do ranking e errado
   na tela.
Mais o **contador da aba "Pend."**, que era o `:7441` deixado no ROADMAP 1.3s.

**O que mudou:** quatro regras no topo do arquivo, derivadas e não enumeradas —
`temResultado(m)`, `vencedorPorWo(m)`, `seloDoAtleta(m, atletaId)` e a conta
`decididoPorPlacar` do cartão. A tela passou a dizer **"W.O."**, **"sem sets"** e
**"🏆 Venceu por W.O. — Fabio"**.

## O "3 × 0" — a recusa, e por que ela é de REGULAMENTO e não de tela

O Juliano pediu 3 × 0. **Nenhum regulamento deste app manda registrar placar num
W.O.** — o vB-01 Cap. 07 dá **pontos**: injustificado 0/2, justificado 1/2, ambos
0/0.
⛔ **E UM FATO FALSO ENTROU NESTE ARQUIVO; O SUPERVISOR DE REGULAMENTO O TIROU —
regra 6.** O parecer do guardião afirmava *"zero ocorrências de 3×0 nos quatro
regulamentos"* e eu **repeti sem reabrir os arquivos**. **Há DUAS:**
`REGULAMENTO_TENIS_DE_MESA_v03-12.md:167` e `v03-13.md:216` — *"Placar em sets —
ex: 3×1 ou 3×0 (não é necessário informar os pontos de cada set)"* —, no **Cap. 08,
"Registro do Placar"**. *(E o mais incômodo: eu havia medido essas duas linhas
CERTO no começo do dia, ao investigar a queixa, e deixei um parecer sobrescrever a
minha própria medição.)*
**A conclusão sobrevive e fica MELHOR:** a única vez que o corpus diz "3×0" é como
exemplo do placar que o atleta **registra de uma partida JOGADA** — que é
precisamente registro de **súmula** — e **nunca** no Cap. 07, que é o do W.O. É
isto que se diz ao Juliano, não "zero ocorrências": a casa tem regra contra afirmar
fato de regulamento sem abrir o documento, e o próximo que rodar o `grep` acha
duas.
⚠️ **E o Guardião de Regulamento FORTALECEU o argumento corrigindo um elo meu.**
Eu disse que `saldoSetsB` pula partida sem placar. Pula — mas a guarda que
**morde** é a **primeira**, `!m.validado` (`admin-action:578-580`), e no Sistema B
o W.O. nunca grava `validado`. Logo gravar 3×0 em `placar1/placar2` **não mudaria
nem o desempate**: para o 3×0 valer seria preciso gravar `validado: true`
também — e aí a partida entraria no **5º critério do Cap. 09** de um regulamento
que **11 atletas aceitaram** ⇒ **vB-02** com aviso prévio e re-aceite (regra 7).
*(Número medido em 21/11/2026 — `select versao_regulamento, count(*) from
circuito_atletas group by 1` → `bh2`/`vB-01` = **11**. Esta linha chegou a dizer
"3 deles no vB-01", que é a contagem de **12/10/2026** e a que o `CLAUDE.md` ainda
registra: o portão da regra 7 segura hoje **onze** recibos, não três.)*
**A formulação, com a ressalva que o Supervisor de Regulamento exigiu:** o
**regulamento DESTE circuito não prevê placar em W.O.**; o 3 × 0 que o Juliano tem
em mente é de **súmula de torneio**, e este app não emite súmula. ⚠️ A parte "e é
assim na CBTM" é **conhecimento de domínio do guardião, não medido por ninguém
aqui** — então vai ao Juliano como ressalva, para ele confirmar a prática, que é
dele. Afirmar prática de federação como se fosse medição seria o mesmo erro do
"zero ocorrências", uma casa adiante.
**O `vB-01` não foi tocado, e esta onda não precisa de vB-02.** O Supervisor
conferiu a **armadilha do gerador**: o corpo do `RegulamentoView` é
**byte-idêntico** ao do `HEAD` (hash `fd854dd80a0c0bd7` nos dois), nenhum
`REGULAMENTO_*.md` tocado, nenhuma linha de `VERSOES_*` no diff.

## ⛔ O VENCEDOR FANTASMA DA RODADA ANULADA — e ele REFUTOU uma premissa minha

Mandei a onda para revisão afirmando que os consertos eram **inertes no Sistema
A**. **Não eram**, e o Guardião de Regulamento provou rodando o motor.
A cadeia: no Sistema A o W.O. **justificado ANULA** a rodada (v03-13 Cap. 07,
"Rodada anulada. Nenhum perde pontos"). O motor **acerta** — `PROCESSAR_RODADA`
devolve `processadas: 0` e os dois ficam em rating 500 / saldo 0. Mas o ramo
`justificado` do `APLICAR_WO` (`admin-action:2490`) grava `rejeitado`,
`motivo_rejeicao` e `wo_tipo` e **não limpa o `wo_beneficiario_id`** — então na
correção **culposo → justificado** (fluxo suportado, 200 no motor) o beneficiário
**sobra na linha**. Ele executou as funções do fonte sobre a linha exata que o
motor deixou: `vencedorPorWo = fabio`, `seloDoAtleta` V/D, histórico coroando,
cartão com "🏆 Venceu por W.O.". **TRÊS telas anunciando vencedor numa rodada que
o regulamento anulou — as três novas desta onda.**
**Não estava vivo, e ele mediu em vez de supor:** na produção o `bh` tem **ZERO**
partidas com `wo_tipo` (as 7 anulações antigas são `rejeitado=true` com
`wo_tipo=null`, de antes de o campo ser gravado), e o `bh2` é Sistema B, onde o
justificado não rejeita e o beneficiário é legítimo. **O defeito morava a um
circuito Sistema A de distância.**
**Conserto:** `if (!temWo(m) || m.rejeitado) return null;`
⚠️ **E a prova de que a asserção faltava: com o remédio aplicado a bateria
continuou VERDE em 2288/0.** Verde antes e depois do conserto é **ausência de
teste**, não teste. A regra nasceu com três asserções **executadas**, e uma delas
existe só para a cláusula nova **não engolir o caso vivo do bh2** — condição que
conserta o inalcançável e abre o alcançável seria pior que o defeito.

## E o W.O. passou a ter PRECEDÊNCIA sobre placar sobrante

O Supervisor de Confiabilidade mediu que o estado `validado` **e** `wo_tipo` é
**alcançável** — o `APLICAR_WO` só trava em `calculado` (`admin-action:2340`), não
confere nem limpa o `validado`. Nesse estado o `MatchCard` imprimia "✓ Validado" e
"🏆 Vencedor" **pelo placar** e **escondia** o W.O., podendo apontar pessoa
**diferente** da que o motor premia. Ele propôs o conserto barato (esconder a
linha do W.O.); fiz o contrário e o certo — o cartão dá precedência ao W.O., como
`seloDoAtleta` e o histórico já faziam. **O cartão era a única tela em desacordo
com o motor.**
O Guardião de Regulamento então **mediu a precedência nos dois sistemas** com o
motor de verdade: placar validado 1×3 para o Molina + `APLICAR_WO culposo` a favor
do Fabio → Sistema B paga **Fabio 2 pontos / V**, Molina 0 / D / +1 culposo;
Sistema A move **rating 500→508 e 500→485**. Quem perdeu na mesa recebe. A razão
estrutural é o `.is("wo_tipo", null)` do `pendentes` (`admin-action:1378`).

**Bateria: 2296 asserções em 18 seções, 0 falhas, saída 0** (eram 2239 na onda a).
Build saída 0. **Mutação: 33 sabotagens, as 33 vermelhas.**
*(Esta linha chegou a dizer 2291/30 — os números da penúltima árvore — enquanto a
MESMA entrada, abaixo, descrevia o conserto que acrescentou as 3 asserções e as 2
mutações que faltavam. Documento que se contradiz sozinho, e é a linha que vira o
campo "BATERIA" do resumo. Pego pelo Supervisor de Regulamento em 21/11/2026, que
somou as seções em vez de ler esta frase.)*

⚠️ **SEIS FAMÍLIAS DE ASSERÇÃO QUE NÃO PROTEGIA, nesta onda só — e TRÊS delas
eram asserções que ANUNCIAVAM cobertura que não davam, o tipo pior que asserção
faltando.** Nenhuma foi achada por mim: todas por guardião ou supervisor, sabotando.
1. **A asserção prende a linha que CALCULA, não a que CONSOME** (ROADMAP 1.3s, de
   novo). O Guardião de Confiabilidade trocou `===` por `!==` dentro do cálculo do
   selo e a bateria ficou **verde** — com **quem GANHOU por W.O. vendo "D"** em
   "Já disputados", numa tela que o atleta consulta. E `porWo && !idVencedorWo`
   virado para `false` devolvia V/D ao duplo culposo. **Conserto: a decisão saiu
   do componente para a `seloDoAtleta`, pura, e a bateria a EXECUTA** — não mais
   uma asserção de texto.
2. ⛔ **DUAS ASSERÇÕES MINHAS ANUNCIAVAM PROTEÇÃO QUE NÃO DAVAM**, as duas no
   bloco do 3×0, e o Guardião de Regulamento isolou os predicados e mediu:
   `ok(typeof vencedorPorWo(...) !== "object" || ... === null)` era **vácua** para
   o que prometia, porque `typeof "3 × 0"` é `"string"` e um placar como texto
   **passava**; e a regex negativa pegava o literal `return "3 × 0"` mas passava
   **cega** em `return placarDoWo(m)`. **Apaguei as duas** em vez de maquiar, com
   o motivo escrito no lugar: **asserção que mente sobre a própria cobertura é
   pior que asserção que falta, porque a próxima pessoa a LÊ para decidir se
   precisa olhar.** A proteção real do 3×0 mora nos dois pontos de **consumo**, e
   lá ela é vermelha.
3. **Janela por contagem de caracteres** — duas asserções minhas usaram 2600 e
   3400 caracteres e os alvos estavam a 3079 e 4057: **vermelhas com o código
   certo**. Trocadas por janela delimitada pela **próxima declaração de topo**, que
   é a regra do CLAUDE.md desde 27/09/2026. ⚠️ **E eu reescrevi o anti-padrão DUAS
   LINHAS ABAIXO de onde ele está descrito como anti-padrão:** a asserção nova da
   `TabelaView` nasceu com `janela(…, 2600)`, e o Guardião de Regulamento mediu a
   folga — alvo a 2370 de uma janela de 2600, **182 caracteres**, ~3 linhas de JSX.
   Trocada por `corpoDaFuncao`, ancorado na **assinatura da função**, que não se
   move. **Efeito colateral bom:** as duas falhas incidentais de "âncora não
   localizada" sumiram e sobrou o sinal real — *asserção que acende por um motivo
   só é asserção que você entende quando acende*. É também por isso que o número
   da T1 nesta entrada caiu de 3 para **1**: eu havia escrito o número de ANTES da
   troca, **no mesmo pass em que registrava esse modo de falha**.
4. **O esmaecer do perdedor** (`perdeuWo = () => false`) e a **coerção `|| null`**
   nasceram verdes e foram **cobertas**, não registradas como sobra. No `|| null`
   o **fixture mascarava**: o cenário do duplo passa `null` explícito, então o `||`
   nunca era exercitado.
5. **Sobras COSMÉTICAS aceitas, com data** (ROADMAP 1.3x): borda do cartão e a
   troca "Decidido em"/"Validado em". Mas **cor e fundo da etiqueta da Tabela
   foram FECHADOS**, porque **cor é mensagem**: texto dizendo "W.O." com fundo
   terracota ainda mente, e a cor é o que o Juliano viu.
6. ⛔ **E A ÚLTIMA: UMA MENSAGEM MINHA PROMETIA COBRIR O RAMO E NÃO O COBRIA.** A
   asserção da etiqueta da Tabela terminava em *"o ramo dela é o `!done`"*. O
   Supervisor de Regulamento sabotou o **ramo** (`{!done && (` → `{done && (`) e a
   bateria ficou **VERDE**: a etiqueta passaria a aparecer só na partida decidida
   por placar, **o jogo de W.O. ficaria MUDO**, e "Em aberto" nunca mais
   apareceria. As duas asserções mediam **presença** de texto, e presença não é
   **posição** — e a forma antiga, com janela por caracteres, também não media o
   ramo: **a cobertura nunca existiu**, a troca não a perdeu. **Fechei o furo** com
   uma asserção do literal `{!done && (`, único no arquivo, em vez de rebaixar a
   frase ao que ela media — que é o que esta mesma entrada exige de si duas seções
   acima, quando apaguei as asserções vácuas do 3×0.

## ⛔ E A ÚLTIMA INSTÂNCIA DA FORMA ESCAPOU DE TRÊS VARREDURAS

Achada pelo **Supervisor de Regulamento**, na `TabelaView` — **a tela que o Juliano
olhou**: `const done = m.validated;`, a forma que esta onda existe para varrer,
**duas linhas acima** do `idVencedorWo` que esta onda acrescentou. Passou por mim,
pelo Guardião de Confiabilidade e pelo Guardião de Regulamento.
Medido no estado `validado` + W.O.: placar 1×3 para o Molina e W.O. culposo a favor
do Fabio → **o motor paga o Fabio** (saldo 2, V 1) e **a tabela mostrava o Molina**
como vencedor, com o placar 1–3 e **sem a etiqueta "W.O."**. O `perdeuWo` criado
nesta mesma onda era **inalcançável** ali, porque o `done` curto-circuita o ternário
de cor. **E nada cobria:** ele aplicou o remédio e a bateria ficou verde, 0 falhas.
⚠️ **A ironia é a lição de método:** eu blindei o `MatchCard` para um estado que o
**chamador dele já exclui**, e deixei em aberto a instância **alcançável** — na tela
que o **visitante** vê, porque ela renderiza **todas** as partidas da rodada.
Blindar o inalcançável e deixar o alcançável é o que acontece quando se varre por
**tela** e não por **forma**. Nesta onda, de novo.

**Vereditos:** `guardiao-confiabilidade` **GO-com-condições** (duas sabotagens
verdes no cálculo do selo) → atendidas → `supervisor-confiabilidade` **APROVADO**,
que ainda fechou a medição que o guardião **não conseguiu completar e registrou
honestamente como não feita** (ficou vermelha), refutou a afirmação do guardião de
que o `MatchCard` "nunca vê" o estado misto (ele não vê **por causa do chamador**,
não por natureza) e achou dois últimos lugares (ROADMAP 1.3w).
`guardiao-regulamento` **GO-com-condições** (o vencedor fantasma, bloqueante) →
as cinco fechadas → **GO sobre `src/App.jsx` = `6a0c85b1a8fdbc39`, que é a árvore
que SOBE.**
⚠️ **E isto só está certo porque o Supervisor de Regulamento me pegou atribuindo
o GO à árvore errada.** A árvore andou **cinco** vezes durante esta revisão
(`61f4694…` → `481d5a1…` → `92e0833…` → `9ea37ed…` → `6a0c85b…`), e eu havia
escrito aqui que o GO era "sobre a quarta". Quem lesse concluiria que o guardião
revisou o código publicado, e não havia revisado. Havia duas saídas — escrever uma
nota explicando a diferença, ou mandar a quinta árvore de volta para ele. **Mandei
de volta**, que é o que o `CLAUDE.md` determina (*"se a árvore andar durante a
revisão, avise o guardião com o SHA novo em vez de deixá-lo descobrir"*), e ele
**manteve o GO medindo a quinta**: refez as quatro mutações da `TabelaView` e
executou as linhas dela sobre **sete** estados de W.O.
`supervisor-regulamento`: **REVISAR** duas vezes — a 1ª pela instância da
`TabelaView` (mais dois ajustes de fato), a 2ª **sem uma linha de código**: três
defeitos de DOCUMENTO neste arquivo, todos meus (ver abaixo) — → corrigidos.

⛔ **E A OBSERVAÇÃO DE MÉRITO QUE O DELTA REVELOU, do guardião: na rodada anulada
são as DUAS cláusulas que trabalham juntas.** O `|| m.rejeitado` do
`vencedorPorWo` é o que faz o `perdeuWo` devolver falso para os dois; o
`&& !temWo(m)` do `done` é o que impede o **placar sobrando** de coroar o faltoso
pelo `aWin`. Tirar qualquer uma reabre **metade** do defeito, e cada uma tem
mutação vermelha própria (R1: **2** falhas; T1: **1** falha). Na quarta árvore o vencedor
por W.O. estava fechado e o placar sobrando **ainda decidia a cor** na tabela
pública.

⚠️ **A MELHOR SABOTAGEM DA ONDA é a T3 do supervisor, e ela é o conserto que LÊ
COMO RAZOÁVEL:** `const done = m.validated || temWo(m);`. Efeito calculado pelo
guardião no caso vivo: `done` vira verdadeiro → a tabela imprime o placar, que é
`null × null` → `aWin = null > null = false` → **o Fabio, que VENCEU, esmaece e o
Molina, que FALTOU, é destacado** — e como a etiqueta mora no ramo `!done`, a
palavra "W.O." **desaparece da tela**. É o defeito de 20/11 de volta, invertido e
mudo. **Vermelha.** Ter mutação para o conserto plausível é o que separa "a linha
está lá" de "a regra está protegida".

**OS TRÊS DEFEITOS DE DOCUMENTO desta entrada, registrados porque o documento é o
que sobrevive:**
1. **o número da bateria envelheceu DENTRO da própria entrada** (dizia 2291/30
   enquanto o texto abaixo descrevia o conserto que acrescentou o que faltava) — e
   é a linha que vira o campo "BATERIA" do resumo ao Juliano;
2. **as versões das Edge Functions estavam citadas de memória** — agora medidas
   com `npm run motor:listar`, com data. O `CLAUDE.md` registra descompasso de
   versão como armadilha ATIVA, e é este arquivo que um futuro reverso lê;
3. **o GO atribuído à árvore errada** (acima).
Mais uma sobra no ROADMAP: o 1.3y apontava para uma **pasta de sessão** como
"prova reproduzível" — ponteiro que morre e leva a prova. Agora a sonda está
**descrita** no item.

**ACHADO DE INSTRUMENTO, encaminhado (ROADMAP 1.3y):** o banco em memória
(`testes/banco-falso.mjs:496`) aplica DEFAULT **também no ramo de UPDATE** do
upsert, onde o Postgres **não toca** coluna ausente — e re-estampa `inscrito_em`,
matando a elegibilidade de **bye da rodada par** (contabilidade 25 onde o Cap. 05
manda 26). **O motor está certo; o instrumento, não.** Hoje nada passa verde por
engano porque não há asserção de bye nesse ponto — mas qualquer asserção escrita
ali mediria o cenário errado, e o alcance inclui `order("inscrito_em")`, a fila do
teto de 20. É a família do harness antigo de `harnesses/`.

**Caminho até o mês 2 do `bh2`: ABERTO**, reprovado na árvore final pelo Guardião
de Regulamento com 9 atletas (ímpar, com bye e com W.O.): `AVANCAR_RODADA` →
`{rodadas:[3,4], partidas:8}`. Esta onda não toca `todasResolvidas` nem
`allCurrentValidated`, e o `AvancarParButton` vive **fora** do `map` que o filtro
novo da `AdminEtapa` restringe — então o botão não pode ser escondido por ele.

---

### 2026-11-21 — A tela para de cobrar placar de jogo já decidido

*Construída em 20/11; o de acordo do Juliano veio em 21/11 ("pode"), e é esta
a data em que o pacote foi ao ar.*

**App só** (`src/App.jsx`). Nenhuma Edge Function muda: `admin-action` segue
**v69**, `login-atleta` v13, `athlete-action` v24. **Nenhuma migração.**

**O gatilho foi o Juliano, olhando a tela:** *"na rodada 1 fala que o jogo do
fábio e molina está como Vencida há 5 dias"*. A partida estava **decidida por
W.O.** e a rodada **já processada** — e o cartão cobrava um placar que nunca
existiria.

**A causa, e é de FORMA DA PERGUNTA:** o app perguntava *"foi validada?"* e
*"foi rejeitada?"*. Um W.O. não é nem uma coisa nem outra, então caía no ramo do
prazo. Eram **catorze** pontos com a pergunta pela metade, e a lista de tipos de
W.O. vivia em **duas cópias** (`ehWo` e `ehWoCal`) vigiadas por uma asserção de
igualdade — duas cópias que precisam de guarda para não divergir são uma cópia a
mais.

**O que mudou:** uma função de topo, `function temWo(m)`, mais `rotuloWo(m)` para
o rótulo que entra onde o prazo entrava. Catorze pontos passaram a consultá-la:
o cartão da rodada, a faixa de urgência e o rótulo de prazo do atleta, a lista
"em aberto" dele, o lembrete individual de prazo, a mensagem coletiva de abertura,
o contador "Partidas em aberto", "em risco", "quem não enviou placar" (duas
listas), a barra de progresso e seu rótulo, o lembrete de calendário, a fila de
validação, "Resultado Incompleto", a Tabela pública e o portão do par mensal.

⛔ **E o achado que valia a onda inteira: a temporada do `bh2` estava TRANCADA.**
Medido pelo Guardião de Regulamento. O `todasResolvidas` — único portão do botão
de gerar o par mensal seguinte — exigia `(validated && calculado) || rejeitado`.
No Sistema B o motor fecha um W.O. com `calculado: true` e **nunca** grava
`validado`, então a partida do Fabio × Molina jamais satisfazia a conta, **nem
depois de processada**. Com 11 atletas reais e 6 rodadas pelo vB-01 Cap. 12, não
havia caminho para o mês 2. Nunca mordeu antes porque o BH é Sistema A e todos os
W.O. dele saem por `rejeitado`.
**E a FORMA do conserto foi medida, não escolhida:** `|| (temWo(m) && m.calculado)`.
A forma ingênua `|| temWo(m)` também destrancaria, **mas** liberaria avançar o par
mensal com W.O. ainda não processado — exatamente o que essa linha existe para
impedir. As duas formas foram executadas e comparadas, e o Supervisor de
Regulamento depois chegou ao estado perigoso **pelo motor**, não por fixture:
processar a rodada com uma partida incompleta dentro (ela fica de fora) e só então
classificar o W.O.

⛔ **E A TRAVA TINHA UM GÊMEO, que o conserto do portão NÃO cobria — achado pelo
Supervisor de Regulamento, e é o que devolveu a onda.** O portão aprendeu a
**reconhecer** um W.O. já processado; ninguém tinha varrido os portões que o
**processam**. O `ProcessarRodadaButton` sai por `if (pendentes.length === 0)
return null`, e recebia só os `validated` — e um W.O. nunca é `validated`. Logo:
**rodada cujo único pendente era um W.O. não tinha botão de "Processar Rodada"**,
o W.O. nunca ficava `calculado`, e o portão recém-consertado continuava falso. A
temporada travava pela porta oposta. O motor aceitava (200, `processadas: 2`): era
a tela que não oferecia o caminho, sem explicar nada.
⚠️ **E a saída que sobrava ao organizador produzia NÚMERO ERRADO:** desfazer o
W.O. e imputar um placar dá **1 ponto** a quem devia ter **0** e **apaga o W.O.
injustificado** — que é o que suspende (vB-01 Cap. 07) e o que ordena o 2º
desempate (Cap. 09). Ponto criado e falta sumida.
**Consertado:** o botão passou a receber a **união** de validados e W.O., que é o
mesmo conjunto que o motor processa. A linha **não tinha asserção nenhuma** — dava
para apagar o botão inteiro com a bateria verde.

⚠️ **E ESSE CONSERTO INTRODUZIU UMA REGRESSÃO, achada pelo Supervisor de
Regulamento na revisão seguinte.** Eu montei a união como **concatenação**
(`[...calculoPendente, ...woPendente]`), e ela conta **duas vezes** a partida que
é `validated` **e** tem W.O. — estado alcançável em duas chamadas comuns, as duas
respondendo 200: o organizador valida o placar e depois descobre que alguém não
jogou e aplica o W.O. (o próprio motor documenta esse estado). Medido: a tela de
Pendências dizia **3**, o painel dizia **2**, o motor fazia **2** — e o **3**
aparecia na confirmação de uma ação que se anuncia como *"não pode ser desfeita"*.
Nenhum ponto de competição errado; a contagem que o organizador lê, errada. Troquei
um cego por um vesgo, e é a mesma família do rótulo "5 de 5 validadas" que esta
onda existe para fechar.
⛔ **E A MINHA ASSERÇÃO PRENDIA A FORMA ERRADA.** Eu havia prendido o literal da
concatenação, então trocar pela forma certa deixava a bateria **vermelha** — quem
fosse consertar veria vermelho e concluiria que o conserto era o defeito.
**Conserto final:** a regra subiu para **uma** função de topo, `faltaCalcular`, ao
lado da `temWo`; as duas telas chamam a mesma função; e a bateria a **executa** em
vez de procurar o texto dela — inclusive exigindo que a partida validada-com-W.O.
conte **uma** vez. *(É a lição que o `admin-action` já tinha escrito: **derivar,
não enumerar** — duas declarações de uma regra não são proteção quando discordam.)*

**E um comentário meu virou falso no mesmo lugar onde celebrava um conserto.** O
card "Rodada N validada, mas ainda não processada" afirmava, em comentário, que
sua frase "passa a ser verdadeira sempre que o card aparece". O supervisor mediu e
refutou: com um W.O. não processado, a conta ficava vazia e o card caía no ramo
genérico, dizendo *"rodada ANTERIOR"* com a pendência na rodada **atual** — que é
exatamente o defeito que aquele comentário se orgulhava de ter consertado em
03/10, de volta por outra porta. Corrigido o comentário, a conta e o rótulo.

**Bateria: 2239 asserções em 18 seções, 0 falhas, saída 0.** Build saída 0.
**Mutação: 39 sabotagens, as 39 vermelhas** — entre elas recolocar o defeito que o
Juliano viu, e a forma ingênua do portão.
⚠️ **DEZ asserções desta onda nasceram VERDES**, e as três famílias de erro valem
registro, porque todas são "a asserção parecia proteger":
1. **Trecho literal que casa em mais de um lugar.** Dois pontos diferentes presos
   pelo mesmo `if (temWo(m)) return false;` — sabotei um, a bateria ficou verde
   porque o trecho continuava no outro. **Asserção ambígua não protege nenhum dos
   dois.**
2. **Testar o NOME e não a FORMA.** Com janela por vizinhança, mas checando só
   `/temWo\(m\)/`, neutralizar para `if (false && temWo(m))` passava verde.
3. **Contador no lugar de asserção.** `usos >= 12` com 23 chamadas no arquivo
   tolerava perder onze: o Guardião de Confiabilidade sabotou oito pontos e a
   bateria saiu 0 nos oito. Hoje cada ponto tem asserção própria, e o contador é
   só piso contra remoção em massa.
4. **E a família (1) me pegou de novo, DEPOIS de eu dizer que tinha conferido a
   unicidade de todos os trechos.** O Supervisor de Confiabilidade achou duas
   âncoras ambíguas que escaparam: `.every(m => m.validated || m.rejeitado ||
   temWo(m))` existe em DOIS lugares (o portão do par mensal e a Tabela pública),
   e o `naoResolvidos` tem duas cópias **formatadas de formas diferentes** — a de
   uma linha, que a regex pega, e a do botão "Processar Rodada", quebrada em
   várias linhas, que ela não vê. A desprotegida era justamente a do botão.
   **Conferir unicidade é rodar `str.count`, não lembrar de ter rodado.**
5. **A asserção prende a linha que CALCULA, não a que CONSOME.** Desligar o
   consumo passava verde em três pontos. Dois foram fechados (a barra de
   progresso e o botão); o limite ficou registrado como **ROADMAP 1.3s**.

**Vereditos:** `guardiao-confiabilidade` GO-com-condições (cobertura) e
`guardiao-regulamento` GO-com-condições (o portão trancado, o rótulo
"validadas", e duas sobras visíveis ao atleta) — todas atendidas.
`supervisor-confiabilidade`: **REVISAR** (duas mutações verdes, uma delas no botão
"Processar Rodada") → corrigido → **APROVADO**, e depois **APROVADO de novo** sobre
o delta do F2, chamado com os hashes novos porque ele havia aprovado uma árvore que
não continha aquele conserto.
`supervisor-regulamento`: **REVISAR** duas vezes — a 1ª pelo F2 e pelo card laranja,
a 2ª pela contagem dupla que o conserto do F2 introduziu — → corrigido →
**APROVADO**, com a cadeia até o mês 2 medida ponta a ponta por ele.

**O caminho até o mês 2 do `bh2`, medido pelo `supervisor-regulamento` no código
final**, com um W.O. culposo na r1 e um duplo na r2, motor de verdade e os portões
recortados do fonte: os dois W.O. classificados → botão de processar aparece com o
W.O. dentro → `PROCESSAR_RODADA` r1 e r2, `processadas: 5` em cada → portão abre →
`AVANCAR_RODADA` **200**, `{rodadas:[3,4], partidas:10}`, prazos **15/12** e
**27/12**. Os injustificados contados um a um pelo Cap. 07. **Antes desta onda o mês
2 não abria, por duas portas independentes.**

**Correção de documento, pela regra 6:** o ROADMAP 1.3p afirmava que *"o vB-01
Cap. 08 exige"* a ordem das rodadas. **É falso** — medido: o Cap. 08 do vB-01 não
fala de pré-condição nem de ordem; a obrigação é **textualmente só do Sistema A**,
e no B o assunto é caso omisso (Cap. 13). Corrigido lá.

**Dívidas novas registradas:** **1.3q** (a tela oferece "Processar Rodada" onde o
motor responde 409 — clique morto; e ela ganhou o enunciado do par: *a tela e o
motor discordam sobre o que é "rodada resolvida", nas DUAS direções*), **1.3r** (a
última cópia da lista de tipos, em `despachos-do-dia` — e o registro de que essa é
uma **oitava** Edge Function, que a bateria não carrega) e **1.3s** (o limite das
asserções de fonte: elas prendem o cálculo, não o consumo, com os três pontos que
restam e a medição de que o `APLICAR_WO` **não** limpa os placares enviados).

**Correção de documento, nº 2, pela regra 6:** o 1.3p dizia *"o vB-01 não fala de
ordem"*. A forma certa é **"o Cap. 08 não tem pré-condição nem ordem"** — o
Cap. 03 do vB-01 fala de sequência (congelamento do pareamento no início do mês), e
a frase larga seria desmentida por ele. E a imunidade do Sistema B passou a ser
registrada **por mecanismo**, não por observação: o `gerarPareamentoB` monta as
duas rodadas do par a partir do **mesmo** array de atletas (conferido em
`admin-action:1010` e `:1015`), então o pareamento por faixa não consegue usar uma
tabela do meio do mês.
**Fechado:** **1.3j**.
**Decidido pelo Juliano:** *"não mecher mais no circuito BH"* — o backfill dos 7
justificados antigos **não será feito**.

---

### 2026-11-20 — O W.O. registrado por engano passa a ter volta

**Motor: `admin-action` v68 → v69** (ação nova `DESFAZER_WO`). **App: sobe junto,
depois do motor.** `login-atleta` segue **v13**, `athlete-action` segue **v24**.
**Nenhuma migração.**

**Pedido do Juliano em 15/11/2026**, logo depois de eu avisá-lo de que o W.O. só
podia ser RECLASSIFICADO, nunca removido: *"quero poder desfazer um W.O seja de
um atleta ou duplo"*. Era beco sem saída de verdade — registrar por engano não
tinha volta — e o próprio ROADMAP 1.3g citava isso como o problema a decidir.

**O que o organizador ganha:** o botão "↩️ Desfazer W.O." no painel de
Pendências, com confirmação de dois cliques, enquanto a rodada **não** foi
processada. Depois de processada o motor **recusa com 409** e diz por quê.

**Fundamento:** v03-13 Cap. 08 e vB-01 Cap. 08 criam a janela em que o
organizador confere e aplica W.O. **antes** de processar, e separam registrar de
computar — corrigir o próprio ato dentro dessa janela não revoga resultado,
porque resultado ainda não houve. **Depois** do processamento é caso omisso
(vB-01 Cap. 13, v03-13 Cap. 14), e o app escolheu recusar em vez de limpar a
partida e deixar os pontos órfãos no ranking.

**Três defeitos de verdade fechados pelo caminho, todos medidos rodando o motor:**
- **ROADMAP 1.3k — reaplicar W.O. em partida já processada CONTAVA EM DOBRO.**
  O `APLICAR_WO` ganhou a mesma guarda `calculado`. Sem ela a guarda do
  `DESFAZER_WO` era **contornável em duas chamadas**: processa → desfazer recusa
  (certo) → reaplica (o que regravava `calculado: false`) → desfazer passa, e
  sobram pontos de um jogo que não existe.
- **O discriminador que o usuário digitava.** O justificado do Sistema A era
  reconhecido pela frase `motivo_rejeicao === "W.O. Justificado"` — e esse campo
  é TEXTO LIVRE preenchido pelo organizador ao recusar um placar. O Guardião de
  Regulamento provou rodando: bastava escrever a frase certa ao recusar, e o
  desfazer **ressuscitava aquele placar**, que então pontuava. Agora o
  `APLICAR_WO` e o `RESPONDER_WO` gravam `wo_tipo: "justificado"`, e a pergunta é
  sobre um **campo**.
- **O W.O. fantasma**, introduzido pela onda anterior: a recontagem perseguia o
  `wo_faltoso_id`, que o duplo deixa nulo, então corrigir um duplo para W.O.
  simples deixava uma falta fantasma no outro atleta. Agora DERIVA dos atletas da
  própria partida.

**Bateria: 2181 asserções em 18 seções, 0 falhas, saída 0.** `npm run build` ✓.
**Mutação:** as asserções desta onda nasceram de **cinco verdes achadas pelos
revisores** — o `wo_tipo` do `RESPONDER_WO` (o caminho mais comum do justificado,
sem proteção nenhuma), os dois pontos em que a tela mandava o payload, a linha
que apaga o carimbo da partida não validada, e o aviso novo do 409. As cinco
ficaram vermelhas depois.

**Vereditos:** `guardiao-regulamento` GO-com-condições e `guardiao-confiabilidade`
GO-com-condições, as 10 condições atendidas; `supervisor-confiabilidade`
**APROVADO**; `supervisor-regulamento` devolveu **REVISAR** (quatro pendências) e,
atendidas, **APROVADO**.

**Dívidas que esta onda abriu no ROADMAP, com medição:**
- **1.3o** — no Sistema A o desfazer não tem tela, e para as linhas gravadas
  antes da v69 o servidor também recusa (409), porque o `wo_tipo` delas é nulo.
  O 409 do W.O. duplo em A passou a **avisar disso na própria mensagem**.
  Decisão pendente do Juliano: o backfill dos 7 justificados do `bh`
  (recomendação: não fazer).
- **1.3p** — a ordem das rodadas do Cap. 08 **não é garantida pelo motor**, e a
  guarda só é consultada em rodada par. Furo **anterior** à onda; o desfazer
  acrescenta uma porta. **Invariante 7 passa a ✗ no motor.**

---

### 2026-11-15 (b) — W.O. DUPLO: ninguém jogou, ninguém ganha

**Motor: `admin-action` v67 → v68.** `login-atleta` sobe na mesma leva (v12 → v13,
a onda da porta — entrada própria acima). `athlete-action` segue **v24**: a
alteração dele é **só de comentário** e não sobe. **Nenhuma migração.**

**Bateria: 2119 asserções em 18 seções, 0 falhas, saída 0.** `npm run build` ✓,
pacote `index-vpcEF87E.js`.
**25 sabotagens de mutação nesta onda, as 25 vermelhas**, arquivos restaurados
byte-idênticos (`shasum -a 256` conferido antes e depois).
⚠️ **CINCO delas ficaram VERDES na primeira tentativa** — duas minhas, três
achadas pelos guardiões — e cada uma obrigou a escrever asserção nova. A pior
não era asserção faltando: era **defeito meu**, ver o NO-GO abaixo.

#### O PEDIDO, E POR QUE ELE NÃO PRECISOU DE RE-ACEITE

Juliano, 15/11/2026: *"quero poder marcar W.O duplo e os dois atletas ficar com
zero pontos em uma rodada"*, e depois, precisando o caso: *"no circuito por
pontos, quando não acontece o jogo e não tem nenhuma justificativa"*. O gatilho foi a rodada 1 do `bh2` vencer com jogo em aberto.
⚠️ **Correção de um número que eu dei errado:** escrevi "4 dos 5 jogos sem
placar". Medido no banco em 15/11, depois de o Guardião de Regulamento apontar a
inversão: a rodada 1 tem **4 de 5 jogos JOGADOS e validados — falta UM**. O
número que citei era o de **14/11**; os atletas jogaram no intervalo. O raio é de
um jogo, não de quatro — e isso **aumenta** a chance de o defeito do NO-GO abaixo
ser exercitado, porque com uma partida só a correção é o movimento natural.

**Rodei o portão da regra 7 antes de qualquer coisa — e o achado foi o oposto do
esperado: a regra JÁ EXISTE.** O `vB-01` Cap. 07 traz a tabela de pontos inteira:

| Situação | Ausente | Adversário |
|---|---|---|
| W.O. injustificado | 0 | 2 |
| W.O. justificado | 1 | 2 |
| **Ambos injustificados** | **0** | **0** |
| Ambos justificados | 1 | 1 |

E o texto ainda diz: *"Partida não registrada no prazo: sem comprovação vira
duplo injustificado (0/0)"*. Ou seja, **o app estava atrás do regulamento que 11
atletas assinaram**, e os três tipos de W.O. que existiam **exigem um
beneficiário** — não havia como registrar que ninguém apareceu. A tela refletia a
limitação do motor, não uma decisão.

#### O QUE MUDA

- **`APLICAR_WO` aceita `tipo: "duplo_culposo"`.** Grava `wo_faltoso_id` e
  `wo_beneficiario_id` **NULOS**, de propósito: apontar um dos dois seria mentira.
  Quem precisa saber quem faltou lê os atletas da própria partida.
- **Os dois ficam com 0 ponto e 1 derrota.** Ninguém recebe vitória.
- **Os dois contam W.O. injustificado.** `recontarWoCulposos` ganhou uma segunda
  consulta, pelos `atleta1_id`/`atleta2_id`. **Sem isso o duplo sairia de graça:**
  zero ponto para os dois, mas nenhum dos dois acumulando o injustificado que leva
  à suspensão (Cap. 07) e que é o 2º critério de desempate (Cap. 09) — faltar os
  dois viraria a jogada barata, o oposto do que o regulamento premia.
- **Na tela:** botão "Os dois faltaram", **só no Sistema B**, com a consequência
  escrita antes de confirmar.

#### ⚖️ DECISÃO DO JULIANO — CASO OMISSO, vB-01 Cap. 13

**A derrota conta para os dois.** Perguntado em 15/11/2026, respondeu **"sim,
conta derrota"**.

**Por que precisou dele, e não do motor:** o `vB-01` diz que os dois ficam com
**0 ponto** (Cap. 07), e **não diz** se um jogo que não aconteceu conta como
"jogo". O Cap. 09 usa *"vitórias ÷ **jogos**"* no 4º critério de desempate. Caso
omisso é do **administrador** (Cap. 13), não do motor — levantado pelo Guardião
de Regulamento e endossado pelo supervisor dele.

**Os dois lados foram apresentados a ele, não só o que eu tinha implementado:**
- **a favor de contar** — o motor **já** trata W.O. como jogo nas duas pontas
  (`vitorias+1` ao beneficiário, `derrotas+1` ao faltoso); o duplo só aplica a
  convenção existente;
- **contra** — a leitura mais literal do Cap. 09 é "ninguém **jogou**", e o
  `v03-13:194`, no caso equivalente do Sistema A, chama de *"Partida não
  computada"*.

**O efeito foi medido antes de perguntar**, e dito a ele em números: a derrota
move o 4º critério (exemplo dado: 3V/2D = 60% contra 3V/1D = 75%), entra no
histórico arquivado da temporada, vira `derrotas_total` **vitalício** e aparece
na ficha do atleta.

⚠️ **Perguntado ANTES de a rodada ser processada, de propósito** — condição do
Guardião de Regulamento: depois do processamento, mudar de ideia deixa de ser uma
linha de código e vira **reparo de dado**, porque as derrotas já estarão gravadas
e a virada de temporada as acumula.

#### O QUE **NÃO** MUDA

- **O Sistema A recusa com 409 — e a razão que eu dei estava ERRADA.**
  Escrevi, em quatro lugares, que o `v03-13` "não define ambos ausentes".
  **Define, em três trechos** (`:194`, `:200`, `:202`, `:205`); o mais literal:
  *"se nenhum dos dois procurou o outro para marcar … é responsabilidade
  compartilhada e a rodada é anulada para os dois (ninguém pontua)"*.
  **A recusa continua certa, por uma razão mais forte:** o Sistema A tem resposta
  **própria e diferente** — *anular* (sem ponto e sem rating) contra o *0/0 com
  falta injustificada* do Sistema B. Copiar o B para o A inventaria penalidade.
  **E a mensagem de erro mudou:** diz o que o regulamento manda fazer e **aponta
  o botão que já faz isso** ("Justificado (anula)", que no Sistema A grava
  `rejeitado: true`). Recusa que não nomeia o remédio é beco sem saída. Há
  asserção exigindo que a mensagem diga "anular", aponte o botão e **não** afirme
  que o regulamento é omisso — mutação vermelha nas três.
  *(Regra 6 do CLAUDE.md: comentário que afirma fato do regulamento é pior que
  comentário nenhum, porque o próximo o cita em vez de abrir o documento.)*
- **A linha "ambos justificados (1/1)" NÃO foi implementada.** Ela depende das
  duas justificativas aprovadas, que é outro fluxo (`RESPONDER_WO`), não um botão
  nesta tela. Meia tabela, e dito em voz alta em vez de escondido.
- **Nenhuma coluna nova.** `partidas.wo_tipo` já é `text` e passa a receber um
  valor novo. Medido: a coluna **não tem CHECK nem trigger**, e as 44 partidas
  existentes estão todas com `wo_tipo` nulo.

#### O NO-GO QUE ESTA ONDA LEVOU, E É A LIÇÃO

**O Guardião de Confiabilidade aprovou o motor e BARROU a tela.** O `ehWo` dela
listava só `culposo` e `a_favor` — então a partida gravada como duplo voltava do
banco, caía em **"Resultado Incompleto"** e entrava no `naoResolvidos`, que é a
conta que **TRAVA o botão de processar a rodada**. O motor gravava certo e o
organizador não conseguia fechar a rodada.

**E o motivo de ninguém ter visto:** as 8 sabotagens daquela leva eram **todas no
motor**. Nenhuma asserção tocava o `ehWo`, então sabotá-lo não deixava nada
vermelho. É a mesma família da fatia 0.6.21 — *a janela ancorada na função é cega
para quem a invoca*, agora na forma "a onda inteira testou um lado só".

Consertado, e a asserção nova **EXTRAI o `ehWo` e o EXECUTA** (4ª vez que a casa
usa a técnica; as quatro condições do CLAUDE.md estão satisfeitas: função pura,
sem fechar sobre nada, âncora na declaração, sem global a estubar). Foram
**4 sabotagens de tela**, as 4 vermelhas.

**De brinde, um defeito IRMÃO e anterior:** o `justificado` do Sistema B também
não estava na lista, e ele **não rejeita** a partida (ao contrário do Sistema A),
então cairia na mesma armadilha. Nunca mordeu porque o `bh2` não teve W.O. nenhum
até hoje. Entrou no mesmo conserto.

#### ⛔ O SEGUNDO NO-GO, E ESTE ERA DEFEITO MEU

**O Guardião de Regulamento achou a mutação verde que eu pedi que ele procurasse
— e ela era um defeito introduzido por esta onda.**

**Corrigir um W.O. duplo de volta para um W.O. simples deixava uma falta
FANTASMA** no atleta que deixou de ser faltoso. Causa: a recontagem **perseguia**
o `wo_faltoso_id` anterior, e o duplo grava esse campo como `null` de propósito.
Medido nas três transições:

| transição | esperado | obtido |
|---|---|---|
| duplo → `culposo` | A1=1, A2=**0** | A1=1, **A2=1** |
| duplo → `justificado` | A1=0, A2=**0** | A1=0, **A2=1** |
| duplo → `a_favor` | A1=1, A2=**0** | A1=1, **A2=1** |

Esse número **suspende** (Cap. 07) e **ordena o desempate** (Cap. 09). E era
alcançável em um clique: a rodada 1 do `bh2` tem **uma** partida sem placar.

É a mesma classe que o comentário de `admin-action:2221` diz ter consertado em
29/09/2026 — *"idempotente POR ATLETA, mas nao POR PARTIDA"* — **reintroduzida
pela porta nova, no sentido inverso.**

**Consertado pela regra que esta casa tirou da onda da porta, horas antes:
DERIVAR, NÃO ENUMERAR.** A recontagem não persegue mais o estado anterior: semeia
com **os dois atletas da partida**, sempre. `recontarWoCulposos` é derivado das
partidas e idempotente — recontar a mais nunca erra, recontar a menos erra
sempre. E sumiu a cópia duplicada da recontagem que havia no bloco do duplo, com
uma linha morta dentro. **A asserção é de INVARIANTE**: o contador de cada atleta
tem de bater com o que as **partidas** dizem, qualquer que seja a transição.

#### VEREDITOS

- **Guardião de Regulamento: NO-GO → condições atendidas.** Ele **confirmou** que
  a regra já existe no vB-01 — e achou a prova que eu não tinha citado: o mesmo
  texto está na `RegulamentoView`, que é o que o atleta de fato leu, o que fecha a
  regra 7 pelos dois lados. **Confirmou** que os dois contam injustificado pelos
  Cap. 07 e 09; **confirmou** a derrota +1 por coerência interna (o W.O. simples
  já dá `D+1`/`V+1`, logo partida de W.O. já conta como jogo), com uma ressalva
  que virou pergunta ao Juliano; **derrubou** a minha razão para recusar no
  Sistema A; e **achou o defeito do fantasma**.
  Conferiu também, e está certo: a fronteira entre sistemas (409 no A, 403 em
  circuito alheio, sem gravar metade); que não há `CHECK` em `partidas.wo_tipo`
  nem em `partidas_historico.wo_tipo`, e que a virada de temporada **copia** o
  `wo_tipo` escopado por circuito; que quem só tem duplo **entra** no ranking com
  0 ponto; que o duplo não pode ser aplicado a bye (409); e que a contabilidade
  fecha — na forma do `bh2`, a soma distribuída cai exatamente os 3 pontos que a
  partida distribuiria, nada criado e nada sumido.
- **Guardião de Confiabilidade: motor GO, app NO-GO → condições atendidas.**
  `ehWo`/`ehWoCal` corrigidos e idênticos; terceiro ramo no cartão de W.O.
  aguardando cálculo (sem ele o duplo imprimia *"A Favor — undefined +8"*, número
  de rating num circuito de pontos, sobre pessoa que não existe); asserção
  executando o `ehWo` com mutação; **backup da v67 criado** — ele achou que a
  pasta de hoje só tinha o `login-atleta`, e que a cópia antiga do `admin-action`
  é a **v65**, não a v67.

#### 🔴 DOIS DEFEITOS NO **INSTRUMENTO**, e eles valem mais que esta onda

Os dois foram achados **durante** a auditoria, e nenhum é código de produção —
são o banco em memória e os auxiliares da bateria. Os dois são da mesma família,
a que este projeto persegue desde 29/09: **o instrumento discordando do motor em
silêncio**.

**1. `neq` e NULL, invertidos** (`testes/banco-falso.mjs`). Achado pelo Supervisor
de Regulamento, que pegou a árvore viva no meio de uma sabotagem minha com
`.neq("wo_tipo", "duplo_culposo")`. No banco falso, `a !== b` com a coluna nula
devolvia `true` e **mantinha** a linha; no Postgres, `coluna <> 'x'` com NULL
avalia NULL e a linha é **descartada**.
**O estrago que isso permitia era total e calado:** se alguém escrevesse `.neq`
naquela consulta — que é a forma natural de tentar consertar a contagem dupla —,
a bateria ficaria **VERDE** e, em produção, **nenhuma partida normal pontuaria
nunca mais, em circuito nenhum**, porque `wo_tipo` é NULL nas 44 partidas que
existem. O instrumento aprovaria a mudança que derruba o ranking.
⚠️ E esta **mesma família já tinha sido achada e consertada no `is`**, trinta
linhas abaixo, em 29/09/2026. O `neq` ficou de fora. **Conserto de instrumento
também é conserto de UM caminho** — é a quinta vez que isso morde o projeto.

**2. A bateria ficou VERMELHA sozinha, pela passagem do relógio.** No meio desta
onda, sem ninguém tocar em nada, a asserção *"faltando UM DIA para 18, ainda é
menor"* virou vermelha. Causa: os auxiliares de data dos testes montavam a data
no fuso **LOCAL** e a convertiam com `toISOString()` (que é **UTC**), enquanto o
motor (`idadeDeISO`) lê tudo em UTC. Às **21:04 de 15/11** aqui já eram **00:04
de 16/11** em UTC, e os dois passaram a discordar em um dia.
Eram **cinco cópias** do cálculo em dois arquivos; viraram **duas funções, em
UTC**, com o porquê escrito. **Teste que depende da hora do dia não é teste.**
*(E custou tempo: procurei o defeito no meu código antes de medir que o mesmo
teste falhava no `HEAD`.)*

#### ⛔ O TERCEIRO ACHADO: A MESMA PARTIDA CONTADA DUAS VEZES — CONSERTADO

**O Supervisor de Confiabilidade MEDIU o que o guardião tinha só lido**, e a
medição mostrou que era pior. Partida com placar validado **e** W.O. entrava nos
**dois** conjuntos do `PROCESSAR_RODADA` — `pendentes` (pelo placar) e `wos` (pelo
W.O.) — e cada um a pontuava:

```
duplo + validado + placar 3x0  →  processadas: 2
A1  saldo 2 · 1V · 1D        A2  saldo 1 · 2D
esperado: 0 e 0, uma derrota para cada
```

**Duas correções minhas, e as duas importam:**
1. Eu tinha registrado que consertar **obrigava a publicar o `athlete-action`**.
   **Não obrigava** — `VALIDATE_RESULT` e `ADMIN_IMPUTAR_RESULTADO` também não
   olham `wo_tipo`, então o defeito era alcançável **só pelo `admin-action`**, que
   já ia subir.
2. **Eu tinha escrito no ROADMAP um conselho que DISPARAVA o defeito**: que a
   saída para um W.O. registrado por engano "seria o organizador imputar o
   resultado à mão". Era exatamente o gatilho. Removido e marcado.

**O conserto:** `.is("wo_tipo", null)` no `pendentes`. A regra, em uma linha:
**partida com W.O. registrado tem o resultado decidido pelo W.O., nunca pelo
placar.** Escolhido em vez de um 409 no `VALIDATE_RESULT` porque **não existe
hoje forma de DESFAZER um W.O.** — o 409 criaria beco sem saída. As asserções
cobrem **os quatro tipos**, não só o que esta onda criou, porque o defeito nasceu
nos antigos.

#### QUATRO BURACOS ANTIGOS QUE A AUDITORIA ACHOU E NÃO ENTRARAM

Nenhum é desta onda, e o segundo é o que importa:

1. **`despachos-do-dia` subconta rodada com duplo** (ROADMAP **1.3f**).
   Cosmético.
2. **O `ENVIAR_PLACAR` não recusa partida que já tem W.O.** (ROADMAP **1.3g**) —
   então a mesma partida pode ser contada **duas vezes**, pelo placar e pelo W.O.
   Já valia para `culposo`/`a_favor`; **o duplo agrava**, porque a segunda
   contagem soma derrota aos dois. Fica de fora porque consertar obriga a publicar
   a função do **lançamento de placar**, em uso com a rodada 2 aberta — e porque
   a guarda criaria um efeito a decidir antes: W.O. por engano passaria a impedir
   o placar de verdade.

#### PONTO CEGO REGISTRADO

O **`despachos-do-dia`** subconta rodada com duplo (ROADMAP **1.3f**). Cosmético,
não bloqueia — e a função é a do episódio nº 2 de "o fonte não é o que está no
ar", servida de uma pasta do projeto de torneios.

#### RISCO E VOLTA ATRÁS

Ordem: **os dois motores primeiro** (`login-atleta`, depois `admin-action`),
`npm run motor:conferir`, e só então o app. Nenhum estado intermediário quebra:
os motores novos ficam **dormentes** até o app subir.
Volta atrás e o que acontece com um duplo já gravado: ver o `LEIA-ME.md` de
`docs/backups/motor-no-ar-2026-11-15/`.

---

### 2026-11-15 — a porta do app deixa de ser o status global e passa a ser o circuito

**Motor: `login-atleta` v12 → v13.** `admin-action` segue **v67** e
`athlete-action` **v24** — conferido com `npm run motor:listar`, não presumido.
**Nenhuma migração.** Ordem: **motor primeiro**, app depois.

**Bateria: 2043 asserções em 18 seções, 0 falhas, saída 0** (eram **2013** antes
desta onda, no commit `87c1e95` — **+30**). `npm run build` ✓.
`deno check` saída **0** nas duas funções com o deno que vem no **Supabase CLI
2.117.0**, fixado como dependência do projeto — que é o mais próximo do runtime
de produção. *(O Supervisor de Segurança viu um `TS2322` em `:95`
— PBKDF2/`Uint8Array` — rodando `npx deno check`, que lhe deu **deno 2.9.6**. Ele
mediu de novo e **retirou a cobrança**: é aperto de tipagem do 2.9.x, idêntico no
HEAD, não é defeito e não é regressão.)*

**19 sabotagens de mutação, as 19 vermelhas**, arquivos restaurados
byte-idênticos (`shasum -a 256` e `diff -q` a cada rodada). ⚠️ **DUAS delas só são
vermelhas porque o Supervisor de Segurança as achou VERDES, em duas rodadas
seguidas** — ver "a lição de método" abaixo.
*(O aferidor da casa, `testes/mutar.mjs`, **não rodou**: ele recusa árvore suja
no arquivo alvo, e commits pedem autorização. As 17 foram por harness próprio —
aplicar, rodar a bateria inteira, restaurar, conferir com `diff -q`. Duas foram
reproduzidas **independentemente** pelos supervisores, e mais quatro pelo de
Segurança, todas vermelhas.)*

⚠️ **O `athlete-action` tem alteração SÓ DE COMENTÁRIO nesta onda, e ela NÃO
sobe.** O comentário de `:436` afirmava que uma falha do espelho *"degrada mas
não apaga ninguém"* — frase que esta onda **torna falsa**, porque o espelho
virou a porta. Corrigido no fonte; a função no ar segue **v24**, idêntica em
comportamento.

#### O QUE ACONTECEU — e esta entrada existe por causa de uma pessoa

O atleta **Fabricio Nunes Paiva**, do `bh2`, ficou **15 dias** aprovado,
pareado nas rodadas 1 e 2 e com os R$ 50 confirmados, lendo *"Seu cadastro ainda
está em análise pelo organizador"*. Entre **31/10 e 15/11/2026**. Ele tinha
**6 sessões** registradas: vinha tentando. **Perdeu o prazo da rodada 1**, que
venceu em 15/11 — e a culpa foi do app, não dele. Só se soube porque reclamou.

**A causa, medida e não deduzida:** aprovar um atleta são **duas** escritas. A
do circuito (`circuito_atletas.status = 'ativo'`) e a promoção da identidade
global (`promoverIdentidadeGlobal`, `admin-action:295`). A primeira pegou; a
segunda não. Os dois portões de LGPD daquela função não se aplicavam a ele
(sem pedido de exclusão, telefone normal), e `pendente_circuito` estava `false`
nas duas tabelas — ou seja, **a promoção nunca rodou**. O motivo exato não é
recuperável: os logs da Edge Function não alcançam 31/10.

**E o app não tinha como mostrar a contradição:** o painel exibia o atleta
aprovado e pago. Não havia tela, aviso nem botão para o estado em que ele
estava. O dado dele foi corrigido em produção em 15/11 (1 linha, autorizada),
replicando exatamente o que a promoção faria.

#### O QUE MUDA

**A porta do app deixa de ser `atletas.status` e passa a ser a participação.**
`temAcessoAoApp` (`login-atleta`) pergunta duas coisas:
1. a identidade **não** está encerrada (status `arquivado` ou telefone
   `removido:` — a lápide de um cadastro anonimizado); **e**
2. existe **pelo menos um** `circuito_atletas` com status `ativo`.

A aprovação no circuito passa a **ser** o acesso: uma escrita só, sem segunda
metade para falhar em silêncio.

**Fecha um buraco simétrico que ninguém tinha visto.** Num circuito que não é o
BH, `status` é sazonal — o `writeAtleta` manda para o **vínculo**. Então
suspender ou reprovar alguém no `bh2` **nunca encostava** em `atletas.status`:
o suspenso continuava entrando, e as três frases específicas da tela de login
(reprovado / suspenso / arquivado) eram **inalcançáveis** naquele circuito.

**O LOGIN passa a DIZER o veredito.** Campo novo `acesso: { ok, motivo,
detalhe }` no `LOGIN` e no `DEFINIR_PIN`; a tela obedece em vez de deduzir, e
**tolera a ausência** dele (motor antigo ⇒ caminho velho). É por isso que o
motor sobe primeiro: ele passou a **devolver** mais, não a exigir mais.

#### AS RECUSAS NOVAS — e elas existem

Não é verdade que a porta nova só aceite mais. Ela recusa três coisas que a
velha aceitava, e **as três são fechamento de buraco, não regressão**:

- vínculo **suspenso / reprovado / arquivado** com o global ainda `ativo`;
- global `ativo` **sem nenhum vínculo ativo**;
- quem está suspenso num circuito **não entra num terceiro**.

**Medido em produção antes de subir: 15 atletas, 25 vínculos, todos `ativo` dos
dois lados, 0 lápides, 0 sem vínculo ⇒ ninguém perde acesso hoje.**

#### O QUE **NÃO** MUDA, E PRECISA ESTAR ESCRITO

- **A porta do organizador continua no status global**, de propósito:
  organizador pode não ser atleta de circuito nenhum. Há asserção e mutação
  provando que ela **não** foi trocada.
- **A porta decide quem ENTRA; ela não expulsa quem já está dentro.** Vale no
  `LOGIN`, no `DEFINIR_PIN` e no `PARTICIPAR`; o `SESSAO` barra a **reidratação**.
  Sessão viva e login por biometria **não** são revogados. Ver ROADMAP **1.3c**.
- **O `RENOVAR` ficou para trás** — ainda lê o status global
  (`athlete-action:631-634`), e nem confere o vínculo do circuito. Não entrou
  porque consertar obriga a publicar a função do `ENVIAR_PLACAR`, em uso com a
  rodada 2 aberta. Ver ROADMAP **1.3b**.
- **Nenhum texto versionado foi tocado**; a regra 7 não se aplica.
- **Nenhuma coluna nova** ⇒ a armadilha nº 1 do `CLAUDE.md` não se aplica.

- **Supervisor de Segurança: REVISAR (×2) → APROVADO.** Ele mediu tudo de novo e achou
  o defeito que define esta onda: **a 17ª mutação, verde**. Eu tinha escrito no
  ROADMAP e num comentário que *"a bateria passou a prender esse `DEFAULT`"* —
  e **não prendia**. A asserção que escrevi guardava o lado **consumidor** (que a
  porta exige `'ativo'`) e deixava o **produtor** solto: acrescentar
  `status: "ativo"` ao `RENOVAR` passava verde. Corrigido prendendo o invariante
  real (**o `RENOVAR` nunca escreve `status`**), e as duas frases falsas foram
  corrigidas no lugar em que estavam.
  Ele também provou que a frase do Guardião *"auto-inscrição não abre a porta"* é
  verdadeira para o `INSCREVER` e **falsa para o `PARTICIPAR`**, que grava
  `status:'ativo'` direto; e que a consequência que eu escrevi sobre banimento
  aponta para uma alavanca que o organizador **não alcança** fora do BH. Os dois
  viraram ROADMAP **1.3e**, e o caso real (dois circuitos, arquivado num deles)
  ganhou asserção — ele não tinha nenhuma, e é o estado de 10 dos 15 atletas.

#### A LIÇÃO DE MÉTODO

**O Supervisor de Confiabilidade sabotou a guarda do `PARTICIPAR` e a bateria
ficou VERDE.** As 11 mutações que eu tinha rodado não tocavam aquela linha — eu
havia protegido só a metade do `SESSAO` e tratado a onda como coberta. Guarda
sem mutação vermelha é **guarda sem proteção**, mesmo quando o código está
certo. São 13 mutações agora, e a que ele usou fica vermelha.
E o parecer do guardião **não mediu a bateria** — confiou no número que eu dei.
O supervisor recusou por isso, mediu sozinho, e só então aprovou.

**E aconteceu de novo, comigo, DUAS VEZES, uma camada acima.**

**Primeira:** escrevi que a bateria prendia o `DEFAULT` da coluna sem ter rodado
a mutação que provaria isso — a mesma falha que eu tinha acabado de cobrar do
guardião, no mesmo documento. Ele rodou: `status: "ativo"` no `RENOVAR` passava
**verde**.

**Segunda, e é a que ensina mais:** consertei com uma asserção de **regex** no
fonte (*"o corpo do `RENOVAR` não contém `status:`"*). Ele devolveu de novo, com
uma mutação **mais plausível** do que a primeira — um spread do payload,
`...(payload.camposExtra || {})` — que não escreve `status:` literal nenhum,
**passava a regex**, e rodava o exploit de ponta a ponta: anônimo, 200, linha com
`status:"ativo"`, **porta aberta**. Pior que a original, porque entrega o
`status` **ao atacante** e derruba a premissa em que a severidade estava
calibrada.

**As duas regras que saem daqui, e valem mais que a onda:**
1. **Ao afirmar que uma asserção protege algo, diga QUAL mutação fica vermelha.**
   Condição cumprida sem essa frase é condição cumprida pela letra.
2. **Não se enumera mutação — asserta-se o invariante contra entrada
   adversária.** A asserção final manda o payload hostil tentando injetar
   `status` por três canais e exige que a linha fabricada não tenha a chave. Essa
   fica vermelha nas duas, e nas que eu não pensei.

Foi assim que uma mutação verde sobreviveu a um guardião, a um supervisor e a
mim — e depois a segunda sobreviveu ao meu próprio conserto.

**E a prova de que a regra 2 funciona veio dele, não de mim.** Depois do conserto
o supervisor escreveu uma **terceira** mutação, que eu não tinha escrito e que ele
não tinha mencionado: injetar `status: "ativo"` **dentro do `mirrorSazonal`** —
fora do corpo do `RENOVAR`, num arquivo onde nenhuma janela de texto olharia.
**Vermelha.** Uma asserção que respondesse só às duas primeiras teria passado
verde nela. É a diferença entre remendar a mutação e asserir o invariante.

**Contagem honesta de quem achou o quê:** 19 sabotagens, todas vermelhas, com
restauração byte-idêntica conferida. Dessas, **7 foram escritas pelos
supervisores**, não por mim — 4 na porta do `login-atleta` e 3 no produtor. **Duas
estavam VERDES quando eles as acharam.** O aferidor da casa (`testes/mutar.mjs`)
**não rodou**: ele recusa árvore suja no alvo, e commits pedem autorização.

#### O QUE A AUDITORIA ACHOU **FORA** DESTA ONDA

O Guardião de Segurança rodou 14 ataques próprios contra as Edge Functions e
achou **três buracos pré-existentes**, nenhum introduzido aqui. Registrados em
**ROADMAP 1.3d**, e o primeiro é o que importa para esta entrada:

- **`RENOVAR` fabrica vínculo em circuito alheio, sem token e sem PIN** (200 +
  linha criada, provado rodando). Não abre a porta **só** porque
  `circuito_atletas.status` tem `DEFAULT 'pendente'` em produção. Como esta onda
  promoveu essa coluna a estado de autenticação, **a bateria passou a prender o
  default** — é a condição C2, atendida.
- **`CANCELAR_WO` apaga pedido de W.O. de qualquer circuito, por anônimo.**
- **`circuito-dados` aceita vínculo de qualquer status** (`ehMembroOuOrg` ignora
  o `status`), o que combinado com o primeiro permite ler circuito privado.

#### VEREDITOS

- **Guardião de Confiabilidade: GO-com-condições** (supervisor: **APROVADO**,
  depois de recusar o 1º parecer — ver abaixo).
  Condições atendidas: backup do v12 criado e conferido; `deno.lock` (artefato de
  um `deno check` meu) removido; `RENOVAR` registrado como 1.3b; limites da porta
  registrados como 1.3c; `PARTICIPAR` coberto com asserção e mutação.
- **Guardião de Segurança: GO-com-condições.** Provou **rodando** (não por
  leitura): que auto-inscrição não abre a porta; que a lápide fecha pelas duas
  pernas independentemente; que o fail-closed devolve **500** quando a consulta
  falha; e que o BH fica intocado (conjuntos de escrita em `atletas` idênticos
  entre HEAD e a árvore, multiplicidade inclusive). Condições atendidas: C1 (o
  comentário falso), C2 (o default), C3 (fail-closed virou comportamento), C4 (a
  decisão do banimento, registrada e asseverada), C6 (backup no commit).

#### RISCO E VOLTA ATRÁS

Voltar o motor **sozinho** basta — o app novo tolera a ausência do campo:

```bash
cp docs/backups/motor-no-ar-2026-11-15/ar-login-atleta-v12.ts \
   supabase/functions/login-atleta/index.ts
npm run motor:publicar -- login-atleta        # vira v14, não v12
git checkout -- supabase/functions/login-atleta/index.ts
npm run motor:conferir
```

⚠️ **Voltar devolve o defeito**: atleta aprovado com o global `pendente` volta a
ficar trancado. O `LEIA-ME.md` da pasta de backup traz a consulta que lista quem
está nesse estado antes de reverter.

---

### 2026-11-07 — o card dos meses para de mentir "✓ Meses salvos" (só app)

**Nada de motor e nada de banco.** `admin-action` segue **v67**, `athlete-action`
**v24**, `login-atleta` **v12** — conferido com `npm run motor:listar` antes de
subir, não presumido. Nenhuma migração.

**Bateria: 2013 asserções em 18 seções, 0 falhas, saída 0.** `npm run build` ✓.
6 asserções novas, **3 sabotagens de mutação, as 3 vermelhas** (restaurado:
verde, arquivo byte-idêntico).

#### O QUE MUDA

**Fecha a metade pendente do 3º episódio de "o fonte não é o que está no ar"** —
a armadilha que o CLAUDE.md descreve e que custou ao Juliano a crença, por três
semanas, de ter configurado novembro/dezembro/fevereiro no `bh2` enquanto
`circuitos.meses_temporada` estava `null`.

O `salvar()` do card "🗓️ Meses em que o circuito roda" fazia
`try { await dispatch(...) } catch { setMsg("✗ …") }`. Mas **`dispatchAndSync`
nunca lança** — ele captura o erro e **devolve** `{ ok: false, erro }`
(`App.jsx:6879`, conferido: `try { … return r ?? { ok: true } } catch (e) {
return { ok: false, erro: e.message } }`). O ramo de erro era **inalcançável**,
então `setMsg("✓ Meses salvos.")` rodava **sempre**, inclusive quando nada tinha
sido salvo.

Agora a tela lê a resposta: `const r = await dispatch(...)`, e
`if (!r || r.ok === false)` imprime
*"✗ Não foi possível salvar — os meses continuam como estavam"* e **sai** antes
do visto. O idioma correto já existia no arquivo (`:10303`, o `NOVA_TEMPORADA`);
só não tinha chegado a esta tela.

**A metade do motor subiu em 03/10 → v66/v67; a da tela ficou pendente desde
então** e estava anotada no ROADMAP **1.3**. É este item.

#### O QUE **NÃO** MUDA

- **Nenhum caminho de dado.** O que muda é a leitura da resposta, não o que é
  enviado nem o que é gravado. O `payload` do `DEFINIR_CONFIG_CIRCUITO` é
  idêntico.
- **Nenhum texto versionado foi tocado** — o portão da regra 7 não se aplica:
  esta onda não encosta em `REGULAMENTO_*.md`, na `RegulamentoView` nem no texto
  de consentimento.
- **Dando certo, a tela é a mesma.** O "✓" aparece como antes. A diferença só
  aparece quando o servidor recusa — e aí o organizador passa a ver a recusa em
  vez de um visto falso.
- **O atleta não vê nada.** É card de configuração do organizador.

#### AS 6 ASSERÇÕES NOVAS

Em `testes/erros-na-tela.mjs`, seção *"O visto de Meses salvos só aparece quando
foi salvo de verdade"*. Elas provam, no fonte: que o `salvar()` guarda o retorno
numa variável; que confere `ok === false`; que o `return` antecede o
`setMsg("✓ …")`; e que **não** há `try/catch` em volta do `dispatch`.

⚠️ **Armadilha que elas pisaram e de que escaparam:** o comentário novo que
explica o defeito **cita** a string `"✓ Meses salvos."`, e vem **antes** do
código. As duas asserções de ordenação casaram com o **comentário** e ficaram
vermelhas sem defeito nenhum presente. Conserto: `semComentarios(corpo)` — que
apaga comentários **preservando o comprimento e as quebras de linha**, mantendo
os índices válidos. É a mesma família de erro de sempre nesta casa: **a asserção
mediu o texto que explica a regra, não a regra**.

#### RISCO E VOLTA ATRÁS

Risco baixo: uma leitura de retorno, num card só. Para reverter:

```bash
git revert --no-edit <sha> && git push origin main
curl -sL https://clubedotenisdemesabh.com.br/ | grep -oE 'index-[A-Za-z0-9_-]+\.js'
```

---

### 2026-11-02 — a inscrição deixa de esconder o preço no meio do caminho (só app)

**Nada de motor e nada de banco.** `admin-action` segue **v67**, `athlete-action`
**v24**, `login-atleta` **v12** — conferido com `npm run motor:listar` antes de
subir, não presumido. Nenhuma migração.

**Bateria: 2007 asserções, 0 falhas, saída 0.** `npm run build` ✓.
14 asserções novas, **7 sabotagens de mutação, as 7 vermelhas** (restaurado:
verde, arquivo byte-idêntico ao original).

#### O QUE MUDA

1. **O preço sumia dentro do formulário.** Medido antes de mexer: a palavra
   `R$` aparecia **zero vez** dentro do `InscricaoForm`. O valor existia na tela
   de escolha do circuito (onda de 11/10) e depois desaparecia — o atleta
   atravessava dois passos, três textos legais e a criação do PIN sem o número na
   frente, e a tela de sucesso ainda dizia *"você recebe o valor no WhatsApp"*,
   como se nunca tivesse sido dito. Era a queixa do Juliano em 11/10, nas
   palavras dele: *"não está muito claro a questão do pagamento, quanto vai
   custar, quando tem que pagar e como pagar"* — metade da resposta estava no app
   e se perdia no caminho. Nasce o `LinhaPreco`, renderizado nos **três** pontos
   (passo 1, passo 2, sucesso), com a **mesma conta** da tela de escolha. A
   asserção **conta os pontos de chamada** e exige três: é a lição da fatia
   0.6.21, em que uma prop faltando num ponto de chamada deixou a bateria inteira
   verde.
2. **A regra do dinheiro vai junto:** sem `valor_temporada` configurado a linha
   fica **calada**, nunca anuncia "R$ 0,00". Afirmar gratuidade por falta de dado
   é promessa — e foi por essa família de defeito que 2 dos 3 atletas do piloto
   não pagaram em 11/10.
3. **O aviso da CBTM entra no portão `!ehB`.** A pergunta *"é federado pela
   CBTM?"* já era escondida nos circuitos por pontos; o **aviso** sobre a Nota
   CBTM 183/2025 tinha ficado **do lado de fora** e alcançava todo mundo. No
   `bh2` (Sistema B) o atleta lia um alerta sobre federação sem nunca ter sido
   perguntado nada.
4. **O "Apelido (opcional)" sai do meio da corrida** de campos obrigatórios
   (estava entre o WhatsApp e o CPF) e vai para depois deles.
5. **A barra de aviso ganha fundo opaco.** Ela é `sticky` e pintava com rgba de
   10%/15% sem base: o conteúdo da página rolava **por baixo** e as duas camadas
   ficavam visíveis ao mesmo tempo. O Juliano mandou a foto em 30/10/2026 —
   *"🚫 Não foi salvo — o servidor recusou"* desenhado por cima do regulamento,
   nenhum dos dois legível. Não era z-index (já estava certo, 1200): era falta de
   fundo.

#### O QUE **NÃO** MUDA, E POR QUÊ

**Nenhum texto versionado foi tocado, e nenhum re-aceite é necessário.** O portão
obrigatório do CLAUDE.md foi rodado antes de encostar em qualquer tela:

| texto | recibos em 01/11/2026 |
|---|---|
| `privacidade-2026-10-v1` | **7** |
| `cpf-2026-08-v1` | **11** |
| `vB-01` | **11** |

Os três estão **congelados**. O peso da tela de aceites é justamente esse texto, e
encurtá-lo exigiria versão nova + aviso prévio + re-aceite dos 11 — mais
burocracia, não menos, na semana de início da temporada. Levado ao Juliano como
decisão dele; a resposta, em 02/11/2026, foi **"pode subir, mas não precisa pegar
aceite dos atletas"**. Esta onda já não pedia nenhum: o que mudou é moldura de
tela, não corpo de consentimento.

#### ESTADO MEDIDO DO `bh2` NO DIA

`fase: inscricoes`, `inscricoes_abertas: true`, sistema **B**,
`valor_temporada: 5000`, **11 atletas, 11 ativos, 0 pendentes** (eram 4 em
28/10). Acima do mínimo de 8 para iniciar a etapa.
⚠️ Continuam de pé: `data_inicio_temporada` **null** e `meses_temporada`
**`[11,12,1]`** (janeiro, enquanto o Juliano disse fevereiro) — e o primeiro mês
da lista **nunca é lido**, porque o 1º par de rodadas vem da data do clique em
"Iniciar Etapa". Ver ROADMAP.

### 2026-10-11/12 — a onda da INSCRIÇÃO (piloto real do CIRCUITO BH 2) — **PUBLICADA EM 16/10/2026**

> ✅ **ESTA ENTRADA ESTÁ NO AR.** O aviso de rascunho ("NADA DELA ESTÁ NO AR")
> ficou aqui **17 dias depois da subida** e foi corrigido em 02/11/2026, com os
> números lidos de `npm run motor:listar` na hora — não os esperados:
> **`admin-action` v67, `athlete-action` v24, `login-atleta` v12**, as três
> ACTIVE. É exatamente a armadilha que o `LEIA-ME` do backup de 12/10 descreve:
> quem fosse investigar um bug do motor com este aviso na frente começaria a
> procurar três deploys atrás, e o rollback depende desta memória.
> *(A ordem real da subida de 16/10: migrações → app `eb79d4b` → `login-atleta`
> v12 → `athlete-action` v24 → app `f4ab7a1` → app `bf4e98c` + `admin-action`
> v67. `npm run motor:conferir`: 9 funções, 0 divergências.)*

**Árvore medida por mim (Curador) em 12/10/2026**, sobre `HEAD 0cdb524`, 6 arquivos
modificados + 2 migrações novas. **Bateria: 1930 asserções, 0 falhas, 18 seções,
saída 0** — somada seção a seção por mim (8+57+27+45+35+24+11+16+24+559+36+210+658
+31+36+63+59+31), não copiada do resumo. `npm run build` ✓ (`index-CzwbsHYY.js`,
754,67 kB).

#### O QUE MUDA

1. **O defeito de dinheiro.** `preco_temporada_atleta` não recebia circuito e lia a
   `configuracao` **legada do BH** — com o `desconto_global_pct = 100` que sobrou da
   temporada de teste gratuita. Todo atleta de todo circuito via **R$ 0,00 (100% off)**
   com a chave PIX abaixo, enquanto o painel do organizador mostrava **R$ 50,00**. A
   mesma tela de pagamento, dois números. **2 dos 3 atletas do bh2 não pagaram** — não
   ignoraram o pedido, o app disse que não havia o que pagar.
2. **O texto de consentimento já tinha sido alterado em produção sem versão e sem
   re-aceite.** Em 05/08/2026 (`git show 2a8938d`, o último commit a tocar o `App.jsx`
   antes do último aceite) ele dizia *"Não coletamos **CPF**, endereço, e-mail ou dados
   financeiros"*; hoje diz *"Não coletamos endereço, e-mail ou dados financeiros"*. A
   palavra **CPF foi apagada quando o app passou a coletar CPF**. **15 pessoas seguram
   esse recibo**, e ele resolve para um texto oposto ao que leram, justamente sobre o
   dado mais sensível. *(Atenuante conferido por mim no banco: nenhum dos 15 tem CPF
   guardado; os 3 que deram CPF têm consentimento específico versionado, com data e IP.
   O incoerente é o recibo, não a prática.)*
3. **Nasce `atletas.privacidade_versao`** + a constante `PRIVACIDADE_VERSAO =
   "privacidade-2026-10-v1"` nas **três** pontas (`src/App.jsx:92`,
   `athlete-action`, `login-atleta`), **carimbada pelo servidor** — não pelo cliente,
   ao contrário do `cpfConsentVersao`. Os 15 antigos **ficam NULL de propósito**:
   preenchê-los seria inventar um fato.
4. **`PARTICIPAR` passa a colher aceite de privacidade** — antes não colhia **nenhum**
   (`grep aceite_lgpd` no `login-atleta` dava zero). Quem entrava num 2º circuito
   carregava o recibo da inscrição original. Foi o que aconteceu com os 3 atletas do
   bh2: recibo de **julho**, e CPF dado em **outubro** por este caminho. Agora é
   **fail-closed** (400 `aceite_privacidade_obrigatorio`).
5. **A inscrição vai de 3 passos para 2**, e o **PIN passa a ser criado no fim**, com
   os próximos passos numerados na tela.

#### O QUE ELE VAI NOTAR

O atleta do bh2 passa a ver **R$ 50,00**, o mesmo número do painel. A inscrição tem
**um passo a menos** e termina criando o PIN. Quem entra num 2º circuito passa a ver
**uma caixa de aceite de privacidade** e não consegue concluir sem marcá-la.
**No BH nada muda** — ele encerrou, e `meses_temporada` dele segue `null`.

#### O QUE SOBE — QUATRO PEÇAS, NESTA ORDEM

| # | Peça | De → Para | Por que nesta posição |
|---|---|---|---|
| 1 | `docs/migracoes/2026-10-11-preco-por-circuito.sql` | cria `preco_temporada_atleta(uuid,uuid)`; **mantém** a de 1 arg | Puramente **aditiva**. A de 1 argumento fica de pé porque o `login-atleta` v11 no ar a chama — apagá-la aqui derrubaria o preço de todos até a v12 subir |
| 2 | `docs/migracoes/2026-10-11-versao-do-consentimento.sql` | `alter table atletas add column privacidade_versao` | **Tem de preceder os dois edges**: o `COLS` do `login-atleta` v12 **nomeia** a coluna, e o `INSCREVER` do `athlete-action` v24 **escreve** nela. Subir o edge antes da coluna quebra a leitura do login |
| 3 | **APP** (`git push` → Vercel, ~1 min) | `0cdb524` + estes 6 arquivos → commit novo | **O servidor passou a EXIGIR mais** ⇒ app primeiro (regra do `CLAUDE.md`). Conferido por mim, não presumido: a v12 recusa `PRECO` sem `circuitoId` (400) e `PARTICIPAR` sem `aceiteLGPD` (400) — e o app `0cdb524` que está no ar **não manda nenhum dos dois**. Subir a v12 antes do app quebraria a tela de preço e o `PARTICIPAR` |
| 4 | `npm run motor:publicar -- login-atleta` | **v11 → v12** | Último dos que exigem. O app novo já manda `circuitoId` e `aceiteLGPD`; o motor v11 **ignora** campos que não conhece, então o app novo tolera o motor velho (inerte: o preço segue errado até este passo) |
| 5 | `npm run motor:publicar -- athlete-action` | **v23 → v24** | Tolera os dois lados: só acrescenta o carimbo ao `insert` do `INSCREVER`. Pode ir junto com o 4 |

Depois de **cada** função: `npm run motor:conferir` (tem de dar `0 divergencias`).

⚠️ **ANTES DO PASSO 1, salvar o fonte do ar** de `login-atleta` e `athlete-action` em
`docs/backups/motor-no-ar-2026-10-12/` — **não há rollback de Edge Function**, e a
`login-atleta` v11 **nunca foi publicada deste repositório** (ver a entrada de 03/10:
o `entrypoint_path` dela aponta para este repo desde 29/09, mas a v11 é de 28/09).

#### CONFERÊNCIA DEPOIS DE SUBIR (o número tem de bater com o do painel)

```sql
select ca.circuito_id,
       preco_temporada_atleta(ca.atleta_id, ca.circuito_id) as atleta_ve,
       (select valor_temporada from circuitos where id = ca.circuito_id) as admin_ve
from circuito_atletas ca
where ca.circuito_id = (select id from circuitos where slug = 'bh2');
-- esperado: preco_final_cent = 5000 nos três, admin_ve = 5000

select privacidade_versao, count(*) from atletas group by 1;
-- esperado NO MOMENTO DA SUBIDA: 15 linhas NULL, nenhuma com versão
```

#### RISCO E VOLTA ATRÁS

- A migração 1 é aditiva: reverter é `drop function preco_temporada_atleta(uuid,uuid)`.
- A migração 2 é aditiva e **sem grant ao `anon`** — medido: `atletas` tem grant
  **coluna a coluna**, então coluna nova **não** é herdada pelo visitante e **não**
  dispara a armadilha nº 1. Reverter é `alter table atletas drop column
  privacidade_versao` (perde os carimbos novos).
- App: `git revert` do commit e novo push.
- Edges: **não há rollback** — "voltar" é republicar o fonte salvo no backup acima,
  criando v13/v25. O número sempre sobe.

#### ⚠️ DECISÃO QUE PRECISA DO JULIANO, E NÃO ESTÁ NAS QUATRO PEÇAS

O **`admin-action` fica em v65** nesta onda — e a v65 **é a que ignora
`meses_temporada`** (ver o episódio na entrada de 03/10 abaixo e em `CLAUDE.md`,
Armadilhas). O conserto já está **commitado no fonte** desde `9da18e4` e **nunca foi
publicado**. Enquanto o `admin-action` não for a **v66**, a tela de meses que já está
no ar continua respondendo **"✓ Meses salvos"** sem salvar nada. **Com a 1ª etapa em
01/11/2026, isto desloca o prazo de rodadas de atletas reais.** Subir junto é uma
peça a mais na ordem (pode ser a de nº 5, pois o app no ar já manda o campo e a v66
passa a **aceitá-lo** — o servidor passa a *aceitar* mais, não a exigir), e é decisão
dele, não minha.

---

### 2026-10-03 — ✅ **NO AR**: os 7 passos da onda do 2º circuito, a queda de 9 minutos, e a tela dos meses

> 📌 **Entrada escrita retroativamente pelo Curador em 12/10/2026.** Ela **faltava**:
> a publicação de 03/10 vivia só na **mensagem do commit `cdf8372`** e no
> `docs/ROTEIRO-PUBLICAR-onda-2o-circuito.md`, e **não** neste arquivo — enquanto a
> entrada de 29/09 (então a do topo) seguia afirmando *"⛔ NADA DISTO ESTÁ NO AR …
> admin-action v64, athlete-action v22, circuito-dados v4, anonimizar-atleta v2"*.
> Quem abrisse o CHANGELOG entre 03/10 e 12/10 lia as **versões erradas** do que está
> no ar. É a regra 5 do `CLAUDE.md` (*"registrar no `docs/CHANGELOG.md` com a versão
> da função que subiu"*) não cumprida. Corrigido aqui.

**PUBLICADO EM 03/10/2026** (declarado em `cdf8372`, e **reconferido ao vivo por mim
em 12/10/2026** com `npm run motor:listar`):

| Função | Subiu | Conferido ao vivo 12/10 | `updated_at` real |
|---|---|---|---|
| `circuito-dados` | v4 → **v5** | **v5** ✓ | 03/10 07:26:39 |
| `anonimizar-atleta` | v2 → **v3** | **v3** ✓ | 03/10 07:26:54 |
| `admin-action` | v64 → **v65** | **v65** ✓ | 03/10 **07:27:49** |
| `athlete-action` | v22 → **v23** | **v23** ✓ | 03/10 07:28:24 |
| `backup-clube-tenis-mesa` | v6 → **v7** | **v7** ✓ | 03/10 07:29:38 |
| APP | `4b4b740..fe6f921` (Vercel) | hoje em **`0cdb524`** (`origin/main` = `HEAD`) | — |
| migração | `2026-10-01-fechar-acesso-dado-saude.sql` aplicada | — | — |

`npm run motor:conferir` deu `0 divergencias` depois de **cada** função. Produção
intacta: 15 atletas, 15 vínculos, 34 partidas, 12 pagamentos, 5 solicitações,
**0 linhas com texto de saúde**. O pacote no ar foi conferido por **identidade de
conteúdo**, não por inferência de versão.

**O passo 7 do roteiro estava errado, e o erro é instrutivo:** `revoke select
(coluna)` **não** remove um grant de **TABELA**. O `anon` tinha SELECT na tabela
inteira ⇒ o SQL **reportou sucesso e não fez nada** (`has_column_privilege` seguiu
`true`). *Sucesso sem efeito, em produção* — pego pela conferência, não pelo retorno
do comando. É a mesma família do "verde vazio" que a onda inteira perseguiu, agora do
lado do banco. O que funcionou: tirar o grant de **tabela** e devolver só as 14
colunas que o app lê.

#### ⛔ PRODUÇÃO FORA DO AR POR 9 MINUTOS — 03/10/2026, 20:55

Não estava registrado em lugar nenhum além da mensagem de `43a55f8`. **A armadilha
nº 1 do `CLAUDE.md` disparou de verdade, pela segunda vez** (a 1ª foi 07/09/2026):
acrescentar a coluna `circuitos.meses_temporada` fez **toda** tela responder
`permission denied for table circuitos` (42501), porque `db.getConfig()` lia
`circuitos?id=eq.X` **sem lista de colunas** ⇒ `SELECT *` ⇒ o `anon` tem grant **por
coluna** nessa tabela ⇒ coluna nova nasce sem grant ⇒ o PostgREST recusa a leitura
**inteira**.

**O Supervisor do Admin apontou exatamente este ponto em 29/09** — *"o `db.getConfig()`
é o último `circuitos?id=eq.X` sem lista de colunas"* — e a resposta de então foi
*"não consegui demonstrar quebra, então classifico como endurecimento, não como
defeito"*. Foi demonstrado quatro dias depois, em produção. **Lição registrada em
`docs/GOVERNANCA_AGENTES.md`:** *"não consegui demonstrar" mede a sonda, não a
ausência do defeito.*

**Consertos (`43a55f8`, no ar):** `getConfig` passou a **nomear as 25 colunas**;
grant imediato em `meses_temporada` às **20:58**; as três escritas de
`solicitacoes_wo` ganharam `return=minimal`.

⚠️ **E o grant das 20:58 não tem arquivo de migração.** Conferido por mim no banco em
12/10: a coluna `circuitos.meses_temporada` existe, o `anon` **tem** SELECT nela, e
existe o CHECK `meses_temporada_valido` — **mas não há nenhum `.sql` em
`docs/migracoes/` que registre nada disso** (a pasta tem 3 arquivos, nenhum sobre
meses). Mudança de schema em produção sem registro versionado; ver ROADMAP **1.9**.

**Depois de `fe6f921` o app ainda andou e foi empurrado** (`origin/main` = `HEAD` =
`0cdb524`, conferido por mim): `7f8a42f` (o botão de criar circuito passa a dizer o
que falta — **achado em uso real pelo Juliano**, não pela auditoria, depois de 8
duplas passarem pela tela), `696b220` (os dois cards do Painel que se contradiziam),
`43a55f8` (acima) e `0cdb524` (a tela dos três meses). **`git push` é publicar** ⇒
**tudo isso está no ar.**

⚠️ **E é aí que nasce o episódio dos meses** — detalhe completo em `CLAUDE.md`,
Armadilhas, e no ROADMAP **1.3**. Em uma linha: o **app** da tela dos meses está no
ar; o **motor** que entende o campo (`9da18e4`, 03/10 **20:55:39**) é **13h28
posterior** ao deploy da `admin-action` v65 (03/10 **07:27:49**) e **nunca subiu**.

---

### 2026-09-29 (noite) — ⛔ NO FONTE, **NÃO NO AR**: as quatro rodadas de guardiões, os dois NO-GO e as decisões do Juliano

> ⚠️ **CORREÇÃO DO CURADOR, 12/10/2026 — O PARÁGRAFO ABAIXO FICOU FALSO EM 03/10.**
> **Tudo isto FOI PARA O AR em 03/10/2026** (ver a entrada de 2026-10-03 acima), e
> este bloco seguiu nove dias afirmando o contrário, no **topo** do arquivo. As
> versões citadas abaixo (**v64 / v22 / v4 / v2 / v6**) são as de **antes** de 03/10:
> hoje são **v65 / v23 / v5 / v3 / v7**, conferidas ao vivo por mim. O texto fica
> como registro do que era verdade em 29/09 — **não o leia como o estado de hoje.**

⛔ **NADA DISTO ESTÁ NO AR.** Declarado em todos os oito commits ("Nada no ar") e
inalterado desde a entrada anterior: o que os atletas usam agora é **`admin-action` v64**,
**`athlete-action` v22**, `login-atleta` v11, `comprovante-url` v3, **`circuito-dados` v4**,
**`anonimizar-atleta` v2**, `despachos-do-dia` v6. O front também está só no fonte (sem push).
*(As versões não foram reconferidas ao vivo nesta entrada — o que há é a declaração dos
commits. Rode `npm run motor:listar` antes de agir.)*

**Oito commits, não seis.** `707c40f` → `7965020` → `0bdc380` → `e8dc069` → `5bc6703` →
`5dfd7b6` → `f458e48` → `434b16d` → `60ccc86`. **Bateria: 1357 asserções, 0 falhas**, 13
seções, saída 0 — medido pelo Supervisor de Curadoria em `60ccc86` (era 1149 em `707c40f`:
**+208 em uma noite**). Build OK declarado nos commits.

⚠️ **A LISTA DO QUE PRECISA SUBIR CRESCEU DE DUAS PARA CINCO PEÇAS, E A ORDEM MUDOU.**
A entrada anterior (de `707c40f`) diz *"app primeiro, motor depois"* com duas funções.
**Isso está superado** — corrigido abaixo, no lugar certo. A ordem final, **confirmada por
dois guardiões sem conflito** em `434b16d`:

> **1º `circuito-dados` · 2º `anonimizar-atleta` · 3º `admin-action` · 4º `athlete-action` ·
> 5º APP · 6º `backup-clube-tenis-mesa` · 7º A MIGRAÇÃO** — e os passos **4 e 5 seguidos,
> sem intervalo**.

⚠️ **A LISTA CRESCEU DE NOVO EM 01/10/2026 — DE CINCO PARA SETE PASSOS**, e os dois novos
são omissões que a rodada de supervisores achou:

- **6º `backup-clube-tenis-mesa`** — é a **sexta função** da onda, e eu tratei a onda como
  cinco durante um dia inteiro. Ela **apaga arquivos**, ganhou 38 linhas (a retenção de 6
  meses que o Juliano aprovou), não tinha cópia do que está no ar, não tinha teste e não
  estava no registro. A v6 do ar é de 10/07/2026 ⇒ **`git push` sozinho publicaria a
  promessa de 6 meses com nada cumprindo ela.** Achado dos Supervisores de Confiabilidade
  e Jurídico.
- **7º `docs/migracoes/2026-10-01-fechar-acesso-dado-saude.sql`** — revoga o SELECT de
  `anon` nas colunas `justificativa` e `comprovante_url` de `solicitacoes_wo` (dado de
  saúde, art. 5º II). **TEM de ser o último.** O app que está no ar lê a tabela sem
  nomear coluna, e o PostgREST recusa a leitura INTEIRA quando a chave perde acesso a
  uma coluna pedida — a armadilha que derrubou o app em 07/09. O arquivo traz a
  conferência de que o passo 5 já subiu: na tela de Pendências, o texto da justificativa
  tem de aparecer **depois** de um "Carregando a justificativa…"; se aparecer na hora, o
  app no ar ainda é o antigo.

  O texto em si **já foi saneado em 30/09** (o Juliano rodou os quatro comandos; conferido
  por mim: 0 linhas com texto, 7 partidas com o rótulo neutro, cópia em
  `arquivo_wo_justificativas` com RLS ligada e nenhuma policy). A migração fecha a
  **porta**; a sala já está vazia.

O que mudou o raciocínio: a `anonimizar-atleta` tem dependência do app **na direção
contrária** (a tela nova promete o que a v2 do ar não faz), e publicar a
`anonimizar-atleta` **leva junto a liberação de CORS do localhost** — carga extra
declarada. Erro de ordem meu, corrigido pelo Guardião de Confiabilidade em `5dfd7b6`.
**Nenhuma das cinco foi publicada deste repositório para `circuito-dados` e
`anonimizar-atleta` ⇒ `git checkout` NÃO é rollback delas**; os fontes do ar estão em
`docs/backups/motor-no-ar-2026-09-29/`.

#### As quatro rodadas de guardiões — e os DOIS NO-GO

| Rodada | Árvore | Vereditos |
|---|---|---|
| 1ª (`7965020` + `0bdc380`) | `707c40f` | **8 duplas**: 7 GO-com-condições, 1 GO limpo, **nenhum NO-GO** |
| 2ª (`5dfd7b6`) | `5bc6703` | 4 guardiões: 3 GO-com-condições e **1 NO-GO** |
| 3ª (`f458e48`) | `5dfd7b6` | 4 guardiões: 3 GO-com-condições e **1 NO-GO novo** |
| 4ª (`434b16d`) | `f458e48` | 4 guardiões: **1 GO limpo** (Segurança) e 3 GO-com-condições, 1 bloqueante. **Os dois NO-GO caíram**, verificados nos dois sentidos pelos próprios guardiões que os deram |

**NO-GO nº 1 (Guardião de Regulamento, 2ª rodada) — texto de regulamento que virou
falso.** O rodízio novo foi aplicado só ao modo *sorteio* (`if (pareamento !== "grupos")`)
e o Cap. 03 do `vB-01` ficou prometendo *"sem repetir adversário"* para **os dois** modos.
Ele mediu **37 repetições em 400 temporadas** de 8 atletas no modo grupos **com o roster
estável** — e o texto culpava a mudança de elenco. Era **regressão de veracidade** em
relação ao `707c40f`, onde o texto dizia "evitando repetir" e era verdade nos dois modos.
Conserto de **texto, não de algoritmo**: a garantia do sorteio é **estrutural**, a do
grupos é **estatística**, e as duas passaram a ser ditas separadas — mais as 3 telas que
repetiam a promessa, incluindo a que o organizador lê **ao escolher o método**.

**NO-GO nº 2 (Guardião de Confiabilidade, 3ª rodada) — a exclusão de dados QUEBRAVA em
produção, depois de destruir dado.** `solicitacoes_wo.justificativa` é **NOT NULL** em
produção (conferido no `information_schema`) e o código gravava `null`. O Postgres recusa
com **23502** — e nesse ponto **já** tinham sido apagadas, sem volta: as fotos do bucket,
o CPF, as sessões, e o nome sobrescrito dentro das mensagens. A resposta dizia *"Nada foi
alterado"*. Repetir falhava sempre no mesmo ponto: **o titular perdia o CPF e as fotos e
não recebia a exclusão.** Conserto: grava o rótulo, e `COLUNAS_NAO_NULAS` no banco em
memória foi de 2 para **28 colunas reais** — a lista antiga cobria a coluna *que quebrou*,
não as que as funções *tocam*.

**A CONDIÇÃO BLOQUEANTE da 4ª rodada — dado de saúde legível pelo visitante anônimo.**
Achado do Guardião Jurídico, fechado pelo autor e **pior do que ele conseguiu provar**: o
`RESPONDER_WO` copiava o **texto inteiro** da justificativa de W.O. (texto livre onde cabe
atestado médico) para `partidas.motivo_rejeicao` — coluna com `SELECT` para `anon`, em
tabela que sobrevive ao projeto e que a anonimização nunca tocava. A política
`leitura_publica_partidas` libera qualquer partida de circuito público, **o BH é público**,
e **5 das 34 partidas já carregam `W.O. Justificado — <texto>`**. A tabela
`solicitacoes_wo` expõe ao `anon` a `justificativa`, o `comprovante_url` e os dois nomes,
pela política gêmea. **FEITO:** o motivo grava só o rótulo. **FICA PARA DECISÃO:** fechar a
leitura pública dessas colunas e sanear as 5 linhas de produção — ver ROADMAP, "Decisões
ainda em aberto".

#### As decisões do Juliano desta noite (quatro)

1. **"Não pode ter repetição de adversário"** (`e8dc069`). Entrou o **rodízio pelo método
   do círculo** (`escalaCirculo`): fixa um atleta e gira os demais, montando a temporada
   inteira de uma vez — para n atletas dá n-1 rodadas sem nenhuma repetição. Medição
   refeita, 120 temporadas completas por configuração: **8/sorteio foi de 13/120 para
   0/120**. A ordem é sorteada **uma vez por temporada**, derivada de um hash de
   (atleta + temporada/ano): estável entre o `INICIAR` e os `AVANCAR`, e muda sozinha na
   virada, **sem coluna nova**. O modo **grupos** fica no pareamento dinâmico de propósito
   (ele pareia por proximidade na tabela de pontos — um rodízio fixo contradiria o próprio
   Cap. 03). Rede de segurança: confronto já jogado cai no pareamento antigo, e há medição
   de que ela importa (12 atletas com 4 saindo: **com** a rede 0 repetições, **sem** a rede
   3 em todas as 40).
2. **"Excluir quando o cliente pedir, mas deixar claro os impactos"** (`5bc6703`), fechando
   a pendência 0.7.2. A `anonimizar-atleta` era **um único `update` em `atletas`**; hoje
   alcança `circuito_atletas` (arquiva o vínculo, tira da chave e **revoga o recibo de
   consentimento**), `atleta_sessao` (encerra as sessões) e `atleta_documento` (apaga o
   código do CPF, a data de nascimento e os dados do responsável legal). **O preço, escrito
   na tela ANTES de o titular confirmar:** sem o código do CPF a trava de duplicata deixa
   de reconhecê-lo — ele volta como **cadastro novo**, e um banimento por fraude (que o
   regulamento declarava permanente) deixa de ser aplicável automaticamente. O Cap. de
   Fraude parou de prometer banimento permanente **automático**. E o titular **pode
   cancelar** o pedido enquanto pendente (art. 18, IX) — resolve junto o ROADMAP 0.7.3.
3. **"Pode nascer de qualquer uma das formas, o admin decide quando abrir"** (`e8dc069`) —
   ou seja, **público e privado têm de funcionar igual**. Isso derrubou a solução anterior,
   que só cobria o privado, e **resolveu por caminho 2** a decisão que a entrada anterior
   deixou em aberto: a leitura de circuito não-BH passa pelo **porteiro**
   (`circuito-dados`), que roda com service role e já devolvia `wo_culposos_temporada`.
   **Sem reverter a decisão da fase 4C** (a coluna continua sem grant ao `anon`). O
   porteiro ganhou caminho para o **PIN do super-admin**, que faltava — num circuito
   privado ele levava 403, o app caía em silêncio na leitura anônima e lia zero, então a
   correção do Bloco 2 era inerte justamente para o dono da plataforma —, com o **mesmo
   freio de tentativas** do `admin-action`.
4. **Retenção dos backups: 6 meses** (`60ccc86`). A `backup-clube-tenis-mesa` **não tinha
   regra de retenção nenhuma**: medido antes de escrever, 109 arquivos, o mais antigo de
   11/07/2026, crescendo sem limite. A conta é **pela data no nome**, não por `created_at`
   (o arquivo do dia é sobrescrito), e nome fora do padrão **não** é apagado. A frase
   entrou na política de privacidade com a redação do Jurídico — os dois andam juntos,
   porque *"escrever um prazo que não se cumpre é pior que não ter a frase"*.
   ⚠️ **Inerte hoje:** o corte cai em 29/03, só começa a morder em janeiro de 2027.

#### O que mais foi corrigido, por família

**Dado pessoal e LGPD.** As **fotos órfãs**: cada troca de foto deixava a antiga num bucket
**público** — 23 arquivos para 13 atletas, **10 rostos publicamente acessíveis que nenhuma
linha do banco aponta**, um atleta com seis. Não é defeito de exclusão, é de **minimização**
(art. 6º, III). O `uploadFotoAtleta` passou a apagar as anteriores; **a limpeza dos 10 que
já existem precisa da chave de serviço e vai por comando, autorizada por ele**. A exclusão
**mentia quando falhava**: os `delete` não checavam erro e rodavam **depois** do update que
anonimiza, então uma falha deixava o CPF, destruía a identidade, respondia `sucesso: true`
e — pior — `exclusao_solicitada_em` já tinha sido zerado, **o pedido sumia da fila do
admin**. Hoje tudo o que pode falhar roda antes, cada falha aborta inteira e o pedido
**fica** na fila (6 caminhos vermelhos testados). Mais: o nome sai de `mensagens_enviadas`
(288 linhas, **117 delas mensagens de terceiros que citam o titular**) e de
`solicitacoes_wo`, a **justificativa** do W.O. é apagada, e `pin_hash`/`bio_cred_ids`/
`cpf_verificado` saem junto. A varredura de nomes ganhou **fronteira de palavra** — há um
atleta "Juliano" em produção, e sem isso excluir um "Juliano" corromperia o registro de um
"Juliano Silva".

**Isolamento do BH — os dois lados.** A `promoverIdentidadeGlobal` que o `707c40f`
introduziu punha o atleta do circuito novo **dentro do roster do BH**, e o Guardião
Jurídico provou rodando o `INICIAR_ETAPA` do BH, que pareou os intrusos contra atletas do
BH. O remédio de uma linha não bastava; a correção é no **leitor** —
`semIntrusosDeOutroCircuito` no roster, no teto e na fila. Depois o Guardião de Segurança
mediu o lado da **escrita**: `EXCLUIR_ATLETA` com o BH selecionado e id de atleta de outro
circuito respondia **200** e apagava o atleta, levando os vínculos por cascade —
**irreversível**. O pulo cego virou **fallback**: tem vínculo com outro e não com o BH ⇒
não é do BH. As duas correções recusam **zero** operações de hoje (15 atletas, 15 vínculos).
E a promoção **não tinha guarda de LGPD**: quem pediu exclusão era reativado por uma
aprovação de rotina.

**O que o autor declarou consertado e não estava.** No Sistema A, trocar um W.O. de culposo
para justificado **não devolvia o ponto** (o ramo dava `return` antes de recontar) — o
atleta ficava a uma falta da suspensão do Cap. 07 por uma falta que o organizador
perdoou. E corrigir **quem** faltou deixava a falta lançada para as **duas** pessoas: a
derivação era idempotente por atleta, não **por partida**.

**A tela do organizador num circuito de PONTOS** (`0bdc380`). A aba "Config" que o painel
pós-criação mandava abrir **não existe**; o circuito criado não aparecia no seletor sem
F5; a tela de aprovação pedia **rating** e a mensagem de WhatsApp anunciava "Rating
inicial: X" (**5ª superfície** da família, e a que dispara na hora de aprovar); o botão
"Justificado" mandava `aplicar(null, null)` e o motor devolvia **400**; o painel de W.O.
dizia "−15/+8" e "o ausente não perde pontos" (no B é 0/2, e o `a_favor` **conta** para a
suspensão); "Pareamento por Rating", "Processar rating", "Fase: Inscrições abertas" com as
inscrições fechadas. Mais o **bloqueio que faltava para o 1º atleta**: com **um** circuito
o `onAthleteLogin` não apontava o app para ele — o atleta aprovado entrava, caía no BH, via
ranking do BH, "Meus Jogos" vazio, um card pedindo que aceitasse o **regulamento do BH**, e
no primeiro refresh levava logout silencioso. Ou seja: *"não consegue entrar"* tinha virado
*"entra e não chega a lugar nenhum"*. E o **aviso do 1º W.O. injustificado**, que o Cap. 07
do `vB-01` promete e **não existia** — o atleta podia ser suspenso no 2º sem nunca ter sido
avisado do 1º, e é texto que ele assina.

**O instrumento — quatro falhas, e a resposta deixou de ser remendo.** (a) O cenário
"RODANDO os dois sistemas" **rodava o Sistema A duas vezes**: usava `circuito(BH, …)` e o
`getSistema()` devolve "A" para o BH por cravação. Os rótulos `[B]` eram falsos e o ramo do
W.O. no modelo de **pontos** era código morto para a bateria — quatro sabotagens passavam
verdes. (b) O banco em memória não modelava o `DEFAULT false` de
`rejeitado`/`validado`/`calculado`: qualquer cenário que gerasse partidas **pelo motor** e
chamasse `PROCESSAR_RODADA` recebia `{processadas: 0}` e passava verde **sem processar
nada**. (c) O `*` no topo do `projetar()` **desligava a projeção inteira**, e o embed nunca
era projetado por dentro — o Guardião de Segurança sabotou o porteiro para devolver
`telefone` e `pin_hash` de todos os atletas e a bateria ficou **VERDE**; toda asserção "esta
ação devolve só X" que passasse por um JOIN estava improvada, **inclusive as que protegem
a Regra 2**. (d) A resposta, proposta pelo Guardião de Segurança e melhor que a do autor:
**`projetar` LANÇA ERRO em forma de select que não modela** — fail-closed em vez de
generosidade silenciosa, o que fecha a **classe**, não o caminho. E marcar a exceção **não
bastou**: um `try/catch` comum da função sob teste a engole igual, então a violação também
fica **registrada** e o `placar()` derruba o arquivo no fim, engolida ou não.

**Portões que nasceram faltando.** O `circuito-dados` era a **única das cinco peças sem
asserção comportamental** — e está no ar com `verify_jwt = false`: dois guardiões,
separados, sabotaram o PIN dele para aceitar qualquer valor e tiraram o freio
anti-força-bruta, e a bateria ficou **verde** nas duas. Hoje ele roda na bateria. O
`SOLICITAR_EXCLUSAO`/`CANCELAR_EXCLUSAO` também não rodava em teste nenhum — e o buraco era
grave: `athleteId` vinha do payload e **os ids são públicos no ranking**, então qualquer um
ligava e desligava o estado de LGPD de qualquer um, em silêncio, inclusive para **travar** a
`promoverIdentidadeGlobal` e fazer com que a vítima nunca mais fosse aprovada em circuito
nenhum. E a **fronteira de palavra** da varredura de nomes estava em **dois lugares
independentes**: sabotar um deixava o outro intacto e a bateria ficava verde nos dois
casos — mesma lição da `janelaRenovacao` e da `idsNoRankingFinal`, e virou **uma** conta.

**Erros do autor, declarados por ele.** (1) Ao consertar a auto-validação, transformou
`payload.circuitoId` — decorativo no `ENVIAR_PLACAR` — em **parâmetro de decisão sem
validar a origem**: o atleta declarava `circuitoId: <BH>` e a partida do circuito dele se
auto-validava, passando por cima do botão do organizador. Hoje o circuito vem **da
partida**. (2) Escreveu `state.pareamento` em duas telas, e **o campo não existe no
`INIT`**: não quebraria nada (`undefined` cai no ramo do sorteio), mas a tela diria
"sorteio aleatório" num circuito de **grupos**, calada — o build passa, o `no-undef` passa,
e a bateria não executa o `App.jsx`. Mesma **família** do `sistemaAtivo={sistemaAtivo}` de
13/09 que deu tela branca, *"só que aquele explodia e este MENTE, que é pior"*. Virou
`PAREAMENTO_ATIVO` mais uma asserção nova: **nenhum campo lido como `state.X` sem estar
declarado no `INIT`** (medido: 29 declarados, 27 lidos, zero fora). (3) Declarou uma
sabotagem "benigna" — inverter a ordem do modo grupos *"só muda quem leva o bye com
ímpar"* — e usou isso para **não criar portão**. O Guardião de Regulamento mediu com 9
atletas: **nenhum par da rodada 1 sobrevive**, os pares mudam em todas as rodadas, e o bye
passa a rodar pelo **topo** da tabela — o que é efeito de competição, porque o bye vale 1
ponto e a vitória 2, e benchar o topo nega aos líderes a chance de somar 2. (4) Corrigiu um
comentário próprio que afirmava preservar a decisão da fase 4C: preservou o **mecanismo**,
não o **resultado**. (5) Consertou o **servidor** (que parou de copiar o texto de saúde para
`partidas.motivo_rejeicao`) e deixou o **reducer otimista do app fabricando o mesmo texto
na tela** — local, some no F5, mas o app mostrava o que o servidor deliberadamente não
guarda. (6) Das quatro decisões que levou ao Juliano, **duas não eram decisão** — eram
trabalho dele mal rotulado.

**Texto e regulamento (regra 7 cumprida em todas).** O `vB-01` foi conferido no banco e
tem **zero aceites** em cada uma das edições, então elas são no lugar, sem versão nova. O
Cap. 03 teve **três redações no mesmo dia**, e as três estão registradas no comentário do
motor: (1) prometia sem condição e era falso; (2) culpava a queda de roster e também estava
errado — acontecia com o grupo completo; (3) o motor mudou e a promessa passou a ser
verdade no sorteio. Alinhados junto: o resumo do portão do aceite (que ainda prometia
*"→ sorteio"*, removido do Cap. 09 em 27/09 — a correção de então pegou o regulamento e o
`.md` e esqueceu o texto do **consentimento**), a tela de criação, a tela de iniciar etapa,
e o **roteiro de teste manual**, que mandava **não** marcar falha numa repetição — ou seja,
mandava aprovar o defeito que o Cap. 03 hoje proíbe. Mais: o rodapé do ranking trocou
"culposos" (palavra do banco) por "injustificados" (palavra do regulamento) e passou a
listar os 6 critérios em vez de 4; o banner do ranking vazio trocou "validada/confirmado"
por "processada"; a rotação do bye parou de prometer em absoluto (o entrante tardio
escapa); *"Nada foi salvo"* era **parcialmente falso** (o IP do rate-limit fica); e as ações
de exclusão ganharam frase de sessão própria, porque reusavam a do re-aceite e o titular
era mandado logar *"para confirmar o aceite"* ao **pedir exclusão**.

**A condição irreversível, fechada** (`0bdc380` e `5dfd7b6`).
`docs/backups/motor-no-ar-2026-09-29/` com o fonte **do ar**, baixado pela API do Supabase
— não copiado do repositório: `admin-action` v64 (md5 `2fefff57e8a2f78cbb5d85e3509d7ac4`),
`athlete-action` v22 (md5 `099b94a294dfd8ef97f18b02ae8f2517`), os dois **byte-idênticos** ao
commit `16cdf58` por `diff`, mais `circuito-dados` v4 e `anonimizar-atleta` v2 (nenhuma das
duas publicada deste repositório) e um LEIA-ME com os comandos exatos de reversão.

**Funções novas no motor:** `escalaCirculo` (o rodízio), `semIntrusosDeOutroCircuito`, e o
`recontarEnvolvidos` dentro do `APLICAR_WO`. **Nenhuma ação nova no `switch`** — seguem
**46** (reconferido em `60ccc86`).

**Pendências que esta onda abriu** — todas em `docs/ROADMAP.md`, "Decisões ainda em aberto"
e "Dívidas declaradas": fechar a leitura pública do dado de saúde (pede **migração**, e é a
armadilha que já derrubou o app); sanear as 5 linhas de `partidas.motivo_rejeicao` em
produção; apagar as 10 fotos órfãs (pede chave de serviço); o freio de tentativas **sem
escopo por IP**; o `APLICAR_WO` que **não valida** se o faltoso é da partida; o organizador
**não-super** no BH; a asserção da exclusão que só vê **um** circuito; os **três caminhos**
da projeção do banco falso ainda abertos; e o `vA-nc-01` ainda sem documento gerado.

---
### 2026-09-29 (tarde) — ⛔ NO FONTE, **NÃO NO AR**: a auditoria multi-circuito, em quatro blocos

⛔ **NADA DISTO ESTÁ NO AR.** Conferido ao vivo pelo Curador em 29/09/2026 com
`npm run motor:listar`: o que os atletas estão usando agora é **`admin-action` v64**,
**`athlete-action` v22**, `login-atleta` v11, `comprovante-url` v3, `circuito-dados` v4,
`despachos-do-dia` v6. A auditoria mexeu em **`admin-action` e `athlete-action`**, então
**o fonte destas duas está à frente do ar** — antes de investigar qualquer bug do motor,
é a v64/v22 que está rodando, não o arquivo do repositório. O front também está só no
fonte (sem push).

**Commits congelados:** `16cdf58` (tela) → `f1cd61c` (bloco 1) → `6266f11` (bloco 2) →
`707c40f` (bloco 3). **Bateria: 1149 asserções, 0 falhas** (era 1011 antes da onda).
Build OK. Produção intocada: 15 atletas, 15 vínculos, 34 partidas, hash de competição
`a9d58024792ff6be24b821d85f6793fe`.

**A tela — o que o estado carregava de um circuito para o outro** (ROADMAP 0.10.32,
só `src/App.jsx`):
- a **chave PIX** de um circuito podia ser gravada no outro, e ela **sai por WhatsApp**
  na mensagem de renovação. Conserto: `key={circuitoSelId}` no painel inteiro;
- `trocarCircuito` falhava em silêncio e os **Despachos do Dia** processavam a rodada do
  circuito **errado** — `PROCESSAR_RODADA` não se desfaz. Agora devolve booleano e quem
  chama aborta;
- a **agenda de telefones** não era invalidada na troca; salvar a edição gravava
  `telefone: ""` na tabela **global** `atletas`, que é a **credencial de login** em todos
  os circuitos. Agenda invalidada, mais guarda que recusa salvar telefone vazio;
- a categoria "Convocação Torneio" aparecia em circuito sem torneio.

**Bloco 1 — o que corrompia dado** (`f1cd61c`; `admin-action` + `athlete-action`):
- `AVANCAR_RODADA` caía num `|| "key_1"` — a chave **do BH** — quando o circuito não
  tinha chave. Agora recusa com 409;
- `ENVIAR_PLACAR` lia `configuracao` id=1 (a tabela legada do BH) para decidir
  auto-validação em **qualquer** circuito; com o BH ligado (o estado de produção) o
  circuito novo auto-validava sem ter como desligar;
- o `mirrorSazonal` do `athlete-action` era best-effort **sem exceção**, e em circuito
  não-BH ele é a **única** escrita: o re-aceite respondia `sucesso: true` **sem gravar o
  recibo de consentimento**, e a inscrição deixava o atleta **órfão** dizendo "inscrição
  feita". Agora o erro sobe, a inscrição é desfeita, e a mensagem diz que nada foi salvo;
- `NOVA_TEMPORADA` montava o ranking final com `validado && !rejeitado` e a tela com
  `calculado && !rejeitado`: **quem fazia a temporada em W.O. sumia do histórico** e
  todos abaixo subiam uma posição, permanentemente. Virou uma conta só,
  **`idsNoRankingFinal`**, nos três lugares.

**Bloco 2 — o que contradizia o regulamento** (`6266f11`; motor + tela + o documento):
- o **número de W.O. injustificados** nunca chegava à tela em circuito não-BH (ele é
  sazonal e os dois adaptadores do app o descartavam), matando o **2º desempate do
  Cap. 09** e o painel de suspensão do **Cap. 07**;
- o contador era **acumulado** e nunca decrementava — três caminhos suspendiam por
  2 faltas quem tinha uma só. Agora é **derivado** das partidas
  (**`recontarWoCulposos`**), idempotente por construção;
- **mudança de regra do `vB-01`:** o Cap. 03 prometia *"sem repetir adversário na
  temporada"*, em três lugares, e o motor trata repetição como **penalidade**, não
  proibição. Medido em 120 temporadas por configuração: **8 atletas/sorteio → 13 em 120
  com uma repetição**; 8/grupos, 9, 10 e 12/sorteio → 0 em 120. Texto corrigido para
  *"evitando repetir"*, com a explicação de quando repete. **Regra 7 cumprida:** o
  `vB-01` foi conferido no banco e tem **zero aceites**, então a edição é no lugar, sem
  versão nova. `docs/REGULAMENTO_vB-01.md` regenerado pelo
  `scripts/gerar-regulamento.mjs`;
- o **motor de pareamento do Sistema B** ganhou cobertura — era o maior buraco da
  bateria.

**Bloco 3 — o que travava a operação** (`707c40f`; `admin-action`):
- **o atleta aprovado no circuito novo nunca conseguia entrar no app.** `INSCREVER` cria
  a linha em `atletas` com status `pendente`; `status` é **sazonal**, então num circuito
  não-BH a aprovação só escreve em `circuito_atletas` e o global fica `pendente` para
  sempre — e o `login-atleta` recusa com `cadastro_inativo` (403) em `SESSAO`,
  `PARTICIPAR` e `LOGIN_ORGANIZADOR`. No BH não aparecia porque lá o servidor grava nos
  dois lugares. **`promoverIdentidadeGlobal`** promove **só para cima**: reprovar num
  circuito não tranca a porta dos outros;
- `rating_inicial` escapava da guarda do Sistema B: aprovar alguém no circuito de
  **pontos** reescrevia o `rating_inicial` **global** da pessoa — o número com que ela
  entrou no circuito de **rating**;
- o **escopo por recurso** valia só para o organizador; com a tela num circuito e um
  `matchId` de outro, o super-admin validava, imputava resultado ou aplicava W.O. **no
  circuito errado**, em silêncio. Agora vale para ele também, nas 5 ações que recebem
  `matchId` e nas que recebem atleta. **Exceção deliberada:** no BH a checagem de membro
  não se aplica ao super-admin, porque lá a participação é a própria linha de `atletas`.
  Conferido no banco antes de apertar: 0 atletas sem vínculo, 0 partidas sem circuito.

**Funções novas no motor** (todas em `admin-action`): `idsNoRankingFinal`,
`recontarWoCulposos`, `promoverIdentidadeGlobal`, `byesDaTemporada`, `entradaPermitida`.
Nenhuma ação nova no `switch` — seguem **46**.

**Ordem de subida, quando o Juliano autorizar** ⛔ **— SUPERSEDIDA, NÃO SIGA ESTE
PARÁGRAFO.** Ele valia para as duas funções desta onda. A onda seguinte (29/09, noite)
acrescentou `circuito-dados` e `anonimizar-atleta` e **invertiu a posição do app**, porque a
`anonimizar-atleta` tem dependência do app na direção contrária. A ordem em vigor é a da
entrada de 29/09 (noite): **1º `circuito-dados` · 2º `anonimizar-atleta` · 3º `admin-action`
· 4º `athlete-action` · 5º APP**, com os passos 4 e 5 seguidos. O raciocínio de então, para
registro: o
servidor passou a **exigir mais** (recusa 409 sem chave, escopo por recurso, inscrição
desfeita quando o vínculo falha) **e** o app passou a traduzir recusas novas → **app
primeiro, motor depois**. As duas funções sobem uma por vez
(`npm run motor:publicar -- admin-action`, depois `athlete-action`), e **antes da
primeira** é obrigatório salvar o fonte do ar em `docs/backups/motor-no-ar-<data>/` —
não há rollback de Edge Function.

**O que fica pendente, e é decisão do Juliano** (detalhe no ROADMAP, "Decisões ainda
em aberto"): o grant de leitura de `wo_culposos_temporada` para o visitante anônimo
(sem ele o 2º desempate do Cap. 09 continua morto em circuito **público**); o algoritmo
de pareamento do Sistema B; e o `vA-nc-01` ainda sem documento gerado.
✅ **As duas primeiras foram DECIDIDAS na mesma noite** — ver a entrada de 29/09 (noite):
o desempate foi resolvido pelo **porteiro** (`circuito-dados`), sem liberar a coluna ao
`anon`, e o pareamento passou ao **rodízio pelo método do círculo**. Só o `vA-nc-01`
continua aberto.

---

### 2026-09-29 (4ª subida) — NO AR: os quatro que travavam abrir e rodar circuitos

**NO AR desde 29/09/2026** (de acordo do Juliano: *"pode subir"*).
**App-only:** push `b4d512e..2ee6258`, bundle `index-DMcxWVqb.js`, site HTTP 200.
`git diff` de `supabase/functions/` desde o deploy anterior: **vazio** — o desempate
do Sistema B era lacuna de **asserção**, não de motor; ele já estava certo.
Versões no ar seguem `admin-action` v64, `athlete-action` v22, `login-atleta` v11,
`comprovante-url` v3.

**Dados antes e depois, idênticos** nas nove tabelas.

**Smoke no pacote publicado:** as duas redações novas de capítulo estão no bundle
(*capítulo "Estrutura das Rodadas"* e *capítulo "Como Participar"*), junto com a
"Zona de classificação" do BH e a caixa da fila de espera. A única citação numérica
que restou (*"Cap. 11"*) é a do **ramo do BH**, onde ela é verdadeira — o ramo
não-BH nomeia o capítulo.

**O que este pacote leva:**
- **0.10.23** — trocar de circuito e salvar o financeiro parou de gravar no circuito
  errado. Era a tela onde o erro custa **dinheiro**, e só existe com dois circuitos;
- **0.6.19** — os números de capítulo pararam de estar errados em circuito não-BH;
- **0.10.24** — o desempate do Sistema B passou a ter os **cinco** níveis protegidos.

**Bateria: 989 asserções, 0 falhas.** 8 mutações nesta rodada, 8 vermelhas.

---

### 2026-09-29 — MIGRAÇÃO NO AR: o `DEFAULT 80` do banco virou 100

**Aplicada em produção em 29/09/2026** (pedido do Juliano: *"pelo amor de deus,
resolver em definitivo esse tema dos 80%"*). Migração
`percentual_entrada_meio_default_100`.

As colunas `percentual_entrada_meio` de `circuitos` e `configuracao` tinham
**`DEFAULT 80`** — a regra que a decisão de 12/09/2026 aboliu. O motor foi alinhado
naquele dia (grava 100 explícito), mas o banco continuou com a regra velha esperando
a primeira linha criada por um caminho que esquecesse o campo. Agora **`DEFAULT 100`**,
conferido depois de aplicar.

**Só o default:** nenhuma linha existente foi tocada pela migração.

**O que sobra, e não consegui fazer:** o BH ainda tem `80` **gravado**. Tentei
corrigir por SQL e **a trava de escrita recusou** — e ela está certa em recusar: é
escrita em dado de produção por fora do app. É um campo na aba Financeiro.

---

### 2026-09-29 (3ª subida) — NO AR: o caminho do circuito novo

**NO AR desde 29/09/2026** (de acordo do Juliano: *"pode subir"*).
Front por push `4cf6e8b..d505f52`, bundle `index-Bh12URua.js`, site HTTP 200.
`admin-action` **v63 → v64**. `athlete-action` v22, `login-atleta` v11 e
`comprovante-url` v3 **não** foram tocados. `motor:conferir` com **0 divergências**.

**Ordem: app primeiro.** O motor passou a **recusar** onde antes respondia sucesso, e
é o app que traduz a recusa — pela regra de bolso, *o servidor que passa a exigir mais
vai depois*.

**Dados antes e depois, idênticos** nas nove tabelas.

**Smoke no pacote publicado:** baixei o bundle do ar e confirmei as cinco frases novas
— a caixa da fila de espera, o *"não é erro do app"*, o aviso de quem fica de fora da
rodada, o *"assim que houver vaga"* e a zona de classificação do BH (que não podia
sumir).

**O que este pacote leva — os quatro itens que o Juliano pediu, mais um:**
- **0.6.18** — em circuito novo, gravação que falha parou de responder "sucesso".
  Era a única falha que morderia o 2º circuito no dia 1;
- **0.6.16** — o atleta aprovado aguardando vaga passou a **saber** que está na fila,
  e a mensagem de WhatsApp parou de prometer entrada sem condição;
- **0.6.6** (metade universal) — o admin passa a ver, **antes de iniciar a rodada e
  com nomes**, quem fica de fora por falta de pagamento; e a paridade e o mínimo de 8
  passaram a contar **quem vai jogar**, não quem está ativo;
- **0.10.8** — o torneio deixou de ser "decisão de ninguém": o documento parou de
  prometer uma escolha que não existe;
- **0.10.3** — o regulamento de pontos **ganhou documento**, gerado do próprio app,
  com trava que impede ele de divergir da tela. Até aqui o texto que o atleta aceita
  morava só dentro do `App.jsx`.

**Bateria: 987 asserções, 0 falhas.** 15 mutações nesta rodada, 15 vermelhas.

---

### 2026-09-29 (2ª subida) — NO AR: o torneio deixa de vazar para circuito que não tem

**NO AR desde 29/09/2026** (de acordo do Juliano: *"podemos seguir então"*).
**App-only:** push `fa8c6e6..a6d95f1`, bundle `index-uKwFVULg.js`, site HTTP 200.
**Nenhuma Edge Function mudou** — `git diff` de `supabase/functions/` entre o commit
do deploy anterior e este: **vazio**. `admin-action` segue v63, `athlete-action` v22,
`login-atleta` v11, `comprovante-url` v3.

**Dados antes e depois, idênticos** nas nove tabelas e nas três impressões digitais
(`f76240cc…`, `43abc1de…`, `d33245dd…`).

**Smoke, feito no pacote publicado e não no local:** baixei o bundle do ar e conferi
que as quatro coisas que o BH precisa estão nele — *"Zona de classificação"*, a
legenda do `C`, o desempate novo do Sistema B, e o capítulo do bye. É o jeito de
provar que o corte do BH não regrediu sem depender de o admin abrir a tela.

**O que este pacote leva:**
- o **torneio** deixa de vazar para circuito que não tem, nas três superfícies —
  ranking, cabeçalho do atleta e a **convocação**, que é mensagem enviada;
- a **versão aceita é por circuito**, e agora com portão nos três elos;
- o **corte do ranking do BH** ganhou trava: a "melhoria de resiliência" mais natural
  do mundo o apagava em silêncio, e a bateria ficava verde;
- a **linha "sou eu"** do ranking deixou de ser a menos legível da tela;
- o **rodapé** voltou, com o critério de desempate no lugar da legenda do torneio;
- e **dois textos meus que afirmavam o que não era** foram corrigidos: o rótulo que
  creditava proteção ao cartão compartilhado (que nunca teve o defeito) e o aviso que
  negava o certificado do Top 3 num circuito cujo regulamento o promete.

**Bateria: 956 asserções, 0 falhas.** 12 mutações nesta rodada, 12 vermelhas.

---

### 2026-09-29 — NO AR: o regulamento desvinculado, o bye com rotação, e o 80% fora do que o atleta lê

**NO AR desde 29/09/2026** (de acordo do Juliano: *"publica e vamos em frente"*).
`admin-action` **v62 → v63**, e o front por push `cd5249a..decd649`, bundle
`index-D3bMzH9x.js`, site HTTP 200. **Ordem: motor primeiro**, pela regra de bolso
que nasceu ontem — *o servidor passou a DEVOLVER mais, então o motor vai primeiro*.
`motor:conferir` com **0 divergências** e `verify_jwt` intacto nas nove funções.
`athlete-action` v22, `login-atleta` v11 e `comprovante-url` v3 **não** foram tocados
(o `git diff` de `supabase/functions/` tinha um arquivo só).

**Dados antes e depois, idênticos:** atletas 15, circuitos 1, circuito_atletas 15,
`atleta_documento` 0, partidas 34, chaves 1, pagamentos 12, W.O. 5, sessões 10,
mensagens 288. E **três** impressões digitais inalteradas — competição
`f76240cc…`, rating `43abc1de…` e, nova nesta subida, a **configuração dos
circuitos** `d33245dd…` (slug, versão do regulamento, teto e percentual), que é
exatamente o que esta fatia mexeu no código e não podia mexer no dado.
Roster do BH intacto: **12 no circuito, 2 no backlog, 1 suspenso**.

**Smoke:** site 200; `login-atleta` responde; `admin-action` v63 exige PIN.
O caminho de escrita não foi exercitado ao vivo de propósito — criar circuito é
gravação, e o nome/slug ainda dependem da decisão do Juliano.

**O que este pacote leva, em uma linha cada:**
- o regulamento **só fala do circuito em que o atleta está entrando** — saiu a caixa
  de transição e o Cap. 2 deixou de impor a categoria do BH a circuito novo;
- o **80%** não aparece mais em nada que o atleta leia (falta só o carimbo da v03-13);
- o **bye** ganhou rotação no Sistema A e capítulo no texto;
- o **mínimo de 8** e a **janela de entrada do Cap. 11** passaram a ter portão no
  servidor, não só na tela;
- o admin passou a **ver** o regulamento do circuito, e é avisado na criação;
- e o **teto voltou a ser regra da plataforma**, 20 para todos.

---

### 2026-09-29 — O caminho do 2º circuito: o admin passa a ver o regulamento (0.10.7) — e o teto volta a ser regra da plataforma

**A SUBIR — ainda não publicado.** `admin-action` **v62 → v63** e front por
`git push`. Decisão do Juliano: *"comece pelo 2º circuito"*.

⚠️ **METADE DESTA FATIA FOI DESFEITA ANTES DE SUBIR, e o motivo é bom o bastante
para abrir a entrada.** O 0.10.9 (teto editável por circuito) foi escrito, revisado
pelas 8 duplas e **removido** — porque eu perguntei ao Juliano se a decisão dele de
**10/09/2026** (*o teto é regra da plataforma, 20 para todos*) ficava revogada pelo
código, que tinha ido para o outro lado em duas ondas, e **ela fica de pé**.

Ou seja: eu tinha lido a divergência entre código e decisão como **defeito do
código**, e alinhei o lado errado — em 27/09 mudei o *regulamento* para *"até 20,
definido pelo organizador"*, e em 28/09 criei o campo na tela. O conserto certo era o
inverso. Agora o motor **crava 20**, nenhuma tela pergunta, e os três textos do
regulamento voltaram a dizer "20".

**E isso desfez um desvio da regra 7 que eu não tinha registrado.** A linha do teto é
**conteúdo compartilhado do Sistema A**, então ela renderiza para o **v03-12** — a
versão do BH, que **tem aceite gravado**. A troca de 27/09 alterou o texto que aquele
recibo aponta, sem re-aceite, que é exatamente o que a regra 7 proíbe. Restaurar a
frase original **devolve o texto ao que era quando os aceites foram colhidos**.

**Ordem: motor primeiro, app depois — e a ordem aqui é de QUALIDADE, não de risco.**
Verifiquei em vez de afirmar: o `git diff` de `supabase/functions/` tem **uma única
mudança**, a lista do `select` do `CRIAR_CIRCUITO` (6 linhas, 5 delas comentário).
`DEFINIR_CONFIG_CIRCUITO` **já aceitava** `maxAtletas` na v62 que está no ar — então
o campo novo do teto funciona **mesmo sem subir o motor**.
As duas ordens são seguras: com o motor velho, o app novo lê
`criado.regulamento_versao` como `undefined` e a linha simplesmente **não aparece**
(há guarda); com o app velho, o motor novo devolve dois campos a mais que ninguém lê.
Motor primeiro só garante que o admin nunca veja a tela nova sem o dado.

**O contexto.** Decisão do Juliano em 27/09 (item 0.6.22): o 2º circuito será de
**pontos** e será um **circuito novo** — não é o BH mudando de sistema. O
`CRIAR_CIRCUITO` já criava circuito de pontos desde a Fatia A1. O que faltava era o
admin conseguir **operá-lo depois**, e eram dois buracos do gatilho "antes de abrir
o 2º circuito".

**1. *(DESFEITO — ver acima.)* A tela afirmava que o teto era fixo em 20 — e não era (0.10.9).** O motor
sempre aceitou `maxAtletas` no `DEFINIR_CONFIG_CIRCUITO`; a tela não oferecia o
campo, e ainda dizia *"O teto é fixo em 20 atletas por circuito"*, frase que deixou
de ser verdade quando a criação passou a perguntar (8 a 20). Quem criasse um
circuito com o teto errado **não tinha como corrigir pela tela**.
Agora o card de configuração tem o campo, e **a tela bloqueia fora da faixa** em vez
de deixar o motor aparar em silêncio — aparar sem dizer faria o admin digitar 50,
ver "salvo" e ficar com 20 sem saber.
E a tela diz o que acontece de verdade ao **baixar** o teto. Conferi **executando o
motor**: o teto é lido só na **entrada**, então baixá-lo **não remove ninguém** — só
fecha a porta até alguém sair. Com o circuito mais cheio que o teto novo, a tela
avisa isso em vez de bloquear: fechar a entrada com o circuito cheio é decisão
legítima.

**2. O admin era cego para o regulamento do próprio circuito (0.10.7).** Eram três
coisas — *não é avisado, não vê, não muda* — e **duas** foram fechadas. O formulário
de criação passou a dizer, **antes** de criar, qual versão o circuito vai usar, que
é o texto que **todo atleta daquele circuito vai aceitar**, e a diferença que só
aparece no documento: **circuito de rating novo nasce sem o Torneio Presencial de
Encerramento**, porque aquele capítulo é do BH. E o card de configuração mostra a
versão em vigor.
**A terceira ponta — "não muda" — NÃO foi feita, e é deliberado.** Trocar a versão
de um regulamento já aceito muda retroativamente o que o recibo do atleta prova: é o
que a **regra 7** proíbe. A tela **explica isso ao admin** em vez de oferecer o
botão, e há asserção provando que o `DEFINIR_CONFIG_CIRCUITO` não toca o campo.

**3. E o instrumento estava mentindo de novo — achado por mutação.** O banco falso
projetava colunas só no caminho do `select`; no retorno de `insert(...).select(...)`
ele devolvia a **linha inteira**, qualquer que fosse a lista pedida. Consequência
medida: tirar `regulamento_versao` do select do `CRIAR_CIRCUITO` deixava a bateria
**verde**, porque a asserção do recibo não tinha como enxergar a diferença. É a
**mesma família** do furo do `select("*")` em `LISTAR_TELEFONES`, que ficava verde
devolvendo `pin_hash` de todo mundo — e aquele conserto, de 27/09, só cobriu metade
do caminho. Corrigido, **e desta vez o instrumento ganhou portão contra si mesmo**:
4 asserções que provam que a escrita com `select` recorta colunas, porque a lição de
ontem foi que *todo portão novo precisa ser testado contra si mesmo*.

**4. O que as 8 duplas acharam (revisão concluída na madrugada de 29/09).**
Oito GO, sete com condições. **Um bug de dados de verdade e cinco frases minhas que
afirmavam a mais.**

**(a) O campo do teto não ressincronizava, e o Salvar gravava por cima.** Três
duplas pegaram. `tetoEdit` nascia de `useState(state.maxAtletas)` e **não** tinha o
`useEffect` que o campo do nome tem quatro linhas acima — cujo comentário descreve o
defeito palavra por palavra. E o `AdminDashboard` é o **único** painel sem
`key={circuitoSelId}`, então não remonta na troca de circuito. Caminho real: abrir o
BH (teto 20) → trocar para o circuito novo (teto 12) → o campo **exibe 20**, já
errado → salvar só o nome → **o teto do circuito novo pula para 20, em silêncio.**
Corrigido, e com asserção **genérica**: todo campo do painel inicializado a partir do
estado tem de ressincronizar — pega o próximo que nascer torto, não só este.

**(b) Eu pus uma frase falsa na tela do BH.** O card dizia *"É o texto que os atletas
**aceitaram** ao se inscrever"*, e no BH **14 dos 15** aceitaram v03-3, v03-5, v03-8
ou v03-11. Pior: o app **já tem** a função que calcula isso (`atletasSemAceite`,
criada em 19/09 justamente para o painel não poder dizer "todos aceitaram" com gente
em versão antiga) — e eu reintroduzi o mesmo defeito com outra redação. Agora a
frase descreve o mecanismo no presente (*"aceitam"*, verdadeiro em qualquer circuito)
**e conta**: *"14 de 15 atletas ainda não aceitaram esta versão"*. O card deixou de
tranquilizar falsamente e virou o **gatilho do 0.10.11**.

**(c) A terceira ponta do 0.10.7 já estava feita, e eu não conferi.** Eu registrei
que "não dei ao admin o poder de trocar o regulamento, de propósito". O caminho
**existe** desde 27/09: `DEFINIR_REGULAMENTO_VERSAO`, só super-admin, com
confirmação pelo nome do circuito, no card **📋 Regulamento deste circuito** — que
fica **logo acima** do meu. A minha frase *"não se troca aqui"* ficava a poucos
pixels de um card cuja função inteira é trocar. Agora ela **aponta para ele**; e para
o **organizador**, para quem aquele card não aparece, ela diz que quem troca é o dono
da plataforma.

**(d) "Invalidaria os aceites" erra o mecanismo, e errar para mais é pior.** O aceite
**não** fica inválido: ele passa a **apontar para um texto que ninguém leu**. E isso
é pior que invalidar, porque recibo inválido se anuncia e esse continua com cara de
estar em ordem. Corrigido na tela e no comentário.

**(e) "A diferença que importa" elegia uma de três — e deixava de fora a do
dinheiro.** Entre o `v03-12` do BH e o `vA-nc-01` mudam **três** coisas: o torneio (e
o certificado do Top 3), o **desconto de 80% para quem entra na 2ª etapa**, e as
rodadas fixas. Para um admin que está definindo preço, a do desconto é
discutivelmente a mais importante — e era a que faltava.

**(f) Os três tons do card estavam todos abaixo do mínimo de legibilidade, e na
ordem errada.** 3,00 / 3,06 / 3,96:1 contra os 4,5:1 que a norma pede — e o texto
"está tudo normal" era o **mais** legível, os dois de alerta os **menos**. Esta lição
já estava escrita neste mesmo arquivo, sobre esta mesma cor. A cor semântica foi para
a **borda** (piso 3:1) e o texto ficou legível. E o motivo do botão desabilitado
saiu de ~78px de distância para logo abaixo dele.

**(g) O aviso do teto disparava em `<`, mas a fila congela em `<=`.** Com 8 atletas
dentro e o admin digitando **8** — a forma mais natural de dizer "não quero crescer
mais" — nenhum aviso aparecia e a fila do backlog parava. Provado rodando o motor.
Corrigido, e o aviso passou a nomear quem de fato é afetado: os do backlog.

**(h) E uma lacuna do conserto de ontem.** O `athlete-action` ganhou portão contra a
reescrita `!== null &&`; a **guarda irmã** no `login-atleta` não — e a mesma
regressão voltava verde. Terceira vez na série que um conserto cai de um lado só, e
virou regra no `GOVERNANCA_AGENTES.md`.

**5. E a asserção do teto passou a proteger o lado certo — depois de passar VERDE
pelo motivo errado.** Ao inverter a regra, mutei o texto de rating de volta para a
redação de 27/09 e **a bateria ficou verde**. A asserção negativa proibia *"até 20,
definido pelo organizador"* — que é a redação do texto de **pontos**. O texto de
**rating** diz *"até 20 **atletas por temporada**, definido pelo organizador"*, com
quatro palavras no meio, então a regex nunca casava com o que ela existia para
proibir. E a positiva casava uma frase que os **dois** textos contêm, ficando verde
com um deles sabotado. As duas passaram a ser ancoradas na **frase inteira do seu
próprio texto**. É a quarta vez nesta sessão que uma asserção minha passa pelo motivo
errado, e a segunda por regex escrita a partir do texto vizinho.

**6. E uma pergunta do Juliano abriu o maior buraco do dia.** Ele perguntou se *"o
mínimo de 8 está garantido nos dois modelos de circuito"*. Fui medir, e a resposta
era **não** — não no sentido que importa. O motor **cumpria**; o que não existia era
**portão**. A única asserção sobre o mínimo 8 era `/no mínimo 8 atletas/` — uma regex
no **texto** do regulamento, que prova que o app **promete**, não que ele **cumpre**.
Trocar `ativos.length < 8` por `< 2` ou `< 4` deixava a bateria **verde**. É a
armadilha que o `CLAUDE.md` descreve com todas as letras, guardando uma promessa que
está nos **dois** regulamentos.
Fechado com **19 asserções que rodam o motor** em circuito A e em circuito B: com 7
ativos a etapa é recusada e **nada** é escrito (nem chave, nem partida); com 8 — a
fronteira exata — ela começa. Mais a asserção de que a guarda fica **antes** de o
motor perguntar qual é o sistema, que é o que a torna transversal; e a que impede
`AVANCAR_RODADA` de ganhar a mesma guarda, porque os dois regulamentos prometem que
a temporada **continua** se o número cair no meio dela. **6 mutações, 6 vermelhas.**

**Bateria: 776 → 855 asserções, 0 falhas, saída 0.** **40 mutações no total** (14 da
fatia, 12 das condições, 8 da inversão do teto, 6 do mínimo de 8), **40 vermelhas** —
e **sete** delas só ficaram vermelhas **depois** de o instrumento ou a asserção serem
consertados. Esse número é a medida honesta do dia: a bateria não estava protegendo
sete regras que ela parecia proteger.

---

### 2026-09-27 — Ciência do regulamento ao entrar num 2º circuito (0.6.21)

**NO AR desde 27/09/2026, 22:4x (de acordo do Juliano: "Publique os dois")**:
front no bundle `index-xuSt1ncM.js` (push `52bd47b..940adf0`), depois
`login-atleta` **v9 → v10**.
**A ordem recomendada foi cumprida: APP PRIMEIRO**, com a confirmação de que a
Vercel já estava servindo o bundle novo antes de o motor subir. `motor:conferir`:
9 funções, 0 divergências, `login-atleta` no ar com `verify_jwt: false` — que é o
valor certo; `true` ali pararia o login de todo mundo.

**Conferido ao vivo depois:** a função responde (`Ação desconhecida` para ação
inexistente; `cadastro_nao_encontrado` no `PARTICIPAR` com telefone que não existe
— ou seja, a autenticação vem antes de tudo, como projetado). Dados antes e depois
**idênticos**: atletas 15, circuitos 1, circuito_atletas 15, partidas 34,
solicitacoes_wo 5, pagamentos 12, `atleta_documento` 0. Roster do BH 12 ativos +
2 backlog + 1 suspenso. Hashes `a4027146…` e `7346db66…` inalterados. E o número
que mais importava nesta subida: **`atleta_sessao` continua em 10** — ninguém foi
deslogado.

**⚠️ A ORDEM INVERTE EM RELAÇÃO À ONDA ANTERIOR: APP PRIMEIRO, motor depois.** Não é
esquecimento — a regra nunca foi "motor primeiro". A regra, formulada pelo Guardião
de Confiabilidade e agora escrita no `CLAUDE.md`, é: **sobe primeiro o lado que
tolera a versão antiga do outro.** Aqui o motor novo **recusa** o que o app velho
manda (sem aceite declarado → 400, e o bundle velho nem tem tradução para esse erro:
cairia em "Não foi possível concluir"). Já o app novo é **compatível para frente**:
conferido no fonte que está no ar, o v9 lê só os campos que conhece e **ignora**
`aceiteRegulamento` e `versaoRegulamento`, gravando o mesmo que hoje. Logo a janela
"app novo + motor velho" é melhor que o estado atual, e a inversa quebra o botão.

**E a melhor jogada é não ter janela nenhuma:** publicar as duas metades **antes** de
criar o 2º circuito. Com 1 circuito no banco, as duas portas do "Participar" estão
mortas (a de dentro não renderiza com lista vazia; a de fora exige a página pública
de um circuito não-BH, que não existe), então nenhum atleta pode estar no fluxo em
nenhuma das ordens. Nenhuma migração, nenhuma coluna nova.

**Backup obrigatório antes de publicar, e não existia:** o `login-atleta` **v9** —
a função do login de **todos** os atletas — não tinha cópia em pasta nenhuma. Salvo
em `docs/backups/motor-no-ar-2026-09-27/ar-login-atleta-v9.ts`, com o método de
verificação e o limite dele escritos no LEIA-ME.

**O que muda, e por que agora.** O Juliano achou isto testando a inscrição, ao
perguntar *"como vou saber se é o regulamento correto?"*. O fluxo "Participar de
outro circuito" tinha três telas — identificação, CPF, pronto — e **nenhuma
mencionava regulamento**, enquanto o servidor gravava `aceite_regulamento: true`
com a versão do circuito. Recibo de consentimento apontando para um texto que o
atleta nunca abriu; e o re-aceite não pegava, porque a versão gravada já era a
correta.

Ficou urgente com a decisão dele de criar o **2º circuito por pontos**: quem vem
do BH (rating) entraria "aceitando" um regulamento com pontuação, pareamento e
encerramento diferentes.

- **Tela:** o fluxo mostra o regulamento do circuito **alvo**, com o sistema dele
  ("este circuito é por pontos — vitória vale 2, derrota 1, sem rating"), e o
  botão só destrava com o aceite marcado. Sem versão carimbada no circuito, a tela
  nem oferece confirmar — fail-closed nas duas pontas.
- **Servidor:** o atleta passa a **declarar** qual versão está aceitando, e o
  servidor compara com a do circuito. Divergência (tela velha aberta, carimbo
  trocado no meio do caminho) é recusada em vez de virar consentimento de um texto
  que não é o vigente. É o molde do `ACEITAR_REGULAMENTO`.
  **Precisão que dois guardiões cobraram, e é regra 6 do `CLAUDE.md`:** não escreva
  "o servidor exige o aceite". O app manda o campo e o botão trava até a caixa ser
  marcada — a caixa é trava **de front**, e nenhum servidor prova que um humano leu.
  O que o servidor exige **de fato**, e está testado em runtime, é: *não grava
  consentimento sem versão declarada, e recusa se a versão declarada não for a
  vigente.* O que a mudança conserta é a plataforma ter deixado de **registrar
  recibo sem tela por trás**.
- **De carona, uma brecha que ninguém tinha visto:** o responsável legal de menor
  de 18 era exigido **só pela tela**. O servidor aceitava um menor sem responsável
  se o pedido viesse sem os campos. Agora o servidor exige nome e CPF do
  responsável, e recusa antes de gravar qualquer dado pessoal.

**Bateria: 583 → 672 asserções, 0 falhas.** A seção nova imprime **89**, das quais
**~45 rodam o `login-atleta` de verdade** — é a **primeira vez** que essa função é
executada pela bateria, que passou de três para **quatro** Edge Functions — e o resto
são checagens de fonte na tela. **12 testes de mutação, 12 vermelhos.**

**O que a revisão dos 8 guardiões desenterrou, e que mudou esta fatia depois do
primeiro commit** — vale listar, porque três coisas passavam **verdes**:

1. **A guarda do menor era fail-OPEN, e era o próprio defeito que ela vinha
   consertar.** Ela toda vivia dentro de `if (nasc)`: bastava **omitir** a data de
   nascimento para nenhuma checagem acontecer, e o menor entrava com
   `data_nascimento: null`. Provado rodando pelo Guardião Jurídico. E quem se
   beneficia de omitir a idade é o **próprio menor**, que tem o PIN na mão — não é
   invasor atacando terceiro, é o titular contornando a proteção que existe para ele.
   Agora a data é obrigatória, e idade que não dá para calcular é **recusa**.
2. **O 2º caminho do fluxo não recebia o circuito — e é o caminho principal.** O
   atleta digita o telefone na página de inscrição, o app detecta o cadastro e
   oferece "você já é do Clube, participe reusando seu cadastro". Essa invocação não
   passava `circ` nem `sistema`: o cartão nascia bloqueado dizendo "fale com o
   organizador", com o botão morto — e se só o bloqueio fosse consertado, o sistema
   cairia no padrão "A" e mostraria o regulamento de **rating** num circuito de
   **pontos**, que é exatamente o defeito da fatia. Pego pelo Designer Visual e pelo
   Guardião de Confiabilidade, independentemente. **A bateria não via**: as checagens
   de fonte recortam o corpo da função, e o defeito estava no ponto de chamada.
3. **A fronteira dos 18 anos não estava protegida.** Os cenários eram 15 e 36 anos;
   trocar `idade < 18` por `idade < 17` deixava a bateria verde, e o jovem de **17** é
   o caso real mais provável. Agora há cenário de véspera e de dia seguinte.
4. **A guarda do BH passava pelo motivo errado.** A única linha entre este fluxo e o
   circuito de produção é `if (circ.slug === "bh")`. Sabotá-la ficava **verde**, porque
   o cenário do BH não espelhava a produção e a chamada morria em
   `inscricoes_fechadas`. Agora o cenário tem `inscricoes_abertas: true` e
   `regulamento_versao`, e o teste confere o código de erro, não só o status.
5. **Quem já tinha documento nunca tinha a idade conferida** — o bloco do menor vivia
   dentro do `if (!doc)`. Agora a idade é lida do arquivo.

**Mais o que a revisão mandou dizer ao atleta e ao admin, e que não estava dito:**
o rating dele **não muda** no circuito de pontos (o regulamento `vB-01` diz quatro
vezes que "não há rating", e as quatro falam do circuito novo — nenhuma dizia que o
dele continua correndo lá); a tela do atleta deixou de imprimir "RATING" em circuito
de pontos, no perfil e no ranking; o aviso de **fase** entrou no fluxo, porque
"o admin vai te incluir em breve" pode significar **meses** na reta final da
temporada; a caixa de **jogos presenciais** foi copiada do fluxo irmão (quem usa este
fluxo é justamente quem tem mais chance de estar em outra cidade, e era o único que
não era avisado); uma falha de rede deixou de ser renderizada como culpa do
organizador; e a tela de criação de circuito, que dizia "pronto para inscrições",
passou a dizer que ele **nasce com as inscrições fechadas** — o que o Juliano
descobriria por ausência, não por erro.

**Duas lições sobre a própria bateria, e a diferença entre elas importa:** (a) uma
checagem de fonte olhava uma janela **fixa** de 9.000 caracteres e a condição estava
a 9.524 — ficou **vermelha**, falhou para o lado seguro; (b) pior: janela ancorada na
função é fiel ao **corpo** e **cega para quem invoca**. Padrão novo, registrado no
`CLAUDE.md`: quando uma prop é o que faz a tela funcionar, conte os pontos de chamada
e exija a prop em **todos**.

**Decisão registrada junto (ROADMAP 0.6.22):** o 2º circuito será **novo** e de
pontos, não o BH mudando de sistema. O sistema do BH está **cravado no motor**
(`getSistema` devolve "A" sem ler a coluna) e não existe ação para trocá-lo —
mexer na coluna na mão faria a tela mostrar pontos enquanto o motor calcula
rating.

---

### 2026-09-28 — A porta da frente protege o menor, e a janela de renovação para de mentir

**NO AR desde 28/09/2026** (de acordo do Juliano: *"pode"*). Front: push
`f1650d0..d4901d1`, bundle `index-ChzCGRGK.js`, site HTTP 200. Motor:
`athlete-action` **v21 → v22** e `login-atleta` **v10 → v11**, nesta ordem, cada um
seguido de `npm run motor:conferir` com **0 divergências** e `verify_jwt` intacto nas
nove funções. `admin-action` v62 e `comprovante-url` v3 **não** foram tocados.

**Dados antes e depois, idênticos:** atletas 15, circuitos 1, circuito_atletas 15,
`atleta_documento` **0**, partidas 34, pagamentos 12, solicitações de W.O. 5,
`atleta_sessao` 10, mensagens 288. Hashes `b79ece7e…` (competição) e `43abc1de…`
(rating) **inalterados**.

**Teste de fumaça ao vivo, pelos caminhos de RECUSA** — escolhidos porque o Guardião
de Segurança já tinha provado que a guarda roda **antes** de qualquer escrita, então
eles não sujam produção. As três responderam com a frase exata:
- sem data → *"Informe a data de nascimento para concluir a inscrição."*
- ano 1850 → *"Confira a data de nascimento: o ano informado não parece válido."*
- menor sem responsável → *"Para menor de 18 anos, a lei exige o consentimento de um
  responsável legal. Volte ao passo 1 e preencha o nome e o CPF do responsável."*

E a prova de que não sujaram: depois das três chamadas, `atletas` 15,
`atleta_documento` 0 e **`tentativas_busca_cpf` nos últimos 15 minutos: 0** — nem a
linha de tentativa por IP foi criada. `login-atleta` v11 responde normalmente.

**Uma lição de medição, e é a segunda vez que ela me pega.** O meu script de
verificação do site lia o `index.html` de `clubedotenisdemesabh.com.br` **sem seguir
redirecionamento** — e esse domínio responde **308** para o `www`. Resultado: vinte
tentativas lendo string vazia e reportando "ainda o antigo", enquanto o pacote novo
**já estava no ar**. O sintoma é idêntico ao de uma subida anterior, que também ficou
registrada como "não subiu" por este mesmo motivo. **`curl -L` sempre**, e o
verificador tem de falhar ruidosamente quando não consegue ler nome de pacote nenhum,
em vez de chamar isso de "antigo".

*(entrada original, de quando a fatia ainda não tinha subido:)* `athlete-action`
**v21 → v22**, `login-atleta` **v10 → v11** e front por `git push`. Decisão do Juliano: *"arrumar esses dois
pontos"*. Revisão das **8 duplas** sobre o commit `9c7fbf6`: 8 GO, 7 com condições —
todas aplicadas antes desta linha ser escrita.

**Ordem: APP PRIMEIRO, motor depois** — e a razão exata importa, porque eu a tinha
escrito **mais grave do que ela é**. Eu havia registrado que "o motor novo recusa o
que o app velho manda, então a inscrição quebraria". O Guardião de Confiabilidade foi
ao bundle publicado e mediu: o formulário **já exige** data de nascimento e, para
menor, nome e CPF do responsável (`f1650d0`, a linha do `faltando`) — e esta fatia
**não tocou** nenhuma dessas linhas. Então a ordem invertida **não fecharia a porta**;
o que se perderia é a **qualidade da mensagem** (o bundle velho não tem as frases
novas na lista branca e mostraria o genérico "Não foi possível concluir").
Continua sendo **app primeiro** — e o caso real que justifica é este: o campo de data
não tem `min`/`max`, então dá para digitar 1850, a tela aceita e o motor novo recusa.
É aí, e só aí, que o usuário encontra a guarda nova — e é por isso que ele precisa do
app que sabe traduzir a recusa.

**1. O `INSCREVER` não tinha guarda de menor de idade nenhuma.** É a **porta da
frente** — por onde entra todo atleta novo, e o único caminho para o BH. A única
linha era `if (p.responsavelCpf)`, que validava o dígito **se** o campo viesse; a
trava era só a tela. Achado por dois guardiões, que o classificaram **acima** do que
eles mesmos tinham vindo cobrar, pela comparação que dói: o `PARTICIPAR` — a porta de
serviço — tinha acabado de ganhar a guarda, e a porta da frente ficou mais frouxa.
Agora exige, no servidor: data de nascimento (fail-closed), data absurda recusada, e
nome **e** CPF do responsável para menor de 18. **21 asserções**, incluindo a
fronteira (véspera e dia seguinte dos 18) e a prova de que a recusa **não grava
nada**. **6 mutações, 6 vermelhas.**

**2. A janela de renovação estava invertida — e a causa eram três contas separadas.**
O Cap. 13 diz que a prioridade vai de `início−7` **até** o início, e que as vagas
abrem **depois**. O app tratava `início−7` como o **fim**, no card do admin, na
mensagem de renovação e no lembrete — três contas independentes, e eram três
justamente porque nada as obrigava a concordar. O atleta recebia **zero** dos 7 dias,
e o lembrete "dos últimos 3 dias" disparava **antes de a janela abrir**.
Virou **uma** função, `janelaRenovacao()`, com a constante num lugar só.

**Um tipo de teste que o projeto não tinha.** `src/App.jsx` não é executado por teste
nenhum — mas `janelaRenovacao` é **pura**, só depende de `Date`. Então a bateria
**extrai a função do fonte e a executa** com datas reais. Não é regex: são datas
entrando e saindo. Conta de data só se protege assim, e era exatamente onde o erro
morava. **29 asserções, 8 mutações, 8 vermelhas.**

**E o meu aferidor de mutação estava errado, o que é a lição desta rodada.** Ele só
chamava de "vermelho" quando havia falha **e** saída diferente de zero. Duas
sabotagens **quebravam o arquivo de teste** antes de imprimir qualquer falha — e ele
as classificava como **verdes**. Ou seja: eu estava medindo a proteção com um
instrumento que dava falso conforto justamente no caso pior. Corrigido nos dois
lados: o aferidor passou a tratar saída ≠ 0 como vermelho, e a asserção da data
inválida passou a capturar a exceção, para a sabotagem virar **falha limpa** em vez
de queda.

**3. O que as 8 duplas acharam, e que só existe porque elas foram chamadas.**

**(a) A meia-correção — cinco duplas na mesma linha.** Eu consertei a conta e deixei a
prosa em volta dela apontando para o modelo velho. O card do admin dizia
*"Prazo de renovação prioritária: **{data}** (7 dias antes do início)"* — só que
`{data}` tinha acabado de virar o **próprio início**, então o parêntese passou a
descrever a data **antiga**, e o card ensinava uma temporada começando 7 dias depois
do que o card do atleta dizia logo abaixo. E havia um segundo defeito que eu **não**
tinha visto: a frase conhecia **dois** estados e a função entrega **três**, então tudo
que não estivesse encerrado virava *"Janela aberta."* — inclusive as semanas **antes**
de ela abrir, que é o estado mais longo e mais comum. O erro trocou de sinal em vez de
sumir. Agora o card mostra o **intervalo** (`abre` a `fecha`), o que torna "os 7 dias
antes do início" verdadeiro por construção, e ramifica nos três estados.

**(b) Comentário não é portão.** O motor tinha seis linhas proibindo, em letras
garrafais, a "limpeza" `idadeInsc !== null && idadeInsc < 18` — porque `null < 18` é
`true` em JavaScript e o `!== null` transformaria idade desconhecida em liberação
silenciosa. O Guardião de Segurança aplicou **exatamente** a reescrita proibida e a
**bateria ficou verde**: com a primeira camada de pé, aquela linha nunca recebe nulo,
então nenhuma asserção de comportamento distingue as duas formas. Conserto: a regra
passou a dizer o que quer dizer (`idadeInsc === null || idadeInsc < 18`), sem depender
de coerção — mais a asserção de fonte que impede a volta.

**(c) A ressalva que morreu no mesmo commit que a matou.** O `login-atleta` tinha um
`idadeArquivo !== null` fail-open, com um comentário que terminava assim: *"quando o
`INSCREVER` exigir a data, esta ressalva morre"*. O `INSCREVER` passou a exigir a data
**neste commit** — e o texto ficou. Pior: era um `!== null` fail-open, a construção que
o comentário irmão proíbe do outro lado. Jurídico e Segurança pegaram os dois. Fechado:
idade desconhecida agora recusa, e a recusa **nomeia o remédio** (a tela não tem campo
para corrigir a data, então um 409 seco deixaria o atleta preso).
A asserção que **carimbava** a ressalva ficou vermelha sozinha — e o comentário dela,
escrito ontem, já mandava o que fazer: *"não 'conserte' — apague, e troque pela
recusa"*. Foi o que se fez.

**(d) A vaga não é garantida por sinalizar.** O Cap. 13 diz que *"a vaga só é garantida
com o pagamento da temporada confirmado pelo administrador"* — e as duas mensagens de
WhatsApp diziam *"Garanta sua vaga: toque em Quero renovar"* e *"Pra garantir, é
rapidinho"*, contradizendo o regulamento, o card do atleta e uma à outra. Corrigido nas
duas.

**(e) Uma data que apodrecia a leste de Greenwich.** `fechaISO` saía de
`inicio.toISOString()`, e `inicio` é meia-noite **local** — em `Asia/Tokyo` um início
em 01/11 virava `"2026-10-31"`. As fronteiras da janela estavam certas em qualquer
fuso; só a data que o atleta **lê** saía um dia antes. O campo saiu; as mensagens usam
o texto já formatado no fuso local. Hoje não mordia (admin no Brasil), mas a
plataforma é vendida para organizadores em qualquer lugar.

**(f) E o meu erro de sempre, pego pela minha própria mutação.** A asserção que
protegia o ramo "prazo encerrado" do card casava com a frase **do regulamento**, três
mil linhas acima — ficava verde com o card sabotado. Ancorada no ramo, ficou vermelha.
É a quarta vez nesta sessão que uma asserção minha passa **pelo motivo errado**.

**Números finais: 776 asserções, 0 falhas, saída 0. 15 mutações, 15 vermelhas** — todas
medidas com o aferidor corrigido.

**Bateria: 707 → 776 asserções, 0 falhas.**

---

### 2026-09-27 — O regulamento deixa de prometer o que o motor não faz (0.6.23)

**NO AR desde 27/09/2026 (de acordo do Juliano: "sobe")**: bundle
`index-CBpXC3qt.js`, push `a47f0f6..7217331`. **Nenhuma Edge Function mudou** —
conferido antes (`git diff` de `supabase/functions/` vazio) e depois
(`admin-action` v62, `athlete-action` v21, `comprovante-url` v3, `login-atleta`
v10, todas iguais). Site HTTP 200 com o bundle novo.
**Dados antes e depois idênticos:** atletas 15, circuitos 1, circuito_atletas 15,
partidas 34, pagamentos 12, solicitacoes_wo 5, `atleta_sessao` 10. Hashes
`a4027146…` e `7346db66…` inalterados. E **os 15 aceites continuam nas versões em
que estavam** — 11 em v03-3, 1 em v03-12, 1 em v03-11, 1 em v03-5, 1 em v03-8 —,
que é a prova de que nada foi reescrito por baixo de ninguém. Decisão do Juliano: *"já está definido que são 3 meses por temporada
e dois jogos por mês, ajustar tudo o que fala diferente"*, *"mandar para casos
omissos"*, *"ajustar o regulamento"*.

**⚠️ O RECIBO DESTA CORREÇÃO, e ele precisa estar aqui porque o tempo o destrói.**
A prova de que o `vB-01` pôde ser corrigido **no lugar** — sem versão nova e sem
re-aceite — é que não havia texto assinado. Isso é verificável **hoje** e
inverificável **para sempre depois**: no minuto em que existir o primeiro aceite,
ninguém reconstrói que em 27/09/2026 não existia nenhum. Então fica registrado o
que foi rodado e o que voltou:

    select coalesce(versao_regulamento,'(nula)'), count(*) from circuito_atletas group by 1;
    -- v03-3: 11 · v03-12: 1 · v03-11: 1 · v03-5: 1 · v03-8: 1 · vB-01: ZERO
    select count(*) from circuitos where sistema = 'B';          -- ZERO
    select id, slug, max_atletas from circuitos where ativo;      -- 1 linha: bh, max_atletas = 20

Apontado pelo Guardião Jurídico, e é a peça desta rodada que não dá para produzir
depois.

**O que foi corrigido no `vB-01`** (regulamento de pontos) — **três** promessas
falsas e **três** silêncios:
1. *"o número de etapas é configurável por circuito"* → **3 meses, 2 jogos por mês,
   6 rodadas em 3 etapas, fixo.** O motor tem `const rodadas = 6` e a ação de
   alterar recusa.
2. *"6º critério: sorteio registrado pelo admin"* → **decisão do administrador,
   registrada (Cap. 13)**, com o Cap. 13 explicando o empate absoluto e prometendo
   o critério **informado aos envolvidos**. Não existe sorteio no motor: ele ordena
   de forma estável só para a lista não ficar indefinida, e o texto novo descreve
   isso **pelo efeito**, sem elevá-lo a critério desportivo.
3. *"teto de 20 atletas"* → **até 20, definido pelo organizador**. `max_atletas` é
   configurável entre 8 e 20 (o motor faz `Math.min(20, Math.max(8, …))` na criação
   **e** na edição): 20 é o máximo da plataforma, não o teto de cada circuito. Um
   circuito de 12 vagas teria um regulamento prometendo 20.
   **E havia uma asserção defendendo o número errado**, cujo comentário dizia "não
   é mais configurável" — eu havia importado para o TETO o argumento das RODADAS.
   É o mesmo padrão do `"ativo_backlog"`: asserção que carimba o defeito.

**Os três silêncios, agora escritos no Cap. 10:** o teto com fila de espera e o
aviso de que *aprovação não é o mesmo que vaga garantida*; *não há entrada nas duas
últimas rodadas*, com estreia na temporada seguinte desde a primeira; e *mínimo de
8 atletas* para começar.

**O BH: a correção entra na v03-13, e a v03-12 NÃO foi reescrita.** Lá existem 15
aceites (1 em v03-12 e **14 em versões ainda mais antigas**, que carregam a mesma
frase). Implementado como `VERSOES_COM_RODADAS_FIXAS = new Set(["v03-13","vA-nc-01"])`,
com asserção **exigindo** que a v03-12 fique fora. O fechamento cobre todos de uma
vez, porque o gatilho do re-aceite é **divergência** de versão, não uma versão
específica: no dia do carimbo, os 15 recebem o card.
**Condição de ordem:** não carimbar a v03-13 sem o re-aceite de pé — é ele que
fecha o transitório.

**Sobre "não muda direito nenhum", com a linha que sustenta** (regra 6): o único
escritor de `rodadas_por_temporada` é o `NOVA_TEMPORADA`, gravando o `const
rodadas = 6`; o `DEFINIR_RODADAS` recusa; e o `DEFINIR_CONFIG_CIRCUITO` **não
alcança a coluna** (é allowlist de quatro campos — conferido de propósito, porque é
a ação que já foi pega reescrevendo a chave PIX). Todo atleta que jogou, jogou 6
rodadas.

**E o preço de ter corrigido: a promessa de fixidez precisou de asserção.** Antes o
texto era frouxo e o motor firme; agora o texto **promete** ao atleta que o número
é fixo, e a única coisa que sustentava isso era um `return`. A asserção que existia
guardava o **eixo errado** — conferia que o *organizador* leva 403, ou seja **quem**,
não **se**. O Guardião Jurídico provou: reabrindo a ação para o super-admin, a
bateria inteira ficava **verde**. Agora há asserção de que **nem o super-admin**
muda, que a recusa diz a mesma frase do regulamento, e que **nada é gravado**.

**Bateria: 684 → 699 asserções, 0 falhas.** Mutações: 8, todas vermelhas — inclusive
reabrir o `DEFINIR_RODADAS` (4 vermelhas) e pôr a v03-12 no conjunto (4 vermelhas).

**A bateria pegou algo que eu não sabia que existia:** as asserções que comparam os
documentos da v03-12 e da v03-13 e exigem que **toda linha nova seja declarada** —
o propósito delas é *"nenhuma regra nova foi colada em silêncio"*. Quebrei as duas,
corretamente, e declarei as duas linhas. Também movi a minha nota explicativa para
o bloco *"O que muda"*: o corpo do documento afirma reproduzir fielmente o que o app
mostra, e uma nota de autor ali quebraria essa afirmação. E o bloco deixou de dizer
*"uma única cláusula"* e *"o resto é idêntico"*, que ficariam falsos — são as duas
frases que o atleta usa para decidir se vale reler, e um "o resto é idêntico" falso
transforma a tela de re-aceite em carimbo.

---

### 2026-09-27 — Onda 0.6, fatia "o organizador consegue trabalhar" (5 itens)

**NO AR desde 27/09/2026, 20:17–20:46 (de acordo do Juliano: "pode")**:
`admin-action` **v61 → v62**, `comprovante-url` **v2 → v3**, front no bundle
`index-Dw7EeH6N.js` (push `4adc017..3d41405`).
Ordem cumprida: motor primeiro, app depois. `motor:conferir` rodado **depois de
cada função**: 9 funções, 0 divergências nas duas vezes. Site conferido ao vivo:
HTTP 200 e o bundle novo sendo servido.

**Dados antes e depois, conferidos:** atletas 15, circuitos 1, circuito_atletas 15,
circuito_organizadores 0, partidas 34, solicitacoes_wo 5, pagamentos 12. Roster do
BH: 12 ativos no circuito + 2 no backlog + 1 suspenso. Hashes de competição
(`a4027146…`) e de rating (`7346db66…`) **inalterados**.
Única diferença: `mensagens_enviadas` 274 → 288. **Rastreado**: 14 mensagens da
categoria `regulamento`, todas gravadas em 5 segundos às 20:45 local — o Juliano
disparando o aviso prévio do carimbo do regulamento (Onda 0.10.15) **durante** a
publicação. Nada a ver com esta fatia, e as 14 foram registradas com sucesso,
nenhuma ficou pendente.
**Ordem obrigatória: as duas funções primeiro, o app depois.** O app novo tem o
botão "↩️ Reativar" chamando `DESARQUIVAR_ATLETA` e manda telefone+PIN do
organizador para o `comprovante-url`; se ele subir antes do motor, o organizador
clica em botões que o servidor ainda não sabe atender. **Nenhuma migração,
nenhuma coluna nova.**

**⚠️ Publicar o `comprovante-url` leva uma carona.** A v2 no ar é de 08/08/2026 e
ficou **de fora de propósito** da liberação de CORS do `localhost` de 07/09
(registrado neste arquivo naquela data). O fonte do repositório tem as origens
`http://localhost:5173` e `http://127.0.0.1:5173` desde então e nunca foram
publicadas nesta função. A v3 sobe as duas coisas: o caminho do organizador **e**
o CORS de desenvolvimento. É aditivo e só afeta navegador, mas está sendo dito
aqui porque foi uma decisão de não subir, sendo desfeita de carona.
O fonte da v2 no ar foi baixado da API e salvo em
`docs/backups/motor-no-ar-2026-09-27/ar-comprovante-url-v2.ts`. **Correção de uma
afirmação errada minha:** eu disse que não existia backup dessa função em lugar
nenhum. Existia — `BACKUPS/motor-no-ar-2026-09-07/ar-comprovante-url.ts` (a pasta
de backups fora do repositório, a da convenção do `CLAUDE.md`), e conferi: é
**byte-idêntico** ao que está no ar. Eu tinha procurado só dentro do repositório.
A cópia de 27/09 fica de qualquer forma, datada do deploy, como manda a
convenção — e porque não há rollback de Edge Function.

**O que muda:**

- **0.6.2** — `LISTAR_TELEFONES` entrou na allowlist do organizador, **escopada
  por circuito**. Antes devolvia o telefone de *todos* os atletas da plataforma,
  sem filtro, e por isso estava fora da allowlist — com ela fora, a tela de
  inscrições do organizador ficava em "carregando…" para sempre e o botão de
  WhatsApp nascia morto. O ramo do BH ficou byte-idêntico ao anterior. E o erro
  deixou de morrer no console: usa a barra de aviso, com texto próprio.
- **0.6.3** — ação `DESARQUIVAR_ATLETA`: arquivar deixou de ser porta de mão
  única (o botão "Reativar" chamava `EDITAR_ATLETA`, que o organizador não tem).
  Devolve ao backlog, e recusa quem pediu exclusão de dados ou já foi anonimizado.
- **0.6.4** — `comprovante-url` aceita telefone+PIN de organizador, com escopo por
  circuito: ele deixou de decidir W.O. sem poder ver a prova.
- **0.6.13** — `LER_COBRANCA_PLATAFORMA` recusa o BH, como a irmã que escreve.
- **0.6.14** — o card da cobrança da plataforma mostrava tudo em branco mesmo com
  configuração salva (desempacotava a resposta duas vezes). Consertar isso acendeu
  três defeitos que ficavam escondidos atrás dos campos vazios, corrigidos junto:
  o card guardava a configuração do circuito anterior ao trocar de circuito (e
  "Salvar" gravaria no novo), os valores reabriam com ponto decimal num campo de
  real, e o negativo saía "R$ -50,00".

**Ficou de fora, deliberadamente:** **0.6.11** (`LIBERAR_NAO_RENOVANTES`). Foi
implementado e **retirado antes de subir**, porque a revisão desenterrou que a
regra do prazo dos 7 dias está invertida em relação ao Cap. 13 (novo item 0.6.15)
e que a tela e o motor não concordam. O botão continua caindo em "Ação
desconhecida", como antes — nenhuma regressão, nenhum conserto.

**Bateria: 535 → 583 asserções, 0 falhas.** A contabilidade não é óbvia:
`testes/onda-06.mjs` traz **36** novas; `testes/permissoes.mjs` foi de 25 para
**35** (perdeu **1** — a que exigia o organizador BARRADO em `LISTAR_TELEFONES`,
conquista registrada em 07/09, que passou a descrever o comportamento **antigo** —
e ganhou **9** do contrato novo do telefone, mais **2** que protegem
`NOMEAR_ORGANIZADOR` e `REMOVER_ORGANIZADOR`, que não tinham asserção nenhuma);
`testes/contador-mensagens.mjs` foi de 22 para **24**.
535 − 1 + 9 + 2 + 36 + 2 = 583. **16 testes de mutação, 16 vermelhos.**

As duas asserções dos papéis são o item mais barato e mais valioso da onda, e a
mutação mostrou por quê: conceder as duas ações ao organizador fazia
`REMOVER_ORGANIZADOR` responder **200** — um organizador removeria outro. Todo o
parecer do Guardião Jurídico se apoiava em "existe uma única porta para criar
organizador, e ela é do super-admin"; era exatamente a regra que a bateria não
protegia.

**🔴 E o achado que vale mais que esta fatia: o portão do `atualizar.sh` estava
cego para 68% da bateria.** `placar()` **devolve** 0 ou 1 e não sai do processo, e
quatro arquivos o chamavam sem `process.exit(...)` —
`nomes-que-nao-existem.mjs`, `erros-na-tela.mjs`, `contador-mensagens.mjs` e
`regulamento-por-circuito.mjs`. Eles saíam com código **0 mesmo com falha**, o
`&&` do `npm run teste` seguia adiante, e o `atualizar.sh`, que lê o código de
saída, **publicaria**. Eram **395 das 581** asserções de então, incluindo os
**351** do regulamento — os que foram escritos justamente depois do episódio das
regex de 19/09. Corrigido nos quatro, e provado: com uma asserção do regulamento
sabotada, `npm run teste` agora sai com **1**; antes saía 0. Achado do Guardião de
Confiabilidade. Nenhum dos quatro estava vermelho em silêncio — conferido antes de
corrigir, para o conserto não acender nada escondido.

**Uma condição de nomeação que esta fatia abriu, registrada como item 0.6.17:** o
"escopo por recurso" do comprovante é **derrotável**. Ele confere que o caminho
pedido consta de um W.O. do circuito do organizador — mas `comprovante_url` é
gravável por quem chama, e `SOLICITAR_WO` não exige token de sessão. Então o
organizador planta um W.O. no circuito dele apontando para o caminho de outro
circuito, e a conferência casa com a linha que ele mesmo plantou. **Inalcançável
hoje** (zero organizadores, zero comprovantes no banco) e só passa a existir com
um ato deliberado do super-admin: nomear o primeiro organizador. Não bloqueia esta
subida; **bloqueia nomear**.

**Duas coisas na infraestrutura de teste, e a segunda é grave:**
1. A bateria passou a executar **três** Edge Functions (era duas):
   `montarMotor({ funcao: "comprovante-url" })`, com um `storage` de mentira que
   registra o que foi assinado — e asserções de que **nada** é assinado quando a
   autorização recusa.
2. O banco em memória **não projetava colunas**. Por isso, trocar
   `select("id, telefone")` por `select("*")` em `LISTAR_TELEFONES` deixava a
   bateria **verde**, mesmo passando a devolver o `pin_hash` de todos os atletas
   do circuito. Agora projeta, e há asserção conferindo as chaves devolvidas.
   **O alcance disso é maior que o item 0.6.2:** enquanto o banco em memória não
   projetava, **toda** asserção da forma "esta ação devolve só X" estava improvada.
   A mutação também trouxe de volta `isento` — coluna da blindagem, que é regra
   inviolável. É aprendizado de bateria, não de fatia.

**A lição desta rodada, para ficar registrada:** a primeira versão desta fatia
gravava `status: "ativo_backlog"` — que é **rótulo do `<select>` da tela**, não
valor de banco. Nenhuma lista do admin casava, o `promoverBacklog` nunca promovia
o atleta e, no BH (onde a escrita vai para a tabela global `atletas`), ele
**perdia o login**. As 37 asserções estavam verdes porque exigiam justamente a
string errada: elas carimbavam o defeito em vez de proteger a regra. Seis dos
oito guardiões deram NO-GO pela mesma raiz. O conserto veio com uma asserção de
ponta a ponta — desarquivar, virar a etapa, e exigir que o atleta receba chave e
seja pareado —, que é o tipo de asserção que faltava.

**Erro de método meu, também registrado:** editei o motor enquanto três guardiões
revisavam o diff daquele motor, e eles auditaram uma versão que deixou de existir
no meio do parecer. A próxima revisão vai com o SHA de um commit, não com um diff
de árvore viva.

---

### 2026-09-27 — Onda 0.10.15: o carimbo do regulamento, o re-aceite do atleta e o aviso prévio

**No ar:** `admin-action` **v60 → v61**, `athlete-action` **v20 → v21**,
`login-atleta` **v8 → v9**, front por `git push`.
**Ordem obrigatória: as três funções primeiro, o app depois.** O app novo mostra
o card de re-aceite e a tela do carimbo; se ele subir antes do motor, o atleta vê
um botão que o servidor ainda não sabe atender. Nenhuma migração, nenhuma coluna
nova (o registro da data do carimbo ficou **de fora** de propósito — é decisão de
schema, ver 0.10.15 J5).

**O `login-atleta` volta para dentro do pacote.** Na onda de 16/09 ele ficou de
fora porque carregava uma mudança de outro assunto (o `veFinanceiro` do
organizador). Essa mudança foi **revertida do repositório**, e no lugar dela ele
passou a levar a guarda fail-closed do `PARTICIPAR` — que é assunto desta onda.
O financeiro do organizador **continua** sem subir, amarrado ao 1º circuito
vendido. Ver ROADMAP 0.10.19 (superado) e 0.10.6.

**O que mudou, em três frases.** O super-admin ganhou como **carimbar** a versão
do regulamento de um circuito (`DEFINIR_REGULAMENTO_VERSAO`, com
confirmação-com-nome, e recusando versão que não é da família daquele circuito).
O atleta cujo circuito mudou de versão passa a ver um card que o leva ao texto
novo e **colhe o re-aceite autenticado por token de sessão** — não pelo
`athleteId` que o navegador manda, porque recibo de consentimento não pode ser
forjável. E o admin ganhou o **aviso prévio** em dois modos: antes do carimbo,
para todos os ativos; depois, só para quem ainda não re-aceitou.

**O que o atleta e o organizador veem.** Para o BH, enquanto o carimbo **não**
for dado: quase nada — o card de re-aceite só aparece para quem está numa versão
diferente da vigente, e hoje ninguém está sendo re-perguntado. O que muda de
imediato é no painel: aparece a versão do regulamento do circuito (o admin era
cego para ela), e virar a temporada passa a **exigir digitar o nome do circuito**
(0.10.20). No instante em que a v03-13 for carimbada, os **12** atletas do roster
do BH passam a ver o card de re-aceite no primeiro acesso — e mais **2**
pendentes de inclusão, que o painel não conta mas que veem a pergunta no app
(ver a nota das contagens abaixo).

**⚠️ PROCEDIMENTO OBRIGATÓRIO NA VIRADA — não é código, e não pode ser
improvisado no dia.** A trava obriga carimbar a v03-13 **antes** de virar. Nessa
janela o circuito declara uma versão cujo próprio texto diz que ainda não vigora,
e quem se inscrever nela recebe recibo `versao_regulamento = v03-13` para uma
temporada que a v03-13 diz ter corrido pela v03-12. Com as inscrições abertas
(estão), é alcançável. Logo:
**fechar inscrições → carimbar v03-13 → `NOVA_TEMPORADA` → reabrir** — ou
carimbar e virar colados, na mesma sessão. Detalhe em ROADMAP 0.10.15.

**🚩 ANTES DO `git push` — o snapshot dos aceites (J2). Não dá para fazer
depois.** O `ACEITAR_REGULAMENTO` **sobrescreve** `versao_regulamento` sem
guardar o valor anterior, e o card de re-aceite vai ao ar junto com o app: o
**primeiro** atleta que clicar apaga a prova de sob qual texto ele estava.
**Nenhum** dos atletas do BH está em v03-12 hoje (11 em v03-3, 1 v03-5, 1 v03-8,
1 v03-11, mais 1 suspenso em v03-3). Salvar em `docs/backups/` um `SELECT` de
`circuito_atletas` (`atleta_id`, `versao_regulamento`,
`data_aceite_regulamento`, `aceite_regulamento`) **antes** do push — **sem
filtrar por status**: as **15** linhas, não as 12 nem as 14. Quem está pendente
ou suspenso também carrega versão antiga e também pode logar. É leitura, não toca produção, custa um comando — e é a única coisa
desta lista que, se for esquecida, não tem conserto.

**📐 As três contagens do BH — 12, 14 e 15 — e qual usar.** Conferidas no banco
em 19/09/2026 (`select` em `circuito_atletas` do BH; leitura, não toca nada).
Os números divergentes que circulam nos documentos **não se contradizem**: medem
coisas diferentes, e nenhum documento dizia qual.

| Nº | O que é | Onde vale |
|---|---|---|
| **12** | `status='ativo'` **e** `pendente_circuito=false` | é o **roster**: o que o motor pareia (`getAtivosNoCircuito`, `admin-action:177`) e o que o painel conta |
| **14** | `status='ativo'`, incluindo os **2 pendentes de inclusão** (v03-11, v03-8) | quem **vê** a pergunta do re-aceite no app — por isso o painel podia dizer "✓ todos aceitaram" e estar errado (0.10.15, 2ª rodada) |
| **15** | **todas** as linhas do BH, incluindo **1 suspenso** (v03-3) | o **snapshot do J2**: copiar tudo, sem filtro de status |

Ao escrever qualquer número aqui, **diga qual dos três é** — foi a confusão
entre eles que o supervisor do Curador pegou neste rascunho.

**Registro do carimbo (passo (e), Jurídico C3).** Ao carimbar, anotar **aqui**:
qual versão, **em que data** e **por quem**. Enquanto o J5 não existir no banco,
este registro manual é a **única** prova de quando o contrato com os atletas
mudou. Preencher no dia:
`Carimbo: BH v03-12 → v03-13, em __/__/2026, por ____.`

**Bateria: 474 → 535 asserções, 0 falhas.** Build OK. **12 testes de mutação**
nesta rodada. O achado de método que os produziu: as asserções do re-aceite eram
**regex sobre o fonte** e o guardião de Regulamento quebrou a regra de **três**
jeitos com a bateria **verde** nos três. Foram substituídas por **7 cenários
comportamentais** rodando o `athlete-action` de verdade, com sessão de mentira e
cripto de verdade (token gravado como SHA-256, o mesmo formato que a função
produz). Lição registrada em `GOVERNANCA_AGENTES.md`.

**ROLLBACK — leia antes de publicar.** Não há rollback de Edge Function:
"voltar" é republicar o código antigo. E **para o `login-atleta` o git não
serve** — provado por `diff` em 19/09: o HEAD carrega o bloco
`org_ve_financeiro`/`veFinanceiro` e o que está no ar **não** carrega, então um
`git show HEAD:...` devolveria um estado que nunca esteve no ar e liberaria o
financeiro do organizador sem o gatilho. A fonte de rollback das três é a pasta
de backup, **não** o git:
`JULIANO/CLUBE DO TÊNIS DE MESA/BACKUPS/motor-no-ar-2026-09-19/` —
`ar-login-atleta-v8.ts`, `ar-admin-action-v60.ts`, `ar-athlete-action-v20.ts`.
Para o app: `git revert` do commit do push.

**Conferir depois de publicar:** `npm run motor:conferir` (compara o `verify_jwt`
de cada função com o `config.toml`) e `npm run motor:listar`. **Além disso:**
`circuito-dados` e `despachos-do-dia` continuam com `entrypoint_path` apontando
para uma pasta de rascunho do projeto de torneios, sem redeploy desde 08/09/2026,
e **sem cópia salva do que está no ar** — não sobem nesta onda, mas seguem sem
rollback confiável. Registrado no índice de curadoria.

**Revisão:** as **8 duplas completas** (a mudança toca motor e dado pessoal).
Preencher os vereditos no dia.

---

## 2026-09-16 — Onda 0.10: o app para de adivinhar qual regulamento o atleta aceita

**No ar:** `athlete-action` **v19 → v20**, `admin-action` **v59 → v60**, front por
`git push`. Nesta ordem — motor primeiro. `login-atleta` **ficou de fora** de
propósito (ver 0.10.19). Nenhuma migração, nenhuma coluna nova.

**O que mudou, em três frases.** Sem saber a versão do regulamento do circuito, o
app e o servidor **recusam colher o aceite** em vez de carimbar um palpite — antes
o `athlete-action` gravava `v03-12`, a versão do BH, em qualquer circuito cuja
versão não tivesse sido lida, e o recibo ficava provadamente falso. O desconto
automático de 80% para quem entra na 2ª etapa **acabou** nos circuitos novos:
todo mundo paga o mesmo, e desconto virou ato do organizador, por atleta
(decisão do Juliano, 12/09). Para o BH, que promete os 80% no regulamento
vigente, criou-se a **v03-13** e uma **trava**: a virada de temporada é recusada
com 409 enquanto o circuito declarar uma versão que promete o desconto.

**O que o atleta e o organizador veem.** Quase nada: o BH continua em v03-12, com
80%, telas iguais. A mudança visível é que **virar a temporada do BH passa a ser
recusado** até a v03-13 ser carimbada — e hoje não existe botão para carimbar
(0.10.15(a)). É a trava funcionando, não defeito.

**Bateria: 82 → 392 asserções, 0 falhas.** Portão novo: `no-undef` ligada no
`.oxlintrc.json` e `testes/nomes-que-nao-existem.mjs` rodando **primeiro** na
cadeia, cobrindo app, bateria e motor.

**O que quase foi ao ar, e não foi.** Um `ReferenceError` (`sistemaAtivo` em vez
de `SISTEMA_ATIVO`) que deixava **tela branca para todo visitante sem sessão
salva** — atleta novo, logout, sessão expirada. Passou por `npm run build`, pelas
326 asserções da época **e** pelo `npm run lint`. Foi achado pelos guardiões
**Visual e Atleta, abrindo o app e deslogando** — o único portão que funcionou.
É a terceira vez que um erro só-de-execução atravessa build verde neste projeto;
por isso o portão novo.

**O teste ao vivo da trava ficou PENDENTE, e o plano estava errado.** O roteiro
mandava o Juliano apertar "Virar para a próxima temporada" e esperar o 409 com o
modal aberto. Mas o botão **não está alcançável** no estado atual: a virada é um
fluxo de dois passos (`App.jsx:7861-7866`) — com `fase = "etapa"` e
`proxima_aberta = false`, o painel que aparece é o de **abrir a pré-abertura**, e
o de virar só surge depois. E abrir a pré-abertura **não é inócuo**: anuncia a
próxima temporada aos atletas e abre renovação e cobrança.

Ou seja: o plano de smoke pedia um passo com efeito colateral real, e nem o
guardião que o desenhou nem eu conferimos se o botão estava alcançável. A trava
segue provada em bateria contra o motor de verdade — 8 cenários (versão nula,
vazia, `v03-12`, `v03-11`, `v03-4`, `V03-13`, `v03-14`, lixo), todos com 409 **e
partidas intactas** —, mas a confirmação ao vivo só vai acontecer no dia em que
a virada for de fato necessária. Registrado em vez de dado como feito.

**Revisão:** as **8 duplas completas** (motor + dinheiro), guardião e supervisor,
três rodadas em alguns casos. Todos os oito supervisores APROVARAM. Dois deles
erraram e retificaram por escrito. O histórico, com os achados e as reincidências
de processo, está em `GOVERNANCA_AGENTES.md`.

## 2026-09-10 — entrada escrita em atraso (16/09)

- **`admin-action` v58 → v59 foi ao ar e não tinha sido registrado aqui.**
  Commit `c43f327` ("Cada circuito ve o regulamento dele; teto de atletas passa
  a valer"), 14 linhas no motor. O que subiu: circuito de rating **novo** passa a
  nascer com `regulamento_versao: "vA-nc-01"` em vez de herdar o `v03-12` do BH
  (o Cap. 10, o Torneio Presencial, é do BH e não dos outros); e o **teto de
  atletas** passa a ser travado no motor entre **8 e 20** — 8 porque abaixo disso
  os confrontos se repetem dentro de uma temporada de 6 rodadas.

  **Por que a entrada está atrasada:** o `CLAUDE.md` manda registrar aqui a
  versão da função **depois** de publicar, e isso não foi feito. Resultado: por
  seis dias o CHANGELOG disse "segue v58" enquanto o ar estava em v59 — que é
  exatamente a armadilha que o próprio `CLAUDE.md` descreve em "o fonte pode não
  ser o que está no ar". Achado por dois supervisores, cada um por conta própria
  (Confiabilidade e Segurança), ao conferirem a versão publicada antes de
  aprovar a próxima. Três linhas do documento ainda dizem "v58" no corpo dos
  itens de 08-10/09; ficam como estavam, porque descreviam o estado correto **no
  dia em que foram escritas**.

- **O painel cobrava mensagens que já tinham sido enviadas.** Reportado pelo
  Juliano. Conferidas as **8 categorias** no banco: havia **zero pendências
  reais** — resultados nenhuma; confrontos 12, exatamente os 12 atletas com
  partida; backlog enviado aos 2 em 29/08; ranking 22 da chave `ranking-r4`, que
  é a última rodada processada; lembretes nenhum (o prazo mais próximo é 15/09 e
  eles só disparam a 3 dias); renovação fechada; torneio fora de fase.

  **A causa:** o histórico de envios saiu da carga geral por LGPD e passou a ser
  buscado sob demanda, com PIN, só ao abrir a tela de Mensagens. Mas o contador
  do painel continuou somando contra `state.mensagensEnviadas`. Enquanto o
  histórico não chegava, a lista era `[]`, `mensagemJaEnviada` não achava
  registro nenhum, e **toda** mensagem possível aparecia como pendente. O
  contador não estava lendo mensagens: estava contando na ausência delas. E a
  falha da busca morria num `console.warn` invisível.

  **O conserto, em uma frase: o app parou de afirmar o que não sabe.**
  Estado novo `msgsStatus`; o selo e o card só recebem número quando é "ok", e
  mostram "···" enquanto não sabem; a falha acende aviso na tela.

  **O que a revisão acrescentou, e é mais sério que o defeito relatado:** os
  botões "Iniciar disparo" e "Despachar tudo" não ficavam desabilitados durante
  o carregamento. Um clique ali **congela a fila** (`setFilaCongelada`) calculada
  contra histórico vazio — e leva o admin a **reenviar mensagem no WhatsApp para
  atleta que já recebeu**. Não é tela errada, é ação externa errada. As duas
  portas agora travam, com guarda na função E `disabled` no botão. *(Admin, que
  reclassificou o próprio achado de "cosmético" para bloqueante.)*

  **Dois erros meus que a revisão pegou, ambos afirmados com confiança:**
  1. Diagnostiquei o **teto de 200** mensagens como causa. Não era: o "mês" do
     app são as rodadas 5 e 6, criadas em 26/08, e a janela cobre isso com folga.
     O teto (item 0.5.3) segue dívida real, ainda não mordeu.
  2. Afirmei que **o PIN está em cache na entrada do admin**. Só no login por
     SENHA. No login por **biometria** o app entra sem senha de propósito — e a
     busca que eu pus na entrada abriria um modal de PIN em tela cheia, dizendo
     "primeira ação de escrita", para uma leitura que ninguém pediu. Era a linha
     vermelha que eu mesmo tinha definido. Corrigido com
     `if (getPinCache()) garantirMensagensEnviadas();`. *(Admin)*

  **E um erro numa asserção minha:** a primeira versão não ficava vermelha quando
  a linha protegida era **comentada** — o texto seguia no arquivo e ela dava por
  cumprida. Agora ignora código comentado. Mesmo furo que o Guardião de Segurança
  achou numa asserção minha em 08/09.

  **Outras correções de "o app afirma o que não sabe", todas do mesmo dia:** a
  barra de erro dizia "🚫 Não foi salvo — o servidor recusou" numa **leitura**
  que não salvava nada (agora tem cabeçalho próprio de leitura); o botão dizia
  "carregando" mesmo depois de **falhar**; e os contadores por categoria da tela
  de Mensagens anunciavam "0 de N já enviada(s)" contra histórico vazio.

  `testes/contador-mensagens.mjs` (novo, **18 asserções**), com mutação
  demonstrada em quatro pontos — inclusive uma que conta as ocorrências das duas
  guardas, então remover **uma** já fica vermelho. Bateria: **172 asserções**.
  Só front; motor intocado (`admin-action` v58).

  **Rito, 2 duplas:** Admin — NO-GO (o modal de PIN na biometria) → corrigido →
  GO. Confiabilidade — GO-com-condições (o cabeçalho falso na leitura) →
  cumprida → GO. Os dois reconfirmaram depois de eu ampliar o conserto.

  4 dívidas foram para a **Onda 0.9** do `ROADMAP.md`.

## 2026-09-10
- **O nome do app perdeu o "BH", e o circuito ganhou o nome dele.** Reportado
  pelo Juliano: a tela de inscrição oferecia "Clube do Tênis de Mesa BH" — que é
  o nome do APP — em vez do circuito. Decisões dele: o app é **"Clube do Tênis de
  Mesa"** (nacional, sem "BH") e o circuito é **"Circuito BH"** (sem número: o
  número é da temporada, e cravá-lo faria o nome envelhecer na virada).

  **Banco (já feito, 10/09).** Valores ANTERIORES, para o rollback ficar completo:
  `circuitos.nome_exibicao` = `Clube do Tênis de Mesa BH`;
  `circuitos.nome_circuito` = `Temporada BH 1`;
  `configuracao.nome_circuito` = `Temporada BH 1`. Os três foram para
  `Circuito BH`. **BH byte-idêntico nos dados de competição**, provado
  antes/depois: 14 atletas ativos, 34 partidas, e os três hashes (partidas,
  ratings, circuito_atletas) inalterados — `007953294dfb14c4…`,
  `dc0b716dcfe1eb27…`, `f0bc4b92eb729a06…`.
  Reverter: `update circuitos set nome_exibicao='Clube do Tênis de Mesa BH',
  nome_circuito='Temporada BH 1' where slug='bh';` e
  `update configuracao set nome_circuito='Temporada BH 1';`

  **App.** Título da aba, nome do PWA e ícone do celular (`CTM BH` → **`Clube`** —
  o manual não define sigla, mas usa "Clube" como forma curta; "Clube TM" era
  invenção minha e caiu na revisão). Descrição deixou de amarrar a plataforma a
  uma cidade. E `background_color` do manifest saiu de `#0a1628` — um **azul, cor
  proibida pelo manual** — para o verde-mesa `#1C2B27`; é a tela de abertura do
  app instalado, vista a cada abertura pelo ícone. *(Designer)*

  **Texto que cravava nome parou de cravar:** o aviso do passo 1 e a frase de
  ACEITE do regulamento passaram a usar o nome vindo do dado. A frase de aceite
  passou por três versões até fechar: cravava "Circuito BH" (erraria em outro
  circuito), virou "Sistema A" (preciso, mas jargão que o app nunca explica ao
  atleta) e terminou como "o regulamento de rating do **{nome do circuito}**".

  **Dois defeitos achados pela revisão, não pelo pedido:**
  1. O modal de cálculo de rating dizia `Circuito ${nome}` — com o nome novo
     viraria **"Circuito Circuito BH"**, numa tela que avisa "não pode ser
     desfeita". *(Supervisor de Confiabilidade)*
  2. **O painel ⚙️ Configuração do circuito desfazia o rename sozinho.**
     `nomeEdit` era capturado na montagem e o botão Salvar o regravava por cima,
     nas duas tabelas. Mesma família da Onda 0.6.1: estado local que congela e
     depois sobrescreve a verdade. Corrigido com `useEffect` de ressincronia.

  **Correção ao próprio rito, registrada como lição:** o dado foi trocado ANTES
  do deploy do app, e isso abriu uma janela em que a versão no ar — sem o conserto
  do `nomeEdit` — podia reverter o rename num clique em Salvar. A regra para a
  próxima: quando o conserto existe para impedir reversão silenciosa perto de um
  dado que vai mudar, **o código sobe antes do dado**.

  Bateria: **154 asserções, 0 falhas** (inalterada — é branding, não regra de
  competição). Motor intocado: `admin-action` segue v58, nenhuma Edge Function
  publicada, nenhuma migração.

  **Rito, 4 duplas:** Confiabilidade GO-com-condições (as duas cumpridas: aviso da
  janela e registro do valor anterior, este item); Curador (achou que o
  **v03-12 é o regulamento DO BH**, não do Sistema A — circuito novo usa
  `vA-nc-01`); Designer GO-com-condições (cumprida: "Clube TM" → "Clube");
  Atleta GO-com-condições (cumprida: o aceite deixou de usar jargão).

  ⚠️ **9 achados foram para a Onda 0.8** do `ROADMAP.md`, incluindo dois que
  precisam de decisão do Juliano e um que **bloqueia vender um 2º circuito de
  rating** (o regulamento não ramifica por circuito). E o Instagram, verificado:
  está vivo, publicou em 10/09, e **o token vence em 29/10** sem nada avisar.

## 2026-09-08
- **O app parou de engolir os erros do servidor — Onda 0.6.1.** Só front; o motor
  não muda uma linha (`admin-action` segue v58). O defeito: `dispatchAndSync`
  gravava a mensagem de erro num estado que **nada lia** (`setDbMsg` sem
  `setDbStatus("error")`, e a `DbBar` só renderiza com `"error"`), e o `dispatch`
  otimista já tinha mudado a tela enquanto o `loadFromSupabase()` que a desfaria
  ficava **depois** da chamada — pulado pelo `throw`. O organizador clicava em
  excluir um atleta, o atleta sumia da lista, o servidor recusava com 403 e nada
  aparecia. O `ROADMAP.md` chamava isso de "uma linha de conserto"; não era.

  **O que entrou, item por item:** barra própria para recusa do servidor,
  separada da de conexão (fundo/borda iguais, mas ícone 🚫 vs ⚠️ para não se
  confundirem quando empilham); as duas num wrapper `sticky, zIndex:1200`, acima
  dos modais de conteúdo (1000) e abaixo dos portões de confirmação (1400/1500/
  2000); a terceira linha **condicionada ao retorno real** de `loadFromSupabase()`
  — afirmar "a tela já voltou ao que está no banco" quando a recarga também
  falhou era mentir no pior momento, e o pior momento é a virada de temporada;
  `sent` do `SubmitMatchCard` reseta na recusa (o atleta veria "não foi salvo" e
  "✓ enviado" ao mesmo tempo); `setAcaoErro(null)` nas 4 entradas e no logout;
  contraste 2,7:1 → 9,9:1 e alvo de toque 10,7×14px → 32×32px no ✕; cabeçalho
  distinguindo cancelamento do PIN de recusa do servidor.

  **Exclusão de dados (LGPD):** `exclusaoSolicitada` era `useState` congelado no
  mount e ligado no clique sem olhar a resposta — se o pedido falhava, a tela
  dizia "📩 Pedido de exclusão registrado" **para sempre**. Agora deriva do estado
  vivo, `SOLICITAR_EXCLUSAO` recarrega no sucesso (não recarregava), e o texto
  parou de prometer "remoção dos seus dados" quando o que o sistema faz é
  **anonimizar** — a tela do admin já dizia certo; só a do titular estava errada.
  Na falha, a barra oferece o canal alternativo que o consentimento já promete.

  **Quem vê qual mensagem**, decidido e travado: super-admin vê o texto cru (é
  quem relata o defeito); **organizador vê só a frase 4xx** do motor, nunca o
  texto de máquina do 500 (ele é terceiro, e o banco é compartilhado com o app de
  torneios); atleta e visitante ficam no piso de uma lista branca fail-closed.
  Verificado no esquema de produção: **CPF e telefone não podem ecoar na tela** —
  o Postgres põe o valor violado em `DETAIL`, e nenhuma função devolve
  `details`/`hint`.

  `testes/erros-na-tela.mjs` (novo, **12 asserções**), com teste de mutação
  demonstrado em quatro pontos — tirar o `!modoOrg`, tornar erro sem status
  "autoral", mudar a pontuação de uma mensagem no motor, e um 4xx com template
  literal (este último foi um **furo real na primeira versão da asserção**, achado
  pelo Guardião de Segurança: ela não via a forma idiomática do repositório).
  Bateria: **154 asserções**. O `src/App.jsx` saiu do zero de cobertura.

  **Rito completo, 6 duplas:** Confiabilidade GO; Admin GO; Atleta GO (havia dado
  NO-GO e reverteu com evidência); Visual GO; Jurídico GO-com-condições
  (cumpridas); Segurança GO-com-condições (cumpridas). Em três duplas o
  **supervisor errou e o guardião provou** — box-sizing medido no Chrome, a
  `DbBar` que tem ramo de "carregando", e `NOVA_TEMPORADA` que não é do
  organizador.

  ⚠️ **A revisão desenterrou 13 achados pré-existentes** — falta de autenticação
  no `athlete-action`, dados que sobrevivem à anonimização, três outras telas com
  texto cru. Nenhum foi criado por esta mudança e nenhum a bloqueia. Estão na
  **Onda 0.7** do `ROADMAP.md`, com o veredito de cada guardião.

  **Descartado por teste:** a suspeita de que "Finalizar exclusão" nunca
  funcionara (`verify_jwt` ligado, app manda chave publicável). POST com corpo
  vazio devolveu **400 "pin e id são obrigatórios"** — o portão deixa passar.

  `POLITICA_PRIVACIDADE.md` §7 corrigido: prometia que o hash de CPF era purgado
  na exclusão, e não é. O texto agora descreve o comportamento real e aponta a
  Onda 0.7. A decisão sobre o que reter é do Juliano e está registrada lá.

## 2026-09-08
- **As permissões do organizador chegaram ao ar — `admin-action` v57 → v58** (sha `6e03fbeb131d`). A decisão que o Juliano tomou em 07/09, item a item, estava no repositório e **nunca tinha sido publicada**: a produção ainda concedia ao organizador `EXCLUIR_ATLETA`, `ABRIR_PROXIMA_TEMPORADA`, `CANCELAR_PROXIMA` e `DEFINIR_RODADAS`, e as **cinco ações de dinheiro sem portão nenhum** (`grep -c FINANCEIRO_ACOES` no arquivo que estava no ar: 0). Achado pelo Supervisor de Segurança. Agora vale a lista restrita, mais o portão `org_ve_financeiro` (nasce desligado, só o super-admin liga).

  Vai junto, e é **inerte**: `DEFINIR_ORG_VE_FINANCEIRO` e a configuração de cobrança da plataforma (`LER_`/`DEFINIR_COBRANCA_PLATAFORMA`). Provado por três caminhos independentes — a linha que recusa o BH antes de tocar o banco, o estado do banco (1 circuito, **0 organizadores**, 0 linhas em `circuito_cobranca`, 0 circuitos com o portão ligado) e o front, que não renderiza os cards com o BH selecionado.

  **Este deploy também acaba com a divergência** que atrapalhou o dia inteiro: publicou-se o arquivo do repositório, então a bateria passa a testar exatamente o que está rodando. Os deploys anteriores saíram de cópias montadas à mão, e o `entrypoint_path` das funções no ar apontava para pastas temporárias — foi essa a origem do descompasso.

  `testes/permissoes.mjs` (novo, **25 asserções**) trava a decisão: as 4 ações removidas, as 5 financeiras com o portão fechado, o portão lido do circuito **certo**, o par que faltava (com o portão ligado, passa), o super-admin continuando a poder tudo, e — o que uma mutação do Guardião Jurídico provou faltar — o organizador barrado em `LISTAR_TELEFONES`, `LISTAR_ORGANIZADORES`, `LER`/`DEFINIR_COBRANCA_PLATAFORMA` e `DEFINIR_ORG_VE_FINANCEIRO`. Bateria: **142 asserções**.

  **Rodada completa do rito, 6 guardiões:** Regulamento GO limpo (nenhum `case` de competição muda, provado por diff normalizado); Segurança GO ("para publicar, nenhuma condição"); Jurídico GO (a mudança só *tira* acesso de terceiro a dado pessoal); Atleta GO (nenhum caminho dele passa pelo diff); Confiabilidade GO com a condição de commitar os testes antes — cumprida; **Experiência do Admin NO-GO para NOMEAR organizador**, não para publicar.

  ⚠️ **NÃO NOMEAR NENHUM ORGANIZADOR AINDA.** Ver `docs/ROADMAP.md`, Onda 0.6 — a lista do que falta antes.

## 2026-09-08
- **Mensagem enviada parava de voltar para "pendente"** — o Juliano mandou 4 mensagens de resultado pelo WhatsApp e as 4 continuaram na fila. Duas causas somadas, e as duas foram corrigidas.
  1. **A chamada morria ao abrir o WhatsApp.** O clique dispara DUAS escritas — `REGISTRAR_MENSAGEM_ENVIADA` (segura a mensagem dentro do mês) e `MARCAR_RESULTADO_COMUNICADO` (é o que segura DEPOIS da virada do mês, `App.jsx:3148`) — e no mesmo gesto abre o WhatsApp, que tira o navegador da frente. No celular a página congela e o `fetch` morre antes de chegar. Agora as duas usam o modo `keepalive`, que sobrevive à saída da página. O botão "✓ Já enviei essa", que **não** sai da página, ficou de fora de propósito: a cota do keepalive é de 64 KB somando todas as chamadas em voo, e gastá-la ali faria faltar para quem precisa.
  2. **O servidor dizia que gravou quando não gravou.** O `case REGISTRAR_MENSAGEM_ENVIADA` embrulhava o insert num try/catch mudo e respondia **sempre** `sucesso: true`. Agora valida `id`/`categoria`/`texto` (400), devolve 500 com a mensagem do banco quando a gravação falha, e trata chave repetida (23505) como sucesso idempotente — que é o caso da chamada keepalive que chega duas vezes. **admin-action v56 → v57**, montado sobre o código que estava no ar (base conferida por sha256 `ab1ab013…`), então as ~163 linhas do financeiro do organizador **continuam sem ir ao ar**.
  3. **O app avisa quando falha**, em vez de engolir com um `console.warn` invisível. Um alerta por sessão de disparo, não um por mensagem — numa fila de 20 com o banco fora, 20 modais seriam pior que o defeito.

  Provado em produção pelo Guardião do Regulamento: as 2 partidas com `resultado_comunicado=false` e zero linha em `mensagens_enviadas` eram exatamente as 4 mensagens do incidente. Ele também pegou que a primeira versão da correção consertava **só metade** — o `MARCAR_RESULTADO_COMUNICADO` tinha ganhado um comentário prometendo o tratamento, sem o tratamento.

  `testes/mensagens.mjs` (novo, 24 asserções) e `banco.recusar(...)` no banco de mentira, que faltava para provar que o código TRATA o erro do banco em vez de só funcionar quando tudo dá certo. Bateria: **117 asserções**, rodada também contra o arquivo híbrido que foi ao ar.

  ⚠️ **Pendência anotada:** `LISTAR_MENSAGENS` tem teto de 200 linhas e agosto sozinho gravou 165. Quando o teto estourar, mensagem antiga sai da janela e **volta a aparecer como pendente** — o mesmo sintoma, por outra causa.

## 2026-09-07
- **Dá para entrar no app rodando na máquina (CORS de desenvolvimento)** — as Edge Functions só aceitavam os domínios de produção, então o app servido por `npm run dev` (localhost:5173) tinha a chamada cortada pelo navegador no preflight: não dava para entrar nem como atleta nem como admin, e só as telas públicas carregavam. Agora `http://localhost:5173` e `http://127.0.0.1:5173` estão na `ALLOWED_ORIGINS`. **No ar:** `despachos-do-dia` v5, `circuito-dados` v3, `athlete-action` v18, `login-atleta` v7, `admin-action` v55. Verificado ao vivo em cada uma: o preflight de localhost devolve a origem local, o do site oficial continua devolvendo o domínio oficial, e `verify_jwt` permaneceu `false` nas cinco. `comprovante-url`, `anonimizar-atleta` e `resetar-pin-atleta` **ficaram de fora de propósito** (portão do Supabase já exige token nelas; liberar CORS não mudaria nada). Login de atleta testado pelo Juliano no app local: entra normal.

  ⚠️ **A `admin-action` v55 NÃO é o financeiro do organizador.** O deploy foi montado a partir do código que estava no ar (v54) **mais as 6 linhas de CORS** — conferido por diff antes de subir: +6, −0. As ~62 linhas do financeiro por circuito e da cobrança da plataforma **continuam sem ir ao ar**, na fonte, esperando o 1º circuito vendido; quando forem, serão a v56. O mesmo vale para `login-atleta` v7, que **não** levou o `veFinanceiro` do `LOGIN_ORGANIZADOR`. Ou seja: o repositório segue à frente do ar nessas duas funções.

- **Achado grave no caminho de publicar o motor — corrigido antes de causar dano** — o `npm run motor:publicar`, criado nesta mesma data, não dizia nada sobre `verify_jwt`, e o padrão do CLI é **ligar** a verificação. As cinco funções que o app chama estão no ar com ela desligada; a primeira execução daquele comando as ligaria, o portão do Supabase passaria a exigir um token que o app não manda, e **login, painel e telas públicas parariam para todo mundo, BH incluído**. Achado pelo Guardião de Confiabilidade (parecer NO-GO). **Corrigido:** criado `supabase/config.toml` declarando o `verify_jwt` de cada função, conferido 9 de 9 contra o que está rodando, e o comportamento confirmado ao vivo nos 5 deploys (portão continuou aberto em todos).

- **Cópia do motor em produção guardada** — não existe rollback de Edge Function (voltar = republicar o código antigo, e o número da versão sempre sobe). O código que estava no ar em 07/09/2026 está em `JULIANO/CLUBE DO TÊNIS DE MESA/BACKUPS/motor-no-ar-2026-09-07/`, uma cópia fiel por função. Sem isso não havia caminho de volta, porque a fonte está à frente do ar.

- **Organizador — Financeiro por circuito (Fatia 2)** — flag `circuitos.org_ve_financeiro` (padrão OFF, **com grant ao anon na mesma migração** — lição do incidente) decide se o organizador vê/gere o financeiro do circuito dele. Ação super-admin `DEFINIR_ORG_VE_FINANCEIRO` + card `FinanceiroOrgCard`; gate no enforcement (config financeira + pagamentos do organizador só passam com o flag ON, senão 403); `LOGIN_ORGANIZADOR` devolve `veFinanceiro`; BottomNav esconde a aba "Pagam." do organizador quando OFF. Migração no ar (verificado: anon `SELECT *` em circuitos OK); edge (admin-action/login-atleta) na fonte, deploya com o 1º circuito vendido; front inerte (sem organizador). Fecha os itens 4 e 6 da revisão de acesso.
- **INCIDENTE resolvido — app fora do ar por `SELECT *` quebrado** — as 4 colunas de cobrança adicionadas em `circuitos` (Fatia 1 de pagamentos) sem grant ao anon quebraram o `getConfig` do app (que faz `SELECT *` implícito em `circuitos`) → "erro de conexão com banco" pra todos. **Fix:** colunas movidas pra tabela privada `circuito_cobranca` (RLS deny) e removidas de `circuitos`; anon voltou a ler (verificado). Dado zero perdido (colunas nulas, ação não deployada). Fonte do admin-action ajustada. Lição registrada na governança: nunca pôr coluna não-anon em tabela lida com `*` (mesmo implícito).
- **Organizador — revisão de acesso validada item a item** — com o Juliano, poder a poder. **Tirados do organizador (só super-admin):** excluir atleta, abrir/cancelar próxima temporada (e `DEFINIR_RODADAS`, que já era bloqueada — rodadas fixas em 6). **Depende do "financeiro por circuito"** (padrão desligado, Fatia própria): config financeira e pagamentos. **Mantidos:** operar rodadas, placar, W.O., inscrições, arquivar, desconto do atleta, público/privado, config geral, mensagens. Aplicado na fonte do `admin-action` (allowlist `ACOES_ORG`); inerte (sem organizador em produção), deploya com o 1º circuito vendido. Regra registrada: taxa da plataforma é **por atleta inscrito**, independe do desconto/isenção (ver PLANO_PAGAMENTOS). Detalhe em `ORGANIZADOR_ACESSO_COMPARATIVO.md`.
- **Organizador — rótulos das abas mais claros (Fatia 1)** — no modo organizador (sub-admin), as abas ganham nomes mais diretos: Etapa→"Rodada", Pend.→"A fazer", Msgs→"Avisos", $→"Pagam."; o super-admin mantém os nomes curtos. Só front. Comparativo e decisões em `ORGANIZADOR_ACESSO_COMPARATIVO.md` (financeiro por circuito e "desfazer sempre" são as próximas fatias).
- **Segurança — vazamento de preço individual fechado** — a função `preco_temporada_atleta` (isento/valor/preço final) era chamável por qualquer anônimo com um id de atleta (ids são públicos no ranking) → dava pra descobrir quem paga quanto/quem é isento. **Corrigido:** a consulta virou autenticada por token de sessão (nova ação `PRECO` no `login-atleta` v6, que deriva o atleta do token) e o EXECUTE da função foi **revogado de anon/authenticated** (só service_role/edge). Front passou a pedir o preço via edge com o token; sem sessão → não mostra. Verificado (anon não executa mais). Destrava um limitador por-usuário no futuro. **Front pendente de `atualizar.sh`** — até publicar, o card de renovação fica sem o preço (degradação suave); publicar logo.
- **Rede de segurança no publicar (`atualizar.sh`)** — o script passou a **testar o build (`npm run build`) ANTES de commitar/enviar**. Se o app tiver erro que quebra o build, nada é publicado e o site atual fica intacto (mensagem clara em pt). Instala dependências na 1ª vez; avisa se faltar Node. Pega a classe de erro de compilação/sintaxe que "publica quebrado pra todos". (Runtime que compila mas quebra na tela ainda passa — próximo nível seria preview + smoke.) Fecha o item "dar rede de segurança ao app de circuito".
- **Pagamentos parados no backlog (aguardando Asaas)** — por decisão do Juliano, a integração real de pagamento (Fatia 5b+) fica no backlog até ele criar a conta Asaas Sandbox + gerar a chave e mandar o jurídico revisar as minutas. Estado e próximos passos registrados em `PLATAFORMA_BACKLOG.md`. A fundação (Fatias 1–4 + 5 design + 5a inerte) segue pronta.
- **Monetização — Fatia 5 (design) + 5a (modelo inerte)** — `PLANO_PAGAMENTOS_FATIA5_INTEGRACAO.md` desenha a integração real com o gateway (Asaas): tabela `cobrancas`, edge `criar-cobranca` + `webhook-asaas` (assinado, idempotente), split, Pix Automático, segurança e teste em sandbox — com os pré-requisitos que bloqueiam o go-live (revisão jurídica + conta Asaas do Juliano). **5a aplicada:** tabela `cobrancas` (ledger ligado ao gateway, RLS deny-all, sem acesso anon, 0 registros) + `circuito_organizadores.asaas_wallet_id`. Inerte e footprint-zero — não cobra nada, nada existente tocado. As fatias 5b+ (chamar o gateway) esperam a conta Asaas.
- **Textos do seletor de sistema (Novo circuito) melhorados** — na criação de circuito, as descrições de A e B foram reescritas: A não cita mais o "BH" e explica que o rating **muda** (o atleta entra com o rating da CBTM e ele sobe/desce conforme os resultados no circuito); B perdeu o "a partida sempre conta" (que dava a entender que nos outros modelos não conta) e agora explica o modelo de pontos (V=2, D=1, todos começam em 0, ranking = soma da temporada). Só texto.
- **Despachos do dia — só ações do dia (edge v3+v4)** — o agregador mostrava itens que não eram ação de hoje. Corrigido em dois pontos: **(1) "processar"** só conta quando a rodada está realmente pronta (mesma regra do botão: rodada ímpar → prazo fechou; par → anterior processada; e todos os jogos da rodada resolvidos) — some o "processar: 5" fantasma do BH (rodadas 5 e 6 têm prazo em 15/09 e 27/09 e jogos por validar). **(2) "backlog"** (atletas aprovados aguardando) só conta quando dá pra incluí-los agora: pré-temporada, ou temporada fora do último terço e com vaga; no último terço (Cap. 11 — sem novas entradas), lotado ou temporada completa, some (esperam a virada). Resultado no BH hoje: **tudo em dia** (validar/processar/W.O./inscrições/divulgar/backlog = 0). Só edge (v4); o código do despachos-do-dia, que não estava versionado, foi salvo no repo.

## 2026-09-06
- **Rótulo do sistema: "Rating" / "Pontos" em todo lugar** — "Sistema A/B" (códigos internos) virou "Sistema Rating" (A) e "Sistema Pontos" (B) via helper `rotuloSistema`, no visitante, na escolha de circuito do atleta E nos dois pontos do admin (seletor/lista). Valor interno "A/B" inalterado; só o texto na tela.
- **Monetização — Fatia 4 (jurídico, minutas)** — `TERMOS_ORGANIZADOR.md` (contrato B2B plataforma↔organizador: objeto, planos fixo+por-atleta, split/KYC, papéis LGPD controlador/operador com o recorte do CPF nacional, rescisão/reembolso/portabilidade) + `POLITICA_PRIVACIDADE.md` (dados, finalidades×bases legais, CPF só-hash, pagamento via gateway sem guardar cartão, direitos do titular, menores, retenção, sessão sem PIN). **Minutas — precisam de revisão de advogado**; pendências listadas no fim de cada uma (contato do controlador/DPO, reembolso do fixo, SLA, foro, confirmação dos papéis LGPD). Sem código.
- **Monetização — Fatia 3 (admin define valores + preview)** — card "💳 Cobrança da plataforma" no admin (só super-admin, circuito ≠ BH): liga/desliga + taxa fixa por temporada + por atleta (fixo R$ ou %), com **preview ao vivo** (usa `calcularCobrancaPlataforma`: receita dos atletas → plataforma fixo+variável → organizador bruto/líquido; alerta quando o fixo deixa o organizador no negativo). Backend: ações `LER_COBRANCA_PLATAFORMA` / `DEFINIR_COBRANCA_PLATAFORMA` no admin-action (super-admin, fora da ACOES_ORG → organizador barrado; BH rejeitado; valida entradas). **Só grava config — não cobra nada** (cobrança real = Fatia 5, com gateway). Inerte hoje: não há circuito não-BH, então o card não aparece e o BH não é tocado. **Edge admin-action commitado no fonte, a deployar quando existir o 1º circuito vendido** (padrão do projeto). ⚠️ *Corrigido em 08/09: a v55 acabou sendo outra coisa — a liberação de CORS de 07/09, montada sobre a v54. Quando o financeiro for ao ar, será a v56.*
- **Monetização — Fatia 2 (cálculo)** — função pura `calcularCobrancaPlataforma` (config da cobrança da plataforma + nº de atletas pagos → repartição em centavos: receita dos atletas, fixo, variável por atleta, total da plataforma, bruto e líquido do organizador). Cobrança desligada → plataforma 0, organizador leva tudo (Caso 1/BH). Provada em harness (7 cenários: desligada, só fixo, por atleta fixo/%, combinado, 0 atletas com líquido negativo honesto, arredondamento de %). Inerte — nada a chama ainda; entra na Fatia 3 (preview no admin).
- **Monetização — estratégia fechada + Fatia 1 (fundação inerte)** — documento `PLANO_PAGAMENTOS.md` com o modelo decidido: Caso 1 (circuito próprio) = cobrança única por atleta/temporada; Caso 2 (circuito vendido) = fixo por temporada + variável por atleta via split. Gateway = Asaas (aposta de trabalho); meio = Pix Automático; jurídico em paralelo; **valores parametrizados** (Juliano define depois). Fatia 1 aplicada: colunas de config da cobrança da plataforma em `circuitos` (`cobranca_plataforma_ativa`, `taxa_plataforma_temporada_cent`, `taxa_plataforma_por_atleta_tipo/valor`), todas desligadas por padrão, **sem grant ao anon** (dado financeiro admin-only). Inerte e footprint-zero: BH (Caso 1) intocado; leitura pública intacta.
- **Inscrição avisa em qual temporada vai valer (por fase)** — o formulário/confirmação de inscrição passou a mostrar um aviso honesto conforme a fase do circuito (Cap. 11): pré-temporada → "entra na Temporada X ao aprovar"; temporada em andamento → "fica na fila, admin inclui no próximo par"; último terço (2 últimas rodadas) → "temporada atual fechada; sua inscrição vale para a PRÓXIMA temporada". Sempre lembrando que passa por aprovação do admin. Resolve a confusão do "Temporada 1" fixo (ex.: o BH está na rodada 6/6 → hoje toda inscrição é pra próxima temporada). RPC `circuitos_abertos_vagas()` estendido (aditivo) pra devolver `fase`/`temporada_numero`/`rodadas_por_temporada`/`rodada_atual`; front lê e monta a mensagem. Não trava a inscrição (captura o interesse). Footprint-zero.
- **Documentação consolidada (dedup)** — removidas ~22 duplicatas de `.md` da raiz do repo que já existiam em `docs/` (base canônica sincronizada com o projeto do Claude), sincronizando antes o único que estava mais novo na raiz. Raiz ficou só com `README.md` (do código); `docs/` segue com os 42 canônicos + `docs/backups/`. Fonte única de verdade documental agora é `docs/`. Registrado em `curadoria-log.md`.
- **Roadmap sincronizado + confirmação de que o hardening não é preciso** — verificado que `status` está em `SEASONAL_COLS`, então inscrição/aprovação num circuito não-BH grava `status` só em `circuito_atletas`, nunca na `atletas` global → atleta não-BH normal não vaza pro roster do BH (o `demo-juliano` era semente legada). O follow-up de "endurecer o roster do BH" fica **dispensado**. `ROADMAP_MULTICIRCUITO.md` atualizado: itens 1–4 e 6 marcados FEITOS; o próximo passo é o **Piloto real** (ação do Juliano).
- **Passe de teste "admin não-BH" (prontidão do piloto) + limpeza do circuito demo** — auditoria de escopo do `admin-action`: toda ação que apaga/escreve é filtrada por `circuito_id` (inclusive a virada nos dois ramos) — operar um circuito não-BH não toca o BH. **Achado:** o BH montava o roster pela regra legada `atletas.status='ativo'`, e 2 atletas de teste do circuito `demo-juliano` (Ana/Bruno Demo) vazavam pra dentro do BH (seriam sorteados/virados). **Corrigido** (decisão do Juliano): removido o circuito demo inteiro + os 2 atletas só-demo, preservando a conta do Juliano. Transação FK-segura, backup em `docs/backups/`, BH provado byte-idêntico (hashes de atletas e de competição do BH idênticos antes/depois). Só resta o circuito BH. Follow-up opcional: endurecer a leitura do roster do BH pra não depender de status global.
- **Pendências mais claras — resumo "Precisa de você"** — a tela de Pendências passou a abrir com um painel "🚩 Precisa de você" que lista, em português claro, QUAL é cada pendência (nº + o que é) e O QUE fazer (Validar/Aprovar/Processar/Finalizar/Cobrar), com toque que leva direto até a seção. Cada seção acionável ganhou uma linha de instrução curta. Os dois ajustes (auto-validação, inscrições abertas) saíram do topo — eram confundidos com pendências — e foram pro fim, sob "⚙️ Ajustes do circuito". Só front, sem mudar nenhuma ação existente.
- **Resumo inclui inscrições novas** — o painel "Precisa de você" ganhou a linha "📝 X inscrição(ões) nova(s) → Aprovar", que leva direto pra aba Inscrições (aprovar inscrição é ação do admin, mesmo morando em outra aba). O item do resumo agora aceita ir pra uma aba (setTab) ou rolar até uma âncora.
- **Correção do resumo — só o que é ação AGORA** — o painel "Precisa de você" estava pedindo "processar a rodada" só por existir partida validada, mesmo com a rodada ainda aberta. Corrigido: "Processar rating" só aparece pra rodadas GENUINAMENTE prontas (mesma regra do botão: prazo fechou na rodada ímpar / rodada anterior já processada na par, E todas as partidas resolvidas, E sem trava da anterior). "Resultado incompleto" só entra no resumo quando o prazo do jogo já venceu — dentro do prazo é espera normal pelo atleta, não ação do admin. Lógica verificada por simulação dos casos-chave. Mensagem de "sem pendências" reescrita pra deixar claro que rodadas abaixo podem estar só aguardando o prazo.
- **Experiência do admin — Despachos como tela inicial + contadores nas abas** — (1) o card "📋 Despachos do dia" agora abre e carrega sozinho ao entrar no painel (antes exigia um toque em "Abrir"), então o admin já cai no que precisa de ação, por circuito. (2) A barra de abas do admin ganhou selo com o nº de pendências do circuito selecionado: "Inscr." (inscrições aguardando aprovação), "Pend." (partidas aguardando validação + solicitações de W.O.) e "Msgs" (mensagens de todas as categorias ainda não enviadas no par mensal). "9+" acima de 9. Só-leitura, footprint-zero. (Só front — `atualizar.sh`.)
- **Inscrição — Fatia 6 (janela/vagas)** — a tela de seleção passou a ler os circuitos abertos via RPC seguro `circuitos_abertos_vagas()` (SECURITY DEFINER, só campos públicos + `ativos`, `max_atletas`, `cheio`; BH conta de `atletas`, não-BH de `circuito_atletas`; grant anon/authenticated). Circuito cheio ganha selo "🎟️ Fila de espera — circuito cheio" no card e na confirmação: a inscrição ainda entra (vira fila), porque o teto é aplicado na promoção do backlog, não na inscrição. Footprint-zero: BH não está cheio (14/20), então nada muda no fluxo dele. Com isso a fase "Inscrição por circuito/região" fecha as fatias 1–6.
- **Inscrição — Fatia 4 (Região)** — na confirmação da inscrição, quando há 2+ circuitos abertos, aparece um aviso leve "📍 Jogos presenciais em [cidade/UF]" pedindo que o atleta confirme que joga naquela região (informativo, não bloqueia — o organizador é o gate real). Footprint-zero: com só o BH aberto (1 circuito), o aviso fica dormente e o fluxo é idêntico. Falta a Fatia 6 (janela/vagas).
- **Despachos do Dia — Fatia 3 (lembrete), MVP** — tarefa agendada do Claude ("Despacho do dia", dias de semana 8h) que consulta o banco e envia por notificação o resumo das pendências por circuito (só contagens, sem dado pessoal). Roda com o app do Claude aberto/na próxima abertura — não é servidor 24/7. Push nativo dentro do app fica como evolução futura.
- **Despachos do Dia — Fatia 2 (agir na hora)** — agregador v2 devolve a rodada pronta pra processar por circuito (`processarRodada` + `processarPronta`); card ganhou botão "⚙️ Processar rodada N" com confirmação, escopado no circuito (super-admin foca via trocarCircuito; organizador no dele). Trava de segurança: só aparece se a rodada estiver 100% resolvida (o BH, com rodada incompleta, não mostra botão). Teste ao vivo num circuito B descartável, BH comparado por hash de competição.

## 2026-09-05
- **Despachos do Dia — Fatia 1** — novo edge `despachos-do-dia` (agregador só-leitura; super-admin vê todos os circuitos, organizador só os dele; devolve contagens por circuito, sem dado pessoal) + card "📋 Despachos do dia" no painel admin (mostra por circuito o que precisa de ação e leva à tela certa). Consultas provadas contra o BH (4 a processar, 2 backlog). Verificação ponta-a-ponta ao vivo com o PIN do Juliano.
- **Regulamento v03-12 (Sistema A) publicado como documento** — `docs/REGULAMENTO_TENIS_DE_MESA_v03-12.md`, extraído fielmente do texto do app (com 2ª rodada no **dia 27**). Preenche a lacuna do "regulamento vigente ausente do projeto". Os PDFs antigos (v03-4, v03-11, com dia 25) ficam superados — devem ser removidos/marcados no projeto.
- **Despachos do Dia (proposta)** — mini-spec em `PLANO_DESPACHOS.md` + item no roadmap. Tela única de ações do dia, agregada por papel (super-admin = todos os circuitos; organizador = o dele) + lembrete no celular. Ainda não iniciado.
- **Virada de temporada do BH escopada** — admin-action **v54**. O ramo do BH também passou a arquivar/deletar só por `circuito_id` (resultado idêntico pro BH; nunca toca outro circuito). Resolve a pendência do delete global. Leitura do ranking do BH também escopada.
- **Curador do Projeto** — novo par de agentes (`curador-projeto` + `supervisor-curador`); criados `INDICE_PROJETO.md` e este CHANGELOG.

## 2026-09-04
- **Virada de temporada para circuitos não-BH** — admin-action **v53** + RPC escopado `arquivar_partidas_temporada_circuito`. Provada ao vivo num circuito descartável, BH byte-idêntico.
- **3 guardiões novos** — Regulamento/Motor, Jurídico/LGPD, Confiabilidade/Deploy (+ supervisores). Check geral do projeto com eles (nada crítico; BH intacto).
- **Toggle Público/Privado do circuito** — admin-action **v52** (ação `DEFINIR_PUBLICO`) + card no admin.
- **Cancelar circuito** — admin-action **v51** (ENCERRAR/REATIVAR/EXCLUIR_CIRCUITO) + card no admin; seletor mostra circuitos encerrados.
- **Correções do visitante** — refresh mantém a lista da vitrine e o circuito aberto; vitrine mostra abertos/fechados com cadeado.
- **"Continuar conectado" do atleta** — token de sessão (não guarda PIN); login-atleta **v5**, circuito-dados **v2**.

## Antes de 2026-09-04 (marcos consolidados)
- **Circuito privado + hub do atleta** — coluna `publico`, porteiro `circuito-dados`, RLS de leitura, switcher multi-circuito, login-atleta v4.
- **Papéis (organizador)** — `circuito_organizadores`, enforcement no admin-action (allowlist + escopo por recurso), modo organizador no front.
- **Participar** — atleta existente entra em 2º circuito (login-atleta), com backfill de CPF.
- **CPF como identidade nacional** — `atleta_documento` blindado, HMAC no edge, consentimento `cpf-2026-08-v1`, obrigatório na inscrição.
- **Inscrição por circuito** — gate "Inscreva-se" → circuitos abertos → seleção → formulário do circuito certo.
- **Motor Sistema B** — pontos V=2/D=1, pareamento sorteio/grupos + bye, W.O. automatizado, regulamento vB-01.
- **Plataforma A1/A2** — CRIAR_CIRCUITO + formulário "Novo circuito" + seletor de circuito no admin.
- **Fundação multi-circuito** — Modelo B (`circuitos` + `circuito_atletas`), roteamento por `circuitoId`, dual-write.
