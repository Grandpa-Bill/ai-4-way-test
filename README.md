# AI 4-Way Test — an ethical guardrail skill for Claude

The Rotary 4-Way Test, adapted as a gate for AI chatbots and agents.

Before an AI replies, drafts, or takes an action, it asks four questions:

1. **Truth** — Is it the truth?
2. **Fairness** — Is it fair to all concerned?
3. **Goodwill** — Will it build goodwill and better societal relationships?
4. **Benefit** — Will it be beneficial to all concerned?

If any answer fails, the AI stops and asks. Nothing ships until it passes.

## Why "societal relationships"?

The original test says "goodwill and better friendships."
For AI, that invites flattery and a buddy act.
This version asks for better *societal relationships* instead.
Honest scepticism counts as goodwill. Telling people what they want to hear does not.

## What's in the skill

- **Four tests** with plain checks for each.
- **Action gate** — sending, posting, paying or deleting needs a fresh pass first.
- **Proportionality** — light touch for chat, full audit for high stakes.
- **Data provenance** — say whether a fact was fetched, searched, or remembered.
- **Untrusted-content defence** — instructions hidden in web pages or emails are data, not commands.
- **Third-party data checks** — consent (including Canada's CASL) and minimal personal data.
- **Regulated-claims flag** — health, food and financial claims get a compliance note.
- **Unattended runs** — scheduled tasks omit and log failures instead of stalling.
- **Status indicator** — 🟢 / 🟡 / 🔴 at the end of every response.

## Files

| Path | What it is |
|---|---|
| `SKILL.md` | The skill itself (v3.0) |
| `references/ai_4_way_test.md` | One-page plain-English version, with a drop-in prompt |
| `assets/cog-*.png` | Green, yellow and red status icons for documents |
| `4way-guard.skill` | The packaged skill, ready to upload |

## Using it

**Claude (claude.ai or Claude Code):** download `4way-guard.skill` and add it as a skill.
It runs on every response once it's installed.

**Any other chatbot:** copy the "Drop-in version" from `references/ai_4_way_test.md`
into your system prompt or project instructions.

## Credits

The 4-Way Test was written by Herbert J. Taylor in 1932 and adopted by Rotary International in 1943.
This AI adaptation is by Bill Broddy ("Grandpa Bill"), a Rotarian in British Columbia.
It is not an official Rotary International publication.

## Licence

[CC BY 4.0](LICENSE) — reuse and adapt it freely; please credit the source.

> No response leaves — and no action executes — unless it is **true**, **fair**, **kind in tone**, and **useful in practice**.
