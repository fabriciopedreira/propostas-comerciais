# Propostas comerciais

Skills em português para quem prepara propostas comerciais. Cada etapa funciona sozinha. Comece com o que você já tem da conversa com o cliente.

## 01 · Diagnóstico comercial

O cliente pede um robô para responder orçamentos em dois dias. O último levou seis. Cinco desses dias foram de espera pela confirmação de estoque do fornecedor. **Quanto tempo um robô que escreve mais rápido conseguiria economizar?**

A skill lê os materiais que você indicar, entrevista você sobre o que falta e ajuda a escolher qual problema resolver primeiro. No exemplo, vale verificar se o estoque pode ser confirmado antes. Ao final, você recebe uma recomendação, o que a sustenta e a próxima verificação antes de assumir um compromisso.

## Instalação

**Usa a IA pelo navegador?** [Claude na web](#claude-na-web) · [ChatGPT](#chatgpt) · [Codex na nuvem](#codex-na-nuvem)

### Copie e cole no Codex ou no Claude Code

Abra o projeto em que quer usar a skill e envie a mensagem abaixo. A IA precisa conseguir acessar o repositório e instalar skills no seu ambiente.

```text
Instale para mim, neste projeto, a skill de diagnóstico comercial deste repositório:
https://github.com/fabriciopedreira/propostas-comerciais

Depois, use a skill em um exemplo fictício e me mostre como começar com um cliente meu.
```

Se a IA pedir permissão para instalar a skill, confira o projeto e a origem antes de aceitar. Se ela só conseguir ler os arquivos, a demonstração pode funcionar sem que a skill fique disponível em outras conversas. Para conferir, abra outra conversa no mesmo projeto e use a mensagem abaixo.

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

## Instalação pelo navegador

### Claude na web

1. [Baixe o ZIP do diagnóstico](https://github.com/fabriciopedreira/propostas-comerciais/raw/refs/heads/main/downloads/diagnostico-comercial.zip) e mantenha o arquivo compactado.
2. Em [Claude → Plugins](https://claude.ai/plugins), selecione **Add → Upload plugin** e envie o ZIP. Se você vê **Customize** no menu, vá a **Customize → Skills → + → Create skill → Upload a skill**.
3. Confirme que o diagnóstico aparece entre os seus plugins ou skills e está ativo. Abra uma nova conversa e experimente a [mensagem de exemplo](#como-começar).

Se a opção estiver ausente, confira em **Settings → Capabilities** se a criação de arquivos e a execução de código estão habilitadas. Contas de equipe podem depender das configurações da organização. [Guia do Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

### ChatGPT

Se o seu espaço de trabalho oferece Skills, [baixe o ZIP do diagnóstico](https://github.com/fabriciopedreira/propostas-comerciais/raw/refs/heads/main/downloads/diagnostico-comercial.zip). Abra **Plugins → Skills → Add → Upload from your computer**, selecione o arquivo e aguarde a verificação. Confira se a skill está instalada antes de usar a [mensagem de exemplo](#como-começar). A disponibilidade depende da conta e das permissões do espaço de trabalho. [Guia do ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

### Codex na nuvem

Para disponibilizar a skill nas tarefas de um projeto, inclua os arquivos na branch que o Codex vai abrir. Isso permite que outras pessoas com acesso à branch também usem a skill.

1. [Baixe o ZIP do diagnóstico](https://github.com/fabriciopedreira/propostas-comerciais/raw/refs/heads/main/downloads/diagnostico-comercial.zip) e descompacte.
2. No repositório do seu projeto, copie a pasta `diagnostico-comercial` inteira para `.agents/skills/`. Confira se existe `.agents/skills/diagnostico-comercial/SKILL.md` e inclua a pasta no controle de versão.
3. Envie a alteração para a branch desejada. No Codex, abra uma nova tarefa nessa branch e teste a [mensagem de exemplo](#como-começar).

[Como o Codex encontra skills](https://developers.openai.com/codex/skills/) · [Como a nuvem carrega o projeto](https://developers.openai.com/codex/cloud/environments/)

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

1. [Baixe o ZIP do diagnóstico](https://github.com/fabriciopedreira/propostas-comerciais/raw/refs/heads/main/downloads/diagnostico-comercial.zip) e descompacte.
2. Copie a pasta inteira `diagnostico-comercial` para `.agents/skills/` do seu projeto no Codex ou `.claude/skills/` no Claude Code. Crie as pastas se necessário.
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
