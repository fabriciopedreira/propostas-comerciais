# Como acrescentar uma etapa

1. Escolha a decisão que a nova skill ajuda a tomar. Descreva os sinais de uso e os limites na descrição de `skills/<nome>/SKILL.md`. Use o mesmo nome em letras minúsculas com hífens na pasta e no campo `name`.
2. Mantenha cada skill instalável por conta própria. Aceite o resultado da etapa anterior ou os dados equivalentes fornecidos pela pessoa. Se faltar algo decisivo, pergunte. O operador escolhe quando passar à próxima etapa.
3. Guarde referências e materiais necessários dentro da própria pasta. Inclua créditos, licenças e alterações quando adaptar material de terceiros. Mantenha exemplos e testes fora da instalação, em `exemplos/<nome>.md` e `testes/<nome>.md`. Use apenas dados fictícios nesses arquivos.
4. Teste em um projeto vazio com o comando do README, trocando o nome da skill. Confira a descoberta por pedido natural, o pedido explícito e um pedido de uma etapa vizinha. Rode os testes em sessões sem o gabarito. Compare a decisão e as evidências usadas.
5. Atualize a tabela do README e o exemplo. Confira com `npx skills add . --list` que só aparecem as skills implementadas.

## Como passar do diagnóstico à definição da oferta

A entrada útil é o pedido do cliente, o problema observado, o impacto, o resultado esperado, o primeiro recorte, as fontes e as dúvidas que podem mudar a oferta. Deixe explícito o que o operador aprovou. Se a indicação for adiar ou parar, registre o que permitiria retomar. Não transforme uma hipótese em compromisso na passagem de etapa.

## Referências de instalação

- [Agent Skills · estrutura do pacote](https://agentskills.io/specification)
- [OpenAI · instalação por URL](https://github.com/openai/skills#installing-a-skill)
- [Vercel · CLI skills](https://github.com/vercel-labs/skills)
- [Claude Code · skills](https://code.claude.com/docs/en/skills)

## Atualizar o ZIP para uso na web

Mantenha uma pasta por skill na raiz de cada ZIP, com o mesmo conteúdo de `skills/<nome>/`. Depois de preparar as mudanças da skill com `git add`, gere o pacote a partir dos arquivos preparados. No exemplo abaixo, o arquivo inclui só o diagnóstico.

```sh
git archive --format=zip --output=downloads/diagnostico-comercial.zip "$(git write-tree):skills" diagnostico-comercial
git add downloads/diagnostico-comercial.zip
```

Para outra skill, ajuste o nome e a exceção em `.gitignore`. Antes do envio, extraia o ZIP em uma pasta vazia e compare o conteúdo com a pasta de origem. O exemplo e os testes ficam fora do ZIP.
