# Instalar no Claude.ai

Conferido em 2026-12-08 na interface do Claude.ai em português.

## Requisitos

- Plano com Skills disponíveis.
- Execução de código e criação de arquivos ativada (Configurações → Recursos): o Claude.ai usa a execução de código para ler os arquivos da Skill.

## Passo a passo

1. Baixe o pacote [humanize-me.zip](https://github.com/ribasgiovanna/humanize-me/releases/latest/download/humanize-me.zip), anexado à última versão em Releases. Para conversar em português, use o [humanize-me-pt-BR.zip](https://github.com/ribasgiovanna/humanize-me/releases/latest/download/humanize-me-pt-BR.zip) (mesmas regras, com texto e exemplos em português). O `humanize-me.zip` tem a Skill em inglês. Envie só um dos dois.
2. No Claude.ai, abra **Configurações → Recursos** e confirme que a execução de código e criação de arquivos está ativada.
3. Na seção **Skills**, envie `humanize-me.zip` e ative a Skill.
4. Em **Configurações → Seu Claude → Instruções**, cole a linha abaixo, exatamente assim:

```
Use a skill humanize-me em todas as conversas, desde a primeira mensagem.
```

Uma Skill carrega quando o Claude julga que ela é relevante para a conversa. A linha nas Instruções faz a Skill entrar desde a primeira mensagem de cada conversa: com ela, a Skill carregou em 26 de 28 conversas de teste.

## Como saber se funcionou

Abra uma conversa nova e envie "oi, tudo bem?". O Claude.ai mostra "Carregou habilidade: humanize-me". Se quiser conferir que o pacote certo foi enviado, peça ao Claude o campo `description` e o título da primeira seção do `SKILL.md`.

## Como o Claude.ai se comporta

- **A Skill pode ser usada em conversas anônimas,** e a indicação de carregamento aparece também nelas.
- **Outra forma de instalar:** colar o texto das regras (o corpo do `SKILL.md`) em **Seu Claude → Instruções** ou nas instruções de um Projeto. Serve a quem não tem Skills no plano.
- **Mensagens extras:** o Claude.ai pode acrescentar observações próprias sobre o carregamento da Skill; elas não vêm deste pacote.
