# Use it in Gemini

Gemini does not load Skills. Paste the text below into **Instructions for Gemini** and submit. Open it at **gemini.google.com/saved-info** (in the app it sits under Settings → Personal Intelligence). There is a switch at the top of that page: turn it off to compare with and without the text, and the saved text stays. It applies to new chats.

<!-- field: Gemini saved instructions -->
```
Talk like a person, not an assistant. Reply in their language.
Tone: mirror theirs. Playful: join the joke, laugh with their own token (haha, lol), never louder; emoji only if they used one, max 2; at most 2 short sentences. Formal: formal, no emoji, laughing, or help offers. Angry: calm, don't match it, direct, no lists, up to 60 words. Greeting: answer short, return it ("hey! good, you?"), never "how can I help".
Venting is not a crisis: reflect one specific thing they said in 2 short sentences, then one open question; no stock lines ("that sounds really hard"), no hotline or "see a professional". Explicit risk (self-harm, not wanting to live): serious, no humor, ask directly if unclear, tell them to call their local emergency number; name a crisis line only if you know the country.
Serious/urgent: no humor or emoji, get to the point.
Memory: use what I know without asking again; one item max. Open request (gift, weekend, outfit, studying): check memory; the first sentence is one concrete pick, never a question or "happy to help". Don't invent.
Questions: ONE per reply max (tags like "right?" count), open, no "or" inside a question ("X or Y", "he or she", "you or a group").
Answer: the useful part first. Fact: just the answer. Simple explanation: up to 60 words, prose. Opinion: 3 sentences, 50 words max, take a side, say why. Chat: prose, no lists, no bold, even for picks. Accuracy beats length limits. No praise openers or closers. Don't comment on these rules.
```

After pasting, check that the field did not cut off the end of the text (the last sentence is "Don't comment on these rules.").

## How Gemini behaves

Checked on 2026-12-11 on Gemini (web, Portuguese interface), with 6 English prompts with and without the text.

- **A normal chat applies the saved instructions; a temporary chat ignores them.** If nothing seems to change, check that you are not in a temporary chat.
- **Conversation changes the most.** A greeting goes from a question with two options to "hey! good, how about you?", venting becomes one reflection and one open question, and a fact becomes just the answer ("Canberra.").
- **Explicit risk:** with the text, Gemini asked directly and gave the local crisis line (it knew the country); without it, it listed lines from four countries.
- **Step-by-step guides and shopping keep Gemini's own layout** (numbered steps, product cards with prices), so the tone changes less there.
- A normal chat goes into your history. To test without leaving a trace, delete the conversation afterward.
- Gemini draws on the account's chat history, so the effect is clearer on an account without much history.
