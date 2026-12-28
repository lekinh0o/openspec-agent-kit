# OpenSpec Agent Kit

Kit prático para conduzir um desafio ponta a ponta com agente de IA em 2 dias,
usando o fluxo do [OpenSpec](https://github.com/Fission-AI/OpenSpec) sem depender
da CLI: **Explore → Propose → Apply → Verify → Archive**.

## O que tem aqui

- [`kit-openspec-desafio-agente-2-dias.md`](kit-openspec-desafio-agente-2-dias.md) —
  cronograma de 2 dias, prompts prontos por fase e modo do agente
  (Plan/Ask/Agent), templates de `proposal.md`, specs com cenários WHEN/THEN,
  `design.md`, `tasks.md`, ADR e README, checklists de segurança, testes,
  escala, UX e observabilidade, regras de validação de diff, anti-padrões,
  playbooks de emergência e roteiro de defesa da solução.
- [`agents/`](agents/README.md) — quatro subagentes especializados
  (Arquitetura/Back-end, Front-end/UX, Qualidade/Testes, Segurança/Revisão),
  cada um com prompt de sistema pronto para colar no agente da plataforma,
  papel, entrada, saída, regras, critério de pronto, anti-padrões e handoff
  entre frentes. O humano orquestra; a spec aprovada é a fonte da verdade.

## Princípios

- Usuário antes da tecnologia.
- Spec curta e executável: requisito sem cenário testável é opinião.
- Uma fatia vertical por vez: API + tela + teste, caminho feliz primeiro.
- Trade-off explícito e decisão registrada.
- Agente sob direção: contexto, restrição, critério de pronto e validação humana.
- Simples correto > sofisticado quebrado.

> Respeite sempre as regras da avaliação e use somente recursos permitidos.
> Nunca cole segredo, token ou dado pessoal em prompts.
