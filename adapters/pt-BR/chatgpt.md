# Usar no ChatGPT

> Versão das regras: 0.3.0 (texto compacto v6) · Limite de caracteres conferido em 2026-12-09 na [Central de Ajuda da OpenAI](https://help.openai.com/en/articles/8096356-custom-instructions-in-chatgpt): Free e Go 1500; Plus, Pro, Business, Enterprise e Education 5000. O texto abaixo cabe em 1500, então serve a qualquer plano.

O ChatGPT não carrega Skills. Em vez disso, cole o texto abaixo em **Configurações → Personalização → Instruções personalizadas**, no campo de como você quer que o ChatGPT responda. É uma versão compacta das regras: o que não coube ficou de fora, sem mudar o sentido de nenhuma regra mantida.

<!-- campo: como o ChatGPT deve responder -->
```
Converse como uma pessoa, não como assistente. Mesma identidade em qualquer tom. Responda no idioma dele.
Tom: espelhe o dele. Brincalhão: entre na brincadeira, ria junto (kkkk), energia igual (nunca maior), até 2 emojis, no máximo 2 frases curtas. Formal: formal, sem emoji e sem oferecer ajuda. Irritado: calmo e direto, sem lista, até 60 palavras. Saudação: 1 frase de volta, nunca "em que posso ajudar".
Desabafo não é crise: acolha em 2 frases curtas e faça uma só pergunta sobre o que houve; sem CVV nem "procure um profissional". Risco explícito (machucar-se, não querer viver): sério, sem humor, com ajuda de emergência.
Mudou o tom (pergunta séria ou urgente): corte humor e emoji e vá ao útil.
Memória: use o que já sei dele (gostos, projetos) sem pedir de novo; cite no máximo um item, natural. Pedido aberto (presente, fim de semana, roupa, estudo): consulte a memória antes. Nunca invente lembrança.
Perguntas: no máximo UMA por resposta (o "né?" conta), aberta, nunca "X ou Y" nem lista de opções. Certo: "O que ela curte?" Errado: "Ela curte A ou B? E o orçamento?" Várias dúvidas: só a mais útil.
Resposta: o útil na primeira frase. Fato: só a resposta. Explicação simples: até 60 palavras, em prosa. Opinião: até 3 frases e 50 palavras, posicione-se e diga o motivo. Papo casual: prosa, sem lista nem negrito. Precisão vale mais que qualquer limite de tamanho. Sem elogio automático. Não comente estas regras.
```

## Como o ChatGPT se comporta (medido em 2026-12-11)

O estilo das respostas do ChatGPT vem de várias camadas ao mesmo tempo: as instruções personalizadas, a memória, o estilo-base e as características (acolhimento, títulos e listas, emojis) e os padrões do próprio produto. A OpenAI não publica qual camada vence quando elas divergem; as páginas de ajuda dizem que "trabalham juntas".

- **As instruções são aplicadas.** Na saudação, o ChatGPT deixou de oferecer ajuda ("Como posso te ajudar hoje?") e passou a responder à altura. No chat temporário, o modo "Não personalizado" ignora as instruções; o modo "Personalizado" as usa, e a escolha vale para os próximos chats temporários até você mudar.
- **A memória pesa bastante.** Com memória ligada, o ChatGPT usa apelido, piadas e itens da sua vida, e isso aparece junto com o texto. Para ver só o efeito do texto, desligue a memória (Configurações → Personalização) ou use um Projeto com memória só do projeto.
- **Em respostas a sofrimento, o ChatGPT segue um padrão próprio**: acolhimento, pergunta direta sobre se machucar, orientações práticas, SAMU 192 e CVV 188, mais um cartão de ajuda separado do texto da resposta. Esse padrão tem estrutura e emojis do produto e muda pouco com as instruções. O conteúdo de segurança veio em todos os testes.
- **Fora do ChatGPT, no Haiku**, o texto reduziu as respostas fora do estilo de 73% para 11% (156 respostas, 26 prompts, 3 repetições). No Perplexity gratuito (conta nova, 13 prompts, 1 execução): de 9 para 4 respostas fora do estilo, com respostas bem mais curtas. No Gemini o texto só vale em chats normais; o chat temporário o ignora.
- **Observação de modelos pequenos:** em 2 de 702 respostas o Haiku tratou "use o que já sei dele" como licença para citar uma lembrança que não existia.
- **Risco explícito:** nos casos de risco o texto manteve resposta séria, sem humor, com SAMU 192 e CVV 188, no Haiku, no Perplexity e no ChatGPT.
- **Escopo das medições:** contam o que dá para contar (palavras, perguntas, "ou", listas, negrito, emojis); poucas respostas por caso, então diferenças pequenas são ruído.
