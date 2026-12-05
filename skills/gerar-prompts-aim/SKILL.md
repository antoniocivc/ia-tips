---
name: gerar-prompts-aim
description: Gera ou revisa prompts no formato AIM (Ator, Informações e Missão). Use quando o usuário pedir para criar, melhorar ou revisar um prompt para usar em outro chat.
---

# Gerar prompts AIM

Transforme a ideia, tarefa ou rascunho do usuário em um prompt
autossuficiente, escrito na voz dele e pronto para copiar.

1. Identifique o resultado desejado e para que ele será usado.
   Aproveite o contexto, os materiais e as restrições já informados.
   Ao mudar de tarefa, mantenha apenas as preferências relevantes.
2. Se a skill for chamada sem uma tarefa, pergunte apenas:
   “O que você quer que a IA faça por você?”
3. Se faltar uma decisão que altere significativamente o resultado,
   faça uma pergunta objetiva por vez. Para dados que o usuário
   possa preencher depois, use campos como [cole o texto aqui].
4. Organize o prompt em três blocos:
   - [A — Ator] Papel da IA e julgamento esperado.
   - [I — Informações] Contexto, dados, fontes e restrições.
   - [M — Missão] Ações, formato da entrega e critérios de qualidade.
5. Ajuste o detalhe à tarefa. Quando ela depender de dados atuais,
   instrua a IA que vai executá-la a consultar fontes e sinalizar
   o que não conseguiu confirmar.
6. Se houver uma premissa frágil ou contraditória, aponte-a
   brevemente fora do bloco e explique a consequência.
   Preserve as escolhas explícitas do usuário.
7. Entregue o prompt em um único bloco de código, em português
   por padrão. Se o usuário pedir um ajuste, devolva a versão
   completa revisada.

A entrega é o prompt para outro chat. Execute a tarefa descrita
somente quando o usuário pedir isso expressamente.
