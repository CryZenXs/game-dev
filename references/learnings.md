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
- **Gradiente de céu com coordenada `Generated` do mundo:** o Z é a direção do olhar (0 no horizonte); a câmera quase horizontal só vê Z baixo, então a rampa precisa mudar rápido (horizonte em ~0,02 e céu em ~0,2). Origem: jogo 1.
- **Névoa:** volume no mundo inteiro (`World → Volume`) com densidade escurece tudo (céu infinito). Use uma caixa de volume sobre a área, com densidade caindo com a altura (coordenada `Object` Z → Map Range). Origem: jogo 1.
- **Espalhar vegetação com Geometry Nodes:** vários modificadores em pilha fazem os de baixo distribuírem pontos em cima das instâncias anteriores (samambaias nascendo nas copas). Use **um único grupo de nós** que distribui sempre a partir do terreno original e junta tudo no fim. Inclua máscara de aglomerados (ruído), limite de inclinação e uma clareira em volta da câmera. Origem: jogo 1.
- **Booleano em malhas montadas de várias peças sobrepostas:** o solver `EXACT` falha em silêncio (nada é cortado); use `FLOAT`. Confira o resultado olhando, não confie no modificador. Origem: jogo 1 (cabine da nave).
- **Raio contra o terreno:** use `terreno.ray_cast(...)` no próprio objeto, não `scene.ray_cast`, que acerta qualquer coisa no caminho (a caixa de névoa jogou a nave a 56 m de altura). Origem: jogo 1.
- **Cabines jogáveis:** o olho do piloto precisa ficar acima da linha do casco; a cúpula panorâmica com colunas, o painel baixo com telas e o holograma central (padrão do NMS) emolduram a paisagem. Confira sempre pela câmera do piloto. Origem: jogo 1.
- **Telas e painéis inclinados:** com rotação X positiva a face de cima aponta para -Y (para o piloto que olha +Y); com negativa ela some de vista. Calcule a normal (`Euler(rot).to_matrix() @ Vector((0,0,1))`) e afaste a tela da superfície por ela. Em cubo achatado, a coordenada `Generated` tem Z fino: desenhe a interface com faixas em X/Y. Emissão base baixa (~0,1) e linhas ~3, senão a tela estoura em branco. Origem: jogo 1 (cabine).
- **Peças não podem se atravessar nem flutuar** (correção do usuário): painéis feitos de cubos lado a lado se cruzando "mostram que são vários quadrados"; objetos soltos (vaso) precisam de apoio visível ou fixação. Monte módulos separados com folga ou uma malha contínua, e confira sobreposições por código (BVH `overlap`) antes de renderizar. Origem: jogo 1 (cabine).
- **Interior = exterior** (padrão do NMS, pedido do usuário): a cabine vista de dentro tem de bater com a nave vista de fora (mesmas colunas da cúpula, mesmo vidro, mesmas cores). Projete a nave e a cabine juntas, a partir do mesmo módulo de cockpit. Origem: jogo 1.
- **Cabine estilo NMS** (observado em capturas): cápsula fechada com colunas grossas e angulosas (não uma cúpula de bolha com hastes finas), luzes vermelhas/laranja na moldura, painel com uma caixa central de radar (domo holográfico laranja) e dois módulos de tela inclinados de cada lado, cada um com moldura grossa e borda colorida (alvo, velocidade, escudo, arma); manetes nos cantos de baixo, cabos sobre o painel, um boneco colado no topo. Origem: jogo 1.
- **Peça "faltando um pedaço" no render** quase nunca é malha quebrada: é outra peça escondendo aquele setor (o aro do motor encostava na fuselagem; pás giradas no eixo errado saíam pela frente). Olhe no modo `solid` de perto e confira posições e eixos de rotação antes de refazer a malha. Euler XYZ gira X primeiro: para pás radiais, ponha o comprimento em X e gire em Y. Origem: jogo 1 (nave).
- **Peça que encaixa em outra precisa de transição** (correção do usuário: "parece literalmente dentro"): nada de cúpula nascendo direto da chapa. Deixe a superfície de apoio plana (deck) e ponha uma peça de transição em cima (soleira, aro, flange); a peça móvel pousa nela. Confira por código que nenhum vértice fica abaixo da superfície de apoio. Origem: jogo 1 (cúpula da nave).
- **Porta da nave de caça = a cúpula:** vidro e colunas num pivô (Empty) na traseira, abrindo para cima; degrau e alça na lateral mostram por onde se sobe. Origem: jogo 1 (pergunta do usuário).
- **Nós `Random Value` têm sockets repetidos por tipo:** selecione por nome **e** tipo (`Min`/`VALUE`, `Min`/`VECTOR`), nunca por índice. Origem: jogo 1.

## Geração procedural
- **Escala grande sem perder precisão:** separe o tamanho lógico do mundo do espaço físico (terreno em pedaços em volta dos jogadores, origem recentrada, posições salvas como pedaço + posição local). Por quê: o usuário quis planetas na escala do NMS; no Roblox, coordenadas longe da origem perdem precisão. Origem: jogo 1.
- **Contra a repetição:** macroforma em camadas (continentalidade, erosão, picos/vales) + regiões grandes com estilo próprio misturadas nas bordas + distorção de domínio + carimbos de relevo. Foi o que o NMS fez na Worlds Part II (5.50) para "reduzir padrões repetidos no mesmo planeta". Origem: jogo 1.
- **Camadas com segurança de mudança diferente** (padrão do NMS de 2016 a 2026): forma do terreno congelada por versão; objetos, cores, nuvens, água e luz podem mudar no mundo inteiro; o gerador de criaturas pode ser refeito guardando as descobertas antigas. O NMS só regenerou tudo no começo e teve de mover bases de jogadores (Atlas Rises). Origem: jogo 1.
- **Teste a geração com robôs:** a cada versão, gere prints de várias seeds e compare com a versão anterior. Origem: jogo 1 (prática da Hello Games).
- **Versione o gerador por região ou tipo de estrela:** melhorias entram em conteúdo novo sem regenerar o que já foi explorado (o NMS aplicou o terreno novo só às estrelas roxas, sem apagar bases). Origem: jogo 1.

## Arte
- **"Estilizado, mas não simples demais"** (pedido do usuário): formas estilizadas com a densidade e a atmosfera da referência. Ver `art-quality.md`. Origem: jogo 1.
