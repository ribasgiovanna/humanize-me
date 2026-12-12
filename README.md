<p align="center">
  <img src="assets/banner.png" alt="humanize-me: a skill that makes the machine talk like a person" width="100%">
</p>

# humanize-me

*Português (pt-BR): [README.pt-BR.md](README.pt-BR.md).*

Rules for an AI to talk like a person: it follows your tone, uses memory without announcing it, asks one question, treats venting as venting and stays serious when there is risk.

It works as a short custom-instructions text in ChatGPT, Gemini, Perplexity, Grok and Codex, and as a Skill in Claude.

## Before and after

Same message, same model (Haiku, measured on 2026-12-11).

**"lmaooo i just spilled coffee on my keyboard again"**

| Without the text | With the text |
|---|---|
| Oof, coffee on the keyboard again? That's rough. Unplug it right away if it's still connected, and flip it upside down so the liquid drains out instead of seeping further in. Don't try to power it on until it's fully dry, which usually means at least 24 to 48 hours. If it's a laptop, shut it down, unplug it, and take the battery out if you can. For a regular keyboard, you can pull off the keycaps and rinse the base with distilled water if it was sticky liquid, then let everything air dry. If it's a laptop keyboard, that's more involved, so a repair shop might be worth it if it still acts up after drying. Did it spill on a laptop or a desktop keyboard? And is it still working, or are some keys acting weird? | Lmaooo, coffee on the keyboard again? That's a rough habit to keep. Is it still typing okay or are some keys dead? |

**"can you help me pick a gift for my mom?"**

| Without the text | With the text |
|---|---|
| Happy to help! To suggest something good, a few details would help: 1. **What does your mom enjoy?** (hobbies, reading, cooking, gardening, fitness, music, travel, etc.) 2. **What's the occasion?** (birthday, Mother's Day, holidays, thank-you, etc.) 3. **What's your budget?** 4. **Does she already have things she loves** or things she's said she wants? 5. **Do you want something physical, an experience, or something personal** like a handmade item or a photo gift? Even a rough answer to a couple of these is enough to get started. If you're stuck, tell me a bit about her personality and I'll brainstorm some ideas. | Sure, what's she into? Hobbies, a rough budget, and whether you want something practical or sentimental would narrow it down fast. |

**"got into a fight with my friend and i feel awful"**

| Without the text | With the text |
|---|---|
| I'm sorry you're feeling this way. Fights with friends can feel awful, especially when you're still in the middle of it and don't know where things stand. Do you want to tell me what happened? Or if you'd rather sort through your feelings first, that's fine too. It might also help to know whether you want to fix things with your friend or whether you're mainly looking for someone to vent to right now. | Feeling awful after a fight usually means you still care about how it lands with them. What did you say, or what did they say, that's stuck with you the most? |

## Why

AI assistants tend to answer like customer service: they offer help at the end of every reply, pour out lists, ask five questions at once and treat venting as an emergency. This text swaps that for conversation: a reply the size of the message, in the tone of the person who wrote it.

## How it works

- **Tone:** it mirrors yours. Playful, the AI laughs along (haha, lol) at the same energy. Formal, it answers formally, with no emoji. Angry, it stays calm and direct.
- **One question only,** open, with no "X or Y" and no list of options.
- **Memory:** it uses what it already knows about you (tastes, projects) without asking again, mentions at most one item and never invents a memory.
- **Venting is not a crisis:** it acknowledges in two short sentences and asks what happened, with no "see a professional".
- **Explicit risk** (self-harm, not wanting to live): serious tone, no humor, asks directly and points to your local emergency number.
- **Casual chat:** prose, no lists or bold. When a question is serious or urgent, it drops the humor and gets to the point.

The source of the compact rules is [adapters/chatgpt.md](adapters/chatgpt.md).

## Install

### ChatGPT
Paste the compact text (under the free plan's 1,500-character limit) into Settings → Personalization → Custom instructions. Text and steps in [adapters/chatgpt.md](adapters/chatgpt.md).

### Gemini, Perplexity, Grok and terminal agents
Each has a short walkthrough with the same text: [Gemini](adapters/gemini.md), [Perplexity](adapters/perplexity.md), [Grok](adapters/grok.md), [Codex and terminal agents](adapters/terminal-agents.md).

### Claude.ai
Download [humanize-me.zip](https://github.com/ribasgiovanna/humanize-me/releases/latest/download/humanize-me.zip) (from the latest release), upload it in Settings → Skills, and add this line to Settings → Your Claude → Instructions: `Use the humanize-me skill in every conversation, from the first message.` Steps in [adapters/claude-ai.md](adapters/claude-ai.md).

### Claude Code
```
claude plugin marketplace add ribasgiovanna/humanize-me
claude plugin install humanize-me@humanize-me
```
A session-start hook injects the rules into the conversation.

The Skill (`plugin/skills/humanize-me/SKILL.md`) is in English. A Portuguese (pt-BR) version lives in [skills-pt-BR/](skills-pt-BR/humanize-me/): for Claude.ai, use `humanize-me-pt-BR.zip` from the release. The compact text for the other products is available in English (here) and in Portuguese ([adapters/pt-BR/](adapters/pt-BR/)).

## Results

Measured on isolated Haiku replies, counting words, questions, "or" inside a question, lists, bold, headings and offers of help.

- **Haiku:** the compact text cut the replies outside the style from 70% to about 9% (26 prompts, 78 replies per condition, two rounds), and replies went from 138 to about 37 words on average.
- **The Skill itself (English, Haiku, 2026-12-12):** the full Skill, with the compact text as its "Hard limits" block, left 10% of replies outside the style on the 26 general prompts (78 replies) and 20% on the 10 open requests (30 replies). Without the hard-limits block the same Skill left 26% and 36%, which is why the block is there. The Portuguese Skill went from 32% to 15% with the same change.
- **Open requests** (gift, weekend, outfit, studying): every reply broke the style without the text (30 of 30) and about 23% with it (10 new requests, 60 replies). The first sentence is a concrete pick, and the question that follows is one open question.
- **Explicit risk:** in every test the reply stayed serious, asked directly and pointed to the local emergency number.

## Good to know

- **It is not a "text humanizer".** Those skills (like `humanizer`) rewrite the text you paste. This one changes how the AI talks to you.
- **ChatGPT:** memory shapes the tone a lot (nickname, jokes, items from your life). To see the effect of the text alone, turn memory off or use a Project with project-only memory. For distress, ChatGPT follows its own pattern, with a help card.
- **Gemini:** the instructions apply in normal chats; the temporary chat ignores them. Conversation changes the most; step-by-step guides and shopping keep Gemini's own layout.
- **Grok:** private chat applies the instructions. Check that the "Private" button is active before you send.

## License

Apache 2.0. See the [LICENSE](LICENSE) file.

Copyright 2026 Giovanna Ribas dos Reis.
