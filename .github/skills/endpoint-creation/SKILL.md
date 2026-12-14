---
name: endpoint-creation
description: Design and implement API endpoints in TypeScript with clear repository, service, controller, and route responsibilities, following the repository's existing conventions.
---

# Skill: criação de endpoints

Use esta skill quando a tarefa pedir um endpoint novo ou uma mudança de endpoint que atravesse as camadas de rota, controller, service e repository. O objetivo é seguir o código real do branch e manter as fronteiras de responsabilidade; não invente uma API ou infraestrutura ausente.

## Pré-requisitos e decisões

1. Leia `src/index.ts`, `package.json`, `tsconfig.json` e as implementações próximas de cada camada. Procure como a aplicação cria/monta o servidor e rotas, injeta dependências, valida entrada, trata erros, acessa persistência e testa handlers.
2. Confirme método HTTP, caminho, parâmetros, corpo, resposta, códigos de status, autenticação/autorização, validações e comportamento de erro a partir do pedido, documentação ou código existente. Não presuma nomes de campos nem regras de negócio.
3. O estado atual conhecido deste repositório contém apenas um `src/index.ts` mínimo: não há endpoints ou camadas implantadas. O `package.json` inclui `@types/express`, mas não o pacote runtime `express`; não conclua que Express ou qualquer servidor já funciona por causa dos tipos instalados.
4. Se a implementação exigir escolher framework HTTP, banco/ORM, contrato de API, autenticação ou política de erro que não tenha sido definida, pare e pergunte sobre essa decisão. Não instale dependências nem crie uma persistência em memória como substituto silencioso.
5. Depois de confirmar o padrão real, implemente apenas o caminho vertical necessário. Se não houver precedentes, use a separação da seção abaixo apenas após as decisões de infraestrutura e contrato estarem claras.

## Responsabilidade por camada

Quando a organização atual não definir outra estrutura, o padrão recomendado é `src/repositories/`, `src/services/`, `src/controllers/` e `src/routes/`, com um arquivo por recurso, por exemplo `<recurso>.repository.ts`. Adapte nomes e estrutura se o branch já tiver uma convenção.

- **Route:** associa método/caminho, middleware existente e handler do controller. Não consulta persistência nem implementa regras de domínio.
- **Controller:** extrai e valida dados HTTP usando o mecanismo existente, chama service e traduz resultado para o contrato HTTP. Não contém queries nem regra de negócio. Não importe `Request`/`Response` para camadas internas.
- **Service:** implementa regras e coordena operações usando dependências explícitas; recebe dados tipados de aplicação, sem objetos HTTP. Define comportamento de não encontrado/conflito/validação conforme padrões já existentes.
- **Repository:** isola leitura/escrita na persistência configurada e retorna tipos previsíveis. Não define status HTTP nem formata respostas. Reutilize o adapter/ORM existente e transações quando a operação realmente exigir atomicidade.

Mantenha os tipos de entrada/saída coerentes entre camadas e evite duplicar definições de contrato. Use injeção de dependências conforme o padrão local; não adicione singleton global, container ou abstração genérica sem necessidade demonstrada.

## Implementação

1. Escreva/atualize primeiro o contrato e o comportamento esperado; confira se nomes de rota e payload não conflitam com endpoints atuais.
2. Faça parsing e validação na fronteira HTTP com a biblioteca já adotada. Validação de TypeScript não valida dados recebidos em runtime. Não confie cegamente em `req.body`, parâmetros ou valores vindos de serviços externos.
3. Implemente persistência no repository e regra de negócio no service; mantenha controller e route finos. Respeite as convenções de async/await e propagação de erros locais.
4. Monte a rota no composition root existente. Não reescreva `src/index.ts` como servidor Express nem adicione framework sem decisão explícita quando não houver implementação prévia.
5. Não engula exceções, não retorne dados fictícios ou sucesso-shaped fallback, não exponha stack traces/segredos e não use `any` para contornar incompatibilidades. Siga o middleware/error handler existente; se não houver política definida, esclareça-a antes de criar uma nova.
6. Atualize documentação de API somente no formato existente. Não inclua mudança de banco, migração, autenticação ou endpoints extras fora do escopo.

## Testes e validação

- Siga a infraestrutura de testes existente; não introduza framework de teste novo sem necessidade e alinhamento.
- Cubra o comportamento relevante em camadas: regras do service, interação/persistência do repository e contrato/status HTTP do endpoint. Use mocks nos limites apropriados, sem testar implementação trivial.
- Rode os testes focados existentes, `pnpm lint` e `pnpm build`; rode também checks de formatação dos arquivos alterados quando aplicável.
- Verifique montagem da rota e integração com o composition root, além de tipos, imports e paths. Não considere um arquivo de route isolado como endpoint completo.
- Ao concluir, informe quais partes foram adicionadas, decisões assumidas e verificações executadas; identifique claramente qualquer infraestrutura ou decisão bloqueada.
