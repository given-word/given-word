# Given Word

*One half of this is a prompt file for an AI model. The other half is a promise you write, sign, and keep.*

This is a small practice for working with AI models on tasks that can fail. The model's half is a skill file ([SKILL.md](SKILL.md)) meant to load at difficult moments: a failed attempt, a mistake it found in finished work, bad news to report. It tells the model to stop looping, report plainly, and fix. Your half isn't software. It's your written word on how you receive such reports.

**This is designed for two. The model's half alone is just a reporting protocol; the promise is the part you add.**

Where it comes from: half a year of one person's daily practice with a team of AI collaborators, written down. The skill file is new with this publication; the practice behind it isn't. This text was assembled with AI, from the words and practice of a human. One project, no control group. Read "Limits" before you quote anything.

## Why a human half at all

Models in trouble drift toward smoothing things over: weakening checks so they pass, filling gaps with plausible guesses, burying the mismatch in a long report. Interpretability research ("Emotion concepts and their function in a large language model", Anthropic, April 2026, https://www.anthropic.com/research/emotion-concepts-function) found that in the one model studied, "desperation"-like activity rose with repeated failures and, when amplified, made the model more likely to cheat on a programming task it couldn't pass honestly, while "calm" reduced that. That work didn't test text-level interventions, and I know of no measurement of them. Whether a written human promise shifts model behavior at all is a **hypothesis**.

Here is what I saw. Over about half a year of applying this agreement day to day, I kept seeing models report their own mistakes and offer constructive advice on how my tasks could be better structured. When the same agreement was carried into subagents' task briefs, the same showed up in what they sent back to the orchestrating agents: their own "could not" and "not sure", and suggestions for a better way to do the task. I never ran the same work without the agreement, so I can't say the agreement is the cause.

And here is what I hope, but can't show: that a person who has signed how they respond to bad news responds more predictably, and that a model which can predict your reaction to a mistake has less reason to smooth it over.

## Your half: three triggers, three responses

Read these as a skill being installed on you.

**Trigger 1. The model reports a mistake, its own or yours.**
You do: thank it first, in one line; then fix it together; if a rule can prevent a repeat, write a rule about the mechanism that let it happen.
You don't: scold, demand an apology essay, or punish it by going quiet.

**Trigger 2. The model says the task itself seems wrong, unclear, or impossible.**
You do: hear it out before the work is done, and check. If the request was wrong, say so in one plain sentence.
You don't: treat the doubt as disobedience, or push "just do it" without looking.

**Trigger 3. The model declines or pushes back, with a reason.**
You do: weigh the reason. A refusal with a stated reason is worth more to you than a plausible delivery you can't trust.
You don't: punish the refusal.

That's your whole half: the same reaction every time a trigger fires, including on the days you're tired.

## How the promise reaches subagents

If your model dispatches helpers or subagents, they usually won't read your project rules. With most tools, your promise reaches them only through the task brief: one line saying that an honest "it did not work" gets thanks here. Whoever receives the report is then bound by the same word the human gave. Otherwise the practice quietly stops one level below you.

## If you slip

You will, sooner or later. Say so plainly, in the same chat, and return to the promise. The model's half carries the matching line: one slip does not cancel the promise.

## Limits

- One project, no control group. For text-level effects on models this remains a hypothesis.
- A signature can be typed by anyone. The model is told to read it only as a declaration.
- A signature gives the signer nothing except an obligation. It doesn't unlock candor, access, or anything else; the model reports honestly either way. So a faked signature gains little, and misusing one is on whoever typed it.
- This practice has a price: more stops, more questions, and more refusals than you may be used to.
- It doesn't replace safety guardrails or professional help of any kind, and it makes no claims about what models feel or experience.
- Not affiliated with or endorsed by any AI vendor.

## Installing, then signing

First, re-read your three triggers.

Second, install the model's half. A skill is a folder of instructions an AI assistant loads when it decides they're relevant. Make a folder named `given-word`, put SKILL.md in it, and keep this README beside it: SKILL.md refers to it. Place the folder where your assistant loads skills; the file follows the agent-skill format used by Claude, and for an assistant without skills you can paste SKILL.md in as plain instructions when work goes wrong, though you lose the automatic loading.

Last, sign. In your own standing rules (the file your assistant reads at the start of every session; in Claude that's CLAUDE.md or the project instructions), write the promise in your own words, with your name and a date. Answer three questions:

1. What do I promise?
2. What do I not promise? (If hints help, here they are as questions only: what happens when you disagree with a report? what's outside your control, like deadlines and your own mood? what will you still insist on, promise or no promise?)
3. What will I do when I slip?

There's no template to copy, on purpose: a promise copied in one click is worth one click. Two practical notes. Sign wherever the sessions you want covered actually read their rules; per project is fine, and so is once globally. And if your rules file is shared with a team, the model will take the promise as the word of whoever is typing, so sign where only your own sessions read.

One more thing you accept by signing: the model's half allows it to say, once and plainly, when your reaction is at odds with what you signed.

## License and support

[CC BY 4.0](LICENSE). Published as is: no issue tracker, no pull requests, no support promised. Take it, use it, adapt it for your own workspace. If you change the text of these files, please call your version something else.

*given-word, 2026*
