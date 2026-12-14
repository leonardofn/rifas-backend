# Instruções para agentes

Estas instruções foram escritas para este repositório, mas seus princípios e skills são reutilizáveis em projetos existentes ou novos. Trate o perfil abaixo como uma observação do branch, não como premissa universal: reavalie o estado e adapte as instruções a cada tarefa.

## Perfil observado deste repositório

- API em TypeScript, gerenciada por `pnpm@10.12.1`; mantenha `pnpm-lock.yaml` sincronizado se dependências precisarem mudar.
- TypeScript estrito, módulos `Node16`, saída em `dist/` e fontes em `src/`. Preserve as opções de `tsconfig.json`; não enfraqueça a tipagem para contornar erros.
- ESLint flat config em `eslint.config.mjs`, com regras recomendadas TypeScript e Prettier integrado. O Prettier usa aspas simples, ponto e vírgula, sem vírgula final, largura 100 e indentação de 2 espaços. Respeite `.editorconfig`.
- No branch em que estas instruções foram criadas, `src/index.ts` é o único arquivo de aplicação e apenas lê `PORT` e escreve uma mensagem no console. Não há servidor HTTP, endpoints, camadas de repository/service/controller/routes ou persistência a imitar. `@types/express` está em devDependencies, mas não implica que Express esteja instalado ou configurado em runtime.
- Esse perfil pode ficar desatualizado. Confirme novamente os arquivos e siga a implementação atual antes de cada tarefa.

## Como adaptar a tarefa ao projeto

1. Examine o pedido, os arquivos pertinentes, scripts, dependências, documentação e testes. Identifique padrões existentes e restrições do projeto; não tome o perfil acima como verdade em outro branch, repositório ou momento.
2. Classifique o trabalho:
   - **Projeto existente:** preserve arquitetura, convenções e contratos já adotados. Estenda o padrão mais próximo, sem migrações ou reestruturações fora do escopo.
   - **Projeto novo ou área ainda não implementada:** estabeleça somente a estrutura mínima para o pedido, alinhada às restrições fornecidas. Não finja que as convenções sugeridas abaixo já existem.
   - **Projeto parcialmente implementado ou inconsistente:** siga a implementação mais próxima e mantenha compatibilidade; proponha mudanças maiores somente se forem necessárias e autorizadas.
3. Separe fatos observados, decisões explícitas do pedido e escolhas ainda abertas. Não invente regras de negócio, contratos HTTP, framework, persistência, autenticação, formato de erros ou ferramenta de testes. Se uma escolha em aberto bloquear uma implementação segura, peça esclarecimento; para detalhes reversíveis e de baixo impacto, siga o padrão existente ou a opção mínima compatível.
4. Faça mudanças pequenas e completas. Reutilize tipos, utilitários, dependências, validação, tratamento de erros e testes existentes. Evite dependências novas quando o que já existe resolver o problema.
5. Mantenha limites claros entre transporte HTTP, regras de negócio e persistência. Use tipos explícitos e `unknown` para dados externos quando apropriado; valide dados na fronteira. Não use `any`, casts ou defaults para mascarar dados inválidos.
6. Propague erros conforme o padrão do projeto. Não engula exceções, retorne sucesso como fallback ou exponha detalhes internos; não registre dados sensíveis.
7. Atualize documentação diretamente afetada. Não reformate arquivos nem altere configuração sem relação com a tarefa.

## Convenção para endpoints

Primeiro replique o padrão de endpoints que já exista. Se o projeto for novo ou não tiver essas camadas, use a separação abaixo como estrutura inicial quando for compatível com o pedido e com as decisões de arquitetura:

- `src/repositories/<recurso>.repository.ts`: consultas/operações de persistência; sem dependência de tipos HTTP.
- `src/services/<recurso>.service.ts`: regras de negócio e coordenação; sem dependência de `Request`/`Response` ou framework HTTP.
- `src/controllers/<recurso>.controller.ts`: valida/adapta entrada HTTP, chama services e converte resultados para o contrato estabelecido.
- `src/routes/<recurso>.routes.ts`: declara método/caminho e associa middleware e controller; sem regra de negócio.

Adapte diretórios, nomenclatura, injeção, DTOs, validação, códigos de status e formato de resposta ao projeto. Monte a rota no composition root existente. Em um projeto novo, só introduza framework, banco/ORM, autenticação, validação ou política de erro quando isso estiver definido pelo pedido ou aprovado pelo usuário. A presença de tipos de uma biblioteca não prova que seu runtime esteja instalado.

## Verificação

- Descubra os scripts e ferramentas do projeto antes de executar comandos. Para este repositório, alterações TypeScript normalmente pedem `pnpm lint` e `pnpm build`; em outros projetos use o gerenciador e os scripts reais.
- Confira formatação apenas nos arquivos afetados; não aplique `--write` indiscriminadamente.
- Se houver infraestrutura de testes, acrescente testes focados para o comportamento novo e rode os testes pertinentes. Em projetos novos, não introduza framework de teste sem necessidade e alinhamento.
- Não afirme que verificações passaram se não foram executadas. Separe falhas preexistentes das causadas pela mudança.

## Skills disponíveis

- Use `.github/skills/lint-setup/SKILL.md` para configurar lint e formatação em projetos TypeScript existentes ou novos.
- Use `.github/skills/endpoint-creation/SKILL.md` para implementar endpoints através das camadas repository, service, controller e routes, seguindo ou estabelecendo o padrão adequado.