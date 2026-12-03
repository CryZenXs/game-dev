# Padrão visual: estilizado, mas não simples

O alvo é **forma estilizada + riqueza de cena**. O que torna uma cena "simples demais" quase nunca é a forma estilizada, e sim a falta de atmosfera, de camadas e de detalhe pequeno.

## O que a referência (No Man's Sky) mostra, por observação dos biomas
- **Atmosfera densa e colorida:** névoa forte que "lava" o horizonte com a cor do céu; dá profundidade e esconde o fim do mundo. Cada planeta tem um tom de céu próprio (rosa, turquesa, laranja, amarelo, verde).
- **Paletas ousadas:** 2 ou 3 matizes dominantes + um complementar forte (flora roxa sobre chão verde, chão vermelho sob céu turquesa). Raramente cores "naturais da Terra".
- **Céu como protagonista:** planetas e luas enormes, anéis, sol baixo com brilho.
- **Camadas de vegetação:** forração (grama, musgo), arbustos coloridos, plantas de médio porte e árvores com copa volumosa em tufos, não bolhas lisas. Aglomerados, nunca espalhado por igual.
- **Detalhe pequeno espalhado:** pedrinhas, plantas baixas, cristais, cogumelos. É o que faz o chão parecer "feito à mão".
- **Terreno com personalidade:** cristas, mesas, arcos, rochas exageradas; o chão mistura grama, terra e pedra (pedra nas encostas íngremes).
- **Clima que muda a cena inteira:** tempestades tingem tudo de amarelo, verde, vermelho.
- **Biomas reconhecíveis à primeira vista:** árido (dunas e mesas em laranja/rosa), gelado (azul e branco, coníferas), tóxico (cogumelos gigantes, verde/roxo), escaldante (vermelho e fogo), radioativo (amarelo/verde ácido), morto (sem atmosfera, céu escuro), pântano (árvores retorcidas, água parada), vulcânico (cones e lava), exótico (formas impossíveis).

## Props e construções: detalhe em 3 escalas + história (o usuário reprovou um abrigo "simples demais" mesmo com esta regra escrita)
A primeira versão de um prop costuma sair só com a escala grande (casca, porta, janelas): isso é um esboço, nunca mostre como pronto. Antes de mostrar, confira as três escalas e a história:
- **Grande (silhueta):** forma que se lê de longe e quebra a caixa: pernas/plataforma, deck, escada, antena, prato, tanques.
- **Média (módulos):** placas com costura, nervuras, respiros com aletas, caixas de força, painéis de acesso, corrimões, holofote, conduítes, cabos (curvas, não retas).
- **Pequena (leitura de perto):** rebites, teclas, puxadores, etiquetas e placas de identificação, listras de perigo, luzinhas de status, papéis, caneca, ferramenta.
- **História:** o objeto conta o que aconteceu (abandonado: placa caída, janela quebrada com cacos, queimado, caixotes tombados, armário aberto, tela rachada).
- **Interior** recebe o mesmo tratamento (nervuras, piso com grade, luz do teto e de emergência, mobília com função: terminal, cama, armários, estante).
- **Itens-chave** (o que o jogador pega) têm modelo próprio e reconhecível, nunca um cilindro com material de luz.
Depois de detalhar: confira peças soltas por BVH e o orçamento (simplificar com Dissolve + Decimate até ~20 mil triângulos num ponto de interesse, ≤ 6 mil por malha). No Blender, `transform_apply` grava posição e rotação na malha (o objeto fica na origem): mover depois é relativo.

## Checklist antes de entregar uma cena ou asset
1. Silhueta legível de longe?
2. Paleta segue a do bioma (2–3 dominantes + 1 complementar)?
3. Há atmosfera (névoa com cor do céu) e profundidade (primeiro plano, meio, fundo)?
4. Há camadas de vegetação e detalhe pequeno no chão?
5. O material mistura variações (não é uma cor chapada só)?
6. Acabamento: chanfros em peças rígidas, normais corretas, sem faces estranhas?
7. Parece pensado por alguém, ou parece gerado? Se parecer gerado, o que falta?
8. Cabe no orçamento do Roblox e do celular (polígonos, texturas)?
