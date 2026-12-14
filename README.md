# Propostas comerciais

Skills em português para quem prepara propostas comerciais. Cada etapa funciona sozinha. Comece com o que você já tem da conversa com o cliente.

## 01 · Diagnóstico comercial

O cliente pede um robô para responder orçamentos em dois dias. O último levou seis. Cinco desses dias foram de espera pela confirmação de estoque do fornecedor. **Quanto tempo um robô que escreve mais rápido conseguiria economizar?**

A skill lê os materiais que você indicar, entrevista você sobre o que falta e ajuda a escolher qual problema resolver primeiro. No exemplo, vale verificar se o estoque pode ser confirmado antes. Ao final, você recebe uma recomendação, o que a sustenta e a próxima verificação antes de assumir um compromisso.

## Copie e cole na sua IA

Abra o projeto em que quer usar a skill e envie a mensagem abaixo. A IA precisa conseguir acessar o repositório e instalar skills no seu ambiente.

```text
Instale para mim, neste projeto, a skill de diagnóstico comercial deste repositório:
https://github.com/fabriciopedreira/propostas-comerciais

Depois, use a skill em um exemplo fictício e me mostre como começar com um cliente meu.
```

## Como começar

Conte o que o cliente pediu, com as palavras que você usaria numa conversa. Por exemplo, envie esta mensagem.

```text
O cliente quer automatizar o atendimento porque os chamados se acumulam no fim do mês. O que ainda preciso entender antes de montar a proposta?
```

Você pode seguir de memória ou fornecer anotações, transcrição e mensagens. Compartilhe apenas dados que possa usar e remova identificadores desnecessários. Para concluir a qualquer momento, peça “Feche o diagnóstico com o que temos”.

Se sua IA ainda não reconhecer a skill, abra uma nova conversa no mesmo projeto. No Codex, também dá para chamar a skill pelo nome com `$diagnostico-comercial`. No Claude Code, use `/diagnostico-comercial`.

## Exemplo de uso

No caso do atendimento, o comercial descobre que só os pedidos de troca estão acumulados. Enquanto o produto fica reservado, ele não pode ser vendido. Antes de oferecer uma automação, vale descobrir o que libera o estoque.

[Leia a entrevista com e sem documentos](exemplos/diagnostico-comercial.md) · [Veja as instruções da skill](skills/diagnostico-comercial/SKILL.md)

## Outras formas de instalar

Use uma das alternativas abaixo se preferir fazer a instalação diretamente. Se já instalou a skill, pode pular esta seção.

<details>
<summary>Instalar para uso pessoal no Codex</summary>

Cole esta mensagem no Codex em um ambiente com acesso ao repositório.

```text
$skill-installer instale https://github.com/fabriciopedreira/propostas-comerciais/tree/main/skills/diagnostico-comercial
```

Abra uma nova conversa depois da instalação. Se a skill ainda não aparecer, reinicie o Codex.

</details>

<details>
<summary>Instalar só neste projeto pelo terminal</summary>

Use uma pasta de projeto com Git e Node.js. Escolha um dos comandos. O primeiro instala no Codex e o segundo no Claude Code. Confirme o destino que o instalador mostrar.

```sh
npx skills add fabriciopedreira/propostas-comerciais --skill diagnostico-comercial -a codex -p
```

```sh
npx skills add fabriciopedreira/propostas-comerciais --skill diagnostico-comercial -a claude-code -p
```

A validação de comportamento deste projeto foi feita no Codex.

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
