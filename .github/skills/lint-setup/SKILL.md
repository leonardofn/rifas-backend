---
name: lint-setup
description: Configure or improve TypeScript linting and code formatting using this repository's existing ESLint, Prettier, pnpm, and strict TypeScript conventions.
---

# Skill: lint e padronização de código

Use esta skill quando a tarefa pedir para criar, completar, corrigir ou documentar o boilerplate de lint, formatação ou scripts de qualidade. O objetivo é integrar a configuração ao projeto existente, não substituir ferramentas sem necessidade.

## Estado conhecido do projeto

- Gerenciador: `pnpm@10.12.1`.
- Configuração ESLint flat: `eslint.config.mjs`; inclui ESLint recommended, regras recommended do `@typescript-eslint`, Prettier como regra, `no-console` como warning, `no-unused-vars` como erro e imports de tipos consistentes.
- Prettier: `.prettierrc`; aspas simples, ponto e vírgula, sem vírgula final, largura 100, indentação 2, parênteses de arrow functions evitados quando possível.
- EditorConfig: espaços, 2 colunas, LF, UTF-8, sem espaços finais e newline final.
- Scripts existentes: `lint`, `lint:fix`, `format`; configuração TypeScript estrita em `tsconfig.json`.

Sempre reabra os arquivos e `package.json` no branch atual: o estado acima pode ter mudado. Preserve as versões e regras atuais, a menos que haja um problema concreto relacionado à solicitação.

## Procedimento

1. **Delimite a solicitação.** Identifique se ela pede configuração inicial, correção de uma falha, novos scripts, cobertura de novos arquivos ou apenas documentação. Não transforme uma tarefa pontual em migração de ferramenta.
2. **Inspecione o estado.** Leia `package.json`, `pnpm-lock.yaml`, `eslint.config.mjs`, `.prettierrc`, `.prettierignore`, `.editorconfig`, `tsconfig.json` e os diretórios relevantes. Confira se as ferramentas já estão instaladas e se o comando solicitado é compatível com as versões presentes.
3. **Preserve os padrões existentes.** Faça a menor alteração necessária. Mantenha ESLint flat config, TypeScript strict, integração com Prettier e convenções EditorConfig. Não desative regras, reduza strictness, adicione ignores abrangentes ou formate todo o repositório como atalho.
4. **Complete o boilerplate apenas quando necessário.** Garanta comandos claros e não redundantes para lint, correção automática e formatação/check de formatação. Inclua os arquivos TypeScript pertinentes sem lintar artefatos (`dist`, `build`, `node_modules`). Não suponha que scripts estejam ausentes antes de verificá-los.
5. **Controle dependências.** Prefira dependências e versões já declaradas. Se uma ferramenta realmente estiver faltando, adicione somente o necessário com `pnpm` e atualize o lockfile; nunca edite o lockfile manualmente nem adicione plugins por preferência pessoal.
6. **Faça mudanças seguras.** `--fix` e Prettier `--write` modificam arquivos. Use-os apenas no escopo necessário, examine o diff e preserve alterações preexistentes. Não aplique correções automáticas a todo o código sem autorização ou necessidade clara.
7. **Valide.** Rode os comandos afetados, normalmente `pnpm lint`, `pnpm build` e `pnpm exec prettier --check <arquivos alterados>`. Se scripts foram adicionados ou ajustados, execute-os pelo nome no `package.json`. Corrija falhas introduzidas pela mudança; reporte falhas preexistentes separadamente.

## Critérios de conclusão

- Os scripts e as configurações correspondem ao escopo solicitado e cobrem os arquivos de código relevantes.
- ESLint e Prettier não se contradizem e o formato permanece consistente com `.prettierrc` e `.editorconfig`.
- Build e verificações pertinentes terminam com sucesso, ou limitações/falhas não relacionadas ficam explícitas.
- O diff não contém reformatação, dependências, ignores ou alterações de regras sem relação com a tarefa.
