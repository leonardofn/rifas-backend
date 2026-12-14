---
name: lint-setup
description: Establish or improve linting and formatting for TypeScript projects, adapting to existing conventions or bootstrapping a new project with a small, coherent toolchain.
---

# Skill: lint e padronização de código

Use esta skill para criar, completar, corrigir ou documentar lint, formatação e scripts de qualidade em um projeto TypeScript. Ela atende projetos existentes e novos: preserve a configuração estabelecida quando houver; em projetos novos, monte apenas o boilerplate necessário, compatível com as restrições e ferramentas escolhidas para o projeto.

## Perfil observado deste repositório

No branch em que esta skill foi criada, há `pnpm@10.12.1`, ESLint flat config (`eslint.config.mjs`), TypeScript strict, integração ESLint/Prettier, `.prettierrc`, `.editorconfig` e scripts `lint`, `lint:fix` e `format`. O Prettier usa aspas simples, ponto e vírgula, sem vírgula final, largura 100 e indentação 2. Esse é apenas um exemplo de perfil existente, pode estar desatualizado e não é requisito para outros projetos; reabra as configurações antes de agir.

## Procedimento

1. **Delimite e classifique.** Identifique se a tarefa pede setup inicial, correção, cobertura de novos arquivos, scripts ou apenas documentação. Determine se é projeto existente, novo ou parcialmente configurado.
2. **Inspecione o projeto existente.** Leia os manifests e lockfiles, scripts, configuração de lint/format, configuração do compilador, arquivos ignore e estrutura de fontes. Confirme versões, gerenciador, linguagem e caminhos incluídos. Não presuma nomes ou comandos a partir do perfil de outro projeto.
3. **Em projetos existentes, preserve e estenda.** Reuse ferramentas, versões e convenções atuais. Faça a menor alteração necessária, sem migração de ferramenta, reformatação ampla, redução de regras, mudanças de strictness ou ignores abrangentes para ocultar problemas.
4. **Em projetos novos, estabeleça o mínimo coerente.** Siga gerenciador, runtime, linguagem, framework e restrições fornecidos. Para TypeScript/Node sem toolchain indicada, ESLint e Prettier podem ser uma opção inicial: escolha versões compatíveis entre si e com o runtime, configure lint para fontes relevantes e artefatos fora do escopo, defina formatação consistente e ofereça scripts explícitos de lint/check/fix apenas quando úteis. Se a escolha da stack ou restrições de versão não estiverem claras e tiverem impacto relevante, pergunte antes de instalar ou gerar arquivos. Não copie configurações completas de outro projeto cegamente.
5. **Mantenha ferramentas consistentes.** Evite regras duplicadas ou conflitos entre ESLint e formatter. Centralize as convenções no formato já adotado. Inclua os arquivos de código pertinentes e exclua somente artefatos conhecidos (`node_modules`, builds gerados), sem esconder fontes ou testes por conveniência.
6. **Controle dependências e alterações.** Prefira dependências existentes. Se uma ferramenta realmente faltar e for aprovada/necessária, use o gerenciador do projeto para adicioná-la e atualizar o lockfile; não edite lockfiles manualmente. Aplique `--fix` e formatadores de escrita somente no escopo necessário e examine o diff.
7. **Valide o resultado.** Rode os comandos reais do projeto; normalmente lint, build/type-check e check de formatação dos arquivos alterados. Em setup novo, execute os scripts recém-configurados e confirme que cobrem os diretórios esperados. Corrija problemas introduzidos e reporte falhas preexistentes separadamente.

## Critérios de conclusão

- O setup cobre os arquivos relevantes do projeto e os comandos estão documentados ou são evidentes nos scripts.
- Linter, formatter, compilador e convenções de editor são compatíveis, sem afrouxamentos ou ignores usados para silenciar erros.
- Em projeto novo, a configuração é mínima, executável e alinhada às decisões aprovadas; em projeto existente, a mudança preserva os padrões locais.
- As verificações pertinentes foram executadas ou suas limitações são informadas claramente.
- O diff não contém dependências, formatação ampla ou configuração sem relação com a solicitação.
