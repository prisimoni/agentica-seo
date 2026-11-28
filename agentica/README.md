# Central de agentes Agentica SEO

Kit de instruções e adaptadores para Prumo (ChatGPT), Claude Code e Codex. Branch independente do portfólio. Nenhuma integração automática, servidor MCP ou credencial é provisionada. Os arquivos são configurações propostas até teste no runtime.

## Ativação

Em nova pasta: `git clone --branch central-agentes https://github.com/prisimoni/agentica-seo.git`. Abra a raiz dessa cópia no Claude Code ou no Codex. Para atualizar uma cópia existente, preserve mudanças locais e use git pull --ff-only quando estiver na branch correta.

- Claude Code: leia CLAUDE.md; subagentes em .claude/agents e skills em .claude/skills.
- Codex: leia AGENTS.md; subagentes em .codex/agents e skills em .agents/skills (verificar suporte na versão instalada).
- Prumo no ChatGPT: use agentica/prumo.md como instrução e o catálogo para encaminhar tarefas. Acesso GitHub precisa estar conectado. Não existe comunicação automática entre ambientes.
- Claude Chat: crie projeto e forneça os arquivos pertinentes; não presumir carregamento de subagentes locais no chat.

## Operação

[Políticas](operacao.md) · [Catálogo](catalogo.md) · [Workflows](workflows.md) · [Handoff](handoff.md) · [Métricas](metricas.md) · [Validação](validacao.md).

Não versionar contexto privado, dados de clientes, resultados confidenciais, tokens ou links privados. Esta branch também é pública. Mantenha informações operacionais sensíveis em armazenamento privado autorizado. O portfólio original permanece em projetos-sites.
