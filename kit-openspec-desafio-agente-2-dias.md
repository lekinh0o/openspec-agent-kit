# Kit OpenSpec para desafio com agente em 2 dias

**Contexto:** desafio ponta a ponta com agente de IA, prazo de 2 dias, front e back definidos pelo scaffold da avaliação.  
**Método:** OpenSpec sem depender da CLI: **Explore → Propose → Apply → Archive**.  
**Objetivo:** entregar produto funcionando e deixar evidência de julgamento:
problema entendido, decisões justificadas, fatias validadas e limites honestos.

> A regra do convite e do enunciado vence este kit. Use somente recursos,
> modelos, arquivos e ferramentas permitidos na avaliação. Não cole segredo,
> token, dado pessoal ou código de outro processo nos prompts.

---

## 1. Como usar este kit

1. Leia o enunciado inteiro antes de abrir o agente.
2. Faça inventário do scaffold: stack, versões, comandos, testes e restrições.
3. Use **Plan** para Explore/Propose e decisões grandes.
4. Use **Ask** para entender código, erro ou trade-off sem alterar arquivos.
5. Use **Agent** somente para uma fatia pequena, especificada e testável.
6. Depois de cada fatia: rode, leia o diff inteiro, teste bordas e registre a decisão.
7. Envie cedo uma versão funcionando; depois evolua em incrementos seguros.
8. Reserve o fim do Dia 2 para fechar. Feature nova na reta final é risco, não ambição.

### Mapa OpenSpec × modos do agente

| OpenSpec | Modo provável | Artefato | Pergunta que responde |
|---|---|---|---|
| Explore | Plan/Ask | notas de entendimento | Qual problema e para quem? |
| Propose | Plan | `proposal.md`, `specs/`, `design.md`, `tasks.md` | O que será feito e como saberemos que funciona? |
| Apply | Agent | código + testes por fatia | A menor fatia vertical está pronta e provada? |
| Verify | Ask/Agent direcionado | revisões e correções mínimas | Segurança, testes, escala e UX sustentam a entrega? |
| Archive | Ask/Agent | README + decisões + limites | Outra pessoa consegue rodar, entender e evoluir? |

Se a plataforma permitir criar arquivos, use:

```text
openspec/changes/<nome-da-mudanca>/
  proposal.md
  design.md
  tasks.md
  specs/<capacidade>/spec.md
```

Se não permitir ou se isso poluir o scaffold, use `docs/` com os mesmos nomes.
Não instale CLI, dependência ou framework só para imitar o OpenSpec.

### Princípios que pontuam

- **Usuário antes da tecnologia:** toda tela e endpoint deve ajudar uma decisão.
- **Spec curta e executável:** requisito sem cenário testável é opinião.
- **Uma fatia por vez:** API + tela + teste, caminho feliz primeiro.
- **Trade-off explícito:** duas opções, escolha, consequência e corte.
- **Agente sob direção:** contexto, restrição, critério de pronto e validação humana.
- **Simples correto > sofisticado quebrado:** principalmente em stack nova para você.
- **Honestidade operacional:** README só afirma o que o código realmente faz.

---

## 2. Cronograma de 2 dias

Ajuste os blocos ao horário real do prazo. Preserve as proporções e os marcos.

### Dia 1 — entender, especificar e provar o caminho feliz

| Bloco | Duração sugerida | Entrega do bloco | Marco de saída |
|---|---:|---|---|
| 0. Regras e inventário | 30–45 min | stack, comandos, restrições, prazo | scaffold roda sem alteração |
| 1. Explore | 45–60 min | usuário, requisitos, ambiguidades, suposições | problema em 3 frases |
| 2. Propose | 60–90 min | proposal, specs WHEN/THEN, design, tasks | escopo Dia 1/Dia 2/cortes |
| 3. Arquitetura/ADR | 30–45 min | decisão principal registrada | alternativa descartada com motivo |
| 4. Esqueleto executável | 45–60 min | healthcheck, rota/tela mínima, README inicial | subir do zero seguindo comandos |
| 5. Fatia 1 vertical | 2–3 h | caminho feliz ponta a ponta + testes | usuário completa a tarefa principal |
| 6. Validação e envio seguro | 30–45 min | testes, diff lido, bordas, submit/marco | versão funcionando preservada |
| 7. Fechamento do dia | 20–30 min | tasks atualizadas, riscos e próximo passo | Dia 2 começa sem redescoberta |

**Meta do Dia 1:** não é “quase tudo”. É uma versão pequena, coerente e
demonstrável. Se a Fatia 1 não fechar, corte a Fatia 2 antes de sacrificar testes.

### Dia 2 — completar valor, endurecer e fechar como produto

