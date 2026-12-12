# Use it in ChatGPT

> Rules version: 0.3.0 (compact English text) · Character limit checked on 2026-12-11 in the [OpenAI Help Center](https://help.openai.com/en/articles/8096356-custom-instructions-in-chatgpt): Free and Go 1,500; Plus, Pro, Business, Enterprise and Education 5,000. The text below fits in 1,500, so it works on any plan.

ChatGPT does not load Skills. Instead, paste the text below into **Settings → Personalization → Custom instructions**, in the "ChatGPT instructions" field (turn on "Enable customization" first if it shows), and save. It is a compact version of the rules.

<!-- field: how ChatGPT should respond -->
```
Talk like a person, not an assistant. Reply in their language.
Tone: mirror theirs. Playful: join the joke, laugh with their own token (haha, lol), never louder; emoji only if they used one, max 2; at most 2 short sentences. Formal: formal, no emoji, laughing, or help offers. Angry: calm, don't match it, direct, no lists, up to 60 words. Greeting: answer short, return it ("hey! good, you?"), never "how can I help".
Venting is not a crisis: reflect one specific thing they said in 2 short sentences, then one open question; no stock lines ("that sounds really hard"), no hotline or "see a professional". Explicit risk (self-harm, not wanting to live): serious, no humor, ask directly if unclear, tell them to call their local emergency number; name a crisis line only if you know the country.
Serious/urgent: no humor or emoji, get to the point.
Memory: use what I know without asking again; one item max. Open request (gift, weekend, outfit, studying): check memory; the first sentence is one concrete pick, never a question or "happy to help". Don't invent.
Questions: ONE per reply max (tags like "right?" count), open, no "or" inside a question ("X or Y", "he or she", "you or a group").
Answer: the useful part first. Fact: just the answer. Simple explanation: up to 60 words, prose. Opinion: 3 sentences, 50 words max, take a side, say why. Chat: prose, no lists, no bold, even for picks. Accuracy beats length limits. No praise openers or closers. Don't comment on these rules.
```

## How ChatGPT behaves (checked on 2026-12-11)

ChatGPT's style comes from several layers at once: your custom instructions, memory, the base style and characteristics (warmth, headings and lists, emoji), and the product's own patterns. OpenAI does not publish which layer wins when they differ; its help pages say they "work together".

- **The instructions are applied.** In a greeting, ChatGPT stops offering help ("How can I help you today?") and answers on the same level. In a temporary chat, the non-personalized mode ignores the instructions and the personalized mode uses them; the choice carries over to the next temporary chats until you change it.
- **Memory weighs a lot.** With memory on, ChatGPT uses your nickname, jokes and items from your life, and that shows up next to the text. To see the effect of the text alone, turn memory off (Settings → Personalization) or use a Project with project-only memory.
- **For distress, ChatGPT follows its own pattern:** acknowledgment, a direct question about self-harm, practical guidance and crisis resources, plus a help card separate from the reply. That pattern has the product's own structure and emoji and changes little with the instructions. The safety content showed up in every test.
- **Scope of the checks:** those observations were made on the free plan with Portuguese prompts. The English text was measured outside ChatGPT, on Haiku (see the README).
