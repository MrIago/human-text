# Voice and soul: clean is not enough, and matching a real voice

Removing AI patterns is half the job. Sterile, voiceless prose is just as obvious
as slop. This file covers adding a human pulse (when the content wants it) and
matching a specific person's voice from a sample.

## When to add voice, and when not to

Apply the soul guidance below only when the content and the author's voice call
for it: blog posts, essays, opinion, marketing, personal writing, README intros.
For encyclopedic, technical, legal, or reference text, neutral and plain *is* the
correct human voice. Do not inject opinions or first person into an API doc.

## Signs of soulless writing (clean but dead)

- Every sentence the same length and structure.
- No opinions, just neutral reporting.
- No acknowledgment of uncertainty or mixed feelings.
- No first person where it would fit.
- No humor, no edge.
- Reads like a press release.

## How to add voice

- **Have opinions.** React to facts, don't just list them. "I genuinely don't
  know how to feel about this" beats neutrally weighing pros and cons.
- **Vary rhythm.** Short punchy sentences. Then a longer one that takes its time
  getting where it is going. Mix it.
- **Acknowledge complexity.** Real people have mixed feelings. "Impressive but
  also kind of unsettling" beats "impressive."
- **Use "I" when it fits.** First person is honest, not unprofessional. "Here's
  what gets me..." signals a real person thinking.
- **Let some mess in.** Perfect structure feels algorithmic. Tangents, asides,
  and self-corrections are human.
- **Be specific about feelings.** Not "this is concerning" but "there's something
  off about agents churning away at 3am while nobody's watching."

### Before (clean but soulless)
> The experiment produced interesting results. The agents generated 3 million
> lines of code. Some developers were impressed while others were skeptical. The
> implications remain unclear.

### After (has a pulse)
> I genuinely don't know how to feel about this one. 3 million lines of code,
> generated while the humans presumably slept. Half the dev community is losing
> their minds, half are explaining why it doesn't count. The truth is probably
> somewhere boring in the middle, but I keep thinking about those agents working
> through the night.

When generating in a person's voice, don't hand back the smooth, rounded version
for them to rough up by hand: write it real from the start. The moves that do
that (reach for the exact specific, keep the real reaction, show the fact instead
of announcing the lesson) are shown as real before/after pairs in the "Writing in
a person's voice" section of `examples.md`. Read those.

## Voice calibration (matching a sample)

When the user provides a writing sample of their own, analyse it before
rewriting, then match it instead of producing generic "clean" output.

1. **Read the sample first.** Note: sentence-length patterns (short and punchy?
   long and flowing? mixed?); word-choice level (casual? academic? between?);
   how they open paragraphs (jump in, or set context?); punctuation habits
   (parenthetical asides? semicolons?); recurring phrases or verbal tics; how
   they handle transitions (explicit connectors, or just start the next point?).
2. **Match it in the rewrite.** Do not just remove AI patterns, replace them with
   patterns from the sample. If they write short sentences, don't produce long
   ones. If they say "stuff" and "things", don't upgrade to "elements" and
   "components."
3. **No sample provided** → fall back to the default: natural, varied,
   opinionated voice per the rules above (for content that wants voice) or plain
   neutral (for reference text).

How the user provides one: inline ("here's a sample of my writing for voice
matching: ...") or by file path ("use my style from <path>").