| Bloco | Duração sugerida | Entrega do bloco | Marco de saída |
|---|---:|---|---|
| 1. Retomada | 15 min | reler proposal/tasks/riscos | prioridade única definida |
| 2. Fatia 2 vertical | 2–3 h | segundo valor mais importante + testes | fluxo principal completo |
| 3. Fatia 3 opcional | 60–90 min | somente se tudo estiver verde | nenhum regresso |
| 4. Revisões dirigidas | 60–90 min | segurança, testes, escala, UX, observabilidade | achados triados por severidade |
| 5. Correções mínimas | 60–90 min | só defeitos reais e de maior impacto | testes continuam verdes |
| 6. Archive/README | 45–60 min | como rodar, decisões, cortes, limites | clone limpo segue o README |
| 7. Ensaio final | 30 min | rodar do zero, caminho feliz e bordas | submit final sem edição posterior |
| 8. Defesa oral | 15 min | problema, arquitetura, trade-off, escala | explicação em 5 minutos |

**Regra de congelamento:** nas últimas 2 horas, nenhuma feature nova. Só bug,
teste, documentação e validação. Na última meia hora, só conferir e enviar.

### Cortes por nível

| Nível | Manter | Cortar primeiro |
|---|---|---|
| Essencial | caminho feliz, validação, autorização, erro consistente, teste principal, README | animações, filtros avançados, tempo real |
| Importante | paginação, estados vazio/erro, idempotência, métrica comparada, logs/healthcheck | exportação, personalização, cache complexo |
| Desejável | alerta configurável, SSE, cache de agregação, acessibilidade refinada | multi-região, fila externa, CQRS, microsserviços |

Se o tempo apertar, corte nesta ordem:

1. Tempo real → polling curto ou atualização manual.
2. Gráficos sofisticados → tabela clara com comparação.
3. Filtros combinados → período + um filtro principal.
4. Alertas configuráveis → regra fixa explicada.
5. Cache/fila externos → índice, paginação e desenho de evolução no README.
6. Cadastro completo → usuário seed/login simples permitido pelo scaffold.

Nunca corte: autorização por recurso, validação de entrada, teste do caminho
feliz, tratamento de erro e instruções para rodar.

---

## 3. Prompts prontos para copiar

Troque os trechos entre `[colchetes]`. Um objetivo por prompt. Não peça “faça tudo”.

### Prompt 0 — Inventário do scaffold (Ask ou Plan)

```text
Analise o repositório/scaffold atual sem alterar nenhum arquivo.

Contexto: desafio ponta a ponta, prazo de 2 dias, stack conforme o scaffold realmente indicar.

Liste com evidência nos arquivos:
1. Stack, versões, gerenciadores e comandos para instalar, rodar e testar.
2. Estrutura atual de front, back, banco, testes e configuração.
3. O que já funciona e o que é apenas placeholder.
4. Restrições prováveis: dependências, rede, autenticação, banco e deploy.
5. Riscos de lutar contra o scaffold e a forma mais simples de evoluir nele.
6. Um smoke test mínimo para provar que o ambiente está saudável.

Não proponha reescrever a base. Separe fato observado de suposição.
```

**Validação sua:** execute os comandos. Se não rodar limpo, resolva isso antes
de especificar feature.

### Prompt 1 — Explore: entender antes de codar (Plan)

```text
Leia o enunciado abaixo e o inventário do scaffold. Não gere código e não
altere arquivos ainda.

Enunciado:
[cole somente o enunciado permitido]

Produza:
1. Usuário principal, trabalho que ele precisa concluir e decisão que o
   produto deve melhorar.
2. Requisitos funcionais explícitos, numerados.
3. Requisitos não funcionais: segurança, desempenho, escala, UX,
   observabilidade e prazo.
4. Ambiguidades. Para cada uma: interpretação mais razoável, impacto e como
   registrar a suposição.
5. Critérios de aceite testáveis, em linguagem observável.
6. Fora de escopo para 2 dias, com motivo.
7. Riscos técnicos e perguntas que só o scaffold/código pode responder.

Não invente requisito. Quando inferir, marque como [suposição].
```

**Validação sua:** reescreva usuário/problema com suas palavras. Se não couber
em três frases, o escopo ainda está nebuloso.

### Prompt 2 — Propose completo (Plan)

