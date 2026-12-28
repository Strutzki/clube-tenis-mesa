# Motor no ar em 28/12/2026 — antes da v70

`ar-admin-action-v69.ts` é o fonte do `admin-action` **v69** baixado do ar
(`supabase functions download`) em 28/12/2026. Ele é **byte-idêntico** ao
`supabase/functions/admin-action/index.ts` de `91c8eb5`, conferido com `diff`.

Serve para VOLTAR caso a v70 (ROADMAP 1.3ab, 2ª etapa: partida fechada não recebe
placar; o "Recusar" sai do servidor) precise ser revertida. Edge Function não tem
rollback: voltar é republicar este arquivo, o que cria uma versão nova (v71).
