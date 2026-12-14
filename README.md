# Propostas comerciais

Skills em português para quem prepara propostas comerciais. Cada etapa funciona sozinha. Comece com o que você já tem da conversa com o cliente.

## 01 · Diagnóstico comercial

O cliente pede um robô para responder orçamentos em dois dias. O último levou seis. Cinco desses dias foram de espera pela confirmação de estoque do fornecedor. **Quanto tempo um robô que escreve mais rápido conseguiria economizar?**

A skill lê os materiais que você indicar, entrevista você sobre o que falta e ajuda a escolher qual problema resolver primeiro. No exemplo, vale verificar se o estoque pode ser confirmado antes. Ao final, você recebe uma recomendação, o que a sustenta e a próxima verificação antes de assumir um compromisso.

[Ver uma conversa de exemplo](exemplos/diagnostico-comercial.md) · [Ler a skill](skills/diagnostico-comercial/SKILL.md)

## Instalar no Codex

Cole esta mensagem no Codex uma vez, em um ambiente com acesso ao repositório.

```text
$skill-installer instale https://github.com/fabriciopedreira/propostas-comerciais/tree/main/skills/diagnostico-comercial
```

Abra uma nova conversa depois da instalação. Se a skill ainda não aparecer, reinicie o Codex. Use o comando abaixo com o pedido real do cliente.

```text
$diagnostico-comercial O cliente quer automatizar o atendimento porque os chamados se acumulam no fim do mês. O que ainda preciso entender antes de montar a oferta?
```

Você pode seguir de memória ou fornecer anotações, transcrição e mensagens. Compartilhe apenas dados que possa usar e remova identificadores desnecessários. Para concluir a qualquer momento, peça “Feche o diagnóstico com o que temos”.

<details>
<summary>Instalar só neste projeto pelo terminal</summary>

Use uma pasta de projeto com Git e Node.js. Escolha um dos comandos. O primeiro instala no Codex e o segundo no Claude Code. Confirme o destino que o instalador mostrar.

```sh
npx skills add fabriciopedreira/propostas-comerciais --skill diagnostico-comercial -a codex -p
```

```sh
npx skills add fabriciopedreira/propostas-comerciais --skill diagnostico-comercial -a claude-code -p
```

No Claude Code, use `/diagnostico-comercial`. A validação de comportamento deste projeto foi feita no Codex.

</details>

<details>
<summary>Instalar sem terminal ou usar o ZIP</summary>

1. [Baixe o repositório](https://github.com/fabriciopedreira/propostas-comerciais/archive/refs/heads/main.zip) e descompacte.
2. Dentro de `skills/`, copie a pasta inteira `diagnostico-comercial` para `.agents/skills/` do seu projeto no Codex ou `.claude/skills/` no Claude Code. Crie as pastas se necessário.
3. Confira se o caminho termina em `diagnostico-comercial/SKILL.md`. Abra o projeto em uma nova sessão.

Mantenha uma instalação por ambiente. Se já usa a instalação pessoal, pode pular a cópia local.

</details>

## Etapas da proposta

| Etapa | O que fica decidido | Disponibilidade |
| --- | --- | --- |
| 01 · Entender o pedido | Qual problema gera impacto, o que precisa mudar e qual parte vale abordar primeiro | [Diagnóstico comercial](skills/diagnostico-comercial/) |
| 02 · Definir a oferta | Entrega inicial, limites e critérios de aceite | Planejada |
| 03 · Estimar o esforço e o valor | Premissas de esforço, custos e preço | Planejada |
| 04 · Organizar o argumento | Como relacionar a entrega ao valor que o cliente reconhece | Planejada |
| 05 · Escrever | Texto da proposta e compromissos explícitos | Planejada |
| 06 · Montar a apresentação | Como apresentar a oferta ao cliente | Planejada |
| 07 · Revisar | Se o que foi prometido cabe no escopo e na estimativa | Planejada |

Você decide quando avançar. O diagnóstico não define preço ou prazo, não envia mensagens nem atualiza sistemas.

## Origem

O diagnóstico adapta o trabalho de Magnus Hedemark e da Anthropic. [Créditos, alterações e licenças](skills/diagnostico-comercial/CREDITOS.md) · [Como incluir uma nova etapa](CONTRIBUTING.md)
