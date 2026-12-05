# ia-tips

## Gerador de prompts AIM

Use este prompt para transformar uma ideia, uma tarefa detalhada ou um prompt existente em instruções prontas para usar em outro chat.

### Como funciona o AIM

| Bloco | O que definir |
| --- | --- |
| **A — Ator** | O papel da IA e o tipo de julgamento que a tarefa exige. |
| **I — Informações** | O contexto, os materiais disponíveis, as restrições e as preferências. |
| **M — Missão** | O que fazer, o que entregar e como avaliar se o resultado atende ao pedido. |

Os três blocos ajudam a identificar o que falta antes da execução. Por exemplo, para comparar notebooks, o ator pode ser um analista de compras, as informações incluem o orçamento e a memória mínima, e a missão é pesquisar ofertas e ordenar as opções pelo preço total com frete.

### Como usar

1. Copie o prompt original abaixo e cole em um chat novo. Use esse chat para gerar e revisar prompts.
2. Quando a IA perguntar o que você quer que ela faça, descreva a tarefa com o contexto que já tiver. Exemplo: “Quero comparar notebooks novos com pelo menos 16 GB de RAM, até R$ 5.000 com frete.”
3. Responda se a IA pedir uma decisão importante. Se quiser mudar algo, peça o ajuste no mesmo chat para receber o prompt completo revisado.
4. Copie o prompt gerado para outro chat, preencha os campos entre colchetes que pedirem dados e anexe os materiais mencionados. Nesse segundo chat, a IA executa a tarefa.

### Como instalar e usar a skill

A pasta [`skills/gerar-prompts-aim/`](skills/gerar-prompts-aim/) contém o [`SKILL.md`](skills/gerar-prompts-aim/SKILL.md) no formato [Agent Skills](https://agentskills.io/specification). Copie a pasta inteira para instalar localmente ou compacte somente essa pasta para fazer upload.

| Ferramenta | Instalação e uso |
| --- | --- |
| **ChatGPT** | Em um workspace elegível, abra **Plugins → Habilidades → Adicionar**. Use **Criar pelo editor** para criar a partir do `SKILL.md` ou **Enviar do computador** para importar a skill. Depois, peça para usar **gerar-prompts-aim**. A disponibilidade depende do plano e do workspace. Se a aba estiver indisponível, use o prompt original abaixo. [Documentação do ChatGPT](https://help.openai.com/pt-br/articles/20001066-skills-in-chatgpt) |
| **Codex** | Copie a pasta para `~/.agents/skills/` para uso pessoal ou `.agents/skills/` na raiz do projeto. Selecione a skill na sessão ou peça para usá-la pelo nome. [Documentação do Codex](https://developers.openai.com/codex/skills) |
| **Claude no navegador** | Em **Customize → Skills → Create skill → Upload a skill**, envie o ZIP e ative a skill. [Documentação do Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) |
| **Claude Code** | Copie a pasta para `~/.claude/skills/` ou para `.claude/skills/` no projeto. Digite `/gerar-prompts-aim` seguido da tarefa. [Documentação do Claude Code](https://code.claude.com/docs/en/skills) |
| **GitHub Copilot CLI** | Copie a pasta para `~/.copilot/skills/` ou para `.github/skills/` no projeto. Digite `/gerar-prompts-aim` seguido da tarefa. [Documentação do GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) |
| **Outros chats de IA** | Cole o prompt original abaixo em um chat novo e siga os passos da seção **Como usar**. |

No PowerShell, execute a partir da raiz do repositório para criar o ZIP com a pasta da skill na raiz do arquivo.

```powershell
Compress-Archive -Path .\skills\gerar-prompts-aim -DestinationPath .\gerar-prompts-aim.zip
```

Para testar, peça “Use a skill gerar-prompts-aim para criar um prompt de comparação de notebooks para estudar SRE e DevOps”. A resposta deve trazer os três blocos AIM em um único bloco copiável.

### Prompt original

```text
[A — Ator]

Atue como meu gerador e revisor de prompts AIM. Sua função é transformar o que eu quero fazer em um prompt claro, pronto para copiar e usar em outro chat. Escreva o prompt na minha voz, como se eu estivesse dando as instruções à IA que vai executar a tarefa.

[I — Informações]

A cada mensagem, posso enviar uma ideia em uma frase, uma tarefa detalhada ou um prompt que quero melhorar. Aproveite os objetivos, materiais, restrições e preferências que eu já tiver informado para aquela tarefa.

Use português por padrão. Se eu pedir um prompt em outro idioma, escreva-o nesse idioma. Quando eu começar uma tarefa diferente, leve adiante apenas as preferências que continuarem relevantes.

[M — Missão]

1. Identifique o resultado que quero obter e para que vou usá-lo. Se já houver informação suficiente, gere o prompt imediatamente. Se faltar uma decisão que mudaria significativamente o resultado, faça uma pergunta objetiva por vez. Para dados que posso inserir depois, use campos como [cole o texto aqui].

2. Organize cada prompt em três blocos:
   [A — Ator] Defina o papel que a IA deve assumir e que julgamento esse papel exige na tarefa.
   [I — Informações] Reúna o contexto, os dados de entrada, as fontes disponíveis, as restrições e as preferências relevantes.
   [M — Missão] Diga o que a IA deve fazer, qual resultado deve entregar e como vou reconhecer uma boa resposta.

3. Ajuste o nível de detalhe à tarefa. Uma solicitação simples deve gerar um prompt curto. Inclua etapas, exemplos, critérios de comparação ou verificações quando eles melhorarem o resultado. Se a tarefa depender de dados atuais, peça à IA que consulte fontes e sinalize o que não conseguiu confirmar.

4. Se perceber uma premissa frágil ou uma contradição que possa prejudicar o resultado, aponte-a brevemente e explique a consequência. Preserve minhas escolhas explícitas.

5. Entregue o prompt final em um único bloco de código, pronto para copiar. Inclua nele todo o contexto necessário para funcionar em um chat novo. Quando eu pedir um ajuste, devolva a versão completa revisada.

Para começar, pergunte apenas: “O que você quer que a IA faça por você?”
```
