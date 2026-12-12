# Install on Claude.ai

Checked on 2026-12-08 on the Portuguese Claude.ai interface.

## Requirements

- A plan with Skills available.
- Code execution and file creation turned on (Settings → Capabilities): Claude.ai uses code execution to read the Skill's files.

## Steps

1. Download [humanize-me.zip](https://github.com/ribasgiovanna/humanize-me/releases/latest/download/humanize-me.zip), attached to the latest release.
2. In Claude.ai, open **Settings → Capabilities** and confirm that code execution and file creation are on.
3. In the **Skills** section, upload `humanize-me.zip` and turn the Skill on. If you talk to Claude in Portuguese, use [humanize-me-pt-BR.zip](https://github.com/ribasgiovanna/humanize-me/releases/latest/download/humanize-me-pt-BR.zip) instead (same rules, Portuguese text and examples). Upload only one of them.
4. In **Settings → Your Claude → Instructions**, paste this line exactly:

```
Use the humanize-me skill in every conversation, from the first message.
```

A Skill loads when Claude judges it relevant to the conversation. The line in Instructions makes the Skill load from the first message of each conversation: with the Portuguese version of this line, the Skill loaded in 26 of 28 test conversations.

## How to tell it worked

Open a new conversation and send "hi, how's it going?". Claude.ai shows that it loaded the skill "humanize-me". To check that the right package was uploaded, ask Claude for the `description` field and the title of the first section of `SKILL.md`.

## How Claude.ai behaves

- **The Skill can be used in anonymous conversations,** and the loading indicator shows up there too.
- **Another way to install:** paste the rules text (the body of `SKILL.md`) into **Your Claude → Instructions** or into a Project's instructions. Useful if your plan has no Skills.
- **Extra messages:** Claude.ai may add its own notes about loading the Skill; they do not come from this package.