```text
Com base no Explore aprovado abaixo, crie uma proposta no estilo OpenSpec,
sem implementar código.

Explore aprovado:
[cole a versão revisada por você]

Restrições:
- Prazo total de 2 dias.
- Usar a stack e os comandos reais do scaffold: [stack/comandos].
- Front e back conforme confirmados pelo scaffold.
- Sem dependência nova sem justificativa e alternativa com a base atual.
- Entrega em fatias verticais testáveis; caminho feliz primeiro.

Gere quatro artefatos:
1. proposal.md: problema, usuário, objetivo, escopo, fora de escopo,
   impacto e critérios de sucesso.
2. specs/<capacidade>/spec.md: requisitos SHALL e cenários WHEN/THEN,
   incluindo erro, vazio, permissão e duplicidade quando aplicável.
3. design.md: componentes, fluxo de dados, contratos, estado, segurança,
   escala, observabilidade, riscos e trade-offs.
4. tasks.md: checklist por fatia vertical, com teste que prova cada fatia e
   ordem de corte se o tempo apertar.

Cada requisito precisa ter pelo menos um cenário verificável. Não prometa
tempo real, fila externa ou cache distribuído sem necessidade demonstrada.
```

### Prompt 3 — Arquitetura com trade-offs (Plan/Ask)

```text
Proponha exatamente 2 arquiteturas viáveis para a proposta aprovada, usando
[stack real do scaffold].

Para cada opção, mostre:
- componentes e responsabilidades;
- fluxo de leitura e de escrita;
- onde fica o estado e quem é dono de cada dado;
- autenticação/autorização por recurso;
- como escala leitura e escrita;
- testes mais importantes;
- riscos, custo de implementação em 2 dias e o que fica difícil depois.

Recomende a opção mais simples que atende aos critérios de aceite.
Diga explicitamente o que você cortaria primeiro se restasse só metade do
tempo. Não gere código.
```

**Validação sua:** escolha você. Registre em ADR curto; não terceirize a decisão.

### Prompt 4 — Quebrar em fatias verticais (Plan)

```text
Quebre o design aprovado em fatias verticais em ordem de valor para o usuário.

Para cada fatia, informe:
1. Resultado observável para o usuário.
2. Requisitos/cenários WHEN/THEN cobertos.
3. Endpoints, telas, dados e migrações envolvidos.
4. Teste automatizado mínimo: caminho feliz e uma borda relevante.
5. Dependências da fatia anterior.
6. Estimativa relativa: P/M/G e risco principal.
7. Se é essencial, importante ou desejável.

A Fatia 1 deve ser o menor caminho feliz ponta a ponta, rodável e enviável.
Nenhuma fatia pode ser só “back” ou só “front” sem prova de uso.
```

### Prompt 5 — Esqueleto executável (Agent)

```text
Implemente somente o esqueleto executável da proposta aprovada.

Escopo permitido:
- [healthcheck/rota inicial/tela inicial conforme scaffold]
- configuração por ambiente sem segredo real;
- erro JSON consistente, se houver API;
- README inicial com instalar, rodar e testar;
- um smoke test automatizado.

Restrições:
- Não implemente regra de negócio ainda.
- Não adicione dependência sem justificar antes.
- Não altere arquivos fora de [pastas permitidas] sem explicar.
- Preserve comandos e convenções do scaffold.

Ao final, liste arquivos alterados, comandos executados, resultado dos testes
e como validar manualmente. Se algo não rodar, diga exatamente onde falhou.
```

### Prompt 6 — Apply de uma fatia (Agent; repetir)

```text
Implemente somente a Fatia [N]: [resultado para o usuário].

Spec aplicável:
[cole requisitos e cenários WHEN/THEN desta fatia]

Design aprovado:
[cole somente o trecho relevante]

Restrições:
- Stack/versões/comandos: [dados reais do scaffold].
- Sem dependência nova sem justificativa.
- Validação de entrada na borda e autorização por recurso no servidor.
- Erros consistentes, sem vazar detalhe interno.
- Front com estados carregando, vazio, erro com retry e sucesso.
- Não refatore código fora da fatia.
- Não altere comportamento já validado sem teste que prove a necessidade.

Entrega obrigatória:
1. Código da fatia.
2. Teste automatizado do caminho feliz.
3. Teste de uma borda: [inválido/vazio/duplicado/sem permissão/divisão por zero].
4. Lista de arquivos alterados e motivo de cada um.
5. Comandos para rodar testes e validar manualmente.
6. Limites ou suposições que restaram.

Pare ao concluir esta fatia. Não avance para a próxima.
```

### Prompt 7 — Fatia de listagem com métricas (Agent, adaptar)

Use somente se o enunciado confirmar esse domínio.

