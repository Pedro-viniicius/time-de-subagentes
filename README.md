# Time de subagentes para o Claude Code

Os 7 subagentes que uso para desenvolver software com o Claude Code. Cada um tem um papel, um modelo e um limite de escrita imposto por hook, para que ninguém faça o trabalho do outro.

Eles estão em uso real no [moises](https://github.com/Pedro-viniicius/moises), meu painel de sessões do Claude Code.

## O time

| Agente | Modelo | Papel | Pode escrever em |
|---|---|---|---|
| [produto](agents/produto.md) | Opus | Discute ideias com o dono e transforma as aprovadas em briefs | só `docs/produto/` |
| [arquiteto](agents/arquiteto.md) | Opus | Desenha a solução e entrega um plano executável | só `docs/produto/planos/` |
| [designer](agents/designer.md) | Sonnet | Especifica telas e fluxos, revisa usabilidade e acessibilidade (WCAG 2.2 AA) | só camada de apresentação |
| [dev](agents/dev.md) | Sonnet | Implementa uma etapa do plano, com testes unitários | código e testes |
| [qa](agents/qa.md) | Sonnet | Prova cada critério de aceite com teste e reproduz bugs antes da correção | só testes e fixtures |
| [revisor](agents/revisor.md) | Opus | Revisa o diff antes de commit ou PR | nada (somente leitura) |
| [seguranca](agents/seguranca.md) | Opus | AppSec e LGPD: auth, dados pessoais, segredos, dependências | nada (somente leitura) |

## O fluxo

```
ideia ──► produto (brief) ──► arquiteto (plano) ──► designer (spec de tela, se houver)
                                                         │
             ┌───────────────────────────────────────────┘
             ▼
     qa escreve o teste que falha ──► dev implementa até passar (TDD)
             │
             ▼
     revisor + seguranca leem o diff ──► achados R1, S1, Q1 voltam ao dev ──► commit
```

1. **Spec**: o `produto` conversa com o dono e grava um brief em `docs/produto/briefs/`.
2. **Plano**: o `arquiteto` lê o brief e as decisões já registradas e grava um plano em etapas em `docs/produto/planos/`.
3. **TDD**: para cada etapa, o `qa` prova o critério com teste que falha e o `dev` implementa até passar, sem enfraquecer teste.
4. **Revisão**: `revisor` e `seguranca` leem o diff; os achados viram IDs (R1, S1, Q1) que o `dev` corrige.

## Os hooks

Cada agente declara um hook `PreToolUse` com matcher `Write|Edit|NotebookEdit` no próprio arquivo. O hook confere o caminho e bloqueia escrita fora do território do agente: o arquiteto não edita código, o revisor e o seguranca não editam nada, o designer não toca em regra de negócio, `.env*` nem migração. A instrução diz "não contorne com o Bash", e o hook garante o resto.

## Como usar

Copie a pasta `agents/` para `.claude/agents/` no seu projeto. Para conversar com o `produto` como sessão principal:

```
claude --agent produto
```

Os demais são chamados pela sessão principal (ou pelo `produto`, no caso do `arquiteto`) quando a tarefa bate com a descrição deles.
