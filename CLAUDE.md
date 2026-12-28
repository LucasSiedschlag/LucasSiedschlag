# Compact instructions

Ao compactar, preserve:
- objetivo atual e critérios de aceite
- decisões tomadas e seus motivos
- arquivos modificados
- abordagens que falharam e por quê
- pendências e próximos passos

# Notas de compactação

Em sessões longas, mantenha `.claude/compact-notes.md` com as instruções do que deve ser preservado ao compactar esta sessão. Um hook `PreCompact` passa esse arquivo ao resumo.

- Atualize ao concluir uma etapa, tomar uma decisão importante ou mudar de objetivo.
- Ao começar uma tarefa nova, substitua as notas da sessão anterior.
- Mantenha curto (bem abaixo de 10.000 caracteres) e sem segredos.
