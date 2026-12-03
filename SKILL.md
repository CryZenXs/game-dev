---
name: game-dev
description: Produção de jogos de verdade, depois do GDD: arte 3D no Blender (modelagem, escultura, criaturas e personagens, retopologia, UV, bake, texturas, rig, animação, exportação para o Roblox, com kit de scripts e portão de qualidade), implementação no Roblox (Luau, sistemas, gameplay), sensação de jogo, desempenho no celular, testes e publicação, com padrão de qualidade alto ("parece feito à mão"). Use sempre que o usuário quiser modelar, texturizar, animar, montar cenas, criar assets, implementar mecânicas ou sistemas, fazer protótipos, guias de estilo, ajustar a sensação do jogo, otimizar ou preparar o lançamento de um jogo; também quando mencionar Blender, Roblox Studio, assets, "deixar bonito", "fazer funcionar no jogo" ou continuar a produção de um jogo que tem GDD. Para planejar ou decidir design use a skill game-design-gdd; para monetização, crescimento e publicação, as skills roblox-* correspondentes.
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

## Kit 3D (Blender 5.3): skills instaladas que esta usa
Os guias e scripts de 3D ficam nas skills instaladas `blender-*` (EL4CTEO/blender-skills), `creature-artist` (arjun988/blender-skills) e `roblox-characters-animation` (EL4CTEO/roblox-skills), em `~\.agents\skills\<nome>\`. Ficam lá, e não copiadas aqui, porque um cron do usuário as atualiza todo dia: esta skill só diz quando usar cada uma e o que fazemos diferente. Carregue a skill pelo nome (ferramenta Skill) ou leia `~\.agents\skills\<nome>\SKILL.md`; leia o que a tarefa pede, não todas. Nos guias, `S/<nome>` = `~\.agents\skills\<nome>`.

**Como rodar um script ao vivo (MCP do Blender):** cada chamada é um namespace novo, então importe toda vez:
```python
import sys, os, importlib; S = os.path.expanduser(r"~\.agents\skills")
sys.path.insert(0, S + r"\blender-asset-qa\scripts")
import qa_check; importlib.reload(qa_check); print(qa_check.run(objects=["X"], profile="roblox"))
```
Todo script tem `run(**kw) -> dict`. Em segundo plano: `python ~/.agents/skills/blender-core/scripts/run_in_blender.py --blend F.blend <script.py> -- --args`. Os scripts rodam Python no Blender do usuário: leia antes de rodar um que ainda não usou, e de novo depois que o cron atualizar.

| Tarefa | Guia |
|---|---|
| Começo, regras do bpy 5.x, rotas | `blender-core` (sempre primeiro) |
| Receitas de ponta a ponta (prop, personagem, Roblox, limpar modelo de IA) | `blender-workflow-recipes` |
| **Portão de qualidade antes de mostrar qualquer malha** | `blender-asset-qa` (`qa_check.py --profile roblox`) |
| Escultura, remesh | `blender-sculpting` |
| Retopologia, UV, densidade de texel | `blender-retopology-uv` |
| Bake alta → baixa (normal, AO, cor) | `blender-texture-baking` |
| Desgaste, sujeira, decalques, pintura | `blender-texturing` |
| Materiais PBR, espaços de cor | `blender-pbr-materials` |
| Visual estilizado, toon, contorno | `blender-stylized-npr` |
| Rig, pesos, poses de estresse, checagem do rig | `blender-character-rigging` |
| Rosto, shape keys, expressões | `blender-facial-shapekeys` |
| Animação, loops sem salto, NLA, retarget, bake de clipes | `blender-animation` |
| Roupas de personagens (alienígenas) | `blender-clothing` |
| Pelo e cabelo (biomas gelados, alienígenas) | `blender-hair-grooming` |
| Naves, armas, props rígidos | `blender-hardsurface-modeling` |
| Geometry Nodes, procedural | `blender-geometry-nodes` |
| Terreno, espalhar vegetação, kits modulares | `blender-environment-kits` |
| Orçamento de polígonos, LOD, draw calls | `blender-game-optimization` |
| Exportar (perfil Roblox: FBX/glTF, SurfaceAppearance) | `blender-export-pipelines` (leia `references/roblox.md` dela) |
| Cena, nomes, coleções | `blender-scene-setup` |
| Luz, câmera, turntable para revisão | `blender-lighting-lookdev`, `blender-rendering` |
| Clima e hora do dia em renders de guia de estilo | `blender-time-of-day`, `blender-weather-fx` |
| Física, lotes e automação | `blender-simulation`, `blender-pipeline-automation` |

## Criaturas e personagens (como fazemos)
1. **Design:** skill `creature-artist` (anatomia, silhueta, esqueleto por tipo; `references/quadruped-anatomy.md` e `flying-creatures.md` dela) + referência real.
2. **Escultura:** base no Tripo (ver `references/learnings.md`); modelagem por código não atinge o padrão para criaturas.
3. **Limpeza e otimização:** receita 5 do `blender-workflow-recipes` + o pipeline em `learnings.md` (soldar, reduzir, UV nova, bake de cor e normal).
4. **Rig:** esqueleto padrão da família (sufixos `_L`/`_R`, Root sem peso e não deformante, ≤ 4 influências, juntas anatômicas completas: carpo na perna da frente, jarrete na de trás). `bind_mesh.py` → acessórios rígidos 100% num osso → `rig_check.py` → poses de estresse (as do script são de bípede; para quadrúpede: galope, pastar, virar, dobra máxima).
5. **Animação:** `blender-animation` (um clipe por arquivo para o Roblox, no lugar, 30 fps, sem escala de osso, `loop_check.py`), no jogo a skill `roblox-characters-animation` (Animator, prioridades, IKControl).
6. **Portão:** `qa_check.py --profile roblox` + `look` de vários ângulos antes de mostrar.

## Referências
- `references/learnings.md`: lições acumuladas. Leia sempre.
- `references/art-quality.md`: padrão visual e checklist de qualidade.
- `references/blender-pipeline.md`: Blender + MCP, exportação para o Roblox, limites.
- `references/roblox-implementation.md`: padrões de implementação no Roblox.
- Skills instaladas do kit 3D (tabela acima): `blender-*`, `creature-artist`, `roblox-characters-animation`.