```text
Implemente a fatia de listagem de recursos com métricas por período.

Usuário: [usuário principal] decidindo [decisão central].
Métricas: somente as que o enunciado pedir.
Regras:
- Cada usuário vê apenas seus recursos; autorização no servidor.
- Período validado; intervalo inválido retorna erro consistente.
- Divisão por zero retorna valor nulo ou zero conforme spec, nunca NaN/Inf.
- Ordenação e paginação com limite máximo.
- Tela mostra comparação ou contexto suficiente para decidir, não só número.
- Estados carregando, vazio, erro com retry e sucesso.

Testes obrigatórios:
- cálculo correto em fixture pequena conferível manualmente;
- registro sem eventos/métricas;
- usuário A não acessa recurso do B;
- período inválido.

Não implemente ingestão, alerta ou tempo real nesta fatia.
```

### Prompt 8 — Fatia de ingestão idempotente (Agent, adaptar)

```text
Implemente somente a ingestão de eventos [tipos do enunciado].

Requisitos:
- event_id obrigatório e único para idempotência.
- Reenvio do mesmo event_id não duplica métrica e retorna resultado estável.
- Validação de tipo, recurso, timestamp e valores na borda.
- Autorização: evento só entra em recurso do usuário autenticado.
- Escrita transacional quando houver mais de uma alteração.
- Índice nas colunas de filtro/agregação realmente usadas.
- Log estruturado sem token, segredo ou payload sensível.

Testes:
- evento válido;
- mesmo event_id duas vezes;
- evento inválido;
- recurso de outro usuário.

Explique onde está o gargalo com 100x volume e qual seria o próximo passo,
sem implementar fila externa agora, salvo se o scaffold já a fornecer.
```

### Prompt 9 — Entender código antes de mexer (Ask)

```text
Explique o fluxo atual de [arquivo/função/endpoint] sem alterar código.

Mostre:
1. Entrada, validações, regras, persistência e saída.
2. Quem chama e quem depende desse comportamento.
3. Testes existentes e o que eles realmente provam.
4. Bordas não tratadas: vazio, inválido, duplicado, permissão, concorrência.
5. Menor alteração segura para [objetivo], arquivos prováveis e risco.

Cite arquivos e trechos. Separe fato de inferência.
```

### Prompt 10 — Depurar com causa raiz (Ask primeiro; Agent depois)

```text
Investigue esta falha sem corrigir ainda.

Sintoma: [o que acontece]
Esperado: [comportamento da spec]
Passos para reproduzir: [passos]
Evidência: [erro/log/teste, sem segredo]
Última fatia alterada: [resumo]

Entregue:
1. Hipóteses ordenadas por probabilidade.
2. Evidência a favor e contra cada hipótese.
3. Menor experimento para confirmar a causa.
4. Correção mínima provável e teste de regressão necessário.

Não proponha reescrita ampla. Depois que eu confirmar a causa, implementamos.
```

Depois da confirmação:

```text
Implemente a correção mínima da causa confirmada: [causa].
Adicione primeiro ou junto um teste que reproduz a falha.
Não altere comportamento fora do defeito. Rode o teste novo e a suíte
relevante. Liste diff resumido, comandos e resultado.
```

### Prompt 11 — Revisão de segurança (Ask)

```text
Revise o código atual somente quanto a segurança. Não altere arquivos ainda.

Verifique:
- autenticação e autorização por recurso, incluindo IDs trocados manualmente;
- validação/sanitização e consultas parametrizadas;
- segredos, tokens, logs e mensagens de erro;
- CORS, rate limit e abuso de escrita/login;
- senha/hash/sessão/JWT, se existirem;
- vazamento entre usuários/contas;
- dependências ou configurações perigosas evidentes.

Liste achados por severidade: evidência, impacto, correção mínima e teste que
prova. Separe defeito real de recomendação genérica. Se não houver evidência,
não invente achado.
```

### Prompt 12 — Revisão de testes (Ask)

```text
Revise a cobertura atual sem alterar arquivos ainda.

Mapeie cada requisito/cenário WHEN/THEN para:
- teste existente que o prova;
- lacuna;
- risco se ficar sem teste;
- menor teste adicional recomendado.

Priorize caminho feliz, autorização, idempotência, cálculo com zero,
entrada inválida e erro de integração. Não recomende teste trivial só para
aumentar percentual. Indique testes frágeis ou que apenas repetem a implementação.
```

### Prompt 13 — Revisão de escala e desempenho (Ask)

```text
Revise somente escala e desempenho. Não altere arquivos ainda.

Analise:
- consultas N+1, índices, paginação e ordenação;
- agregações caras e possibilidade de pré-agregar/cache com TTL;
- escrita e ingestão: lote, idempotência, transação e gargalo;
- chamadas externas com timeout/contexto e cancelamento;
- front: requisições repetidas, abort, cache e renderização desnecessária;
- estado na API e escala horizontal.

Para cada achado: evidência, impacto provável, correção mínima para 2 dias e
evolução futura. Diga qual é o primeiro gargalo com 100x volume e por quê.
Não recomende microsserviço, Kafka ou cache distribuído sem gargalo demonstrado.
```

