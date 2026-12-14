# Instruções para agentes

## Contexto do repositório

- Este projeto é uma API em TypeScript. O pacote é gerenciado por `pnpm` (`pnpm@10.12.1`); use `pnpm` e mantenha `pnpm-lock.yaml` sincronizado quando dependências realmente precisarem mudar.
- O TypeScript usa modo estrito, módulos `Node16`, saída em `dist/` e código de aplicação em `src/`. Preserve as opções de `tsconfig.json`; não enfraqueça a tipagem para contornar erros.
- O ESLint usa configuração flat em `eslint.config.mjs`, com regras recomendadas de TypeScript e Prettier integrado. O Prettier usa aspas simples, ponto e vírgula, sem vírgula final, largura 100 e indentação de 2 espaços. Respeite também `.editorconfig`.
- No estado atual observado, `src/index.ts` é o único arquivo de aplicação e apenas lê `PORT` e escreve uma mensagem no console. Não há implementação existente de endpoints, repositórios, serviços, controllers, rotas, servidor HTTP ou persistência a imitar. `@types/express` está nas dependências de desenvolvimento, mas isso não significa que Express esteja instalado ou configurado em runtime.
- Por isso, trate qualquer arquitetura de endpoint descrita abaixo como convenção para uma implementação nova, não como comportamento já existente. Reconfirme o estado do branch antes de cada tarefa e siga qualquer implementação mais recente que já tenha sido adicionada.

## Regras gerais de implementação

1. Antes de editar, examine os arquivos e scripts pertinentes, busque padrões próximos e determine o escopo exato. Reutilize dependências, tipos, tratamento de erros e convenções que já existam.
2. Faça mudanças pequenas e completas. Não invente regras de negócio, contratos HTTP, autenticação, banco de dados, ORM, framework ou formato de erro. Quando uma decisão desse tipo for necessária e não estiver especificada nem definida no código, peça esclarecimento antes de introduzi-la.
3. Mantenha limites claros entre transporte HTTP, regras de negócio e persistência. Não acesse banco de dados no controller nem coloque lógica de HTTP no service ou repository.
4. Use tipos explícitos e `unknown` para dados externos quando apropriado. Valide entrada na fronteira da aplicação; não use `any`, asserções de tipo ou valores padrão para mascarar dados inválidos.
5. Propague erros conforme o padrão do projeto. Não engula exceções, não retorne sucesso como fallback e não exponha detalhes internos em respostas HTTP. Não adicione logging de dados sensíveis.
6. Evite dependências novas quando as existentes resolvem o problema. Não adicione framework, banco, biblioteca de validação ou infraestrutura apenas para completar um exemplo.
7. Atualize documentação diretamente afetada. Não reformate arquivos sem relação com a mudança.

## Convenção para endpoints novos

Primeiro procure uma implementação equivalente no branch atual e replique-a. Se ainda não houver estrutura de camadas, use a seguinte separação apenas quando ela for compatível com as decisões de framework e persistência do projeto:

- `src/repositories/<recurso>.repository.ts`: consultas e operações de persistência; recebe/devolve tipos de domínio ou persistência, sem importar tipos HTTP.
- `src/services/<recurso>.service.ts`: regras de negócio e coordenação; depende da abstração/repository, sem conhecer Express ou `Request`/`Response`.
- `src/controllers/<recurso>.controller.ts`: adapta parâmetros e corpo HTTP para chamadas de serviço e converte resultados/erros para respostas conforme o contrato estabelecido.
- `src/routes/<recurso>.routes.ts`: declara método e caminho, associa middleware existente e controller; não contém regra de negócio.

Use nomes, organização, injeção de dependências, DTOs, validação, códigos de status e formato de resposta já adotados, se existirem. Monte a rota no ponto de composição já usado pela aplicação. Se não existir servidor HTTP, contrato de API ou persistência definidos, não os escolha silenciosamente como parte de uma tarefa de endpoint; esclareça a decisão necessária.

## Verificação

- Para alterações TypeScript, rode os scripts relevantes definidos em `package.json`, normalmente `pnpm lint` e `pnpm build`.
- Para formatação, use o Prettier instalado e confira apenas os arquivos envolvidos; não aplique `--write` indiscriminadamente ao repositório.
- Se houver testes ou infraestrutura de testes no branch atual, acrescente testes focados para o comportamento novo e rode os testes pertinentes. Não afirme que verificações passaram se não foram executadas.
- Não altere regras de lint, `tsconfig.json` ou scripts existentes só para fazer uma implementação passar; corrija a causa ou explique a incompatibilidade.

## Skills disponíveis

- Use `.github/skills/lint-setup/SKILL.md` para criar ou ajustar lint, formatação e scripts de qualidade.
- Use `.github/skills/endpoint-creation/SKILL.md` para planejar e implementar endpoints através das camadas repository, service, controller e routes.
