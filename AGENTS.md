# Regras de sync com Lovable

- Nunca `git push --force`, `git rebase` ou `git squash` no `main`.
- Sempre `git pull` antes de `git push`.
- Nao editar `.env`. Nao commitar `.env.local`.
- Mudanca de schema so via `supabase migration new` + `supabase db push`.
- Rodar `npm run build` antes de cada commit.
- Nao renomear pastas de `src/`, `supabase/` ou `public/`.