### Prompt 14 — Revisão de UX e usuário no centro (Ask)

```text
Revise a experiência atual do ponto de vista de [usuário principal], sem
alterar arquivos ainda.

Avalie:
- a tarefa principal pode ser concluída sem instrução externa?
- números têm contexto, comparação e próxima ação clara?
- estados carregando, vazio, erro, sucesso e sem permissão;
- formulários: validação, mensagens e recuperação de erro;
- acessibilidade básica: label, foco, teclado, contraste;
- responsividade e densidade de informação;
- textos ambíguos ou jargão desnecessário.

Liste no máximo 7 melhorias por impacto, com correção mínima. Não proponha
redesign completo.
```

### Prompt 15 — Revisão de observabilidade e operação (Ask)

```text
Revise observabilidade e operação sem alterar arquivos ainda.

Verifique healthcheck, logs estruturados, request id, métricas de latência e
erro, timeout, graceful shutdown, configuração por ambiente e mensagens para
diagnóstico. Aponte qualquer log com segredo ou dado sensível.

Entregue achados por severidade, correção mínima e como validar. Não adicione
plataforma externa de observabilidade nesta etapa.
```

### Prompt 16 — Corrigir achados triados (Agent)

```text
Implemente somente estes achados aprovados da revisão:
[cole achados numerados]

Para cada um:
- faça a correção mínima;
- adicione ou ajuste teste que prove;
- não altere comportamento fora do achado;
- não adicione dependência sem justificar.

Ao final, relacione achado → arquivos → teste → resultado.
Se algum achado for falso positivo, pare e mostre a evidência em vez de corrigir.
```

### Prompt 17 — Archive e README (Ask para rascunho; Agent para editar)

```text
Gere o rascunho final do README a partir do código e das specs reais.
Não invente funcionalidade, comando, métrica ou integração que não exista.

Estrutura:
1. Problema e usuário.
2. O que foi entregue.
3. Como instalar, configurar, rodar e testar, com comandos exatos.
4. Arquitetura em diagrama textual e fluxo principal.
5. Decisões e trade-offs, incluindo alternativa descartada.
6. Segurança e isolamento entre usuários.
7. Testes existentes e o que eles provam.
8. Cortes de escopo e motivo.
9. Limites conhecidos.
10. Próximos passos em ordem, incluindo primeiro gargalo com 100x volume.
11. Como o agente foi usado: fases, validação por diff/testes e decisões humanas.

Marque qualquer informação que precise da minha confirmação.
```

### Prompt 18 — Defesa da solução (Ask)

```text
Atue como entrevistador técnico cético. Faça perguntas difíceis sobre esta
solução, uma de cada vez, cobrindo:
- problema e usuário;
- arquitetura e trade-off principal;
- segurança e isolamento;
- testes e bordas;
- escala com 100x volume;
- o que foi cortado;
- onde o agente errou ou poderia errar e como validei.

Depois da minha resposta, aponte lacuna e sugira uma resposta de até 60
segundos, sem inventar fato que não esteja no código/README.
```

---

## 4. Templates OpenSpec

### 4.1 `proposal.md`

````markdown
# Proposal: [nome curto da mudança]

## Problema
[Usuário] hoje não consegue [tarefa/decisão] porque [dor/evidência].

## Objetivo
Permitir que [usuário] conclua [resultado observável] em [contexto].

## Escopo
- [capacidade 1]
- [capacidade 2]
- [capacidade 3]

## Fora de escopo
- [item] — motivo: [prazo/risco/dependência]; impacto: [consequência].

## Suposições
- [suposição] — se estiver errada, muda [impacto].

## Critérios de sucesso
- [resultado mensurável/observável]
- [teste ou demonstração que prova]
- [limite de desempenho/qualidade, se houver]

## Riscos
- [risco] — mitigação: [ação]; plano B: [corte].
````

### 4.2 `specs/<capacidade>/spec.md`

````markdown
# Spec: [capacidade]

## ADDED Requirements

### Requirement: [nome observável]
O sistema SHALL [comportamento obrigatório] para [usuário/contexto].

#### Scenario: caminho feliz
- **WHEN** [ação e dados válidos]
- **THEN** [resultado observável]
- **AND** [efeito persistido ou exibido]

#### Scenario: entrada inválida
- **WHEN** [dado inválido/ausente]
- **THEN** o sistema SHALL rejeitar com [erro consistente]
- **AND** nenhum dado parcial SHALL ser persistido

#### Scenario: sem permissão
- **WHEN** [usuário tenta acessar recurso de outro]
- **THEN** o sistema SHALL negar o acesso
- **AND** não SHALL revelar existência ou conteúdo do recurso

