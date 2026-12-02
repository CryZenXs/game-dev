# Aprendizados acumulados

Cada item: a regra, o porquê, a origem. Adicione no fim da seção certa; edite ou apague o que deixar de valer.

## Ambiente e ferramentas
- **Blender travando ao abrir com placa Intel antiga (HD 620, driver de 2022):** o crash vem do driver Vulkan (`igvk64.dll`). Abra com `blender.exe --gpu-backend opengl` e fixe em Preferences → System → GPU Backend → OpenGL. Origem: jogo 1.
- **`uvx mcp-for-blender install-addon` falha com "Could not find a Blender user addons directory"** quando a pasta ainda não existe. Crie `%APPDATA%\Blender Foundation\Blender\<versão>\scripts\addons` e rode com `BLENDERMCP_ADDONS_DIR` apontando para ela. Origem: jogo 1.
- **Registre o servidor MCP do Blender com a telemetria desligada:** `claude mcp add blender -s user -e DISABLE_TELEMETRY=true -- uvx mcp-for-blender`. Origem: jogo 1.
- **Sites com proteção anti-robô (Cloudflare) bloqueiam downloads por `curl`.** Não contorne; veja as imagens no navegador integrado (abrindo a URL direta da imagem e montando um painel na mesma origem) e anote o que observou. Origem: jogo 1.
- **Com o painel do navegador escondido, `await`/timers no JavaScript travam.** Rode o script sem esperar e tire o screenshot em outra chamada. Origem: jogo 1.

## Blender (técnica)
- **Converter curva com bevel em malha e depois aplicar Remesh + Decimate pode destruir a forma** (o arco virou 14 faces). Para tubos e arcos, gere a malha direto com `bmesh` (anéis de vértices ao longo do caminho) e deforme com ruído. Origem: jogo 1.
- **Em máquina fraca, use `look` com shading `material` para iterar** (instantâneo) e `rendered` só para a conferência final (um render rápido do EEVEE levou ~44 s na HD 620). Origem: jogo 1.
- **Gradiente de céu com coordenada `Generated` do mundo:** o Z vai de ~0 no horizonte a 1 no zênite; posicione a rampa entre 0,0 e ~0,45. Origem: jogo 1.

## Arte
- **"Estilizado, mas não simples demais"** (pedido do usuário): formas estilizadas com a densidade e a atmosfera da referência. Ver `art-quality.md`. Origem: jogo 1.
