# Implementação no Roblox: padrões

Ponto de partida; amplie a cada produção.

- **Servidor com autoridade:** inventário, economia, dano, construção, compras. O cliente só pede ações e mostra resultados.
- **Dados:** DataStore para o permanente, MemoryStore para o temporário; escritas disputadas com `UpdateAsync`; compras deduplicadas por `PurchaseId` no `ProcessReceipt`.
- **Anti-trapaça:** limite de frequência em todo RemoteEvent, checagem de velocidade e teleporte, validação de tiros no servidor.
- **Geração procedural:** função pura da seed (`Random.new(seed)`, ruído), versionada, com teste de regressão; o que é só visual roda no cliente.
- **Ajustes ao vivo:** ConfigService para números de balanceamento.
- **Desempenho:** `StreamingEnabled`, malhas reaproveitadas, orçamento por região, teste num Android de entrada desde o início.
- **Terreno procedural:** altura por coluna (ruído com distorção de domínio, regiões, cordilheira, mar, ravinas) + formações 3D por função de ocupação (arcos, agulhas, rochas), escrito com `Terrain:WriteVoxels` em pedaços de 128 studs, com `task.wait()` por pedaço. 2 km × 2 km em ~15–22 s no Studio. Paleta do planeta via `Terrain:SetMaterialColor` + `Atmosphere`. `math.noise` fica em ~±0.35 (p10/p90): calibre limiares medindo antes. Para iterar no editor, faça `require` de um clone da pasta de módulos (o `require` guarda em cache).
- **Prints no Studio (screen_capture):** com posição de câmera passada direto, o terreno aparece meio carregado. Posicione a `CurrentCamera` por `execute_luau`, espere ~6 s e capture sem posição. A borda da área gerada aparece como vazio azul: enquadre de dentro dela.
- **Importar do Blender (GLB via Open Cloud):** chega com 1 m = 1 stud (escale ×3,57 com `Model:ScaleTo`) e sem cores quando o material é por nós; exporte uma malha por material com o nome `Peça__Material` e reaplique as cores por nome (cor linear → sRGB), Neon para emissivos. Junte a nave por material (401 peças viraram 21). Esqueleto: aplique escala/rotação do armature antes de exportar. **Pivô:** o modelo importado pode vir com `PrimaryPart`; aí `WorldPivot` é ignorado e o modelo fica enterrado: zere `PrimaryPart` antes de ajustar o pivô. Teste uma cópia limpa no ar antes de culpar o arquivo. Cada upload é permanente: confira tudo antes de subir de novo.
- **Ferramentas:** o Roblox Studio pode ser controlado pelo MCP do Studio (`execute_luau`, skills `rbx-*`); confira APIs na documentação oficial antes de usar.
