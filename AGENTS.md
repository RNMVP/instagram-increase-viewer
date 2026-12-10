# AGENTS.md

## Fluxo de branches

`dev` é a branch de integração; `main` só recebe `dev` quando o usuário pede.

1. **Início**: o trabalho parte de `origin/dev` (um worktree novo nasce da `main`: `git reset --hard origin/dev` antes da primeira edição).
2. **Fim**: ao terminar uma tarefa bem-sucedida (incluindo a resolução de um ticket do wayfinder), commit, push da branch e PR para `dev` (`gh pr create --base dev`).
3. **Merge**: faça você mesmo, com `gh pr merge --merge`, e depois atualize `dev` localmente para a próxima tarefa partir dela.

Os passos 2 e 3 são aprovação permanente: abra e faça o merge sem perguntar. Nunca faça push direto, merge ou force-push na `main`. Branches `research/*` nunca entram em `dev` nem em `main`.

## Agent skills

### Issue tracker

Issues ficam como arquivos markdown em `.scratch/<feature>/` na raiz do workspace. See `docs/agents/issue-tracker.md`.

### Triage labels

Os cinco labels padrão (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`), gravados numa linha `Status:` de cada issue. See `docs/agents/triage-labels.md`.

### Domain docs

Multi-context: `GLOSSARY-MAP.md` na raiz do workspace aponta um `GLOSSARY.md` por bounded context em `instagram-increase-viewer-api/src/<bc>/`. See `docs/agents/domain.md`.
