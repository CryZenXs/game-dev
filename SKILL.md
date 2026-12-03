---
name: game-dev
description: Produção de jogos de verdade, depois do GDD: arte 3D (modelagem, texturas, animação no Blender), implementação no Roblox (Luau, sistemas, gameplay), sensação de jogo, desempenho no celular, testes e publicação, com padrão de qualidade alto ("parece feito à mão"). Use sempre que o usuário quiser modelar, texturizar, animar, montar cenas, criar assets, implementar mecânicas ou sistemas, fazer protótipos, guias de estilo, ajustar a sensação do jogo, otimizar ou preparar o lançamento de um jogo; também quando mencionar Blender, Roblox Studio, assets, "deixar bonito", "fazer funcionar no jogo" ou continuar a produção de um jogo que tem GDD. Para planejar ou decidir design use a skill game-design-gdd; para monetização, crescimento e publicação, as skills roblox-* correspondentes.
---

# Desenvolvimento de jogos

Leva um jogo do GDD até algo jogável, bonito e estável. É **um jeito de trabalhar, não um roteiro fixo**: adapte ao jogo, à máquina e ao ritmo do usuário.

## Antes de começar
- Leia o `GDD.md` do projeto (decisões de design já tomadas) e `references/learnings.md` (lições de produções anteriores).
- Confira o ambiente: Blender (versão, add-on MCP conectado?), Roblox Studio (MCP conectado?), placa de vídeo e limites da máquina. Ajuste o trabalho ao que a máquina aguenta.

## Princípios
**Qualidade de "feito à mão".** Tudo deve parecer pensado por um artista ou designer, mesmo quando feito por IA. Estilizado, **mas não simples demais**: formas estilizadas com densidade de detalhe, atmosfera e acabamento. Leia `references/art-quality.md` antes de qualquer arte.

**Referência quando houver dúvida.** Se você não tem uma ideia clara e boa de como algo deve ser (uma nave, um tipo de criatura, um sistema), pesquise referências reais antes de produzir (capturas do jogo de inspiração, artes do estilo) e escreva o que observou. Se já sabe bem como fazer, não precisa pesquisar a cada asset. Na dúvida, pesquise.

**Veja o que fez.** Depois de cada passo visual, olhe o resultado (render ou viewport) e corrija antes de seguir. Entregue só o que você mesmo aprovaria.

**Piloto antes de escala.** Faça uma amostra completa (um bioma, uma criatura, um sistema), aprove com o usuário, e só então repita o processo para o resto.

**Do GDD para o jogo, sem reinventar.** Decisões de design vêm do GDD. Se a produção mostrar que algo não funciona, proponha a mudança ao usuário e registre no GDD.

## Fases (mapa, não trilha)
1. **Pré-produção:** guia de estilo (uma página por bioma ou área), protótipos técnicos (gerador, servidor), teste de desempenho na máquina-alvo.
2. **Arte:** modelagem, UV, texturas, rigs e animações no Blender → exportação para o Roblox. Ver `references/blender-pipeline.md`.
3. **Implementação:** sistemas em Luau seguindo a arquitetura do GDD (servidor com autoridade, dados, anti-trapaça). Ver `references/roblox-implementation.md`.
4. **Sensação de jogo:** resposta dos controles, câmera, sons, partículas, retorno visual; ajustar até ficar gostoso de jogar.
5. **Desempenho e testes:** celular de entrada, testes automatizados, testes com jogadores.
6. **Lançamento:** use `roblox-publish-checklist`, `roblox-growth`, `roblox-monetization`.

## A skill evolui com o uso
Quando o usuário corrigir algo que vale para outros jogos, quando uma ferramenta falhar de um jeito que vai se repetir, ou quando uma técnica der muito certo, registre em `references/learnings.md` (ou na referência específica) e avise numa linha. Se o usuário disser "a skill deveria...", edite na hora. Decisões de um jogo só vão para o GDD dele.

Os arquivos estão na pasta desta skill. Se ela for um repositório git, faça commit das mudanças e ofereça enviar.

## Skills instaladas que complementam esta (2026-12-03)
- `blender-*` (EL4CTEO/blender-skills, Blender 5.3): comece por `blender-core`; para criatura ou personagem do Tripo até o jogo, `blender-workflow-recipes` (receita "AI or downloaded asset cleanup" e "game characters"), `blender-retopology-uv`, `blender-texture-baking`, `blender-character-rigging` (pesos com alternativa por proxy, poses de estresse), `blender-animation` (loops sem salto), `blender-game-optimization`, `blender-export-pipelines` (perfil Roblox). Passe sempre pelo `blender-asset-qa` antes de mostrar. Os scripts rodam Python no Blender: leia antes de rodar.
- `creature-artist`: checklist de anatomia, silhueta e esqueleto por tipo de criatura.
- `roblox-characters-animation`: Animator, AnimationTrack, IKControl no jogo.

## Referências
- `references/learnings.md`: lições acumuladas. Leia sempre.
- `references/art-quality.md`: padrão visual e checklist de qualidade.
- `references/blender-pipeline.md`: Blender + MCP, exportação para o Roblox, limites.
- `references/roblox-implementation.md`: padrões de implementação no Roblox.