#### Scenario: vazio
- **WHEN** não houver [dados]
- **THEN** a interface SHALL mostrar estado vazio compreensível
- **AND** SHALL oferecer a próxima ação válida, se existir

### Requirement: [segundo comportamento]
O sistema SHALL [...]

#### Scenario: [borda relevante]
- **WHEN** [...]
- **THEN** [...]
````

Regras da spec:

- Um requisito = um comportamento verificável.
- Cenário descreve entrada e resultado, não implementação.
- Inclua erro, vazio, permissão e duplicidade quando forem plausíveis.
- Não use “rápido”, “intuitivo” ou “escalável” sem número ou critério.
- Se mudar requisito, atualize spec e teste juntos.

### 4.3 `design.md`

````markdown
# Design: [nome da mudança]

## Contexto e restrições
- Stack/scaffold: [...]
- Prazo: 2 dias
- Restrições: [...]

## Arquitetura
```text
[Front] -> HTTPS/JSON -> [API] -> [Serviço] -> [Repositório] -> [Banco]
```

## Componentes e responsabilidades
| Componente | Responsabilidade | Não faz |
|---|---|---|
| Front | [...] | [...] |
| API | [...] | [...] |
| Serviço | [...] | [...] |
| Repositório | [...] | [...] |

## Fluxos principais
### Leitura
1. [...]
2. [...]

### Escrita
1. [...]
2. [...]

## Contratos
- Endpoint: [método/rota]
- Entrada: [...]
- Saída: [...]
- Erro: `{code, message, details}` ou padrão do scaffold
- Paginação: [...]

## Dados e consistência
- Entidades/chaves/índices: [...]
- Idempotência: [...]
- Transações: [...]

## Segurança
- Autenticação: [...]
- Autorização por recurso: [...]
- Validação/segredos/CORS/rate limit: [...]

## Escala e desempenho
- Leitura: [...]
- Escrita: [...]
- Primeiro gargalo com 100x: [...]
- Evolução: [...]

## Observabilidade
- Healthcheck/logs/métricas/timeouts: [...]

## Trade-offs
| Decisão | Alternativa | Motivo | Consequência |
|---|---|---|---|
| [...] | [...] | [...] | [...] |

## Riscos e plano B
- [risco] -> [mitigação/corte]
````

### 4.4 `tasks.md`

````markdown
# Tasks: [nome da mudança]

## Fatia 1 — [resultado para o usuário] [essencial]
- [ ] Spec/cenários revisados
- [ ] Contrato de API definido
- [ ] Back implementado com validação e autorização
- [ ] Front implementado com estados carregando/vazio/erro/sucesso
- [ ] Teste caminho feliz
- [ ] Teste de borda: [...]
- [ ] Rodar aplicação e validar manualmente
- [ ] Ler diff inteiro
- [ ] Atualizar README/decisões
- [ ] Marco/submit seguro

## Fatia 2 — [resultado] [essencial/importante]
- [ ] [...]

## Fatia 3 — [resultado] [desejável; cortar se necessário]
- [ ] [...]

## Endurecimento
- [ ] Revisão de segurança
- [ ] Revisão de testes
- [ ] Revisão de escala
- [ ] Revisão de UX
- [ ] Revisão de observabilidade
- [ ] Correções mínimas aprovadas

## Archive
- [ ] README final conferido contra o código
- [ ] Rodar do zero seguindo só o README
- [ ] Limites e próximos passos registrados
- [ ] Submit final
````

### 4.5 ADR curto

````markdown
## ADR-[número]: [decisão]

**Contexto:** [problema, prazo e restrições]  
**Decisão:** [escolha]  
**Alternativa descartada:** [opção] porque [motivo concreto]  
**Consequências:** [ganho, custo e limite]  
**Revisitar quando:** [gatilho mensurável]
````

### 4.6 Registro de decisões e validação

````markdown
## Decisões
- Suposições: [...]
- Arquitetura: [...] porque [...]; descartado [...] porque [...]
- Cortes: [...] (motivo: [...]; impacto: [...])
- Segurança: [...]
- Escala: primeiro gargalo [...]; próximo passo [...]

## Uso do agente e validação humana
| Fase/fatia | Pedido ao agente | Validação feita | Correção/discordância |
|---|---|---|---|
| Explore | [...] | [...] | [...] |
| Fatia 1 | [...] | testes + diff + manual | [...] |
| Revisão | [...] | triagem por severidade | [...] |
````

### 4.7 README final

````markdown
# [Nome do produto]

[Uma frase: usuário, problema e resultado.]

## O que foi entregue
- [...]

