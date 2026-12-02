# Blender: pipeline e exportação para o Roblox

## Duas formas de trabalhar
- **Ao vivo (mcp-for-blender):** o Blender fica aberto com a cena na memória; `execute_blender_code` roda Python (`bpy`) e `look` mostra o resultado. Melhor para iterar e ajustar. Comece com `get_addon_status` e `get_scene_info`. Peça ao usuário para salvar o trabalho antes.
- **Em segundo plano:** `blender --background --python script.py` para lotes (bake, exportar muitos arquivos).

## Regras do MCP (do próprio servidor)
- Procure nós de shader pelo tipo, nunca pelo nome (nomes são traduzidos): `next(n for n in mat.node_tree.nodes if n.type == "BSDF_PRINCIPLED")`.
- Não fixe identificadores de enum; leia-os da API.
- Cor de material vai nas entradas dos nós; `diffuse_color` só afeta o viewport.
- Trabalhe em passos pequenos e imprima o que precisa saber.

## Texturas para o Roblox
- PNG de até 1024×1024 (512 para objetos médios).
- `SurfaceAppearance`: cor, normal (OpenGL, tangente), rugosidade, metal, emissivo.
- O Roblox recomenda não gravar luz na cor; para o visual pintado, use gradientes e desgaste pintados com sombreamento leve.
- Gere os mapas por bake no Blender a partir dos nós.

## Exportação (a conferir na primeira exportação real)
- Formato FBX ou glTF; escala e eixo precisam ser testados com um cubo de referência na primeira vez (1 stud ≈ 0,28 m, verificar).
- Limite de triângulos por MeshPart e regras de rig/animação: conferir na documentação do Roblox antes de produzir em escala, e anotar aqui o que valer.
