# game-dev

Skill do [Claude Code](https://claude.com/claude-code) para **produzir** um jogo depois do GDD: arte 3D no Blender, implementação no Roblox, sensação de jogo, desempenho e lançamento, com padrão de qualidade alto ("parece feito à mão").

Complementa a skill de planejamento [game-design-gdd](https://github.com/CryZenXs/game-design-gdd).

## O que ela faz
- Conduz a produção por fases (pré-produção, arte, implementação, sensação de jogo, desempenho e testes, lançamento), sem ordem rígida.
- Usa referências reais antes de produzir e confere visualmente cada passo antes de entregar.
- Trabalha no Blender ao vivo pelo [mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) ou em segundo plano por scripts.
- Segue um padrão visual "estilizado, mas não simples demais", com checklist de qualidade.
- **Evolui com o uso:** problemas de ferramenta, técnicas que funcionaram e correções do usuário viram lições em `references/learnings.md`.

## Instalação
```bash
git clone https://github.com/CryZenXs/game-dev ~/.claude/skills/game-dev
```

## Estrutura
```
SKILL.md                            o jeito de trabalhar
references/learnings.md             lições acumuladas (atualizado com o uso)
references/art-quality.md           padrão visual e checklist
references/blender-pipeline.md      Blender, MCP e exportação para o Roblox
references/roblox-implementation.md padrões de implementação no Roblox
```

## Licença
[MIT](LICENSE)