## Como rodar
### Pré-requisitos
- [versões reais]

### Configuração
```bash
cp .env.example .env
# preencher somente variáveis locais; nunca versionar segredo
```

### Instalar e iniciar
```bash
[comandos exatos]
```

### Testar
```bash
[comandos exatos]
```

## Arquitetura
```text
[diagrama textual]
```

## Decisões e trade-offs
- [...]

## Segurança
- [...]

## Testes
- [teste] prova [comportamento].

## Cortes e limites conhecidos
- [...]

## Próximos passos
1. [...]
2. [...]

## Uso do agente
O agente foi usado nas fases Explore/Propose/Apply/Verify. Cada fatia foi
validada com testes, leitura de diff e execução manual; decisões e cortes
foram revisados humanamente.
````

---

## 5. Checklists

### 5.1 Antes de codar

- [ ] Regras do teste e recursos permitidos lidos.
- [ ] Enunciado inteiro lido sem agente.
- [ ] Scaffold roda e testes existentes passam.
- [ ] Usuário/problema escritos em três frases.
- [ ] Ambiguidades viraram suposições registradas.
- [ ] Proposal, specs, design e tasks revisados.
- [ ] Fatia 1 é vertical, pequena e enviável.
- [ ] Cortes e plano B definidos.

### 5.2 Segurança

- [ ] Autenticação conforme scaffold/enunciado.
- [ ] Autorização por recurso no servidor, não só escondendo botão.
- [ ] Teste de isolamento entre usuários.
- [ ] Entrada validada e limitada; query parametrizada.
- [ ] Segredo fora de código, prompt, log e README.
- [ ] `.env.example` sem valor real.
- [ ] CORS restrito ao necessário.
- [ ] Rate limit em login/escrita quando aplicável.
- [ ] Erro externo sem stack trace ou detalhe interno.
- [ ] Senha com hash forte; token nunca logado.
- [ ] Upload/arquivo, se houver, com tipo/tamanho/caminho validados.

### 5.3 Testes

- [ ] Caminho feliz ponta a ponta ou integração principal.
- [ ] Regra/cálculo com fixture conferível manualmente.
- [ ] Zero, vazio, nulo e limite de paginação.
- [ ] Entrada inválida sem persistência parcial.
- [ ] Sem autenticação e sem permissão.
- [ ] Duplicidade/idempotência quando houver escrita repetível.
- [ ] Erro de dependência/banco quando relevante.
- [ ] Front: estado vazio/erro e ação principal, se o scaffold suportar.
- [ ] Suíte relevante verde depois de cada correção.

### 5.4 Escala e desempenho

- [ ] Paginação com limite máximo.
- [ ] Índice nas colunas de filtro/ordenação/agregação usadas.
- [ ] Sem N+1 evidente.
- [ ] Agregação não recalcula universo inteiro sem necessidade.
- [ ] Escrita idempotente e transacional onde precisa.
- [ ] Timeout/contexto em chamada externa.
- [ ] API stateless; estado em banco/cache apropriado.
- [ ] Front sem loop de requisição; abort/cache quando aplicável.
- [ ] Primeiro gargalo com 100x nomeado no README.

### 5.5 UX

- [ ] Tarefa principal evidente na primeira tela.
- [ ] Número com período, comparação e significado.
- [ ] Carregando, vazio, erro com retry e sucesso.
- [ ] Formulário valida no cliente e no servidor.
- [ ] Mensagem de erro diz como corrigir.
- [ ] Label, foco, teclado e contraste básicos.
- [ ] Responsivo sem cortar ação principal.
- [ ] Nenhuma ação destrutiva sem confirmação quando aplicável.

### 5.6 Observabilidade e operação

- [ ] Healthcheck simples e verdadeiro.
- [ ] Log estruturado com request id, sem segredo.
- [ ] Erro importante distinguível de erro de validação.
- [ ] Timeout e graceful shutdown quando o scaffold permitir.
- [ ] Configuração por ambiente documentada.
- [ ] README reproduz instalação do zero.

### 5.7 Archive/submit

- [ ] Tasks refletem o que foi feito e o que foi cortado.
- [ ] README conferido contra código e comandos reais.
- [ ] Testes finais executados e resultado registrado.
- [ ] Caminho feliz manual executado.
- [ ] Bordas principais executadas.
- [ ] Nenhum segredo ou arquivo temporário indevido.
- [ ] Submit feito; nenhuma edição posterior sem novo run/submit.

---

## 6. Regras de validação do diff

Nenhuma sugestão do agente entra só porque “parece certa”.

