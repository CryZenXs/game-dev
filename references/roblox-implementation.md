# Implementação no Roblox: padrões

Ponto de partida; amplie a cada produção.

- **Servidor com autoridade:** inventário, economia, dano, construção, compras. O cliente só pede ações e mostra resultados.
- **Dados:** DataStore para o permanente, MemoryStore para o temporário; escritas disputadas com `UpdateAsync`; compras deduplicadas por `PurchaseId` no `ProcessReceipt`.
- **Anti-trapaça:** limite de frequência em todo RemoteEvent, checagem de velocidade e teleporte, validação de tiros no servidor.
- **Geração procedural:** função pura da seed (`Random.new(seed)`, ruído), versionada, com teste de regressão; o que é só visual roda no cliente.
- **Ajustes ao vivo:** ConfigService para números de balanceamento.
- **Desempenho:** `StreamingEnabled`, malhas reaproveitadas, orçamento por região, teste num Android de entrada desde o início.
- **Ferramentas:** o Roblox Studio pode ser controlado pelo MCP do Studio (`execute_luau`, skills `rbx-*`); confira APIs na documentação oficial antes de usar.
