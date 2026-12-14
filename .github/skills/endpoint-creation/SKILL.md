---
name: endpoint-creation
description: Implement TypeScript API endpoints in existing or new projects, following established architecture or scaffolding repository, service, controller, and route layers when needed.
---

# Skill: criação de endpoints

Use esta skill para criar ou alterar endpoints em projetos TypeScript. Em projetos existentes, siga os padrões reais. Em projetos novos ou áreas sem implementação, estabeleça um caminho vertical mínimo com as camadas repository, service, controller e routes, respeitando as decisões aprovadas. Não assuma que exemplos deste repositório já existem em outro branch ou projeto.

## 1. Inspeção e decisões

1. Leia o pedido, composition root/entrypoint, manifest, configuração TypeScript, documentação de API, endpoints relacionados, middlewares, persistência e testes. Identifique como a aplicação inicia o servidor, monta rotas, injeta dependências, valida entrada e traduz erros.
2. Classifique a área como existente, nova ou parcialmente implementada. Em área existente, replique a implementação mais próxima. Em projeto novo, confirme as restrições e decisões arquiteturais antes de criar infraestrutura.
3. Defina o contrato a partir do pedido ou documentação: método e caminho, parâmetros, corpo, resposta, status, validação, autenticação/autorização e erros. Não invente regras de negócio ou campos.
4. Não presuma que tipos de uma biblioteca significam que ela está instalada em runtime. Neste repositório, por exemplo, `@types/express` existe no perfil observado, mas não indica que Express esteja instalado. Confirme sempre manifests e código atuais.
5. Se o pedido não definir uma escolha relevante — framework HTTP, banco/ORM, autenticação ou formato de erro — e o código também não estabelecer padrão, pergunte antes de introduzi-la. Não substitua persistência real por dados em memória nem adicione dependências/framework silenciosamente. Para detalhes de baixo impacto e reversíveis, adote o padrão local ou a opção mínima compatível.

## 2. Responsabilidades das camadas

Quando essas camadas já existirem, preserve sua estrutura e nomenclatura. Se forem necessárias e estiverem ausentes, use como padrão inicial diretórios como `src/repositories/`, `src/services/`, `src/controllers/` e `src/routes/`, com arquivos por recurso, por exemplo `<recurso>.repository.ts`.

- **Route:** associa método/caminho, middleware existente e controller. Não consulta persistência nem implementa regra de domínio.
- **Controller:** valida/adapta os dados HTTP com os mecanismos existentes, chama service e traduz resultados para o contrato HTTP. Não contém queries nem regra de negócio; objetos HTTP não devem vazar para camadas internas.
- **Service:** implementa regras de negócio e coordena operações com dependências explícitas; recebe dados tipados de aplicação, sem conhecer framework ou tipos HTTP.
- **Repository:** isola leitura/escrita na persistência configurada e retorna tipos previsíveis. Não define status HTTP nem formata respostas. Reutilize adapter/ORM existentes e transações quando a operação exigir atomicidade.

Mantenha tipos de entrada/saída coerentes entre camadas e evite duplicar contratos. Use injeção de dependências conforme o padrão local; não adicione singleton global, container ou abstração genérica sem necessidade demonstrada. Se a arquitetura estabelecida no projeto usar outra divisão equivalente, não a reestruture apenas para forçar esses nomes.

## 3. Implementação vertical

1. Confirme que o contrato não conflita com rotas existentes e identifique os pontos de montagem e tipos a atualizar.
2. Faça parsing e validação na fronteira HTTP com a biblioteca já adotada. Tipos TypeScript não validam dados em runtime. Trate corpo, parâmetros e dados externos como não confiáveis.
3. Implemente persistência no repository e regra de negócio no service; mantenha controller e route finos. Respeite async/await, transações e propagação de erros locais.
4. Conecte as camadas e registre a rota no composition root real; um arquivo de rota isolado não constitui endpoint completo. Em projeto novo, crie somente os entrypoints e infraestrutura necessários ao escopo e decisões aprovadas.
5. Siga middleware/política de erro existente. Não engula exceções, retorne dados fictícios ou fallback de sucesso, exponha stack traces/segredos, nem use `any` ou casts para contornar incompatibilidades. Se não houver política definida, esclareça antes de criar uma nova.
6. Atualize documentação de API e configuração diretamente afetadas. Não inclua migrações, autenticação, endpoints ou mudanças de infraestrutura fora do escopo.

## 4. Testes e validação

- Siga a infraestrutura de testes existente. Em projeto novo sem testes, não introduza framework apenas por hábito; confirme a necessidade e compatibilidade antes.
- Cubra o comportamento novo de forma focada: regras de negócio do service, persistência relevante do repository e contrato/status HTTP. Use mocks nos limites apropriados, sem testar implementação trivial.
- Rode testes pertinentes, lint, build/type-check e formatação conforme scripts reais do projeto. Confirme tipos, imports, paths, registro de rota e composição da aplicação.
- Reporte quais verificações foram executadas e quaisquer decisões, suposições ou bloqueios. Separe falhas preexistentes das introduzidas pela mudança.

## Critérios de conclusão

- O endpoint está ligado ao servidor e às dependências reais, com contrato e comportamento consistentes com o pedido.
- Cada camada mantém suas responsabilidades; nenhuma regra, persistência ou dado fictício foi inventado para preencher lacunas.
- Projetos existentes mantêm seus padrões; projetos novos recebem apenas a estrutura mínima necessária, após decisões relevantes estarem claras.
- Testes e verificações pertinentes passaram, ou limitações estão explicitadas.
