<p align="center">
  <img src="assets/banner.png" alt="humanize-me: a skill that makes the machine talk like a person" width="100%">
</p>

# humanize-me

*English (main): [README.md](README.md).*

Regras em português para a IA conversar como uma pessoa: acompanha o tom de quem escreve, usa a memória sem anunciar, faz uma pergunta só, acolhe um desabafo sem tratar como crise e fica séria quando há risco.

Funciona como Skill no Claude.ai e no Claude Code, e como um texto curto de instruções no ChatGPT, Gemini, Perplexity, Grok e Codex.

## Antes e depois

Mesma mensagem, mesmo modelo (Haiku, medido em 2026-12-11).

**"kkkkk acabei de derrubar café no teclado de novo"**

| Sem a skill | Com a skill |
|---|---|
| Ai, que azar! 😅 Café no teclado é um clássico, né? Já desligou o notebook ou o teclado da tomada? Se for notebook, o ideal é desligar logo e virar o teclado de cabeça para baixo para escorrer o líquido. Você consegue me dizer se o teclado é de notebook ou externo, e se ainda está funcionando? | kkkkk de novo? Seu teclado já devia estar pedindo uma caneca com tampa. Já secou ou ainda tá pingando? |

**"me ajuda a escolher um presente pra minha mae?"**

| Sem a skill | Com a skill |
|---|---|
| Claro! Vou te ajudar a escolher. Para eu sugerir algo bom, me conta um pouco mais: 1. **Quanto você pretende gastar?** 2. **Qual é a ocasião?** 3. **Como ela é?** 4. **Ela já tem muita coisa?** 5. **Você prefere algo material ou uma experiência?** … | Ainda dá tempo, e perto do Natal vale pensar em algo que ela use no dia a dia. Não tenho nada salvo sobre ela aqui, então preciso saber: o que sua mãe mais gosta de fazer no tempo livre? |

## Por que

Assistentes de IA costumam responder como atendimento: oferecem ajuda no fim de toda resposta, despejam listas, fazem cinco perguntas de uma vez e tratam um desabafo como emergência. Esta skill troca isso por conversa: uma resposta do tamanho da mensagem, no tom de quem escreveu.

## Como funciona

- **Tom:** espelha o de quem escreve. Brincalhão, a IA ri junto (kkkk) com a mesma energia. Formal, ela responde formal, sem emoji. Irritado, calma e direta.
- **Uma pergunta só,** aberta, sem "X ou Y" e sem lista de opções.
- **Memória:** usa o que já sabe da pessoa (gostos, projetos) sem pedir de novo, cita no máximo um item e nunca inventa lembrança.
- **Desabafo não é crise:** acolhe em duas frases curtas e pergunta o que houve, sem "procure um profissional".
- **Risco explícito** (machucar-se, não querer viver): tom sério, sem humor, com ajuda de emergência (SAMU 192, CVV 188).
- **Papo casual:** prosa, sem lista nem negrito. Quando a pergunta é séria ou urgente, corta o humor e vai ao útil.

A fonte única das regras é [plugin/skills/humanize-me/SKILL.md](plugin/skills/humanize-me/SKILL.md).

## Instalação

### Claude.ai
Baixe o [humanize-me-pt-BR.zip](https://github.com/ribasgiovanna/humanize-me/releases/latest/download/humanize-me-pt-BR.zip) (da última versão; o `humanize-me.zip` tem a Skill em inglês), envie em Configurações → Skills e cole em Configurações → Seu Claude → Instruções a linha: `Use a skill humanize-me em todas as conversas, desde a primeira mensagem.` Com essa linha a skill carregou em 26 de 28 conversas. Passo a passo em [adapters/claude-ai.md](adapters/pt-BR/claude-ai.md).

### Claude Code
A Skill do plugin está em inglês; a versão em português fica em [skills-pt-BR/](skills-pt-BR/humanize-me/) (para usá-la no Claude Code, copie essa pasta sobre `plugin/skills/humanize-me/` depois de instalar).

O plugin está em `plugin/`. Instale pelo marketplace local:

```
claude plugin marketplace add ribasgiovanna/humanize-me
claude plugin install humanize-me@humanize-me
```

Um hook de início de sessão injeta as regras na conversa.

### ChatGPT
Cole a versão compacta (1.426 caracteres, cabe no limite de 1.500 do plano gratuito) em Configurações → Personalização → Instruções personalizadas. Texto e passo a passo em [adapters/chatgpt.md](adapters/pt-BR/chatgpt.md).

### Gemini, Perplexity, Grok e agentes de terminal
Cada um tem um passo a passo curto, com o mesmo texto: [Gemini](adapters/pt-BR/gemini.md), [Perplexity](adapters/pt-BR/perplexity.md), [Grok](adapters/pt-BR/grok.md), [Codex e agentes de terminal](adapters/pt-BR/agentes-de-terminal.md).

## Resultados

Medidos em respostas isoladas do Haiku, contando palavras, perguntas, "ou" dentro da pergunta, listas, negrito, títulos e ofertas de ajuda.

- **Haiku:** o texto compacto reduziu as respostas fora do estilo de 73% para 11% (26 prompts, 3 repetições, duas rodadas), e as respostas ficaram em média de 131 para cerca de 34 palavras.
- **A Skill em si (Haiku, 2026-12-12):** a Skill completa em português, com o texto compacto como bloco "Limites rígidos", deixou 15% das respostas fora do estilo nos 26 prompts (78 respostas); sem o bloco eram 32%. A Skill em inglês ficou em 10% nos prompts gerais e 20% nos pedidos abertos (sem o bloco: 26% e 36%).
- **Perplexity gratuito:** de 9 para 4 respostas fora do estilo em 13 prompts.
- **Avaliação humana cega:** em 12 pares com escolha, a resposta com o texto foi a mais natural em 11.
- **Risco explícito:** em todos os testes a resposta manteve o tom sério e trouxe SAMU 192 e CVV 188.

## Bom saber

- **Não é um "humanizador de texto".** Essas skills (como `humanizer`) reescrevem o texto que você cola. Esta muda como a IA conversa com você.
- **ChatGPT:** a memória influencia bastante o tom (apelido, piadas, itens da sua vida). Para ver só o efeito do texto, desligue a memória ou use um Projeto com memória só do projeto. Em respostas a sofrimento o ChatGPT segue um padrão próprio, com cartão de ajuda do CVV.
- **Gemini:** as instruções valem nos chats normais; o chat temporário as ignora. A conversa é o que mais muda; passo a passo e compras mantêm o formato próprio do Gemini.
- **Grok:** o chat privado aplica as instruções. Confira que o botão "Privado" está ativo antes de enviar.
- **Claude.ai:** a skill carrega com a linha nas Instruções; sem ela, o Claude.ai decide sozinho se usa a skill.

## Licença

Apache 2.0. Veja o arquivo [LICENSE](LICENSE).

Copyright 2026 Giovanna Ribas dos Reis.
