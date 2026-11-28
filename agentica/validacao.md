# Roteiro de validação

Status inicial: configuração versionada, não testada em runtimes locais.

- [ ] Inventariar agentes e skills existentes no ambiente, evitar duplicidade.
- [ ] Confirmar carregamento de AGENTS.md/CLAUDE.md e skill selecionada.
- [ ] Confirmar descoberta dos perfis no runtime e testar delegação em tarefa fictícia.
- [ ] Testar handoff Prumo → Claude Code/Codex → Prumo manualmente.
- [ ] Validar que ausência de fonte retorna bloqueado/N/M.
- [ ] Testar isolamento entre dois projetos fictícios e ausência de escrita sem aprovação.
- [ ] Rodar piloto SEO editorial, GEO e relatório com fontes autorizadas.
- [ ] Rodar QA de desenvolvimento/performance em staging.
- [ ] Registrar versão, resultado, evidência, bloqueios e aceite fora do Git público.
