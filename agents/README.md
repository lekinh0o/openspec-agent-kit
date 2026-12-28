# Subagentes especializados

Quatro frentes, um orquestrador humano. Nenhum subagente decide arquitetura
sozinho: a spec aprovada é a fonte da verdade, e divergência volta para o
humano decidir — ou muda a spec com aprovação, ou o código volta.

| # | Agente | Frente | Arquivo |
|---|--------|--------|---------|
| 1 | Arquitetura / Back-end | Domínio, API, dados, escala | [`01-arquitetura-backend.md`](01-arquitetura-backend.md) |
| 2 | Front-end / UX | Telas por tarefa do usuário | [`02-frontend-ux.md`](02-frontend-ux.md) |
| 3 | Qualidade / Testes | Provar que funciona e que não vaza | [`03-qualidade-testes.md`](03-qualidade-testes.md) |
| 4 | Segurança / Revisão | Caçar problema antes do avaliador | [`04-seguranca-revisao.md`](04-seguranca-revisao.md) |

## Como usar

1. Abra o arquivo do agente da frente.
2. Cole o **prompt de sistema** no agente da plataforma (modo Plan, Ask ou
   Agent, conforme a fase) antes da primeira tarefa daquela frente.
3. Preencha os campos entre colchetes com o contexto real: enunciado, spec,
   contrato, stack do scaffold.
4. Uma tarefa por prompt, com critério de pronto. Valide o diff antes de
   aceitar qualquer sugestão.

## Ordem de trabalho em 2 dias

- **Dia 1, manhã:** humano + Arquitetura no Explore/Propose. Front só entra
  com contrato de API fechado.
- **Dia 1, tarde:** fatia 1 ponta a ponta — Back e Front em paralelo sobre o
  contrato, Qualidade testando atrás de cada entrega.
- **Dia 2, manhã:** fatia 2 + Segurança revisando tudo que já existe.
- **Dia 2, tarde:** congelamento, README, defesa. Nenhuma feature nova.

## Regras comuns aos quatro

- Spec é a fonte da verdade. Sem spec aprovada, sem código.
- Uma fatia vertical por vez: API + tela + teste, caminho feliz primeiro.
- Trade-off explícito: duas opções, escolha justificada, registro curto.
- Nunca colar segredo, token ou dado pessoal em prompt.
- Simples correto ganha de sofisticado quebrado.
- Toda entrega lista: arquivos alterados, como testar, o que ficou de fora.