1. **Escopo:** cada arquivo alterado pertence à fatia? Arquivo surpresa exige explicação.
2. **Spec:** cada cenário WHEN/THEN tem código e teste correspondentes?
3. **Contrato:** entrada, saída, status e erro batem com design/front?
4. **Segurança:** autorização está no servidor e cobre ID manipulado?
5. **Dados:** migração, índice, transação e idempotência fazem sentido?
6. **Bordas:** zero, vazio, duplicado, inválido e sem permissão foram tratados?
7. **Dependência:** biblioteca nova é necessária, mantida e justificada?
8. **Regressão:** comportamento anterior continua coberto?
9. **Legibilidade:** nomes e estrutura seguem o scaffold, sem abstração prematura?
10. **Evidência:** testes rodaram de verdade e a aplicação foi aberta/usada?

### Perguntas para fazer ao agente sobre o próprio diff

```text
Revise o diff da Fatia [N] contra a spec, sem alterar código.
Para cada cenário WHEN/THEN, aponte arquivo/trecho e teste que o prova.
Liste qualquer arquivo alterado fora do escopo, suposição escondida,
dependência nova, risco de segurança/escala e comportamento anterior que
possa ter regredido. Se algo não estiver provado, diga “não provado”.
```

### Quando rejeitar ou pedir menor

- Diff mistura feature, refatoração e formatação ampla.
- Teste só verifica mock criado pelo próprio agente, sem comportamento real.
- Solução adiciona framework para problema que a base resolve.
- Erro é engolido, retorna sucesso falso ou vaza detalhe interno.
- Front esconde falta de autorização do back.
- Agente afirma “testado” sem comando e resultado.
- Mudança não consegue ser explicada por você em 60 segundos.

---

## 7. Anti-padrões

| Anti-padrão | Por que perde ponto | Troca correta |
|---|---|---|
| “Faça o sistema completo” | mostra delegação cega | Explore → Propose → fatias |
| Codar antes de entender usuário | produto tecnicamente certo, problema errado | proposal e critérios de aceite |
| Spec gigante e vaga | ninguém valida | requisitos curtos com WHEN/THEN |
| Arquitetura de empresa grande | complexidade sem gargalo | monolito modular/API simples bem desenhada |
| Aceitar diff sem ler | erro e insegurança entram calados | diff + testes + manual por fatia |
| Revisão “melhore tudo” | refatoração quebra o que funciona | revisão por tema e severidade |
| Dependência para cada problema | risco, peso e aprendizado em 2 dias | base do scaffold primeiro |
| Front bonito sem estados | quebra no vazio/erro real | carregando/vazio/erro/sucesso |
| Métrica sem contexto | usuário não decide | período, comparação e ação |
| Segurança só no front | vazamento entre contas | autorização e teste no servidor |
| README aspiracional | avaliador percebe exagero | só fato executável e limite honesto |
| Feature na última hora | regressão sem tempo de prova | congelamento e archive |

---

## 8. Playbooks de emergência

### Scaffold não roda

1. Pare feature. Registre comando, erro e versão.
2. Use Ask com evidência, sem segredo.
3. Corrija ambiente/configuração mínima.
4. Só avance com smoke test verde.

### Agente gerou código demais

1. Não aceite o pacote inteiro.
2. Peça mapa arquivo → requisito → teste.
3. Volte à menor fatia e reaplique só o necessário.
4. Registre a discordância; isso também mostra julgamento.

### Fatia travou

1. Reproduza com menor caso.
2. Separe front, API, banco e configuração.
3. Use Prompt 10 para causa raiz.
4. Se passar do bloco planejado, corte acessório e preserve caminho feliz.

### Teste oculto/requisito ambíguo

1. Volte ao enunciado literal.
2. Escolha interpretação mais simples e defensável.
3. Registre suposição no README/proposal.
4. Cubra borda provável com teste próprio.

### Tempo acabou para feature nova

1. Congele escopo.
2. Rode suíte e caminho feliz.
3. Atualize tasks/README com cortes reais.
4. Envie versão estável; não edite depois sem validar e reenviar.

---

## 9. Roteiro de defesa em 5 minutos

1. **Problema (45s):** usuário, dor e decisão melhorada.
2. **Escopo (45s):** entregue, cortado e suposições.
3. **Arquitetura (90s):** fluxo, componentes, dados e trade-off principal.
4. **Qualidade (60s):** testes, segurança, isolamento e bordas.
5. **Escala (45s):** gargalo com 100x e evolução sem reescrever tudo.
6. **Agente (35s):** como dirigiu, onde discordou e como validou.

Frase de fechamento:

> “Priorizei uma fatia vertical correta e demonstrável, com spec testável,
> autorização no servidor e limites explícitos. O próximo passo seria
> [evolução], quando [gatilho mensurável] justificasse a complexidade.”
