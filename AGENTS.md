# somosconnect — pagina estatica

HTML puro, sem build, sem package.json. Preview local: `npx -y serve . -l 3001`

- Branch de sync com Lovable: `master`. Nunca renomear.
- Nunca `git push --force`, `git rebase`, `git commit --amend` ou `git squash`.
- Sempre `git pull` antes de `git push`.
- Commit pequeno e frequente; diff grande quebra o preview.
- Mudanca cirurgica (texto, cor, espacamento). Nao reestruturar pasta sem pedido.
- `index.html` concentra CSS e JS inline; editar por trecho, nao reescrever o arquivo.
- Nao introduzir bundler, framework ou dependencia sem pedir.